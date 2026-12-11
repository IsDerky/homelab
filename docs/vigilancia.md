# Vigilancia

Dos partes, para que un fallo del servidor no apague también el aviso.

## Vigilante externo

Un Cloudflare Worker con cron cada 5 minutos y KV. El servidor y los backups le mandan latidos. Si alguno no llega a tiempo, me escribe por Discord:

| Señal | Plazo |
|---|---|
| Servidor | 15 min |
| Backup del sistema | 13 h |
| Backup de los servidores de juego | 30 h |
| Simulacro de restauración | 40 días |

Avisa una vez al pasarse el plazo, recuerda cada 24 h y avisa cuando vuelve. El Worker, su KV y el cron están declarados en [Terraform](https://github.com/IsDerky/asistente-ops/tree/main/watchdog/terraform). Es el patrón *dead man's switch*: si el servidor muere entero, nadie mandaría el aviso desde dentro.

## Recolector y bot

**Recolector** (`ops-collect`, Python sin dependencias, timer cada 5 minutos). Junta en un JSON el estado del sistema, SMART, servicios, backups, `docker stats`, certificados, fail2ban y el honeypot. También procesa el journal y agrupa los mensajes de log por huella, para detectar lo que es nuevo.

**Bot de operaciones** (Discord, solo DMs y solo yo). Lee el JSON y responde a preguntas tipo "¿cómo van los backups?" usando un LLM con herramientas. Las acciones (reiniciar la app, lanzar un backup) solo se ejecutan con un botón que caduca a los 10 minutos: el modelo propone y yo confirmo. Manda un resumen diario por la mañana y lleva las caducidades de certificados y dominios.

## Métricas

Prometheus + Grafana ([rol `monitoring`](ansible.md#rol-monitoring)):

- node_exporter en el servidor y en los nodos (estos por el túnel);
- cAdvisor para el consumo de cada contenedor, también los de los servidores de juego;
- blackbox para comprobar las webs desde fuera del proceso y que los certificados no caduquen, Wings de los tres nodos incluido;
- un exportador propio en Python que convierte el JSON del recolector y el estado de los backups en métricas.

Los servidores de juego son de otras personas y no se entra en ellos, pero un contenedor que mina o escanea se nota desde fuera. El rol `abuso` mira cada minuto, en el servidor y en los nodos, el cgroup de cada contenedor (CPU y su límite) y la tabla de conexiones del kernel (`conntrack`): cuántas conexiones salen, a cuántos destinos distintos, cuántas se quedan en SYN sin respuesta y cuántas van a los puertos típicos de los pools de minería. Solo cuenta lo que sale del contenedor; los jugadores que entran no. Avisa con dos alertas: conexión a un pool sostenida 5 minutos y tráfico de escaneo o ataque sostenido 10. La CPU al límite sola no avisa, porque un servidor de juego puede ir así. El mismo rol saca la RAM de cada contenedor (en uso sin la caché inactiva, la propia de los procesos y el límite) y cada noche `ram-servidores` guarda la mediana, el p95 y el máximo del día por servidor en un JSONL que no caduca con la retención de Prometheus: es lo que hace falta para recomendar un plan con datos reales.

El mismo rol busca túneles y proxies: subir un frpc o un SOCKS5 camuflado como plugin y usar la IP del nodo como proxy. `tuneles-contenedores` repasa cada 20 segundos los procesos que cuelgan del cgroup de cada contenedor y salta por cuatro cosas: el ejecutable lleva dentro la ruta del proyecto de una herramienta de túnel (frp, chisel, gost, xray, v2ray, sing-box, hysteria, cloudflared, ngrok, nps, rathole, bore), y eso no cambia aunque se renombre; su sha256 es una muestra ya vista; se le pasa con `-c` una configuración de frp; o el contenedor tiene una conexión abierta a un servidor de túnel conocido. La primera vez copia las pruebas (ejecutables, configuraciones, procesos, conexiones y los `.jar` de la raíz, `plugins/` y `mods/` del servidor, que es por donde entra el lanzador, con un listado de esas carpetas y sus sha256) a una carpeta que la cuenta de solo lectura puede leer, y publica `contenedor_tunel`. Las carpetas del servidor se recorren sin seguir enlaces simbólicos, para que un enlace a un fichero del host no acabe en las pruebas. En la máquina del panel, `tuneles-accion` lo recoge de Prometheus cada 15 segundos y busca el servidor en la BD del panel con una consulta configurable; si la consulta dice que se puede cortar sin preguntar, lanza una orden también configurable (que puede encargarse también de la cuenta del dueño), y si no, no toca nada. Entre que arranca el túnel y la suspensión pasa alrededor de un minuto como mucho. En los dos casos manda un MD con el dueño, lo encontrado y dónde están las pruebas. Si el túnel sigue vivo a los 15 minutos salta además una alerta.

Dashboards: el servidor, todos los servicios, la operación (disponibilidad y backups), los servidores de juego y los nodos de fuera (con reinicios y parches pendientes).

Alertmanager solo avisa de lo que no cubre lo anterior: que la app falle lo bastante como para comerse su margen de error del mes (SLO del 99,5 %), disco o memoria a punto de acabarse en cualquier máquina, una copia local fallida o atrasada, un certificado a punto de caducar y que la propia monitorización deje de ver algo. Las reglas tienen tests con `promtool` en el CI.

## Qué ha cambiado

Lo primero que pregunto ante un aviso es «¿qué ha cambiado?». `cambios-recoger` lo apunta cada dos minutos desde varias fuentes: paquetes (el historial de apt, distinguiendo automáticas, a mano y root), reinicios (el `boot_id`), pasadas de Ansible (cada módulo deja una línea en el journal; se agrupan por pasada y se descarta la deriva nocturna en `--check`), despliegues (`deploy-repo` lo deja en el journal al terminar bien) y commits de la configuración en git. Cada cambio va a Grafana como anotación con la etiqueta `cambio` (todos los dashboards la enseñan) y a un fichero que lee `alert-dm`: cada aviso por DM lleva los cambios de las dos horas anteriores.

## Qué me avisa y qué no

Solo lo que importa: servidor caído, backup fallido, alguien que inicia sesión, algo que caduca. Probé a avisar de anomalías en los logs y era ruido, así que el bot las aprende en silencio y me las cuenta solo si le pregunto. Los reinicios pendientes de los nodos tampoco avisan: se ven en el dashboard y reinicio cuando no corta partidas.
