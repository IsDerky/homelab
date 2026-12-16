# Ansible

Roles para montar piezas del homelab:

- `base`: zona horaria, paquetes básicos y usuario de administración con sus claves SSH.
- `ssh`: `sshd_config` desde plantilla, solo con claves por defecto.
- `ufw` y `fail2ban`: cortafuegos y baneos, con jails y filtros propios (`playbooks/firewall.yml`).
- `backup`: backups con restic a Google Drive (vía rclone), timers de systemd y simulacro de restauración.
- `avisos`: DMs por Discord para inicios de sesión SSH, errores de SMART y el latido a un vigilante externo.
- `sai`: SAI por USB con NUT. Avisa por DM de cortes de luz, apaga el servidor con batería baja y deja métricas para node-exporter (`playbooks/sai.yml`).
- `nginx`: nginx con los vhosts del inventario y certbot con validación DNS de Cloudflare.
- `cloudflared`: túnel de Cloudflare gestionado desde el panel, solo con el token.
- `bentonime`: la parte de sistema de la app principal (usuario, unidad systemd, sudo mínimo para el deploy). El código lo despliega su CI.
- `adguard`: AdGuard Home en Docker Compose como servicio systemd, con Unbound opcional (`playbooks/apps.yml`, junto con `bentonime`).
- `code_server`: code-server con un usuario sin privilegios (también en `playbooks/apps.yml`).
- `inicio`: página de inicio propia, estática, con carpetas, widgets y el estado de cada web sacados de Prometheus (`playbooks/inicio.yml`).
- `vaultwarden`: gestor de contraseñas compatible con Bitwarden, solo en loopback y con usuario propio (`playbooks/vaultwarden.yml`).
- `changedetection`: changedetection.io para vigilar cambios en páginas (precios, versiones), solo en loopback (`playbooks/changedetection.yml`).
- `backrest`: interfaz web de restic para mirar y restaurar copias, con los repositorios en solo lectura (`playbooks/backrest.yml`).
- `integridad`: AIDE solo sobre las webs, con contadores para Grafana, y aviso si aparece PHP nuevo en una carpeta pública (`playbooks/integridad.yml`).
- `vigilancia_paneles`: aviso si un administrador entra desde una red nueva y administradores trampa en paneles con BD local (`playbooks/vigilancia.yml`).
- `vigilancia_dominios`: aviso semanal de certificados de emisores raros y dominios parecidos registrados (`playbooks/vigilancia.yml`).
- `exportador_jugadores`: jugadores conectados en cada servidor de juego por su estado público, para Prometheus (`playbooks/exportador-jugadores.yml`).
- `homeassistant`: Home Assistant en Docker Compose con la red del host, detrás de nginx y sin abrir su puerto (`playbooks/homeassistant.yml`).
- `matter_hub`: puente Matter que publica entidades de Home Assistant para Alexa, Google o Apple, con la interfaz solo en localhost (`playbooks/matter-hub.yml`).
- `bd_servidores`: MariaDB, PostgreSQL y MongoDB para las bases de datos de los servidores de Pterodactyl, en cada máquina con Wings y solo en su red de Wings o del túnel (`playbooks/bd-servidores.yml`).
- `caddy_webs`: Caddy delante de los servidores de webs (HTTPS sin puerto y dominios propios); lo configura el panel por la API (`playbooks/caddy-webs.yml`).
- `roninfc`: una web Next.js con puppeteer como servicio systemd encerrado, que se puede dejar instalada y apagada (`playbooks/webs.yml`).
- `quadlet`: servicios en contenedores rootless de Podman, cada uno con su usuario y una unidad quadlet de usuario con límite de memoria y reinicio (`playbooks/quadlet.yml`).
- `ci`: runners de GitHub Actions en el servidor que solo pueden desplegar con `deploy-repo`, más sus deploy keys y el registro en GitHub (`playbooks/ci.yml`).
- `monitoring`: Prometheus, Alertmanager, Grafana, blackbox, node_exporter y cAdvisor, más un exportador propio en Python y los avisos por DM de Discord (`playbooks/monitoring.yml`).
- `honeypot`: el mismo honeypot de [cowrie-honeypot](https://github.com/IsDerky/cowrie-honeypot), pero como rol en vez de `install.sh`.
- `pterodactyl`: Wings (binario con versión fija, unidad y límites), live-restore de Docker y la cola y el planificador del panel (`playbooks/pterodactyl.yml`). La versión de Wings solo cambia con `playbooks/wings-etapas.yml`: un nodo cada vez, empezando por el del grupo `wings_canario`, con comprobaciones tras cada reinicio y vuelta al binario anterior si alguna falla.
- `actualizaciones`: parches de seguridad automáticos con unattended-upgrades en los nodos de fuera, sin reinicios y sin tocar Docker ni Wings (`playbooks/actualizaciones.yml`).
- `wireguard`: túnel entre el servidor y los nodos de fuera, con las claves generadas en cada máquina (`playbooks/wireguard.yml`).
- `node_exporter`: node-exporter suelto escuchando solo en la IP del túnel, para los nodos (también en `playbooks/wireguard.yml`).
- `crowdsec`: CrowdSec con el bouncer de iptables y la lista de la comunidad, alimentado también por el honeypot (`playbooks/crowdsec.yml`).
- `cuenta_ro`: cuenta SSH de solo lectura con la clave restringida y sudo solo para comandos de consulta con argumentos fijos (`playbooks/ssh.yml`).
- `auditd`: registro forense sin alertas. Apunta los comandos de las sesiones de personas (no los de los servicios) y los cambios en cuentas, sudo, SSH, servicios, cron y módulos del kernel, y quién lee las credenciales trampa. Se consulta con `ausearch -k <clave> -i` (`playbooks/auditd.yml`).
- `trampas`: ficheros con credenciales falsas (por ejemplo un `.git-credentials`) con un token por máquina. Solo los usaría alguien que ha entrado; el dominio al que apuntan avisa si llega uno (`playbooks/trampas.yml`). Leerlos no avisa, así que las copias y la deriva no dan falsos positivos.
- `bbr`: control de congestión BBR y cola `fq`, aplicados en caliente (`playbooks/bbr.yml`).
- `earlyoom`: mata antes de que la máquina se ahogue sin memoria, primero los servidores de juego y nunca antes las bases de datos, Wings ni el panel (`playbooks/earlyoom.yml`).
- `zram`: swap comprimida en RAM con zram-tools, por delante de cualquier swap en disco (`playbooks/zram.yml`).
- `planificador_disco`: planificador de E/S `bfq` en los discos, para que el peso de E/S de cada contenedor reparta el disco cuando hay atasco (`playbooks/planificador-disco.yml`).
- `mariadb_binlog`: binlogs de MariaDB para restaurar a cualquier minuto con el volcado de `server-backup` (`playbooks/mariadb-binlog.yml`).
- `rest_server`: destino de restic en solo-añadir para una tercera copia que la máquina de origen no puede borrar; la caducidad se hace en local (`playbooks/rest-server.yml`).
- `deriva`: cada noche el servidor se pasa `site.yml` en `--check` contra sí mismo y deja en Grafana cuántas tareas cambiarían (`playbooks/deriva.yml`).

## Uso

```bash
cd ansible
ansible-galaxy collection install -r requirements.yml
cp inventory.example.ini inventory.ini   # tu servidor y tus variables
ansible-playbook playbooks/base.yml --check --diff   # ver qué cambiaría
ansible-playbook playbooks/base.yml
```

Para muchas variables es más cómodo `group_vars/<grupo>.yml` que el inventario. Esa carpeta tampoco va a git. Yo tengo el inventario y las variables en un repo privado aparte, con los secretos cifrados con Ansible Vault, y apunto a él con `ANSIBLE_INVENTORY`.

El honeypot necesita en el servidor Docker con Compose v2, systemd e iptables.

`playbooks/site.yml` aplica todo en orden. En una máquina nueva, restaura `/etc/letsencrypt` del backup antes de llegar a nginx.

## Rol `base`

| Variable | Por defecto | |
|---|---|---|
| `base_timezone` | `Europe/Madrid` | |
| `base_packages` | ver `defaults/main.yml` | Paquetes que tienen que estar instalados |
| `base_admin_user` | `admin` | Usuario con sudo |
| `base_admin_keys` | `[]` | Claves públicas que pueden entrar con ese usuario |
| `base_masked_services` | `[]` | Servicios parados y enmascarados (con su `.socket` si lo tienen) |
| `base_disable_cloud_init` | `false` | Crea `/etc/cloud/cloud-init.disabled` |

En una instalación de Ubuntu con escritorio que luego se queda como servidor sobran cosas que siguen arrancando: wifi, bluetooth, perfiles de energía, automontaje de discos… Enmascararlas (no solo deshabilitarlas) evita que D-Bus u otro paquete las vuelva a levantar.

## Rol `ssh`

Ansible pasa a ser el dueño de `/etc/ssh/sshd_config`: los cambios a mano se pierden en la siguiente pasada. Antes de instalar el fichero lo valida con `sshd -t`, así que una plantilla rota no llega a aplicarse. Si cambia, hace `reload` (las sesiones abiertas no se cortan) y guarda copia del anterior.

Los valores por defecto son los seguros. Si hace falta relajar algo mientras se migra (por ejemplo, dejar la contraseña hasta tener claves en todos los equipos), se sobrescribe en el inventario y se quita después.

| Variable | Por defecto | |
|---|---|---|
| `ssh_allow_users` | `[]` | `usuario` o `usuario@ip`. Vacío = sin `AllowUsers` |
| `ssh_password_authentication` | `false` | |
| `ssh_permit_root_login` | `prohibit-password` | |
| `ssh_x11_forwarding` | `false` | |
| `ssh_allow_tcp_forwarding` | `no` | `yes`, `local` (solo `ssh -L`), `remote` o `no` |
| `ssh_allow_agent_forwarding` | `false` | |
| `ssh_match_blocks` | `[]` | Bloques `Match` (ver `defaults/main.yml`) |

Antes de aplicarlo la primera vez: deja una sesión abierta como root y comprueba que el usuario nuevo entra con su clave y puede usar sudo.

`playbooks/ssh.yml` también lo aplica a los nodos de `wings_remotos`, si los hay. Ahí no corre el rol `base`, así que antes mete las claves de `base_admin_keys` al usuario con el que entra Ansible (el `ubuntu` de la imagen del proveedor). En esas imágenes la contraseña la suele activar el propio `sshd_config`; al reescribirlo se va.

### Rol `cuenta_ro`

Una cuenta de solo lectura para consultar las máquinas sin entrar como admin. Va en `playbooks/ssh.yml`, antes del rol `ssh`.

- La clave está en `/etc/ssh/authorized_keys/<usuario>`, de root: la cuenta no puede añadirse otras. Delante lleva `cuenta_ro_key_options` (`from="IP"`, `restrict`…). El bloque `Match` de `ssh_match_blocks` apunta `AuthorizedKeysFile` ahí y quita reenvíos y TTY.
- `adm` y `systemd-journal` para leer logs sin sudo. sudo solo para comandos de consulta con los argumentos escritos (`cuenta_ro_sudo_noexec`, con `NOEXEC` para que no lancen otros programas; `cuenta_ro_sudo_exec` para los que tienen que hacerlo, como `ufw status`, que llama a iptables). Se valida con `visudo -cf` antes de instalarlo.
- Los nodos no se exponen para esto: su clave solo vale desde la IP del servidor en el túnel, y la cuenta del servidor solo puede reenviar al 22 de los nodos por el túnel (`permitopen` en la clave y `PermitOpen` en sshd). Se entra con `ssh -J`.

## Rol `bbr`

Control de congestión BBR y cola `fq` en todas las máquinas. Con cubic, una pérdida suelta (wifi del jugador, un trayecto largo) parte la ventana por la mitad; BBR mide ancho de banda y retardo en vez de reaccionar a cada pérdida, y `fq` le da el ritmo de envío. El sysctl solo afecta a las colas que se creen después, así que a la interfaz de salida se le cambia en caliente (con varias colas, una `mq` nueva crea sus hijas ya con `fq`).

## Rol `earlyoom`

El OOM del kernel llega tarde: antes de matar nada, la máquina se pasa minutos paginando y todo va a tirones, también lo importante. earlyoom actúa antes (por defecto con menos del 5 % libre) y elige por `oom_score`, que ya baja `OOMScoreAdjust` en las unidades críticas (rol `endurecimiento`). Además, `earlyoom_evitar` deja para el final las bases de datos, Wings, Docker, nginx, PHP-FPM, sshd y systemd, y `earlyoom_preferir` pone delante a los servidores de juego (`java`): si hay que matar algo, cae una partida y no el panel.

Cada minuto, `earlyoom-contador` suma lo que ha matado (las líneas «sending SIGTERM/SIGKILL to process» de su journal, solo las que escribe el propio earlyoom) y deja en el textfile de node-exporter `earlyoom_muertes_total` y `earlyoom_ultima_muerte_timestamp_segundos{proceso}`. Va por el journal y no por `-N` porque earlyoom 1.6 (Ubuntu 22.04) no lo tiene. Un dashboard puede marcar cada muerte con `changes(earlyoom_ultima_muerte_timestamp_segundos[2m]) > 0`.

## Rol `zram`

Swap comprimida en RAM (zram-tools, zstd, el 25 % de la RAM por defecto) con prioridad por encima de la swap en disco, y `vm.page-cluster=0`. Antes de que earlyoom tenga que matar nada, lo menos usado se comprime en memoria en vez de ir a disco, y en máquinas sin swap da margen ante un pico. Algunos kernels de nube traen zram en `linux-modules-extra`: el rol lo instala para cada kernel instalado que no tenga el módulo, así que tras actualizar el kernel hay que volver a pasarlo antes de reiniciar.

## Rol `planificador_disco`

Docker da a cada contenedor un peso de E/S (`--blkio-weight`; en Pterodactyl, el «io» de cada servidor), pero en cgroup v2 ese peso solo lo aplica `bfq` (o `io.cost`): con `mq-deadline` o `none`, que es lo que traen muchas máquinas, todos los contenedores se reparten el disco a partes iguales aunque tengan pesos distintos. El rol carga `bfq` al arrancar, deja una regla de udev para los discos (también los que se conecten después) y lo pone en caliente. Medido con fio: un solo contenedor rinde casi igual (−1,5 %), y dos escribiendo a la vez con pesos 100 y 1000 pasan de ir a la par a repartirse ~1:9. Si el disco está libre, nadie va más lento. Wings mira al arrancar si los pesos tienen efecto, así que tras el cambio se reinicia (`systemctl try-restart`: solo si está en marcha; los servidores de juego siguen).

bfq reparte entre hermanos: los contenedores (`docker-*.scope`) compiten con los servicios de `system.slice`, que pesan 100. Por eso `planificador_disco_pesos_servicios` sube al máximo los que no deben esperar a un contenedor con mucho peso (MariaDB, nginx, PHP-FPM, Wings) con `systemctl set-property` (`IOWeight=10000`: systemd va de 1 a 10000 y lo traduce a la escala de bfq, 1-1000, así que 1000 se quedaría en 181), en caliente y sin reiniciarlos; las bases de datos de los servidores (`bd_servidores`) llevan el mismo peso en su compose (`bd_servidores_peso_io`) y, como docker compose 5.7 lo guarda pero no siempre lo pone en el cgroup al crear el contenedor, el rol lo aplica con `docker update` (en caliente) si falta. Las tareas de fondo (copias, deriva, AIDE…) ya van con `IOSchedulingClass=idle`, que con bfq solo usa el disco cuando nadie más lo pide.

## Rol `mariadb_binlog`

Activa los binlogs de MariaDB (`70-binlog.cnf`, después de `50-server.cnf`): formato ROW, `sync_binlog=1` (una transacción confirmada ya está en el disco) y 8 días de retención. Activarlo reinicia MariaDB una vez. Con ellos, el volcado de `server-backup` deja su posición y se puede volver a cualquier minuto (ver el rol `backup`).

## Rol `rest_server`

[rest-server](https://github.com/restic/rest-server) de restic con `--append-only` y `--private-repos`, escuchando solo en la IP que se le dé (la del túnel), con usuario y contraseña (bcrypt, generada con `htpasswd` leyendo la contraseña por stdin: no pasa por la línea de órdenes ni por la salida). Binario con versión y SHA-256 fijos. Una vez por semana, `rest-server-caducar` aplica aquí la retención de cada etiqueta (`rest_server_retencion`), libera espacio y comprueba un 5 % de los datos: lo hace con la contraseña del repositorio, que por eso es distinta de la de los otros repositorios. Probado en un contenedor: sin credenciales da 401, con ellas se crea el repositorio y se sube, `forget` desde fuera falla y la caducidad local sí borra.

## Rol `ufw`

Pone las reglas, después las políticas por defecto y al final activa ufw, así que en una máquina nueva no hay ningún momento con todo cerrado y SSH sin abrir. Si ninguna regla abre `ufw_ssh_port`, el rol falla antes de tocar nada.

Solo añade reglas: una que se quite de `ufw_rules` hay que borrarla a mano con `ufw delete`.

```yaml
ufw_rules:
  - port: "443"
    proto: tcp
  - port: "22"
    proto: tcp
    from: 192.168.1.0/24
    comment: SSH LAN
```

## Rol `backup`

Instala `server-backup` y sus timers: `sistema` cada 6 h, `clientes` a diario, `mantenimiento` los domingos (prune y `check` de un cuarto del repo) y `simulacro` el primer domingo de mes, que restaura en `/var/tmp` y comprueba que lo restaurado sirve.

Los secretos (`backup_restic_password` y `backup_rclone_conf`) van en Ansible Vault y solo se escriben si el fichero no existe, es decir, en una máquina nueva. Si ya existe no se toca: sobrescribir la contraseña de un repo que ya tiene datos lo dejaría sin poder abrirse, y rclone reescribe su config al renovar el token. A cambio, el rol comprueba que la contraseña del vault es la del servidor y, al final, que restic abre el repositorio de verdad (`restic cat config`, solo lectura).

El script usa `discord-dm` y `ops-ping` para avisar; no los instala este rol.

**Volver a un minuto concreto.** Con el rol `mariadb_binlog`, cada volcado de MariaDB del modo `sistema` apunta su posición en el binlog (`--master-data=2`), y la copia se lleva también los binlogs cerrados (el abierto se cierra antes con `FLUSH BINARY LOGS`). Para volver al minuto anterior a un error: restaurar el volcado y reaplicar con `mariadb-binlog --start-position=<la del volcado> --stop-datetime='<minuto>'` desde su fichero. Probado con la base de una app real: un cambio hecho después del volcado se conserva y un borrado hecho después del minuto elegido no.

**Tercera copia en solo-añadir** (`backup_nodo_*`). Después de la local, `sistema` y `clientes` suben también a un rest-server en otra máquina (rol `rest_server`) que va con `--append-only`: desde aquí se puede subir pero no borrar ni reescribir, así que quien tomase esta máquina no podría llevarse las tres copias por delante. Esa copia no caduca desde aquí (`forget` está prohibido); la caduca la otra máquina con la misma retención. Su repositorio tiene una contraseña propia, distinta de la de Drive, porque la otra máquina también la necesita para caducar. Como la local, no avisa por DM: queda en el estado (`<modo>-nodo.json`) y la vigila Prometheus.

**Binarios.** restic y rclone se descomprimen al lado y se comprueba su versión antes de sustituir los de antes, con `set -e`: si falta `bunzip2` o `unzip` (el rol los instala), la tarea falla en vez de dejar un binario vacío.

**Bloqueos huérfanos.** Si restic muere a medias (un reinicio, falta de memoria) deja su bloqueo en el repositorio, y la copia siguiente se quedaría esperando las 6 h de `--retry-lock`. Antes del primer comando contra cada repositorio, el script mira los bloqueos: los de este equipo con el proceso muerto y más de 1 h los quita con `restic unlock`, que además nunca toca el de una copia en marcha. Los de otros equipos no los toca. Deja `restic_bloqueo_mas_viejo_segundos` y `restic_bloqueos_huerfanos` por destino en el textfile de node-exporter: restic refresca sus bloqueos cada 5 min, así que uno viejo es que algo va mal.

restic y rclone son los binarios oficiales, con versión y SHA-256 fijos, en `/usr/local/bin`. Los paquetes de Ubuntu 24.04 se quedaban muy atrás (restic 0.16 y un rclone de 2022) y se desinstalan. El nuevo se escribe al lado, se comprueba que da la versión esperada y solo entonces sustituye al anterior. Los paquetes de apt se quitan al final, para que un backup que salte en medio no se quede sin restic. Para actualizar, se cambian versión y sumas en `defaults/main.yml`.

### Copia local y NAS

Con `backup_local_mount` (un disco montado), `sistema` y `clientes` hacen además la misma copia en un repo restic local, con la misma contraseña y la misma retención. Va en un proceso aparte (`server-backup _local <modo>`): si el disco no está o falla, la copia de Drive ya está hecha y no se marca como fallida. `mantenimiento` hace en local un `check --read-data` completo cada semana. En local es rápido, y es la única forma de saber que el disco está sano cuando la carcasa USB no deja leer el SMART.

El modo `nas` copia la carpeta del NAS a Drive a diario. No a local: estaría en el mismo disco.

Cada ejecución deja su resultado en `/var/lib/server-backup/estado/<modo>-<destino>.json` (si fue bien, cuándo, la última vez que fue bien y la antigüedad máxima aceptable). `ops-exporter` lo publica y el rol `monitoring` avisa si una copia local falla o si alguna copia se queda atrás. Los fallos de Drive siguen avisando por DM desde el script, como antes.

### Nodos de Wings de fuera

Los volúmenes de los nodos remotos (`backup_remote_nodes`) entran en la copia de `clientes`. Antes de subir, el servidor los trae por rsync a `/var/lib/server-backup/nodos/<nodo>` y restic los sube con los de aquí, a Drive y al disco local, con la misma retención. Esa carpeta se queda entre copias, así que cada día solo viaja lo que ha cambiado.

Es el servidor el que tira de los nodos, y no al revés, para que los nodos no guarden ni la contraseña de restic ni el acceso a Drive. En cada nodo, root tiene la clave del servidor en `authorized_keys` con `restrict,command="rrsync -ro /var/lib/pterodactyl"`: con ella no hay shell ni reenvío de puertos, solo se puede leer esa carpeta y no se puede escribir. Para que sshd lo deje, el nodo necesita `ssh_permit_root_login: forced-commands-only` y `root` en `ssh_allow_users`.

Además de los volúmenes se trae `/var/lib/pterodactyl/nodo`, que deja ahí cada 6 h `nodo-export` (timer en el nodo) y acaba en `/var/lib/server-backup/nodos-sistema/<nodo>`:

- `config.yml` de Wings. Se puede volver a sacar del panel, pero si alguien lo ha tocado a mano (redes de Docker, montajes, límites) eso solo está en el nodo.
- `estado.json`: si el nodo pide reinicio y por qué paquetes, y cuántos parches de seguridad quedan pendientes. Con el rol `actualizaciones` los parches se instalan solos pero el reinicio no, así que esto es lo que dice cuándo toca.

La config de Wings lleva el token del nodo: en el nodo la copia es `0600` de root y en restic va cifrada como todo lo demás.

Si un nodo no responde, la copia sigue con los demás y se sube lo último que se trajo de él. Avisa por DM y deja `nodo-<nombre>-traida.json` en el estado, así que Prometheus avisa también si pasa más de 30 h sin traerlo.

La clave se genera en el servidor (`/root/.ssh/nodos-backup`) y la segunda jugada de `playbooks/backup.yml` la instala en los nodos y apunta sus claves de host. Las dos jugadas tienen que ir en la misma pasada.

| Variable | Por defecto | |
|---|---|---|
| `backup_modes` | sistema, clientes, mantenimiento, simulacro | Timers que se instalan. Hay también `nas` |
| `backup_local_mount` | `""` | Disco para la copia local. Vacío = sin copia local |
| `backup_remote_nodes` | `[]` | Nodos de los que traer los volúmenes (`nombre`, `host`) |
| `backup_apps_laravel` | `[]` | `{dir, bd, min_tablas}`. La carpeta va al modo `sistema` sin `node_modules` ni cachés, la BD se vuelca y el simulacro comprueba que el volcado está entero |
| `backup_restic_version` / `_sha256` | `0.19.1` | Sumas por arquitectura (`amd64`, `arm64`) |
| `backup_rclone_version` / `_sha256` | `1.75.2` | |

## Rol `usb_storage`

Un disco externo con LVM: una partición, un grupo de volúmenes y los volúmenes del inventario, cada uno en ext4 y montado por UUID. Lo que no se asigna queda libre en el grupo, y agrandar un volumen después es cambiar su tamaño en el inventario y `resize2fs`, sin mover datos.

```yaml
usb_storage_device: /dev/disk/by-id/usb-...   # no /dev/sdX: cambia según el orden de conexión
usb_storage_volumes:
  - { name: backup, size: 80g, mount: /srv/backup-local, owner: root, mode: "0700" }
  - { name: nas, size: 120g, mount: /srv/nas }
```

- **Lo único que borra datos** (firmas y tabla de particiones) solo se ejecuta con `-e usb_storage_init=true` y si el disco aún no es de LVM. Una pasada normal nunca formatea: `lvol` no reduce volúmenes (`shrink: false`) y `filesystem` no reformatea uno que ya existe.
- Montaje con `nofail` y un timeout de 10 s: si el disco no está, el servidor arranca igual.
- Los permisos de cada volumen solo se tocan si tiene `owner`. Si no, los pone el rol que lo usa (así dos roles no se los cambian en cada pasada).

Para desconectar el disco sin riesgo:

```bash
systemctl stop smbd                     # suelta el NAS
umount /srv/nas /srv/backup-local
vgchange -an usb
```

Al volver a conectarlo: `mount -a && systemctl start smbd`.

Con la recuperación automática encendida, antes de desconectarlo a propósito: `touch /etc/usb-storage-recuperar.pausa` (y borrarlo al acabar).

### Recuperación automática

Un USB que pierde el enlace un momento vuelve con otro nombre (`sdb` → `sdc`), pero los montajes siguen sobre el dispositivo viejo y ext4 acaba en solo lectura. Con `usb_storage_recuperar: true`, un timer comprueba cada minuto cada volumen (montado, escribible y sobre el disco actual) y, si alguno falla, hace lo mismo que a mano: para los servicios de `usb_storage_recuperar_servicios`, desmonta, reactiva LVM, `e2fsck -p`, monta, prueba a escribir y arranca los servicios. Avisa por DM con `discord-dm` (rol `avisos`), con la velocidad del enlace USB y los resets de la última hora.

```yaml
usb_storage_recuperar: true
usb_storage_recuperar_servicios: [smbd, backup-nas.timer]
```

No lo intenta si `e2fsck -p` pide intervención ni a partir de `usb_storage_recuperar_max_hora` (3) recuperaciones en una hora: deja todo parado y avisa en rojo. Lo que se estuviera escribiendo en el momento del fallo se pierde igual (una copia de Samba a medias, una pasada de backup). Probado en contenedor con un disco falso (device-mapper sobre un fichero): errores de escritura, volumen desmontado, pausa, límite por hora y sistema de archivos roto.

## Rol `nas`

Una carpeta compartida por Samba para la LAN:

- Solo SMB3, con cifrado si el cliente lo admite. Sin NetBIOS (`nmbd` enmascarado, solo el puerto 445), sin invitados ni sesiones anónimas, sin impresoras.
- Escucha solo en las interfaces de `nas_interfaces` y acepta solo `nas_hosts_allow`. El cortafuegos va aparte (regla del 445 solo para la LAN en `ufw_rules`).
- Un usuario de sistema sin shell. La contraseña de Samba sale del vault y solo se pone al crearlo. Para cambiarla: `smbpasswd <usuario>` en el servidor y actualizar el vault.
- Con `nas_require_mount` (por defecto) se niega a seguir si la carpeta no está montada. Si no, sería una carpeta vacía en el disco del sistema y los archivos acabarían ahí.
- La configuración se valida con `testparm` antes de instalarla.
- `nas_lectores`: usuarios locales que pueden leer todo el NAS sin entrar por Samba. Van por ACL (la primera vez con `-R` sobre lo que ya hay, y por defecto para lo nuevo), sin cambiar dueño ni permisos.
- `nas_carpetas_propias` (`{ nombre, usuario }`): subcarpetas donde escriben a la vez ese usuario local y Samba, y cada uno puede cambiar o borrar lo del otro (ACL por defecto). Sirve para pasar ficheros entre una máquina de la LAN y un usuario del servidor sin darle escritura en el resto.

## Rol `fail2ban`

Cada jail y cada filtro va en su fichero de `jail.d/` y `filter.d/`. Si algo cambia, primero pasa `fail2ban-client --test` y solo entonces recarga; con una config rota, fail2ban sigue con la anterior. Deja esas carpetas solo para root, porque fail2ban ejecuta como root las `action` que haya en ellas.

Ejemplo para el SFTP de Wings (Pterodactyl), que no pasa por sshd:

```yaml
fail2ban_filters:
  - name: wings-sftp-bots
    definition:
      journalmatch: _SYSTEMD_UNIT=wings.service
      failregex: 'WARN:.*failed to validate user credentials \(invalid format\) ip=<HOST>:\d+'

fail2ban_jails:
  - name: wings-sftp-bots
    settings:
      enabled: true
      filter: wings-sftp-bots
      backend: systemd
      maxretry: 3
      findtime: 1d
      bantime: 7d
      bantime.increment: true
      action: iptables[name=wings-sftp-bots, port=2022, protocol=tcp]
```

## Rol `crowdsec`

fail2ban banea a quien ya te está atacando. CrowdSec además comparte lo que ve y recibe la lista de la comunidad: una IP que ha atacado a otros llega ya bloqueada. Convive con fail2ban; cada uno tiene su regla.

- **De dónde lee** (`crowdsec_acquis`, un fichero en `acquis.d` por fuente): el log de Wings y el JSON de Cowrie, además de lo que el paquete detecta solo (auth.log, syslog). Wings por su fichero y no por el journal: por el journal las líneas llegan con prefijo de syslog y el parser de la colección no las reconoce.
- **Colecciones** (`crowdsec_collections`): `crowdsecurity/linux`, y de la comunidad `lourys/pterodactyl` (fuerza bruta contra el SFTP de Wings) y `PumbaLP/cowrie` (todo el que hace login o mete comandos en el honeypot). Revisadas antes de añadirlas; son YAML declarativo, sin código.
- **Dónde bloquea** (`crowdsec_bouncer_chains`): solo en `INPUT`, lo que escucha la propia máquina (API y SFTP de Wings). Lo publicado por Docker va por `DOCKER-USER` y aquí no se toca: el honeypot está en la misma máquina, y bloquear ahí le quitaría justo lo que tiene que registrar. Así lo que ve el honeypot sirve para cerrarle Wings a esa IP.
- El repositorio es el de CrowdSec, con preferencia sobre el de Ubuntu (que trae una versión muy vieja). Al final comprueba que el bouncer ha metido su regla en iptables.
- **Puerto de la API local** (`crowdsec_lapi_port`): la de serie es el 8080, el mismo que Wings. Va en `config.yaml.local` antes de instalar el paquete, que arranca CrowdSec al instalarse; después se ajusta la URL de cscli y la del bouncer.
- Métricas en `127.0.0.1:6060` (`monitoring_crowdsec_port` en el rol `monitoring`): fila "CrowdSec" en el dashboard de operación. No avisa por DM; si deja de responder, salta `ObjetivoCaido`.
- Se activa con `crowdsec_activo: true` en el inventario.
- **Otras máquinas sin CrowdSec propio** (`crowdsec_bouncers_remotos`): bloquean con las decisiones de esta (honeypot, Wings y la lista de la comunidad) con solo el bouncer de iptables, contra la API por el túnel (`crowdsec_lapi_remota`). La API pasa a escuchar en todas las interfaces (`crowdsec_lapi_listen: 0.0.0.0`) y el cortafuegos deja el puerto solo a esas máquinas. Cada una tiene su bouncer y su clave: se genera aquí con `cscli bouncers add`, va directa a un fichero de root y Ansible la lleva a la otra máquina en la misma pasada (segunda jugada de `playbooks/crowdsec.yml`) sin que salga en la salida. Allí va en `crowdsec-firewall-bouncer.yaml.local`, que las actualizaciones del paquete no pisan. Probado con dos contenedores: una decisión en uno acaba en el ipset del otro, y la clave no aparece ni con `-vvv`.

Probado en un contenedor 24.04 con systemd: en seco sobre limpio, dos pasadas (la segunda `changed=0`) y logs de mentira de Wings y Cowrie que acaban en un baneo dentro del ipset.

| Variable | Por defecto | |
|---|---|---|
| `crowdsec_collections` | `[crowdsecurity/linux]` | Colecciones del hub |
| `crowdsec_acquis` | `[]` | `nombre` y `config` (lo que va en el YAML de `acquis.d`) |
| `crowdsec_bouncer_chains` | `[INPUT]` | Cadenas de iptables donde bloquea |
| `crowdsec_lapi_port` | `8080` | API local (cscli y bouncer). Cambiarlo si hay Wings |

## Rol `avisos`

Instala `discord-dm` y los scripts que lo usan:

- `login-alert`, llamado desde PAM al abrir sesión por SSH. Avisa salvo si se entra desde `avisos_login_trusted_ips`. Va como `optional`, así que si falla se entra igual.
- `smartd-discord`, que se engancha a los discos que pongas en `avisos_smartd_lineas` (uno por línea de `smartd.conf`).
- `ops-ping` y su timer, solo si defines `avisos_watchdog_env`.

`avisos_discord_env` y `avisos_watchdog_env` son el contenido de los `.env` y van en el vault.

## Rol `sai`

NUT en modo `standalone` con el SAI por USB (`usbhid-ups`). upsmon apaga el servidor cuando la batería baja de `sai_carga_baja` % o quedan menos de `sai_autonomia_baja` segundos; los umbrales del propio SAI se ignoran (`ignorelb`) porque suelen llegar tarde.

Los avisos van por `discord-dm` (rol `avisos`): corte de luz, vuelta de la luz con lo que duró, batería baja, sin conexión con el SAI y cambio de batería. Un corte de menos de `sai_aviso_tras` segundos no avisa, y la conexión perdida solo avisa si dura más de `sai_aviso_sin_conexion_tras`. upsmon corre como `nut` y el token es de root, así que `nut` solo puede lanzar `sai-aviso` por sudo, y este solo acepta los tipos de aviso de upsmon.

La clave de upsmon contra upsd se genera en la máquina (`/etc/nut/.clave-upsmon`) y no pasa por el inventario. Las métricas (`sai_*`) salen cada 30 s a `sai_metricas_dir`. Se ven en el dashboard "SAI" del rol `monitoring`.

`sai_cortar_salida` hace que, tras apagar, el SAI corte su salida y la devuelva al volver la luz. Solo sirve si la BIOS enciende el equipo al volver la corriente, y apaga también todo lo demás que cuelgue del SAI. Por defecto no.

## Rol `nginx`

Los vhosts no son plantillas: son los `.conf` tal cual, en `files/nginx/` junto al inventario (`nginx_sites_dir`). Antes de recargar pasa `nginx -t`.

```yaml
nginx_sites:
  - name: pterodactyl
  - name: web-nueva
    enabled: false   # se copia pero no se activa
    check:           # cuando esté activa, tiene que dar 200
      url: http://127.0.0.1:8084/
      host: web.example.com
```

Con `check`, al final del rol (ya recargado nginx) pide esa URL con esa cabecera `Host` y falla si no da 200. Solo para los vhosts activos.

Los certificados no se piden desde el rol, salvo el comodín de la LAN (abajo). El rol deja certbot, su plugin de Cloudflare y el token en `/root/.secrets/cloudflare.ini` (`nginx_certbot_cloudflare_ini`), y `certbot.timer` se encarga de renovar.

- `nginx_certbot_dns_certs`: certificados creados con el plugin nginx (validan por el puerto 80) que pasan a renovarse por DNS-01. Lo hace `certbot reconfigure`, que prueba la renovación antes de guardar el cambio. Así ya no dependen del 80 ni de por dónde llegue el tráfico.
- `nginx_certbot_deploy_hooks`: comando a lanzar cuando se renueva un certificado concreto, para servicios que solo lo leen al arrancar (Wings, por ejemplo).

Pasar el panel de Pterodactyl al túnel y cerrar 80/443 en el router: [runbook](../docs/runbook-panel-por-tunel.md).

### Servicios de la LAN, cada uno con su nombre

Cada servicio que solo se usa desde casa tiene su propio nombre (`grafana.derkyu.lol`, `honeypot.derkyu.lol`…) en vez de colgar de otro como subcarpeta. Así cada uno tiene su vhost, sus cabeceras y su CSP, y una app no rompe a la otra al desplegarse.

```yaml
nginx_lan_zone: derkyu.lol
nginx_lan_ip: 192.168.1.10
nginx_lan_names: [inicio, oficina, honeypot, grafana]
```

Para cada nombre, el rol crea o corrige en Cloudflare un registro A a `nginx_lan_ip` (sin proxy: es una IP privada y desde fuera no lleva a ningún sitio) con el mismo token de certbot. Y saca un solo certificado comodín `*.derkyu.lol` por DNS-01 (`/etc/letsencrypt/live/lan`) que vale para todos, así que añadir un servicio no pide otro certificado. Las llamadas a Cloudflare llevan el token y van con `no_log`; qué nombres se van a tocar sale en una tarea aparte.

El nombre por sí solo no abre nada: cada vhost tiene `allow 192.168.1.0/24; deny all;`, y desde fuera el 443 no llega (el panel y las webs públicas van por el túnel).

Añadir un servicio: su nombre en `nginx_lan_names` y su `.conf` en `nginx_sites` con `ssl_certificate /etc/letsencrypt/live/lan/...`.

Cambiar de dominio: `nginx_lan_zone` al nuevo, `nginx_lan_zone_alias` al viejo y otro `nginx_lan_cert`. Sale un comodín con las dos zonas, así que cada vhost puede llevar los dos nombres en `server_name` mientras dura el cambio. Los registros A de la zona vieja no se tocan: se borran a mano al terminar.

## Rol `cloudflared`

Añade el repo de Cloudflare, instala `cloudflared` y lo arranca con el token del túnel (`cloudflared_tunnel_env`, en el vault). Las rutas del túnel se gestionan en el panel de Cloudflare, no aquí. Como reiniciar el túnel corta lo que pasa por él, solo se reinicia si cambia el token o la unidad.

## Rol `bentonime`

Solo lo que es del sistema: el usuario (con el grupo `render` para que ffmpeg use la GPU), la unidad systemd y un sudoers que deja al deploy reiniciar y consultar su servicio y nada más (validado con `visudo -cf` antes de instalarlo). El código, las dependencias y las migraciones los hace el CI de la app, por versiones y con vuelta atrás.

Al cambiar la unidad **solo recarga systemd, no reinicia la app**, para no cortar a quien esté viendo algo. El siguiente deploy reinicia y aplica el cambio. El `.env.production` (con los secretos) no lo crea el rol: si falta, falla y pide restaurarlo del backup.

Con `bentonime_umami_dominio` (un dominio de `umami_sitios`), la unidad lee también `/etc/umami/<dominio>.env`, donde el rol `umami` deja el `UMAMI_WEBSITE_ID` de la web; sin él la app no carga la analítica.

## Rol `adguard`

AdGuard Home con el DNS solo en la IP de la LAN (`adguard_dns_listen`; en `127.0.0.53:53` ya está systemd-resolved) y el panel en loopback para nginx. `conf/` y `work/` son datos de AdGuard y van en el backup, no en Ansible. El compose es el mismo que había, así que aplicar el rol no recrea el contenedor: en un servidor que es el único DNS de la casa, eso es un corte.

### Unbound

Con `adguard_unbound: true`, AdGuard deja de mandar las consultas a un DNS público y se las pasa a Unbound, que resuelve él mismo desde los servidores raíz y valida DNSSEC. Nadie de fuera ve todas las consultas de la casa juntas, y una respuesta falsificada con la firma rota se rechaza. A cambio, la primera consulta a un dominio tarda algo más (luego sale de caché, y Unbound la renueva antes de que caduque).

- Unbound va en el mismo compose, en una red propia con IP fija y sin puertos publicados: solo le llega AdGuard.
- Antes de tocar AdGuard, el rol comprueba que Unbound resuelve y que devuelve SERVFAIL para `dnssec-failed.org`, un dominio con la firma rota a propósito. Si falla, AdGuard sigue como estaba.
- El upstream está en `conf/AdGuardHome.yaml`, que es de AdGuard: el rol lo lee, cambia solo `upstream_dns` y `fallback_dns`, guarda copia del anterior y reinicia el contenedor. Como respaldo se queda con los upstream de antes (o `adguard_fallback_dns`), así que si Unbound se cae la casa sigue teniendo DNS.
- Activarlo la primera vez recrea AdGuard (cambia de red): unos segundos sin DNS.
- Que la LAN resuelve se comprueba desde un cliente permitido, no desde el servidor: con `allowed_clients`, AdGuard le responde REFUSED al propio servidor. Desde Windows: `Resolve-DnsName nlnetlabs.nl -Server <ip>` tiene que resolver y `dnssec-failed.org` tiene que fallar.
- Unbound descarta las respuestas que apuntan a IPs privadas (protección contra DNS rebinding), así que un registro público como `oficina.derkyu.lol → 192.168.1.10` se queda sin respuesta. Los dominios de `adguard_unbound_private_domains` sí pueden devolverlas; el rol los pone en `unbound/lan.conf`, que se monta en `custom.conf.d/` de la imagen.

| Variable | Por defecto | |
|---|---|---|
| `adguard_unbound` | `false` | |
| `adguard_unbound_image` | `klutchell/unbound:1.26.2` | |
| `adguard_network_subnet` | `172.31.53.0/24` | Red del compose |
| `adguard_unbound_ip` | `172.31.53.53` | |
| `adguard_fallback_dns` | `[]` | Vacío = los upstream que tuviera AdGuard |
| `adguard_unbound_private_domains` | `[]` | Dominios propios que pueden resolver a IPs de la LAN |

## Rol `code_server`

code-server (VS Code en el navegador, del paquete `.deb`) corriendo con un usuario normal en vez de root. Su terminal y sus extensiones tienen los permisos de ese usuario: si alguien llegara a entrar, no sería root directamente, y para administrar hay que pasar por `sudo` con contraseña.

Con `code_server_migrate_from` hace el cambio una sola vez: para el `code-server@` del usuario anterior, copia su `config.yaml`, extensiones y ajustes, corrige las rutas absolutas de `extensions.json` y arranca el del usuario nuevo en el mismo puerto. Si el usuario nuevo ya tenía un code-server suyo, sus carpetas se apartan (`*.antes-de-migrar-<fecha>`), no se borran. Al acabar deja una marca (`.migrado-de-<usuario>`) para no repetirlo. Lo que haya delante (en mi caso un proxy con TOTP) no se entera del cambio.

| Variable | Por defecto | |
|---|---|---|
| `code_server_user` | `""` | Obligatoria |
| `code_server_migrate_from` | `""` | Usuario del que migrar (p. ej. `root`) |
| `code_server_port` | `8081` | El de su `config.yaml`, para comprobar que arranca |

## Rol `inicio`

Página de inicio propia en `/var/www/inicio`, sin librerías: iconos cuadrados con el nombre debajo, carpetas que se abren encima (como las de iOS) y widgets con cifras. El fondo son curvas de nivel generadas en un canvas (estáticas, de morado a verde).

- **Los datos no salen del navegador.** `inicio-datos` (Python, sin dependencias) corre cada `inicio_intervalo` segundos con un temporizador, hace a Prometheus solo las consultas del inventario y escribe `/run/inicio/datos.json` ya sin las consultas. La página lee ese fichero; nadie puede lanzarle a Prometheus una consulta propia desde la página.
- **Estado de cada web desde las sondas de blackbox** (`probe_success`, por `instance`): cada app dice qué sonda es la suya con `sonda`. Una carpeta se marca en rojo si alguna de sus apps no responde, y arriba sale cuáles.
- Una consulta que falla deja su cifra en «–», no rompe la página. Si `datos.json` se queda viejo (más de 4 intervalos), la página lo avisa.
- El servicio corre con el usuario de sistema `inicio`, sin capacidades, solo con red a localhost y escribiendo solo en `/run/inicio` (no `DynamicUser`: su carpeta iría a `/run/private`, 0700, y nginx no llegaría).
- **Widget de caducidades** (`caducidades:` en vez de `cifras:`, tamaño `6x3`): lista las más cercanas de una consulta con una serie por cosa (`caducidad_timestamp_segundos` del rol `monitoring`: nombre corto, fecha y cómo renovar) y agrupa en una línea lo que se renueva solo (los certificados TLS de las sondas). Ámbar en el último mes y rojo en la última semana, como los avisos. Al pulsarlo, una vista completa con todo y cómo renovar cada cosa.
- Qué sale y en qué orden va en `inicio_elementos` (widgets, apps y carpetas; el formato está comentado en `defaults/main.yml`). El vhost es del inventario: raíz en `/var/www/inicio` y `location = /datos.json` con `alias /run/inicio/datos.json`.

| Variable | Por defecto | |
|---|---|---|
| `inicio_elementos` | `[]` | Widgets, apps y carpetas, en orden |
| `inicio_titulo` | `Inicio` | Título de la pestaña |
| `inicio_intervalo` | `30` | Segundos entre actualizaciones de los datos |
| `inicio_prometheus` | `http://127.0.0.1:9090` | Prometheus (el servicio solo tiene red a localhost) |
| `inicio_dir` | `/var/www/inicio` | Dónde va la página |

## Rol `vaultwarden`

[Vaultwarden](https://github.com/dani-garcia/vaultwarden) (servidor compatible con las apps de Bitwarden) en Docker Compose como servicio systemd, en `127.0.0.1:8086` y detrás de nginx. En mi caso solo se entra desde la LAN; fuera de casa las apps siguen funcionando con su copia local y sincronizan al volver.

- Corre con un usuario de sistema propio, no como root dentro del contenedor.
- Sin registro libre. Las cuentas se invitan desde `/admin`; sin SMTP configurado, el invitado se registra directamente con ese correo.
- El token de `/admin` es un hash argon2 (`docker run --rm -it vaultwarden/server /vaultwarden hash`) y va en un fichero aparte (`ADMIN_TOKEN_FILE`): en el compose habría que escapar sus `$`.
- La copia la hace `server-backup sistema`: vuelca la BD con `sqlite3 .backup` (la que está en uso se excluye) y se lleva el resto de `data/` (adjuntos y la clave RSA de las sesiones). El simulacro comprueba la integridad del volcado.

| Variable | Por defecto | |
|---|---|---|
| `vaultwarden_domain` | `""` | Obligatoria. URL completa (`https://…`) |
| `vaultwarden_admin_token` | `""` | Hash argon2, en el vault. Vacío = sin `/admin` |
| `vaultwarden_signups_allowed` | `false` | |
| `vaultwarden_port` | `8086` | |
| `vaultwarden_image` | `vaultwarden/server:1.37.5` | |

## Rol `changedetection`

[changedetection.io](https://github.com/dgtlmoon/changedetection.io) en Docker Compose como servicio systemd, en `127.0.0.1:8087` y detrás de nginx. Lo uso para seguir precios de piezas y páginas de versiones; los avisos se configuran en la propia web (Apprise: Discord, correo…).

- Por defecto sin navegador: las páginas se piden con `requests`. Con `changedetection_navegador: true` se añade un Chrome aparte ([sockpuppetbrowser](https://github.com/dgtlmoon/sockpuppetbrowser), unos 500 MB) publicado solo en `127.0.0.1`, y en cada página se elige «Playwright Chromium» como forma de leerla. Sirve para tiendas que exigen JavaScript o bloquean peticiones sin navegador; las que van detrás de un desafío de Cloudflare siguen sin poder leerse.
- Los datos van en `datastore/` dentro de `changedetection_dir`; si esa carpeta está en `/opt`, entra en `server-backup sistema`.

| Variable | Por defecto | |
|---|---|---|
| `changedetection_base_url` | `""` | Obligatoria. URL con la que se entra (sale en los avisos) |
| `changedetection_port` | `8087` | |
| `changedetection_navegador` | `false` | Chrome aparte para páginas con JavaScript |
| `changedetection_navegador_port` | `3011` | |
| `changedetection_dir` | `/opt/changedetection` | |
| `changedetection_image` | `ghcr.io/dgtlmoon/changedetection.io:0.70.3` | |

## Rol `backrest`

[Backrest](https://github.com/garethgeorge/backrest) en Docker Compose, en `127.0.0.1:8088` y detrás de nginx, solo para **mirar y restaurar**. Las copias las siguen haciendo los timers del rol `backup`.

- Usa el `restic` del host (el que instala `backup`) para tener la misma versión que hace las copias.
- Los repositorios de `backrest_repos` se montan en solo lectura en `/repos/<nombre>`, con la contraseña en `RESTIC_PASSWORD_FILE`. Al darlos de alta en la web hay que poner la bandera `--no-lock`: sin ella restic se queda reintentando crear el bloqueo. No crear planes.
- Lo restaurado sale en `backrest_restaurar_dir` (dentro del contenedor, `/restaurado`), fuera de `/opt` para que no entre en la copia.
- El primer acceso pide crear el usuario de la web.

| Variable | Por defecto | |
|---|---|---|
| `backrest_activo` | `false` | Lo comprueba el playbook |
| `backrest_repos` | `[]` | `{nombre, ruta}` de cada repositorio local |
| `backrest_password_file` | `/root/.restic-pass` | |
| `backrest_rclone_conf` | `""` | Config de rclone para repos `rclone:…` (solo lectura). Vacío = sin rclone |
| `backrest_restaurar_dir` | `/srv/restaurado` | |
| `backrest_port` | `8088` | |
| `backrest_image` | `garethgeorge/backrest:v1.14.1` | |

## Rol `integridad`

Dos comprobaciones sobre las webs, pensadas para no avisar por cada despliegue:

- **AIDE** solo sobre `integridad_rutas`, no sobre todo el sistema (la revisión diaria de Ubuntu se desactiva). Cada noche compara hash, permisos y dueño con la noche anterior, guarda la base nueva y deja en el textfile de node-exporter cuántos ficheros se añadieron, quitaron o cambiaron (`integridad_ficheros{tipo}`). No avisa; la lista exacta queda en el journal de `integridad-aide.service`.
- **PHP nuevo en carpetas públicas** (`php-publico`, cada 10 min): una app Laravel solo tiene `index.php` en `public/`, así que un `.php`, `.phtml` o `.phar` nuevo ahí o en las subidas es lo que deja una webshell. Manda un MD con `discord-dm` una sola vez por fichero. La primera pasada solo guarda la lista.

| Variable | Por defecto | |
|---|---|---|
| `integridad_rutas` | `[]` | Rutas que vigila AIDE. Vacío = sin AIDE |
| `integridad_excluir` | `[]` | Expresiones regulares de AIDE (logs, cachés, `node_modules`) |
| `integridad_hora` | `04:40` | |
| `integridad_php_publico` | `[]` | Carpetas servidas por la web. Vacío = sin aviso |
| `integridad_php_cada` | `10min` | |

## Rol `vigilancia_paneles`

Para paneles web con la base de datos en el MariaDB local (consulta como root por el socket, sin contraseñas). Las consultas van en el inventario, porque dependen de cada panel.

- **IP nueva de un administrador** (`vigilancia_paneles_ip`): cada consulta devuelve `usuario<TAB>ip` de los admins. Si aparece una red que no se había visto para ese usuario (IPv4 /16, IPv6 /48, para que la IP dinámica del mismo proveedor no avise), llega un MD. La primera pasada solo aprende.
- **Administradores trampa** (`vigilancia_paneles_trampas`): un usuario admin con contraseña aleatoria que no se guarda en ningún sitio. Si no existe se crea; si cambia su huella (alguien entra con él, pide otra contraseña, crea una clave de API o lo toca en la base) llega un MD.

Un `vigilancia-paneles.timer` cada 5 minutos; estado en `/var/lib/vigilancia-paneles`.

## Rol `vigilancia_dominios`

Una pasada semanal por cada dominio de `vigilancia_dominios_lista`, con MD solo si hay algo:

- **Certificados** emitidos para el dominio o sus subdominios (Certificate Transparency por la API de Cert Spotter) de un emisor fuera de `vigilancia_dominios_emisores_ok`. Las renovaciones de Let's Encrypt no avisan.
- **Dominios parecidos** registrados ([dnstwist](https://github.com/elceef/dnstwist) en Docker, imagen fijada por digest) que no estaban la semana anterior.

La primera pasada solo aprende; si un servicio de fuera falla, no avisa.

## Rol `exportador_jugadores`

Cada minuto pide a la Application API de Pterodactyl (clave de solo lectura) la lista de servidores y pregunta a cada uno por su estado público, como la lista de servidores del propio juego: Minecraft Java (Server List Ping), Bedrock (ping de RakNet), juegos de Steam (A2S_INFO) y FiveM/RedM (`dynamic.json`). No entra en los servidores ni usa RCON, y solo guarda cifras: los nombres de jugadores que manda Minecraft se descartan.

Qué protocolo usa cada juego va en `exportador_jugadores_reglas`, por nido o por huevo. El puerto de consulta sale de las variables del servidor si apuntan a un puerto asignado (Wings no publica los demás); si no, el principal con `desplazamiento` y después los otros asignados.

Métricas en el textfile de node_exporter: `jugadores_conectados`, `jugadores_maximo` y `jugadores_responde` por servidor (etiquetas `servidor`, `nombre`, `nodo`, `juego`), `jugadores_sin_consulta` por juego y `jugadores_api_ok`/`jugadores_pasada_*` de la propia pasada.

## Rol `trampas`: claves SSH y Cowrie

Además de los ficheros trampa, `trampas_ssh` añade una entrada en `~/.ssh/config` (con la clave como un fichero trampa más) que lleva al honeypot. `trampas_cowrie_log` activa un vigilante cada minuto: una sesión SSH al honeypot desde un origen de `trampas_cowrie_locales` (la máquina, la red de Docker del honeypot, la LAN) manda un MD. Abrir y cerrar el puerto, como hace la comprobación del rol `honeypot`, no cuenta: tiene que haber un cliente SSH.

## Rol `homeassistant`

[Home Assistant](https://www.home-assistant.io/) en Docker Compose como servicio systemd, para controlar en local lo que antes pasaba por la nube de cada fabricante.

- Con la red del host: el descubrimiento (SSDP, mDNS), el Wake on LAN por broadcast y el control local de aparatos no funcionan bien detrás del NAT de Docker. Docker no publica nada y el puerto no se abre en ufw: se entra por nginx.
- Desde la 2026.8 el bloque `http:` de `configuration.yaml` ya no vale y el proxy de confianza se configura en la interfaz (Ajustes → Sistema → Red, con `127.0.0.1` y `::1`). Hasta entonces, todo lo que llega por nginx devuelve 400; el primer alta se hace con un túnel SSH a `127.0.0.1:8123`.
- `configuration.yaml` solo tiene lo que no tiene pantalla (paquetes, temas, días de historial) y carga `packages/` para lo que se quiera llevar en Ansible. Integraciones, usuarios y red viven en `.storage`, que gestiona la interfaz.
- La configuración va en `/var/lib/homeassistant` (fuera de `/opt`) para que `server-backup sistema` la copie y vuelque la BD del historial con `sqlite3 .backup` (ver `backup_sistema_extra` en el rol `backup`).

| Variable | Por defecto | |
|---|---|---|
| `homeassistant_image` | `ghcr.io/home-assistant/home-assistant:2026.11.2` | |
| `homeassistant_config_dir` | `/var/lib/homeassistant` | Configuración y datos |
| `homeassistant_tz` | `Etc/UTC` | |
| `homeassistant_mem` | `1g` | Tope de memoria del contenedor |
| `homeassistant_recorder_dias` | `10` | Días de historial |
| `homeassistant_ssh_clave` | `false` | Genera una clave ed25519 propia en `<config>/ssh` para `shell_command` contra otras máquinas (con orden forzada en el otro lado) y deja la pública en `homeassistant_ssh_publica` |
| `homeassistant_packages` | `{}` | `{nombre: YAML}` que van a `<config>/packages/<nombre>.yaml` y reinician Home Assistant al cambiar |
| `homeassistant_custom_components` | `[]` | Integraciones de la comunidad sin HACS: `{nombre, version, url, sha256}`. Se descarga el tarball con su suma, se extrae solo `custom_components/<nombre>` y, al cambiar de versión, se quita la anterior entera |

## Rol `matter_hub`

[Home Assistant Matter Hub](https://github.com/RiDDiX/home-assistant-matter-hub) (la continuación mantenida del proyecto original) en Docker Compose como servicio systemd. Publica entidades de Home Assistant como uno o varios puentes Matter, así que un altavoz como un Echo las controla en local, sin la skill de cada fabricante.

- Red del host: Matter usa mDNS, IPv6 link-local y un puerto UDP por puente (desde el 5540; Alexa solo empareja bien en el 5540). Ese puerto hay que abrirlo en ufw para la LAN, en IPv4 y en `fe80::/10`.
- La interfaz web (8482) solo hace falta para crear el puente y ver el código de emparejamiento. No tiene más protección que una lista blanca de IP: por defecto solo `127.0.0.1`, y se entra con `ssh -L 8482:127.0.0.1:8482`.
- El token de Home Assistant va en un fichero de entorno solo para root.
- `/var/lib/matter-hub` guarda las claves de los emparejamientos: si se pierde, hay que volver a emparejar en cada controlador. Va en la copia (`backup_sistema_extra`).

| Variable | Por defecto | |
|---|---|---|
| `matter_hub_ha_token` | `""` | Obligatoria. Token de larga duración de Home Assistant, en el vault |
| `matter_hub_ha_url` | `http://127.0.0.1:8123/` | |
| `matter_hub_image` | `ghcr.io/riddix/home-assistant-matter-hub:2.0.60` | |
| `matter_hub_http_whitelist` | `127.0.0.1` | Una IP o CIDR para la interfaz web |
| `matter_hub_data_dir` | `/var/lib/matter-hub` | |

## Rol `bd_servidores`

Las bases de datos de los servidores de Pterodactyl, en cada máquina con Wings: MariaDB (el "Database Host" nativo del panel), PostgreSQL y MongoDB, cada uno en su contenedor con su tope de memoria. Van aparte del MariaDB del sistema (el del panel), para que lo que hagan los servidores no toque al panel.

- Red del host escuchando solo en `bd_servidores_ip`. En la máquina del panel es la IP del host en la red de Wings (`pterodactyl0`, `172.18.0.1`); en un nodo de fuera, la IP del túnel de WireGuard: el panel llega por el túnel y los servidores del nodo también, porque es una IP de su propio host. No se publica nada con Docker, así que todo pasa por ufw: hacen falta reglas que abran los puertos desde la red de Wings por `pterodactyl0` y, en los nodos, desde el panel por `wg0`.
- Usuario de sistema propio y contraseñas en ficheros. En MariaDB, `root` solo desde dentro del contenedor y el usuario del panel con `ALL PRIVILEGES ... WITH GRANT OPTION` (lo que pide Pterodactyl). En PostgreSQL el usuario del panel es el superusuario; `pg_hba` solo lo deja entrar desde `bd_servidores_panel_from`, y desde la red de Wings cada usuario solo entra a la base que se llama como él (`sameuser`). En MongoDB, `--auth` y el usuario del panel como `root`; cada servidor recibe un usuario con `readWrite` en su base. Los usuarios de administración se crean al inicializar cada motor: cambiar sus contraseñas después es a mano.
- `bd-servidores-volcar <carpeta>` vuelca los motores que estén en marcha. En el servidor lo llama `server-backup sistema` (y el simulacro comprueba que cada volcado está entero); en los nodos, `nodo-export`, y la copia se lo trae con el resto.
- En el panel: Admin → Databases, con la IP de arriba, el puerto de MariaDB y el usuario del panel, ligado al nodo. PostgreSQL y MongoDB los usa una extensión del panel.

| Variable | Por defecto | |
|---|---|---|
| `bd_servidores_ip` | `""` | Obligatoria. IP en la red de Wings o en el túnel |
| `bd_servidores_after` | `""` | Unidad que tiene que estar antes (en los nodos, `wg-quick@wg0.service`) |
| `bd_servidores_root_password` | `""` | En el vault, 20+ caracteres |
| `bd_servidores_panel_password` | `""` | En el vault, 20+ caracteres |
| `bd_servidores_postgres_password` | `""` | En el vault, 20+ caracteres |
| `bd_servidores_mongo_password` | `""` | En el vault, 20+ caracteres |
| `bd_servidores_panel_user` | `pterodactyl` | El mismo en los tres motores |
| `bd_servidores_panel_from` | `[<ip>/32]` | Desde dónde entra el panel a PostgreSQL |
| `bd_servidores_red_wings` | `172.18.0.0/16` | |
| `bd_servidores_port` | `3306` | |
| `bd_servidores_mem` | `768m` | Tope de memoria de MariaDB |
| `bd_servidores_buffer_pool` | `256M` | `innodb_buffer_pool_size` |
| `bd_servidores_image` | `mariadb:11.4.13` | |
| `bd_servidores_postgres` | `true` | |
| `bd_servidores_postgres_image` | `postgres:17.12` | |
| `bd_servidores_postgres_port` | `5432` | |
| `bd_servidores_postgres_mem` | `512m` | |
| `bd_servidores_postgres_shared_buffers` | `128MB` | |
| `bd_servidores_postgres_max_connections` | `100` | |
| `bd_servidores_mongo` | `true` | |
| `bd_servidores_mongo_image` | `mongo:8.0.38` | |
| `bd_servidores_mongo_port` | `27017` | |
| `bd_servidores_mongo_mem` | `768m` | |
| `bd_servidores_mongo_cache_gb` | `0.25` | `wiredTigerCacheSizeGB` |

## Rol `caddy_webs`

Caddy en los nodos con servidores de webs, para servirlas por HTTPS sin puerto: la dirección por defecto (`<nombre>.web.<dominio>`) y los dominios propios de cada web. Va hacia el puerto principal de cada servidor.

- El rol no escribe rutas. La configuración la hace una extensión del panel: carga la del nodo entera con `POST /load` en cada cambio y cada hora, y Caddy la guarda y la recupera al arrancar (`--resume`). `inicial.json` solo vale para el primer arranque: deja la API escuchando en `caddy_webs_admin` y nada más.
- Red del host. La API escucha en la IP del túnel; hace falta una regla de ufw que la abra solo desde el panel por `wg0`. Público solo el 443 (regla de ufw en el inventario y, en la imagen de Oracle, también en `rules.v4`, que el rol añade). Fuera, en la Security List de Oracle, también hay que abrir el 443.
- El 80 se queda para certbot (el cert de Wings), así que los certificados salen por TLS-ALPN en el 443 y `http://` no redirige. Son on-demand: antes de pedir uno, Caddy pregunta al panel si el dominio está dado de alta.
- `data/` (certificados) y `config/` (última configuración) no los toca Ansible.

| Variable | Por defecto | |
|---|---|---|
| `caddy_webs_admin` | `""` | Obligatoria. `IP:puerto` de la API (en los nodos, la IP del túnel) |
| `caddy_webs_after` | `""` | Unidad que tiene que estar antes (en los nodos, `wg-quick@wg0.service`) |
| `caddy_webs_iptables_ports` | `["443"]` | Puertos que se abren en `rules.v4` si la máquina lo tiene |
| `caddy_webs_image` | `caddy:2.10.2` | |
| `caddy_webs_mem` | `256m` | |
| `caddy_webs_dir` | `/opt/caddy-webs` | |

## Rol `roninfc`

La web que vino del VPS ([runbook de la migración](../docs/runbook-migracion-vps.md)). El rol solo prepara la máquina: usuario de sistema sin shell, `/srv/roninfc/releases` y la unidad systemd. El código no lo toca: lo compila y publica el CI en `releases/<sha>` y enlaza `current`.

Con `roninfc_enabled: false` deja la unidad instalada pero parada y deshabilitada. Con `true` la arranca, y antes comprueba que el CI ha publicado alguna versión. Después espera a que `roninfc_check_path` devuelva JSON con datos (`success` y `data` no vacío), no solo un 200: la ruta hace scraping con Chrome y así se prueba también que puppeteer funciona dentro del encierro de systemd.

| Variable | Por defecto | |
|---|---|---|
| `roninfc_enabled` | `false` | Encendida o solo preparada |
| `roninfc_port` | `3051` | Solo en `127.0.0.1` |
| `roninfc_root` | `/srv/roninfc` | Fijada también en el script de despliegue |
| `roninfc_memory_max` | `1536M` | Next y Chrome juntos |
| `roninfc_check_path` / `roninfc_check_timeout` | `/api/partidos` / `90` | |

## Rol `quadlet`

Para pasar servicios sueltos de systemd (bots, webs pequeñas) a contenedores sin que ninguno corra como root en la máquina. Cada entrada de `quadlet_servicios` tiene su usuario de sistema sin shell, con home en `quadlet_home_base`, su propio rango de subuid/subgid (65536 ids, lejos de los de las cuentas normales; si ya tenía uno no se toca) y lingering, para que su systemd de usuario arranque con la máquina. El rol escribe `~/.config/containers/systemd/<nombre>.container` y Podman genera de ahí `<nombre>.service` en el systemd del usuario.

Dentro del contenedor el proceso corre con el uid del usuario (`UserNS=keep-id`), sin capacidades, sin poder ganar privilegios y con la raíz de solo lectura; solo escribe en sus volúmenes. La salida va al journal tal cual (`LogDriver=passthrough`): `journalctl _SYSTEMD_USER_UNIT=<nombre>.service` como root. Límite con `MemoryMax` de la unidad y `Restart=on-failure`.

La imagen no la trae el rol: la construye el despliegue de cada app (`podman build` como su usuario, etiqueta del commit) y la etiqueta como `imagen`. Sin ella el rol deja todo listo y parado; con ella arranca, y reinicia si cambian la unidad o el entorno. Los secretos van en `fichero_entorno`, que se copia al home del usuario con permisos 0600.

Para que las alertas vean estas unidades: el usuario en `monitoring_systemd_usuarios` y la unidad como `usuario@nombre.service` en `monitoring_systemd_units`. Al pasar un servicio de systemd normal, hay que pararlo antes de aplicar (cambiar el home de un usuario con procesos vivos falla).

| Variable | Por defecto | Para qué |
|---|---|---|
| `quadlet_servicios` | `[]` | `{nombre, usuario, imagen, memoria}` y opcionales `descripcion`, `orden`, `red`, `volumenes`, `tmpfs`, `entorno`, `fichero_entorno`, `solo_lectura`, `arrancar`, `subid` |
| `quadlet_home_base` | `/var/lib/quadlet` | Homes de los usuarios (imágenes y unidades) |
| `quadlet_subid_base` | `1000000000` | Primer subuid; cada servicio usa 65536 desde aquí según su posición |
| `quadlet_espera_arranque` | `10` | Segundos que tiene que seguir activo tras arrancar |

## Rol `ci`

Push a `main` → las comprobaciones corren en `ubuntu-latest` → el runner del servidor (uno por repo, con su nombre como etiqueta) ejecuta `sudo -n /usr/local/sbin/deploy-repo <repo> "$GITHUB_SHA"`. Los workflows comunes están en [IsDerky/ci](https://github.com/IsDerky/ci).

- **Los runners corren como `deployer`**, sin contraseña ni shell, y su sudoers solo le deja `deploy-repo <repo> *` para los repos de `ci_repos`.
- **`deploy-repo` no usa la carpeta del runner.** Trae el repo a `/var/lib/deploy-repo/<repo>` con una deploy key de solo lectura (clave de host de GitHub fijada) y solo instala commits que ya están en `origin/main`: quien tome el runner solo puede desplegar lo publicado. Un despliegue de cada repo a la vez, y si falla, DM con la fase.
- **Las webs las compila `webbuild`**, sin privilegios, sobre una copia del código. Se publican cambiando un enlace (`releases/<sha>`) y, si el servicio está encendido, se reinicia, se prueba y se vuelve a la versión anterior si no responde.
- **GitHub desde el controlador.** Con `gh` logueado, el rol sube las deploy keys que falten y registra los runners que falten (token de registro de 1 h que no se guarda). A los que ya estaban les deja las etiquetas propias como en la configuración (`config.sh` solo las pone al registrar; las de sistema no se tocan; con `--check` solo dice cuáles cambiarían). La versión del runner no se fija: se actualiza solo, así que solo cuenta al registrarlo, y se comprueba con la sha256 de sus notas de versión. Con `ci_github: false` solo hace la parte del servidor.
- **`ci_repos_retirados`**: para el runner, quita su unidad y su carpeta, la copia del repo y la deploy key, y lo da de baja en GitHub (runner y deploy key).

| Variable | Por defecto | |
|---|---|---|
| `ci_repos` | oficina, asistente, roninfc | `{nombre, github}`. Cada uno con su caso en `deploy-repo` o sus pasos en `ci_pasos` |
| `ci_pasos` | `{}` | `nombre: fichero` del controlador con los pasos de despliegue de un repo sin caso propio. `deploy-repo` los carga con `source` tras traer el commit |
| `ci_repos_retirados` | `[]` | Mismo formato, más `borrar` (lista de carpetas que dejó su despliegue) |
| `ci_github` | `true` | Deploy keys, runners nuevos y etiquetas con `gh` |
| `ci_runners_dir` | `/opt/actions-runner` | |

## Rol `monitoring`

```
node_exporter ─┐
cAdvisor ──────┤
blackbox ──────┤                         ┌─ Grafana (dashboards)
ops-exporter ──┼─→ Prometheus (15 días) ─┤
alertmanager ──┘                         └─ Alertmanager ─→ alert-dm ─→ discord-dm ─→ DM
```

- **Prometheus, Alertmanager, Grafana, blackbox, node_exporter y cAdvisor** en Docker Compose, como un servicio systemd (`monitoring.service`). Todos con la red del host y escuchando solo en `127.0.0.1`: lo que publica Docker se salta ufw, así que no se publica ningún puerto. Cada contenedor tiene tope de memoria.
- **node_exporter** da además el estado de las unidades systemd de `monitoring_systemd_units` y, de los timers de la lista, la última vez que se dispararon. Lo escribe `systemd-textfile` desde el host cada 30 s (el contenedor no puede hablar con D-Bus por AppArmor). Solo las de la lista: todas serían cientos de series.
- **cAdvisor**: CPU, memoria, swap, red, E/S y OOM de cada contenedor, incluidos los servidores de juego de Wings. Es lo que faltaba para ver si un servidor va justo de memoria o tiene la CPU limitada. Va en el 9338 (su 8080 de siempre es el de Wings) y con las métricas caras desactivadas (uso de disco por capa, procesos, TCP...).
- **blackbox** hace tres tipos de comprobación: las HTTP de `monitoring_http_probes`, que exigen un 200 y un cuerpo concreto y cuentan para el SLO; las TLS de `monitoring_tls_probes`, que solo piden que el servicio conteste por HTTPS con un certificado válido (Wings sin token da 401 y vale), para los nodos de Wings de fuera y para avisar si un certificado no se renueva; y las de contenido de `monitoring_content_probes`, cada 15 min, para lo que puede romperse aunque la portada dé 200: una API que necesita Chrome o un CSS que nginx no puede leer.
- **`ops-exporter`** (Python, solo la librería estándar): lee el JSON que deja `ops-collect` cada 5 minutos (backups, simulacro, SMART, certificados, servicios, fail2ban, deploys y servidores de juego de los tres nodos de Wings) y lo sirve en el formato de texto de Prometheus. No repite nada de lo que da node_exporter. Corre con un usuario efímero de systemd (`DynamicUser`) que solo puede leer ese fichero, por el grupo.
- **`alert-dm`**: Alertmanager solo sabe escribir en canales de Discord, y los avisos del servidor van por DM. Este pequeño receptor traduce su webhook a una llamada a `discord-dm`. El token de Discord es de root (0600): systemd se lo pasa como credencial (`LoadCredential`) a un usuario efímero, sin cambiarle los permisos. Si no consigue mandar el DM, responde 500 y Alertmanager lo reintenta.
- **Dashboards y fuente de datos como código** (provisioning de Grafana). Lo que se cambie desde la web no se guarda. Hay cuatro: *Servidor* (node_exporter), *Bentonime y operación*, *Pterodactyl y contenedores* (nodos, servidores de juego y cAdvisor) y *Todos los servicios*, una tesela verde o roja por cada web, unidad systemd y contenedor, con enlace a la web cuando la tiene.

La configuración se valida antes de instalarla (`promtool check config`, `promtool check rules` y `amtool check-config` con las mismas imágenes). Si cambia, se recarga con SIGHUP sin reiniciar. Por eso se monta por carpetas y no fichero a fichero: Ansible reemplaza cada fichero por uno nuevo, y un montaje de fichero suelto seguiría viendo el antiguo (la recarga cargaba la configuración de antes sin dar ningún error). Al final, el rol espera a que Prometheus pueda leer **todos** sus objetivos; no basta con que los contenedores estén arrancados.

### Alertas

Pocas y solo de cosas graves. Lo demás (backups, certificados de este servidor, servidor caído entero, SMART) ya lo avisan el vigilante externo, el bot y smartd, y repetirlo sería ruido.

| Alerta | Cuándo |
|---|---|
| `SLOQuemaRapida` | Una web gasta su margen de error 14,4 veces más rápido de lo permitido, en 1 h y en 5 min a la vez |
| `DiscoCasiLleno` | Menos del 10 % libre en `/` durante 15 min |
| `MemoriaAgotada` | Menos del 5 % de RAM disponible durante 10 min |
| `ObjetivoCaido` | Prometheus no puede leer algún exporter en 15 min (si no, las alertas que dependen de él no saltarían) |
| `RecolectorParado` | El snapshot de `ops-collect` lleva más de 30 min sin actualizarse |
| `SinRespuestaHTTPS` | Una comprobación TLS falla durante 10 min (un reinicio de Wings tarda segundos y no cuenta) |
| `CertificadoPorCaducar` | Un certificado de las comprobaciones TLS caduca en menos de 14 días. Certbot renueva a 30, así que a 14 algo ha fallado; el caso típico es Wings, que solo lee el certificado al arrancar |
| `CloudflareBloqueado` | La sonda `bloqueo-cloudflare` ve 30 min seguidos la IP de Cloudflare de una web propia cortada por la operadora |
| `CaducaEnUnMes` / `CaducaEnUnaSemana` | Algo del calendario de caducidades (`monitoring_caducidades` y los dominios de `monitoring_dominios`) entra en su último mes o en su última semana. Un solo DM por aviso: ni recordatorio diario ni «Resuelto» al renovarlo |
| `ContenidoRoto` | Una comprobación de contenido falla dos veces seguidas |

**El SLO.** Cada comprobación HTTP tiene un objetivo de disponibilidad en 30 días (`monitoring_slo_target`, 99,5 % por defecto: unas 3,6 h de fallo al mes). Avisar en cuanto falla una comprobación sería ruido. Esperar a incumplir el objetivo sería avisar tarde. La alerta mira **a qué ritmo se gasta el margen**, en dos ventanas a la vez, como propone el libro de SRE de Google: a 14,4 veces el ritmo permitido, el margen del mes se acaba en unos 2 días. La ventana larga (1 h) evita que salte por un fallo suelto. La corta (5 min) hace que se apague en cuanto se arregla.

Las alertas tienen tests (`tests/alertas_test.yml`, con `promtool test rules`): una caída completa avisa, un fallo suelto de vez en cuando no, y al arreglarse se apaga. El CI los pasa junto con los tests de los dos scripts.

### Variables

| Variable | Por defecto | |
|---|---|---|
| `monitoring_reglas_extra` / `monitoring_dashboards_extra` | `[]` | Ficheros del controlador con reglas de Prometheus y dashboards de Grafana de más (por ejemplo, del inventario privado) |
| `monitoring_grafana_admin_password` | `""` | Obligatoria. En el vault |
| `monitoring_grafana_root_url` | `http://127.0.0.1:3005/` | Si va detrás de nginx en un subdirectorio, la URL completa |
| `monitoring_grafana_anonymous_viewer` | `false` | Ver sin iniciar sesión (rol Viewer) |
| `monitoring_http_probes` | `[]` | `servicio`, `url` y opcionalmente `body_regex` y `slo` |
| `monitoring_slo_target` | `0.995` | Objetivo por defecto de las comprobaciones |
| `monitoring_tls_probes` | `[]` | `nombre` y `url`. No cuentan para el SLO |
| `monitoring_content_probes` | `[]` | `nombre`, `url`, `body_regex` y opcionalmente `timeout` (máx. 85s). Cada `monitoring_content_interval` (`15m`) |
| `monitoring_remote_nodes` | `[]` | node-exporter de otras máquinas (`nombre`, `target`): job `nodos` |
| `monitoring_systemd_units` | `[]` | Unidades cuyo estado exporta node_exporter (expresiones regulares) |
| `monitoring_caducidades` | `[]` | Lo que no se puede comprobar desde el servidor (un certificado de SSH que vive en otro equipo, un token): `nombre`, `fecha` (`AAAA-MM-DD`) y opcionalmente `renovar` (sale en el aviso) y `corto` (el nombre en la lista de la página de inicio). Métrica `caducidad_timestamp_segundos` |
| `monitoring_dominios` | `[]` | Dominios cuya caducidad se lee del registro por RDAP una vez al día (`caducidad-dominios`, misma métrica). Si una consulta falla se conserva la fecha anterior; `dominio_rdap_ok` dice si la última dio fecha |
| `monitoring_bloqueo_cf_dominios` | `[]` | Dominios detrás de Cloudflare. Cada 15 min, `bloqueo-cloudflare` mira si la operadora corta su IP (https no conecta y http a esa IP no lleva `cf-ray`). Métricas `cloudflare_*` y alerta `CloudflareBloqueado` |
| `monitoring_precio_kwh` | `""` | Precio del kWh con impuestos: métrica `luz_precio_kwh_euros` para calcular el coste de la luz con los vatios del SAI |
| `monitoring_cadvisor` | `true` | Métricas por contenedor |
| `monitoring_wings_local_node` | `local` | Nombre del nodo de Wings local en las métricas de servidores de juego |
| `monitoring_ops_group` | `""` | Grupo que puede leer el snapshot. Vacío = sin ops-exporter |
| `monitoring_alert_dm` | `true` | Avisos por DM (necesita `discord-dm`, del rol `avisos`) |
| `monitoring_retention_time` / `_size` | `15d` / `2GB` | Lo primero que se cumpla |
| `monitoring_mem` | ver `defaults/main.yml` | Tope de memoria por contenedor |

## Qué hace el rol `honeypot`

1. Comprueba que hay destinos para la prueba de aislamiento y que la subred Docker está libre.
2. Instala el cortafuegos (`honeypot-firewall`), el compose, el `.env`, la limpieza de `systemd-tmpfiles` y la unidad systemd. Todo sale de variables (`defaults/main.yml`).
3. Arranca `honeypot.service`, que pone las reglas de iptables antes de levantar el contenedor.
4. Espera a que escuchen los puertos y lanza la prueba de aislamiento desde la red del honeypot. **Si algún destino responde, para el honeypot y falla.**

Es idempotente: una segunda pasada sin cambios termina con `changed=0`, y solo se reinicia el servicio cuando cambia algo que le afecta.

| Variable | Por defecto | |
|---|---|---|
| `honeypot_test_targets` | `[]` | Obligatoria. `ip:puerto` que el honeypot no debe alcanzar |
| `honeypot_subnet` | `172.30.250.0/24` | Subred Docker; el cortafuegos filtra por ella |
| `honeypot_ssh_port` / `honeypot_telnet_port` | `2222` / `2223` | Puertos del host |
| `honeypot_hostname` | `web-prod-02` | Lo que ve el atacante |
| `honeypot_retention` | `30d` | Antigüedad a partir de la que se borran logs y descargas |
| `honeypot_image` | `cowrie/cowrie:3.1.4` | |
| `honeypot_user` | `cowrie` | Usuario del host con el que corre el contenedor. La imagen trae el uid 999, que en Ubuntu suele ser de otro servicio |
| `honeypot_data_group` | igual que el usuario | Grupo de los datos (p. ej. `systemd-journal` para leer los logs sin root) |

## Cómo se prueba

El workflow `ansible.yml` pasa `ansible-lint` y además aplica el rol de verdad sobre el runner de GitHub Actions, que trae Docker, systemd e iptables:

1. Levanta dos señuelos: un servidor HTTP en el host y un nginx en otra red Docker.
2. **Control positivo**: comprueba que un contenedor normal sí llega a los dos. Si no llegara, la prueba no demostraría nada.
3. Aplica el rol con esos señuelos como destinos prohibidos. La prueba de aislamiento del rol tiene que pasar.
4. Lo aplica otra vez y exige `changed=0`.

## Rol `pterodactyl`

Lo que rodea a Pterodactyl y se puede describir como configuración. El código del panel no: se actualiza a mano con Blueprint y sus extensiones, y eso no encaja en un rol.

- **Wings** con versión fija y el SHA-256 de cada arquitectura. Si el binario instalado ya coincide, no se descarga nada; para actualizar, se cambian versión y sumas en `defaults/main.yml`. La unidad es la de la documentación, y el límite de ficheros abiertos va en un ajuste aparte (`wings.service.d/limites.conf`): con el 4096 de la documentación, Wings avisa al arrancar de que se queda corto.
- **live-restore en Docker.** docker-ce viene de un repositorio de fuera y unattended-upgrades no lo actualiza, así que se actualiza a mano. Sin live-restore, reiniciar dockerd reinicia todos los contenedores, también los servidores de juego. Con él, siguen funcionando mientras dockerd vuelve. Se añade a lo que ya hubiera en `daemon.json` y se aplica con un reload, sin reiniciar nada.
- **Panel** (solo en el nodo que lo tiene): la unidad de la cola (`pteroq`) y el planificador (`schedule:run` cada minuto) en `/etc/cron.d/pterodactyl`. Antes estaba a mano en el crontab de root: el rol lo quita de ahí antes de ponerlo, para que no corra dos veces.

Reiniciar Wings no para los servidores de juego (son contenedores y Wings se reengancha al volver). Solo se cortan unos segundos la consola web y el SFTP. El rol lo reinicia cuando cambia el binario, la unidad o el límite.

`playbooks/pterodactyl.yml` lo aplica a este servidor con el panel y a los nodos del grupo `wings_remotos` (solo Wings y Docker), si el inventario lo tiene.

| Variable | Por defecto | |
|---|---|---|
| `pterodactyl_wings_version` / `_sha256` | `1.13.4` | Sumas por arquitectura (`amd64`, `arm64`) |
| `pterodactyl_wings_nofile` | `65536` | `LimitNOFILE` de Wings |
| `pterodactyl_docker_live_restore` | `true` | |
| `pterodactyl_panel` | `false` | Cola y planificador del panel |
| `pterodactyl_panel_dir` / `_user` | `/var/www/pterodactyl` / `www-data` | |

## Rol `actualizaciones`

Los nodos externos tenían más de cien paquetes sin actualizar porque nadie entraba a hacerlo. El rol deja unattended-upgrades instalando solo los parches de seguridad (los orígenes que trae Ubuntu por defecto en `50unattended-upgrades`, que no se toca). Lo demás se sigue actualizando a mano.

- **Nunca reinicia solo.** Un reinicio corta las partidas. Si un parche lo pide, queda en `/var/run/reboot-required` y el `estado.json` que se trae el servidor de backups lo dice (ver [Nodos de Wings de fuera](#nodos-de-wings-de-fuera)).
- **Docker no se toca.** Viene de un repo de fuera y no entra en los orígenes de seguridad, pero va en la lista negra por si acaso.
- **needrestart no reinicia Docker, containerd ni Wings** cuando se actualiza una librería que usan. Con live-restore los servidores seguirían, pero se hace a mano.

Los ajustes van en `52homelab` y `20auto-upgrades`, y al final se comprueba con `apt-config` que apt los lee. Probado en 22.04 y 24.04.

| Variable | Por defecto | |
|---|---|---|
| `actualizaciones_reinicio_auto` | `false` | |
| `actualizaciones_excluir` | paquetes de Docker | Lista negra de unattended-upgrades |
| `actualizaciones_no_reiniciar` | docker, containerd, wings | Servicios que needrestart deja en paz |
| `actualizaciones_limpieza_dias` | `7` | Cada cuánto se limpia la caché de apt |

## Rol `wireguard`

Túnel WireGuard entre máquinas del inventario (`playbooks/wireguard.yml`). Lo uso entre el servidor de casa y los nodos externos: por ahí van las métricas de los nodos, que así no se exponen a Internet.

- **Quién conecta con quién.** Los nodos tienen IP pública fija y escuchan en UDP 51820 (`wireguard_listen_port` y `wireguard_endpoint`). Con ellos el servidor de casa abre la conexión y `PersistentKeepalive` mantiene abierto el NAT del router, así que ese túnel no depende del router ni de la IP de casa.
- **El móvil** (`wireguard_clients`): para entrar a los servicios de la LAN desde fuera. Aquí sí escucha el servidor de casa, con el UDP reenviado en el router. Túnel partido: el móvil solo manda por él lo que va a la IP del servidor, y los nombres de la LAN ya resuelven a esa IP en el DNS público. ufw y los `allow` de los vhosts dejan pasar solo la IP del móvil, no la red del túnel (los nodos están en ella y no tienen por qué ver la LAN). La clave privada se genera en el PC, va al móvil por QR y se borra.
- **Claves.** Cada máquina genera su clave privada (`/etc/wireguard/wg0.key`, `0600`), que no sale de ella ni pasa por la plantilla: la carga `PostUp`. Las públicas se leen en la misma pasada, así que el playbook va sin `--limit` (si falta algún peer, se niega).
- **iptables de la imagen.** Algunas imágenes de Ubuntu de proveedores cloud traen un `REJECT` al final de `INPUT` guardado en `/etc/iptables/rules.v4`. Si está, el rol mete el UDP del túnel y lo que entra por `wg0` antes del `REJECT`, en el fichero y en caliente. No usa `netfilter-persistent save`, que guardaría también las reglas de Docker. En el cortafuegos del proveedor, si lo hay, hay que abrir el UDP a mano.
- Al final hace ping a cada peer por el túnel.

| Variable | Por defecto | |
|---|---|---|
| `wireguard_address` | `""` | Obligatoria. IP dentro del túnel |
| `wireguard_peer_hosts` | `[]` | Máquinas del inventario con las que hace túnel |
| `wireguard_listen_port` | `0` | `0` = no escucha, conecta él |
| `wireguard_endpoint` | `""` | Cómo la alcanzan los demás (`host:puerto`) |
| `wireguard_keepalive` | `25` | Hacia los peers con endpoint |
| `wireguard_clients` | `[]` | Dispositivos fuera del inventario (`nombre`, `address`, `public_key`). Necesita `wireguard_listen_port` |

## Rol `node_exporter`

node-exporter suelto para las máquinas sin el rol `monitoring`: Docker Compose como servicio systemd, con la red del host y escuchando solo en `node_exporter_listen`. En los nodos es la IP del túnel, y la unidad arranca detrás de `wg-quick@wg0`. El Prometheus del servidor los lee con `monitoring_remote_nodes` (job `nodos`, etiqueta `nodo`) y salen en el dashboard "Nodos de fuera".

Tiene el colector textfile en `/var/lib/node-exporter/textfile`. Ahí deja `nodo-export` (rol `backup`) `nodo.prom` con lo mismo que `estado.json`: `nodo_reinicio_pendiente` y `nodo_parches_seguridad_pendientes`. Se ven en el dashboard; no avisan.

| Variable | Por defecto | |
|---|---|---|
| `node_exporter_listen` | `""` | Obligatoria. `IP:puerto` |
| `node_exporter_after` | `""` | Unidad sin la que no arranca (p. ej. `wg-quick@wg0.service`) |
| `node_exporter_image` | `prom/node-exporter:v1.12.1` | |

## Rol `deriva`

Que `site.yml` dé `changed=0` el día que se aplica no dice nada de una semana después: alguien toca un fichero a mano, o se fusiona algo y no se aplica. Cada noche el servidor se pasa `site.yml` en `--check` contra sí mismo y deja en el colector textfile cuántas tareas cambiarían (`homelab_deriva_cambios`), si falló algo y cuándo fue. En Grafana, fila "Deriva de Ansible" del dashboard de operación; qué tareas, en `/var/lib/deriva/cambios.txt`.

- **En el propio servidor, no en el PC**: la clave de Ansible tiene frase y el PC no está siempre encendido. Trae el código (público, por https) y el inventario (privado, con una deploy key de solo lectura que genera él y que el rol da de alta en GitHub con `gh` desde el controlador). La frase del vault queda en `/etc/deriva` (root, `0600`): casi todo lo que descifra ya está desplegado en esa máquina.
- **Solo contra sí mismo** (`--limit` y `ansible_connection=local`). Lo que necesita a otras máquinas en la misma pasada lleva la etiqueta `nodos` en `site.yml` y se salta (`deriva_skip_tags`).
- `--check` no cambia nada. Las tareas que corren igualmente (`check_mode: false`) son todas de consulta.
- ansible-core con versión fija en un venv propio (Renovate la sube). Con prioridad baja, tope de CPU y memoria, a las 03:15.
- Va en `playbooks/deriva.yml`, fuera de `site.yml`: necesita cosas del controlador y la propia comprobación corre `site.yml`.

| Variable | Por defecto | |
|---|---|---|
| `deriva_repo_codigo` / `deriva_repo_config` | `""` | Obligatorias. URL del código (https) y del inventario (SSH). Si el del inventario trae `playbooks/site.yml` (y `roles/`), también se comprueba, después del público |
| `deriva_github_config` | `""` | `owner/repo` del inventario para dar de alta la deploy key. Vacío = a mano |
| `deriva_skip_tags` | `[nodos]` | Lo que no se puede comprobar desde la propia máquina |
| `deriva_calendario` | `*-*-* 03:15` | `OnCalendar` del timer |
