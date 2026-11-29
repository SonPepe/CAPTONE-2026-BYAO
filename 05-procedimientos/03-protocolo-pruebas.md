# Protocolo de pruebas y bitácora del laboratorio

> Documento generado a partir del informe final del proyecto. Las referencias a secciones, figuras, tablas y salidas de consola corresponden a la numeración del informe (`01-informe/`). Las claves aparecen como marcadores, por ejemplo `<psk-GTD>`.

### 3.22.2 Bitácora del laboratorio

La maqueta se construyó por etapas. La tabla resume los hitos, que explican varias de las decisiones del diseño final.

| Etapa | Período | Hitos |
|---|---|---|
| Construcción inicial | Octubre de 2026 | EVE-NG sobre VMware; casa matriz, datacenter y red de transporte de GTD y Claro; switches Aruba reemplazados por IOSvL2; dos sucursales de prueba (B01 detrás de doble NAT y B02 con Claro en modo bridge). |
| Integración SD-WAN | Octubre de 2026 | Túneles dial-up, BGP del overlay y navegación real a Internet desde la casa matriz a través del datacenter. Se resolvieron la MAC virtual duplicada del HA, la ruta por defecto por DHCP y el bucle de NTP. |
| Simplificación del diseño | Noviembre de 2026 | Retiro de las sucursales para liberar recursos y decisión de diseño hub-and-spoke centralizado, sin ADVPN. |
| Segmentación y políticas | Noviembre de 2026 | VLAN de la casa matriz y del datacenter, zonas, servicios personalizados, políticas y perfiles de seguridad. |
| Endurecimiento del acceso | Noviembre de 2026 | Usuarios por rol, SSH, ACL de gestión, banners con códigos de servicio y aviso legal en los catorce equipos. |
| Incidentes del núcleo de GTD | Noviembre de 2026 | Recuperación de la adyacencia IS-IS con MD5 y corrección de una configuración aplicada en el router equivocado. |
| Respaldos y ajustes finales | 23 y 29 de noviembre de 2026 | Respaldos completos; DHCP en LAN-USUARIOS, port9 deshabilitado, anuncio BGP de los segmentos del datacenter y auto-descubrimiento ADVPN deshabilitado en ambos FortiGate. |

*Bitácora de construcción de la maqueta.*

### 3.22.4 Protocolo detallado de pruebas

Para cada prueba se registra su objetivo, el procedimiento, los comandos usados, el resultado esperado y el obtenido. Este protocolo permite repetir las pruebas en producción durante el piloto y en cada ola.

#### P1. Túneles y sesiones BGP

| Campo | Detalle |
|---|---|
| Objetivo | Verificar que la casa matriz establece un túnel y una sesión iBGP por transporte. |
| Procedimiento | Revisar los túneles en ambos extremos y las sesiones BGP; revisar la tabla de rutas. |
| Comandos | get vpn ipsec tunnel summary; get router info bgp summary; get router info routing-table bgp |
| Resultado esperado | Tres túneles activos, tres sesiones establecidas y rutas por tres caminos. |
| Resultado obtenido | Cumplido: túneles activos y rutas ECMP en ambos extremos. |
| Evidencia | Figuras 6 y 10; Salida de consola 1 |

#### P2. Aislamiento underlay / overlay

| Campo | Detalle |
|---|---|
| Objetivo | Comprobar que los extremos de túnel no se aprenden por el overlay. |
| Procedimiento | Revisar las rutas hacia 203.0.113.1 y 172.16.20.0/29 en la casa matriz. |
| Comandos | get router info routing-table details |
| Resultado esperado | Solo rutas estáticas de underlay hacia los extremos de túnel. |
| Resultado obtenido | Cumplido: /32 estáticas por GTD y Claro y /29 por la MPLS. |
| Evidencia | Salida de consola 1 |

#### P3. Medición de SLA

| Campo | Detalle |
|---|---|
| Objetivo | Verificar la medición continua por túnel. |
| Procedimiento | Revisar el health-check en la interfaz gráfica y en la CLI. |
| Comandos | diagnose sys virtual-wan-link health-check |
| Resultado esperado | Latencia, jitter y pérdida por miembro, actualizados cada segundo. |
| Resultado obtenido | Cumplido: 0 % de pérdida y 8 a 11 ms. |
| Evidencia | Figura 8 |

#### P4. Caída de un transporte

| Campo | Detalle |
|---|---|
| Objetivo | Comprobar la continuidad ante la pérdida de un túnel. |
| Procedimiento | Cortar el transporte y mantener un ping continuo desde la LAN. |
| Comandos | diagnose sys virtual-wan-link health-check; ping continuo |
| Resultado esperado | El tráfico continúa por los otros túneles en segundos. |
| Resultado obtenido | Cumplido durante la falla de IS-IS: el servicio siguió por GTD y Claro. |
| Evidencia | Figura 28 |

#### P5. Degradación sin caída

| Campo | Detalle |
|---|---|
| Objetivo | Comprobar el traslado de sesiones cuando un túnel excede el SLA. |
| Procedimiento | Introducir latencia o pérdida en un enlace emulado. |
| Comandos | diagnose sys virtual-wan-link service |
| Resultado esperado | La regla deja de usar el miembro fuera de SLA. |
| Resultado obtenido | Parcial: umbrales configurados; falta instrumentar la degradación. |
| Evidencia | Configuración del health-check |

#### P6. Alta disponibilidad

| Campo | Detalle |
|---|---|
| Objetivo | Verificar el clúster y su conmutación. |
| Procedimiento | Revisar el estado y forzar el cambio de rol. |
| Comandos | get system ha status; execute ha failover set 1 |
| Resultado esperado | Clúster sincronizado; el secundario asume sin cortar sesiones. |
| Resultado obtenido | Parcial: clústeres sincronizados; conmutación en la demostración. |
| Evidencia | Figura 23 |

#### P7. Matriz de flujos

| Campo | Detalle |
|---|---|
| Objetivo | Comprobar que solo los flujos definidos están permitidos. |
| Procedimiento | Intentar accesos permitidos y no permitidos entre segmentos. |
| Comandos | diagnose debug flow; registro de tráfico |
| Resultado esperado | Los flujos no definidos se deniegan y se registran. |
| Resultado obtenido | Aprobada en configuración. |
| Evidencia | Tablas de políticas |

#### P8. Salida a Internet centralizada

| Campo | Detalle |
|---|---|
| Objetivo | Comprobar que la navegación sale por el datacenter. |
| Procedimiento | Navegar y trazar la ruta desde la casa matriz. |
| Comandos | traceroute; diagnose sniffer packet |
| Resultado esperado | El tráfico pasa por un túnel y sale por el datacenter. |
| Resultado obtenido | Cumplido: navegación real a 8.8.8.8 por el túnel, el datacenter y GTD. |
| Evidencia | Salida de consola 2 |

#### P9. Perfiles de seguridad

| Campo | Detalle |
|---|---|
| Objetivo | Verificar la aplicación de los perfiles. |
| Procedimiento | Revisar las políticas y los registros de seguridad. |
| Comandos | Registros de AV, IPS, web y DNS |
| Resultado esperado | Perfiles aplicados y eventos registrados. |
| Resultado obtenido | Parcial: sin FortiGuard las categorías web no se resuelven. |
| Evidencia | Figuras de perfiles |

#### P10. Endurecimiento del acceso

| Campo | Detalle |
|---|---|
| Objetivo | Verificar el estándar en todos los equipos. |
| Procedimiento | Intentar Telnet, SSH desde redes no autorizadas y cambios con el usuario soporte. |
| Comandos | show users; show access-lists; show login |
| Resultado esperado | Solo SSH desde redes de gestión; soporte sin configuración. |
| Resultado obtenido | Cumplido en switches, routers y firewalls. |
| Evidencia | Banners y configuraciones del Anexo B |

#### P11. Respaldo y recuperación

| Campo | Detalle |
|---|---|
| Objetivo | Verificar que las configuraciones son completas y restaurables. |
| Procedimiento | Respaldar y restaurar tras los incidentes. |
| Comandos | show running-config; respaldo completo de FortiGate |
| Resultado esperado | Configuraciones completas y versionadas. |
| Resultado obtenido | Cumplido: respaldos del 23 y 29 de noviembre. |
| Evidencia | Anexo B |

#### P12. DHCP de LAN-USUARIOS

| Campo | Detalle |
|---|---|
| Objetivo | Verificar la entrega de direcciones y el tráfico del cliente. |
| Procedimiento | Conectar la estación y generar tráfico hacia Internet. |
| Comandos | execute dhcp lease-list; diagnose sniffer packet |
| Resultado esperado | Dirección desde .10, gateway .1 y DNS de Google. |
| Resultado obtenido | Cumplido: 10.200.51.10 con retorno por el mismo túnel. |
| Evidencia | Salida de consola 2 |

#### P13. Acceso remoto y pérdida del datacenter

| Campo | Detalle |
|---|---|
| Objetivo | Validar el diseño de confianza cero y de contingencia. |
| Procedimiento | No se ejecuta en la maqueta. |
| Comandos | — |
| Resultado esperado | Acceso por aplicación con MFA; continuidad con hub secundario. |
| Resultado obtenido | Fuera de alcance: documentado como diseño. |
| Evidencia | Secciones 3.18 y 3.17 |

## 3.23 Matriz de trazabilidad de requerimientos

La matriz relaciona cada requerimiento derivado del diagnóstico (Tabla 8) con la decisión de diseño que lo atiende, su implementación en la maqueta y la prueba que lo verifica. Permite comprobar que ningún requerimiento quedó sin respuesta y que cada decisión tiene un origen en una brecha real.

| ID | Requerimiento | Diseño | Implementación en la maqueta | Prueba | Estado |
|---|---|---|---|---|---|
| R1 | Transporte multi-operador con diversidad física | 3.8, 3.6 | MPLS de GTD, Internet de GTD e Internet de Claro en casa matriz y datacenter | P1, P4 | Cumplido |
| R2 | Selección automática de camino por SLA y enrutamiento dinámico | 3.9 | Health-check SLA_HUB_DC, reglas por zona e iBGP sobre cada túnel | P3, P4, P5 | Cumplido; P5 parcial |
| R3 | Zonas y políticas por servicio en el datacenter | 3.10.3, 3.11.4 | Z-DC-PROD, Z-DC-DATOS, DMZ y políticas SITIOS-A-DC y APP-A-BBDD | P7 | Cumplido |
| R4 | Firewall como puerta de enlace de cada segmento | 3.10, 3.12 | Subinterfaces VLAN en los FortiGate para todos los segmentos | P7 | Cumplido |
| R5 | Salida a Internet centralizada con inspección | 3.11.6 | Política SITIOS-A-INTERNET con perfiles y SD-WAN de salida | P8, P9 | Cumplido; P9 parcial |
| R6 | Registro de tráfico, SLA medido y registro centralizado | 3.19 | Registro en todas las políticas y medición por segundo; FortiAnalyzer como diseño | P3 | Parcial: sin FortiAnalyzer en la maqueta |
| R7 | Estándar de acceso administrativo | 3.13 | Usuarios por rol, SSH v2, ACL de gestión y banners en los catorce equipos | P10 | Cumplido |
| R8 | Acceso remoto por aplicación con MFA | 3.18 | Documentado como diseño | P13 | Fuera de alcance de la maqueta |
| R9 | Menor costo y alta rápida de sucursales | 3.27, 3.7.7 | Plantilla validada en la casa matriz; vecinos BGP por rango en el hub | P1 | Cumplido en diseño |

*Trazabilidad entre requerimientos, diseño, implementación y pruebas.*
