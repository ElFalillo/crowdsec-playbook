# Playbook CrowdSec — Detección y bloqueo colaborativo de ataques

Guía práctica para entender, instalar y probar CrowdSec en un laboratorio Proxmox con dos máquinas virtuales Debian 13: una víctima que se defiende y una atacante que simula un ataque de fuerza bruta por SSH.

## Índice

1. [Qué es CrowdSec](#qué-es-crowdsec)
2. [Ejemplo sencillo: los porteros de la ciudad](#ejemplo-sencillo-los-porteros-de-la-ciudad)
3. [Montaje del laboratorio](#montaje-del-laboratorio)
4. [Instalación en la víctima](#instalación-en-la-víctima)
5. [Configuración](#configuración)
6. [Pruebas: ataque de fuerza bruta SSH](#pruebas-ataque-de-fuerza-bruta-ssh)
7. [Gestionar bloqueos](#gestionar-bloqueos)
8. [Comandos favoritos](#comandos-favoritos)
9. [Problemas frecuentes y soluciones](#problemas-frecuentes-y-soluciones)
10. [Recomendaciones para producción](#recomendaciones-para-producción)
11. [Limpieza](#limpieza)
12. [Fuentes](#fuentes)

---

## Qué es CrowdSec

CrowdSec es un sistema de código abierto que detecta y bloquea ataques. Lee los logs de los servicios (SSH, nginx, Apache…), reconoce comportamientos de ataque (fuerza bruta, escaneos web, rastreo de vulnerabilidades) y bloquea la IP atacante en el cortafuegos.

| Pieza | Qué hace | Analogía |
| --- | --- | --- |
| **Security Engine** (motor) | Lee logs, los interpreta (*parsers*) y busca patrones de ataque (*scenarios*) | Las cámaras y el vigilante |
| **Bouncer** (remediación) | Ejecuta la decisión: bloquea la IP en el firewall, nginx, etc. | El portero |
| **cscli** | Herramienta de consola para ver alertas, bloqueos y configuración | El panel de control |

Flujo de un evento:

```
Log de SSH → Adquisición → Parser (entiende la línea) → Lista blanca → Escenario (¿es un ataque?) → Decisión (ban) → Bouncer (bloquea en el firewall)
```

**Es colaborativo:** cuando un servidor detecta un atacante, envía la señal de forma anónima a la red de CrowdSec y recibe a cambio una lista de bloqueo comunitaria con IPs que están atacando a otros.

**Diferencia con Fail2ban:** hace lo mismo que Fail2ban (leer logs y bloquear IPs), pero además comparte la información entre servidores y separa la detección (motor) del bloqueo (bouncers).

## Ejemplo sencillo: los porteros de la ciudad

Un portero de discoteca apunta a quien intenta colarse 5 veces en un minuto y no lo deja entrar durante 4 horas. Eso es Fail2ban.

Ahora imagina que todos los porteros de la ciudad comparten su lista. Si alguien causó problemas en otra discoteca anoche, tu portero ya lo tiene apuntado antes de que llegue a tu puerta. Eso es CrowdSec.

## Montaje del laboratorio

Hacen falta dos VMs en la misma red:

| VM | Papel | Qué se instala |
| --- | --- | --- |
| **victima** | Servidor protegido | Debian 13 + `openssh-server` + `crowdsec` + bouncer |
| **atacante** | Simula el ataque | Debian 13 + `sshpass` (nada de CrowdSec) |

> [!WARNING]
> No ataques desde tu propio PC ni desde la máquina con la que administras la víctima: CrowdSec bloquearía esa IP y perderías el acceso SSH. Usa siempre una VM atacante desechable.

> [!TIP]
> Si las VMs son clones y se llaman igual, cambia el nombre de una para no confundirte de terminal: `sudo hostnamectl set-hostname atacante`.

Para ver la IP de cada VM:

```bash
ip -br a
```

- Muestra las interfaces de forma resumida. Apunta la IP de la interfaz `UP` (en Proxmox suele ser `ens18`), sin el `/24`.

### Snapshot de la víctima (en el host Proxmox)

```bash
qm snapshot <VMID-victima> antes-crowdsec
```

- Crea un punto de restauración. Para volver a él: `qm rollback <VMID-victima> antes-crowdsec`.

## Instalación en la víctima

> [!IMPORTANT]
> Todos los pasos de esta sección se ejecutan **solo en la víctima**.

### 1. Herramientas previas y servidor SSH

```bash
sudo apt-get update
sudo apt-get install -y curl gnupg debian-archive-keyring openssh-server
```

- Instala lo necesario para añadir repositorios y el servidor SSH, que será el servicio atacado.

### 2. Clave del repositorio oficial

```bash
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://packagecloud.io/crowdsec/crowdsec/gpgkey | gpg --dearmor | sudo tee /etc/apt/keyrings/crowdsec_crowdsec-archive-keyring.gpg > /dev/null
```

- Descarga la clave pública de CrowdSec para que `apt` verifique la firma de los paquetes.

### 3. Añadir el repositorio

```bash
echo "deb [signed-by=/etc/apt/keyrings/crowdsec_crowdsec-archive-keyring.gpg] https://packagecloud.io/crowdsec/crowdsec/any any main" | sudo tee /etc/apt/sources.list.d/crowdsec_crowdsec.list
sudo apt-get update
apt policy crowdsec
```

- Añade el repositorio oficial y muestra qué versión se va a instalar.
- Debian trae su propio paquete `crowdsec`, más antiguo. Comprueba que la versión **Candidate** viene de `packagecloud.io` y que es superior a la 1.4.6.

### 4. Instalar el motor

```bash
sudo apt-get install -y crowdsec
```

- Durante la instalación detecta los servicios del sistema (SSH, nginx…) e instala sus colecciones de parsers y escenarios.

### 5. Instalar el bouncer

```bash
sudo apt-get install -y crowdsec-firewall-bouncer-iptables
sudo cscli bouncers list
```

- Sin bouncer, CrowdSec solo detecta. Con él, además bloquea las IPs en el cortafuegos (en Debian 13 funciona sobre nftables).
- `cscli bouncers list` debe mostrar un bouncer con `✔️` en la columna *Valid*.

## Configuración

### 1. Leer los logs de SSH desde el journal

En Debian 13 el log de SSH no está en `/var/log/auth.log`, sino en el journal de systemd.

```bash
sudo tee /etc/crowdsec/acquis.d/ssh.yaml > /dev/null <<'EOF'
source: journalctl
journalctl_filter:
  - "_SYSTEMD_UNIT=ssh.service"
labels:
  type: syslog
EOF
sudo systemctl restart crowdsec
```

- `source: journalctl` indica a CrowdSec que lea del journal de systemd.
- `_SYSTEMD_UNIT=ssh.service` filtra solo los mensajes del servicio SSH.
- `type: syslog` indica qué parser debe interpretar esas líneas.

### 2. Lista blanca propia (tu IP de administración)

```bash
sudo tee /etc/crowdsec/parsers/s02-enrich/mi-lista-blanca.yaml > /dev/null <<'EOF'
name: local/mi-lista-blanca
description: "IPs que nunca se deben bloquear"
whitelist:
  reason: "equipo de administración"
  ip:
    - "<IP-administracion>"
EOF
```

- Los eventos que vienen de estas IPs se descartan antes de llegar a los escenarios, así que nunca se bloquean.
- `s02-enrich` es la fase de procesamiento en la que se aplica.
- Pon solo la IP de tu PC de administración, **nunca** la de la atacante ni un rango entero.

### 3. Quitar la lista blanca de redes privadas (solo laboratorio)

CrowdSec incluye por defecto el parser `crowdsecurity/whitelists`, que ignora las redes privadas (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`). En un laboratorio en una red `192.168.x.x`, ningún ataque interno se detectaría.

```bash
sudo cscli parsers remove crowdsecurity/whitelists --force
sudo systemctl reload crowdsec
```

- `--force` hace falta porque el parser forma parte de la colección `crowdsecurity/linux`.

### 4. Desactivar temporalmente la penalización propia de SSH (solo laboratorio)

OpenSSH 10 (Debian 13) incluye **PerSourcePenalties**, que corta por su cuenta las IPs que fallan varias veces. Durante la prueba se adelantaría a CrowdSec y no se vería quién bloquea.

```bash
echo "PerSourcePenalties no" | sudo tee /etc/ssh/sshd_config.d/lab-crowdsec.conf
sudo sshd -t && sudo systemctl reload ssh
```

- Crea un fichero de configuración adicional que desactiva la penalización.
- `sshd -t` valida la configuración y, solo si es correcta (`&&`), se recarga SSH.

### 5. Comprobar qué está vigilando

```bash
sudo cscli collections list
sudo cscli metrics show acquisition parsers
```

- Deben aparecer las colecciones `crowdsecurity/linux` y `crowdsecurity/sshd`.
- En *Acquisition Metrics* debe aparecer `journalctl:journalctl-_SYSTEMD_UNIT=ssh.service` con líneas leídas.

## Pruebas: ataque de fuerza bruta SSH

### 1. Preparar la atacante

```bash
sudo apt-get install -y sshpass
ping -c 3 <IP-victima>
```

- `sshpass` pasa la contraseña a `ssh` desde el comando, como haría un robot.
- `ping` comprueba que hay conexión con la víctima.

### 2. Lanzar el ataque (en la atacante)

```bash
VICTIMA=<IP-victima>
for i in $(seq 1 10); do
  echo "Intento $i"
  sshpass -p 'contraseña-incorrecta' ssh -o StrictHostKeyChecking=no -o ConnectTimeout=5 prueba@$VICTIMA exit
done
```

- `VICTIMA=...` guarda la IP en una variable. Sustituye `<IP-victima>` por la IP real.
- El bucle intenta entrar 10 veces con un usuario y una contraseña incorrectos.
- `StrictHostKeyChecking=no` evita la pregunta de confianza en el servidor. `ConnectTimeout=5` limita la espera.

**Resultado esperado:**

| Intentos | Respuesta | Significado |
| --- | --- | --- |
| Primeros 5–7 | `Permission denied, please try again.` | SSH responde y rechaza la contraseña |
| Siguientes | `Connection timed out` o `Connection reset` | La IP está bloqueada |

### 3. Ver la detección (en la víctima)

```bash
sudo cscli metrics show acquisition
```

- *Lines poured to bucket* debe tener un número: son las líneas que han llegado a los escenarios.

```bash
sudo cscli alerts list
```

- Lista las alertas: escenario (`crowdsecurity/ssh-bf` o `ssh-slow-bf`), IP de origen y número de eventos.

```bash
sudo cscli alerts inspect -d <ID>
```

- Muestra el detalle de una alerta con las líneas de log exactas que la provocaron.

```bash
sudo cscli decisions list
```

- Lista los bloqueos activos: IP, motivo, tipo (`ban`) y tiempo restante (4 horas por defecto).

### 4. Resultado verificado en el laboratorio

La prueba se hizo en dos rondas. La primera falló por dos motivos que no tienen nada que ver con el ataque; la segunda funcionó.

| Ronda | Configuración | Qué se vio | Conclusión |
| --- | --- | --- | --- |
| 1 | Configuración por defecto | La conexión se cortó a partir del 8.º intento (`Connection reset by peer`), pero `cscli alerts list` y `cscli decisions list` estaban vacíos | El corte lo hizo OpenSSH (`PerSourcePenalties`), no CrowdSec |
| 1 | `cscli metrics show acquisition` | 70 líneas leídas, 55 interpretadas y **55 en lista blanca**; ninguna llegó a los escenarios | La lista blanca por defecto descartaba toda la red `192.168.x.x` |
| 2 | Sin `crowdsecurity/whitelists` y con `PerSourcePenalties no` | Apareció la alerta `crowdsecurity/ssh-bf` en `cscli alerts list` y el `ban` de la IP atacante en `cscli decisions list` | CrowdSec detecta y bloquea correctamente |

Lecciones:

- Que la conexión se corte no demuestra que CrowdSec funcione: confírmalo siempre con `cscli alerts list` y `cscli decisions list`.
- `cscli metrics show acquisition` es la primera herramienta de diagnóstico: indica si los logs se leen, se entienden y llegan a los escenarios.
- Con la configuración por defecto, CrowdSec **no reacciona a ataques desde la red interna**.

## Gestionar bloqueos

```bash
sudo cscli decisions delete --ip <IP-atacante>
```

- Desbloquea una IP.

```bash
sudo cscli decisions add --ip 203.0.113.66 --duration 1h --reason "prueba manual"
```

- Bloquea una IP a mano durante 1 hora. `203.0.113.66` es una IP reservada para documentación.

```bash
sudo cscli decisions list -a
```

- Con `-a` se ven todas las decisiones, incluidas las de la lista comunitaria.

## Comandos favoritos

| Para qué | Comando |
| --- | --- |
| Ver si lee y entiende los logs | `sudo cscli metrics show acquisition parsers` |
| Ver alertas detectadas | `sudo cscli alerts list` |
| Ver detalle de una alerta | `sudo cscli alerts inspect -d <ID>` |
| Ver IPs bloqueadas | `sudo cscli decisions list` |
| Desbloquear una IP | `sudo cscli decisions delete --ip <IP>` |
| Bloquear una IP a mano | `sudo cscli decisions add --ip <IP> --duration 1h` |
| Ver los bouncers conectados | `sudo cscli bouncers list` |
| Ver las colecciones instaladas | `sudo cscli collections list` |

## Problemas frecuentes y soluciones

### El ataque se corta, pero `cscli alerts list` y `cscli decisions list` están vacíos

Revisar la tabla de adquisición:

```bash
sudo cscli metrics show acquisition
```

| Síntoma en la tabla | Causa | Solución |
| --- | --- | --- |
| No aparece ninguna fuente de SSH | CrowdSec no lee el journal | [Configuración, paso 1](#1-leer-los-logs-de-ssh-desde-el-journal) |
| *Lines whitelisted* igual a *Lines parsed* | Las IPs de la red interna están en lista blanca | [Configuración, paso 3](#3-quitar-la-lista-blanca-de-redes-privadas-solo-laboratorio) y revisar la lista blanca propia |
| Todo correcto, pero el corte llega antes que la alerta | `PerSourcePenalties` de OpenSSH bloquea primero | [Configuración, paso 4](#4-desactivar-temporalmente-la-penalización-propia-de-ssh-solo-laboratorio) |

## Recomendaciones para producción

- **Mantén `PerSourcePenalties` activado.** Funciona bien junto con CrowdSec.
- **Sustituye la lista blanca de redes privadas** por una propia con solo las IPs de administración. La lista por defecto confía en toda la red interna, así que un equipo comprometido dentro de la LAN podría atacar sin que CrowdSec reaccione.
- **Revisa periódicamente** `cscli alerts list` y `cscli metrics`, o centraliza las alertas de varios servidores en la Console web de CrowdSec.


## Fuentes

- [Instalación de CrowdSec en Linux (documentación oficial)](https://docs.crowdsec.net/u/getting_started/installation/linux)
- [Repositorio oficial de CrowdSec](https://github.com/crowdsecurity/crowdsec)
