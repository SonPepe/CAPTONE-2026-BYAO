# Procedimientos de operación y diagnóstico

> Documento generado a partir del informe final del proyecto. Las referencias a secciones, figuras, tablas y salidas de consola corresponden a la numeración del informe (`01-informe/`). Las claves aparecen como marcadores, por ejemplo `<psk-GTD>`.

## 3.21 Procedimientos de operación y diagnóstico

Esta sección reúne los procedimientos de diagnóstico para las fallas más probables de la solución. Cada procedimiento parte del síntoma que ve el equipo de operaciones, ordena las comprobaciones de la más simple a la más profunda e indica qué buscar en cada salida. Los comandos corresponden a FortiOS 6.2 y a Cisco IOS 15; las depuraciones se desactivan al terminar con `diagnose debug disable` y `diagnose debug reset` en FortiGate y con `undebug all` en Cisco.

### 3.21.1 Un túnel IPsec no se establece

**Síntoma.** El monitor IPsec muestra el túnel caído y el miembro SD-WAN asociado aparece muerto.

| Paso | Comando | Qué revisar |
|---|---|---|
| 1 | get vpn ipsec tunnel summary | Qué túneles están caídos y si hay tráfico en los que están activos. |
| 2 | execute ping-options source <IP de la WAN> y execute ping 203.0.113.1 | Que la loopback pública del hub sea alcanzable por el underlay del transporte. |
| 3 | get router info routing-table details 203.0.113.1 | Que la ruta estática /32 salga por la interfaz WAN correcta. |
| 4 | diagnose vpn ike log-filter dst-addr4 203.0.113.1 | Limitar la depuración al hub. |
| 5 | diagnose debug application ike -1 y diagnose debug enable | Mensajes de fase 1: propuesta no aceptada, peer ID sin coincidencia o clave incorrecta. |
| 6 | diagnose vpn ike gateway list (en el hub) | Si la instancia dial-up existe y con qué peer ID llegó. |

**Causas frecuentes y corrección.** propuestas distintas entre extremos; `localid` del spoke distinto del `peerid` del hub; clave compartida errónea; ruta del underlay por la interfaz equivocada; política LOCAL-LOOPBACKS sin IKE o ESP en el hub.

### 3.21.2 La sesión BGP del overlay no se establece o no llegan rutas

**Síntoma.** El túnel está activo, pero el spoke no tiene la ruta por defecto ni los segmentos del datacenter por ese túnel.

| Paso | Comando | Qué revisar |
|---|---|---|
| 1 | get router info bgp summary | Estado de cada vecino: Established con prefijos recibidos, o Active / Connect. |
| 2 | execute ping 10.200.255.1 (o .65 / .129) | Alcance a la IP del hub dentro del túnel. |
| 3 | get router info bgp neighbors 10.200.255.1 | Motivo del último cierre, temporizadores y capacidades negociadas. |
| 4 | get router info bgp neighbors 10.200.255.2 advertised-routes (en el hub) | Qué rutas entrega el hub después de RM-OVERLAY-OUT. |
| 5 | get router info routing-table bgp | Que las rutas aprendidas estén instaladas por los tres túneles. |
| 6 | execute router clear bgp ip 10.200.255.1 soft in | Volver a solicitar las rutas sin cortar la sesión. |

**Causas frecuentes y corrección.** IP del túnel del spoke fuera del rango del `neighbor-range`; AS distinto; mapa de rutas que niega más de lo previsto; red no anunciada porque falta en `config network` o no existe en la tabla de rutas del hub.

### 3.21.3 Un miembro SD-WAN aparece fuera de SLA

**Síntoma.** El tablero de SLA muestra latencia, jitter o pérdida sobre el umbral en uno de los túneles.

| Paso | Comando | Qué revisar |
|---|---|---|
| 1 | diagnose sys virtual-wan-link health-check SLA_HUB_DC | Valores medidos por miembro y si está vivo. |
| 2 | diagnose sys virtual-wan-link service | Qué miembro seleccionó cada regla en ese momento. |
| 3 | execute ping-options source <IP del túnel> y execute ping 10.200.255.254 | Confirmar la medición de forma manual hacia LB-HEALTH. |
| 4 | diagnose netlink interface list <interfaz WAN> | Errores y descartes en la interfaz física del transporte. |
| 5 | Consulta al operador con el código de servicio | Incidentes abiertos en el circuito afectado. |

**Causas frecuentes y corrección.** degradación real del operador; saturación del acceso, que se corrige con calidad de servicio o mayor ancho de banda; umbrales demasiado estrictos para el transporte, que se revisan en la revisión mensual de SLA.

### 3.21.4 El tráfico de una zona sale por un túnel inesperado

**Síntoma.** Una aplicación de la zona crítica usa un transporte de Internet aunque la MPLS cumple el SLA.

| Paso | Comando | Qué revisar |
|---|---|---|
| 1 | diagnose firewall proute list | Las reglas SD-WAN instaladas, su orden y sus miembros. |
| 2 | diagnose sys virtual-wan-link service | El miembro elegido por cada regla. |
| 3 | diagnose debug flow filter addr <IP de origen> | Limitar el seguimiento al equipo afectado. |
| 4 | diagnose debug flow show function-name enable, diagnose debug flow trace start 10 y diagnose debug enable | La regla y la ruta que eligió la sesión. |
| 5 | diagnose sys session filter src <IP> y diagnose sys session list | Sesiones antiguas que conservan su camino original. |

**Causas frecuentes y corrección.** el origen no pertenece al grupo GRP-Z-CRITICA; una regla anterior más general captura el tráfico; la sesión se creó cuando la MPLS estaba fuera de SLA y se mantiene hasta expirar o limpiarse.

### 3.21.5 El clúster HA no sincroniza

**Síntoma.** `get system ha status` muestra los equipos fuera de sincronía o aparecen dos primarios.

| Paso | Comando | Qué revisar |
|---|---|---|
| 1 | get system ha status | Rol de cada equipo, prioridad, monitoreo de interfaces y estado de sincronización. |
| 2 | diagnose sys ha checksum cluster | Qué parte de la configuración difiere entre los dos equipos. |
| 3 | diagnose sys ha checksum recalculate | Recalcular las sumas después de corregir la diferencia. |
| 4 | execute ha manage 1 admin | Entrar al secundario para revisar su estado local. |
| 5 | Revisión física del heartbeat (port10) | Que el enlace de heartbeat esté activo y en el mismo segmento. |

**Causas frecuentes y corrección.** heartbeat caído, que provoca dos primarios; diferencias de firmware o licencia; el mismo ID de grupo en dos clústeres que comparten capa 2, que genera la misma MAC virtual, como ocurrió en el laboratorio antes de asignar los grupos 10 y 20.

### 3.21.6 Un agregado LACP opera con un solo miembro o una VLAN no pasa

**Síntoma.** Pérdida de redundancia en la LAN o un segmento sin conectividad con su puerta de enlace.

| Paso | Comando | Qué revisar |
|---|---|---|
| 1 | diagnose netlink aggregate name LACP-AGG (FortiGate) | Estado LACP de port1 y port2 y del agregado. |
| 2 | show etherchannel summary (switch) | Que Po10 y Po1 estén en uso (SU) con sus dos miembros (P). |
| 3 | show lacp neighbor | Que el vecino LACP sea el FortiGate o el otro switch esperado. |
| 4 | show interfaces trunk | Que la VLAN esté permitida y activa en Po10 y en Po1. |
| 5 | show spanning-tree vlan <VLAN> | Raíz y estado de los puertos para la VLAN afectada. |

**Causas frecuentes y corrección.** un miembro con velocidad o dúplex distinto; VLAN no agregada a `switchport trunk allowed vlan` en uno de los dos switches; puerto de usuario bloqueado por bpduguard al recibir una BPDU, que se rehabilita con `shutdown` y `no shutdown` tras retirar el equipo que la envió.

### 3.21.7 Se pierde una adyacencia IS-IS en la red del operador

**Síntoma.** Rutas de loopbacks faltantes, LDP caído y túneles MPLS sin underlay.

| Paso | Comando | Qué revisar |
|---|---|---|
| 1 | show isis neighbors | Qué adyacencia falta. |
| 2 | show clns interface <interfaz> | Tipo de red, nivel y estado de la autenticación. |
| 3 | show key chain | Que la clave de ISIS-CORE sea la misma en ambos extremos. |
| 4 | debug isis adj-packets | Hellos rechazados por autenticación. |
| 5 | show mpls ldp neighbor | Que LDP se recupere tras la adyacencia. |

**Causas frecuentes y corrección.** clave MD5 distinta o ausente en un extremo, la causa del incidente del laboratorio; interfaz sin `isis network point-to-point` en un extremo; configuración aplicada en el router equivocado, que se previene verificando el nombre del equipo antes de pegar un bloque.

### 3.21.8 Una sesión que debería permitirse es denegada

**Síntoma.** Un usuario reporta que no alcanza un servicio que la matriz de flujos autoriza.

| Paso | Comando | Qué revisar |
|---|---|---|
| 1 | diagnose debug flow filter addr <IP del servidor> | Limitar el seguimiento al destino. |
| 2 | diagnose debug flow trace start 10 y diagnose debug enable | Mensaje `Denied by forward policy check` y el identificador de la política que actuó. |
| 3 | show firewall policy <id> | Interfaces, objetos y servicios de la política esperada. |
| 4 | Registro de tráfico en FortiAnalyzer | Si la sesión llega y con qué política se registra. |

**Causas frecuentes y corrección.** el segmento no pertenece a la zona de la política; servicio sin el puerto que usa la aplicación; orden de las políticas; perfil IPS que bloquea una firma, visible en el registro de seguridad.

### 3.21.9 Un equipo no obtiene dirección por DHCP

**Síntoma.** La estación de LAN-USUARIOS queda con una dirección 169.254.x.x.

| Paso | Comando | Qué revisar |
|---|---|---|
| 1 | execute dhcp lease-list | Si el servidor entregó una dirección a la MAC del equipo. |
| 2 | diagnose debug application dhcps -1 y diagnose debug enable | Mensajes DISCOVER, OFFER, REQUEST y ACK. |
| 3 | show interfaces status y show mac address-table vlan 510 (switch) | Que el puerto esté activo en la VLAN 510 y la MAC se aprenda. |
| 4 | show spanning-tree interface <puerto> | Que el puerto no esté bloqueado por bpduguard. |

**Causas frecuentes y corrección.** puerto en otra VLAN; VLAN 510 no permitida en un troncal; rango agotado; servidor DHCP en otra interfaz.

### 3.21.10 No hay acceso SSH a un switch o router

**Síntoma.** El administrador no puede iniciar sesión por SSH.

| Paso | Comando | Qué revisar |
|---|---|---|
| 1 | show ip ssh (desde la consola) | Que SSH versión 2 esté habilitado. |
| 2 | show access-lists ACL-GESTION | Coincidencias en la línea deny: el origen no es una red de gestión. |
| 3 | show login y show login failures | Si el equipo está en modo de bloqueo por intentos fallidos. |
| 4 | show users | Sesiones vty ocupadas. |

**Causas frecuentes y corrección.** origen fuera de ACL-GESTION, como el tráfico de ADMIN-LAB traducido a la IP del túnel; bloqueo de 120 segundos tras cinco fallas; clave RSA no generada, que se crea con `crypto key generate rsa modulus 2048`.
