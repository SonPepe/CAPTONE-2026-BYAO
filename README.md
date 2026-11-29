# Migración de una red MPLS a una arquitectura SD-WAN segura y segmentada

**Caso Banco YAO** · Proyecto Capstone PTY4624, sección 002V · Ingeniería en Conectividad y Redes · Duoc UC, Sede Plaza Norte · Noviembre de 2026

<img src="recursos/qr-repositorio.png" alt="Código QR de este repositorio" width="140" align="right">

Banco YAO opera 150 sucursales, una casa matriz en Santiago y un datacenter principal en Alicanto sobre una red MPLS de un solo operador, con rutas estáticas, conmutación manual y segmentación débil. Este proyecto diseña la migración a una arquitectura SD-WAN **hub-and-spoke centralizada en el datacenter**, con tres transportes (MPLS de GTD, Internet de GTD e Internet de Claro), túneles IPsec con iBGP, reglas SD-WAN por zona según SLA medido, salida a Internet centralizada e inspeccionada, segmentación por zonas, alta disponibilidad en cada capa y endurecimiento del acceso administrativo, alineado con la normativa de la CMF, la Ley 21.663 y PCI DSS.

La solución se validó en una maqueta EVE-NG de dieciséis equipos de red que reproduce la casa matriz, el datacenter y las redes de transporte de los dos operadores.

Este repositorio reúne todo el proyecto. El código QR de la portada del informe apunta aquí.

## Contenido

| Carpeta | Contenido |
|---|---|
| [01-informe](01-informe) | Informe final en Word y PDF |
| [02-presentacion](02-presentacion) | Presentación de la defensa |
| [03-diagramas](03-diagramas) | Arquitectura de producción, underlay, overlay, segmentación, carta Gantt y flujo económico |
| [04-configuraciones](04-configuraciones) | Configuración completa de los catorce equipos respaldados, lista para copiar y pegar |
| [05-procedimientos](05-procedimientos) | Guía de implementación, diagnóstico, protocolo de pruebas, BCP y DRP, gestión del proyecto y scripts |
| [06-laboratorio](06-laboratorio) | Topología EVE-NG, nodos e imágenes, exportación del laboratorio e instrucciones para reproducirlo |
| [07-evidencias](07-evidencias) | Capturas de la maqueta citadas en el informe |

## La solución en breve

![Arquitectura objetivo](03-diagramas/d1_arquitectura.png)

- **Hub-and-spoke centralizado**, sin ADVPN: todo el tráfico de los sitios pasa por el hub del datacenter, donde se inspecciona.
- **Un túnel IPsec por transporte** y una sesión iBGP sobre cada túnel; el hub acepta a los sitios por rango de vecinos y les entrega la ruta por defecto y los segmentos del datacenter.
- **Reglas SD-WAN por zona**: la zona crítica (cajas y cajeros) prefiere la MPLS mientras cumpla el SLA; la zona de oficina reparte la carga entre los transportes de Internet. El cambio de túnel ocurre en torno a 3 segundos.
- **Bloque propio 203.0.113.0/24** anunciado por eBGP a GTD y a Claro, con filtros en ambos sentidos.
- **Segmentación**: el firewall es la puerta de enlace de cada VLAN y las políticas se escriben por zona y por servicio.
- **Alta disponibilidad**: clústeres FortiGate activo-pasivo, LACP y Rapid-PVST en la LAN.
- **Gestión del proyecto**: metodología TOGAF ADM para la arquitectura y guía PMBOK, 8.ª edición, con enfoque híbrido para la gestión.

## Laboratorio

![Topología de la maqueta](06-laboratorio/topologia-eve-ng.png)

La carpeta [06-laboratorio](06-laboratorio) explica cómo reproducir la maqueta: imágenes de los nodos, importación del laboratorio en EVE-NG, orden de encendido y verificación.

| Equipo | Sitio | Plataforma | Líneas |
|---|---|---|---|
| [FTG-BANK-01](04-configuraciones/casa-matriz/FTG-BANK-01.conf) | Casa matriz | FortiGate VM64-KVM | 4.742 |
| [CORE-AGG-01](04-configuraciones/casa-matriz/CORE-AGG-01.txt) | Casa matriz | Cisco IOSvL2 15.2 | 235 |
| [CORE-AGG-02](04-configuraciones/casa-matriz/CORE-AGG-02.txt) | Casa matriz | Cisco IOSvL2 15.2 | 226 |
| [FTG-DC-01](04-configuraciones/datacenter/FTG-DC-01.conf) | Datacenter | FortiGate VM64-KVM | 6.764 |
| [TIS-CORE-01](04-configuraciones/datacenter/TIS-CORE-01.txt) | Datacenter | Cisco IOSvL2 15.2 | 244 |
| [TIS-CORE-02](04-configuraciones/datacenter/TIS-CORE-02.txt) | Datacenter | Cisco IOSvL2 15.2 | 237 |
| [GTD](04-configuraciones/operador-gtd/GTD.txt) | Operador GTD | Cisco IOSv 15.9 | 423 |
| [MPLS-GTD-B](04-configuraciones/operador-gtd/MPLS-GTD-B.txt) | Operador GTD | Cisco IOSv 15.9 | 271 |
| [MPLS-GTD](04-configuraciones/operador-gtd/MPLS-GTD.txt) | Operador GTD | Cisco IOSv 15.9 | 285 |
| [INET-GTD-B](04-configuraciones/operador-gtd/INET-GTD-B.txt) | Operador GTD | Cisco IOSv 15.9 | 258 |
| [INET-GTD](04-configuraciones/operador-gtd/INET-GTD.txt) | Operador GTD | Cisco IOSv 15.9 | 273 |
| [CLARO](04-configuraciones/operador-claro/CLARO.txt) | Operador Claro | Cisco IOSv 15.9 | 282 |
| [INET-CLARO-B](04-configuraciones/operador-claro/INET-CLARO-B.txt) | Operador Claro | Cisco IOSv 15.9 | 258 |
| [INET-CLARO](04-configuraciones/operador-claro/INET-CLARO.txt) | Operador Claro | Cisco IOSv 15.9 | 273 |

## Equipo

| Integrante | Frente de trabajo |
|---|---|
| José Daniel Rodríguez Smith | Arquitectura WAN, underlay de operadores, overlay y enrutamiento |
| Vasco Osorio | Segmentación, políticas de seguridad y endurecimiento |
| Francisco Moya | Laboratorio, alta disponibilidad, evidencias y documentación |

**Docente:** Claudio Alberto Hormazabal Ocampo

## Avisos

- Proyecto académico. Banco YAO es un caso de estudio; el direccionamiento público usa los rangos de documentación de la RFC 5737.
- Las claves que aparecen en las configuraciones son exclusivas del laboratorio y no se usan en ningún otro sistema.
- Las imágenes de los nodos (FortiGate, Cisco IOSv e IOSvL2) no se incluyen porque su licencia no permite redistribuirlas; [06-laboratorio](06-laboratorio/imagenes-nodos) indica cómo obtenerlas.
