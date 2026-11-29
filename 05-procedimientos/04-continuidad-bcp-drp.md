# Plan de continuidad del negocio (BCP) y de recuperación ante desastres (DRP)

> Documento generado a partir del informe final del proyecto. Las referencias a secciones, figuras, tablas y salidas de consola corresponden a la numeración del informe (`01-informe/`). Las claves aparecen como marcadores, por ejemplo `<psk-GTD>`.

## 3.16 Plan de continuidad del negocio (BCP)

El Capítulo 20-9 de la Recopilación Actualizada de Normas exige a los bancos gestionar la continuidad del negocio con una metodología formal de análisis de impacto (BIA), estrategias aprobadas por el Directorio, planes de contingencia y de recuperación ante desastres para los procesos críticos, un sitio de contingencia que no quede expuesto a los mismos riesgos que el principal y pruebas al menos anuales (CMF, s.f.-c). Este plan cubre la parte que corresponde a la red: la conectividad y la seguridad de la que dependen los procesos críticos. Su estructura sigue además la norma ISO 22301 (ISO, 2019) y la guía de planificación de contingencias de NIST (Swanson et al., 2010).

### 3.16.1 Análisis de impacto en el negocio (BIA)

Los tiempos se proponen para aprobación del Directorio, como exige la norma. El RTO es el tiempo máximo para recuperar el servicio, el RPO la pérdida máxima de datos aceptada y el MTPD el período máximo tolerable de interrupción antes de un daño grave para el banco.

| Proceso crítico | Dependencia de la red | Impacto de la interrupción | MTPD | RTO | RPO | Prioridad |
|---|---|---|---|---|---|---|
| Atención en caja | Z-CRITICA de cada sitio hacia SRV-APP | Clientes sin atención; pérdida de transacciones y de reputación | 1 h | 15 min | 0 (en línea) | 1 |
| Cajeros automáticos | LAN-ATM hacia la aplicación de cajeros | Clientes sin efectivo; reclamos y exposición mediática | 2 h | 30 min | 0 (en línea) | 1 |
| Canales digitales | DMZ-WEB e Internet del datacenter | Clientes sin banca en línea; alto impacto reputacional | 2 h | 30 min | 15 min | 1 |
| Cierre diario y procesos por lotes | Red del datacenter y replicación | Atraso contable y regulatorio | 8 h | 4 h | 15 min | 2 |
| Telefonía y contact center | LAN-VOZ hacia SRV-PBX | Clientes sin canal telefónico | 4 h | 1 h | No aplica | 2 |
| Correo y productividad | Z-OFICINA hacia Internet y SRV-INFRA | Menor productividad interna | 24 h | 4 h | 1 h | 3 |
| Trabajo remoto | Acceso de confianza cero en el datacenter | Personal remoto sin acceso | 24 h | 8 h | No aplica | 3 |

*Análisis de impacto en el negocio de los procesos que dependen de la red.*

### 3.16.2 Escenarios y estrategias de continuidad

La norma exige considerar como mínimo la falla de sistemas, los ciberataques, la ausencia de personal crítico, la inaccesibilidad a las instalaciones y la falta de servicios de terceros. La tabla los traduce al ámbito de la red.

| Escenario | Efecto en la red | Estrategia | Recuperación esperada |
|---|---|---|---|
| Falla de un transporte | Un túnel fuera de SLA o caído | SD-WAN traslada las sesiones a los otros transportes | ≈ 3 segundos, automática |
| Falla de un operador completo | Todos los accesos de un operador caídos | Segundo operador en todos los sitios; bloque propio anunciado por ambos | Segundos, automática |
| Falla de un firewall o de un switch | Pérdida de un miembro del clúster o de un agregado | Clúster activo-pasivo con session pickup y monitoreo de LACP | Segundos, automática |
| Pérdida del datacenter principal | Hub, salida a Internet y servidores no disponibles | DRP: hub secundario en el datacenter de contingencia (sección 3.17) | RTO de 15 a 30 minutos para la conectividad |
| Ciberataque (ransomware o intrusión) | Propagación lateral o tráfico de comando y control | Segmentación que contiene el incidente, aislamiento de zonas, IPS y filtro DNS; restauración desde respaldos | Contención en minutos; restauración según DRP |
| Denegación de servicio desde Internet | Saturación de los accesos del datacenter | Servicio de mitigación del operador y anuncio del bloque propio por dos operadores | Según contrato con el operador |
| Ausencia de personal crítico | Cambios o diagnóstico sin especialista disponible | Procedimientos documentados, roles de respaldo y plantillas en FortiManager | Inmediata con el personal de respaldo |
| Inaccesibilidad a la casa matriz | Edificio no disponible | Las sucursales no dependen de la casa matriz; trabajo remoto por acceso de confianza cero | Inmediata para sucursales |
| Falla de un proveedor | Operador o fabricante sin respuesta | Contratos con SLA, soporte 24×7, repuestos en sitio y dos operadores | Según contrato |

*Escenarios mínimos de continuidad y estrategia de la red.*

### 3.16.3 Organización y roles

| Rol | Responsabilidad |
|---|---|
| Comité de crisis (gerencia general, riesgo operacional, TI y comunicaciones) | Declara la contingencia o el desastre, aprueba decisiones de alto impacto y autoriza las comunicaciones externas |
| Coordinador de continuidad | Activa el plan, coordina a los equipos, mantiene la bitácora de la contingencia y prepara los reportes regulatorios |
| Equipo de redes | Diagnostica, ejecuta los procedimientos de conmutación y recuperación de la red y verifica los SLA |
| Equipo de seguridad | Analiza los eventos, contiene incidentes, conserva la evidencia y apoya el reporte a la CMF y al CSIRT Nacional |
| Comunicaciones | Informa a clientes, sucursales y colaboradores según el plan de comunicaciones |
| Operadores y fabricante | Atienden fallas de transporte y de equipos según sus contratos |

*Organización para la gestión de la continuidad.*

### 3.16.4 Activación y escalamiento

| Nivel | Situación | Activación |
|---|---|---|
| 1. Incidente local | Un sitio degradado; la redundancia automática mantiene el servicio | Equipo de redes; registro y seguimiento normal |
| 2. Contingencia | Varios sitios o un operador afectados; servicio crítico en riesgo | Coordinador de continuidad; evaluación de reporte a la CMF dentro de 30 minutos |
| 3. Crisis o desastre | Pérdida del datacenter principal o ciberataque de gran alcance | Comité de crisis; activación del DRP y reporte a la CMF y al CSIRT Nacional |

*Niveles de activación del plan.*

### 3.16.5 Pruebas y mantenimiento del plan

| Prueba | Alcance | Frecuencia |
|---|---|---|
| Ejercicio de escritorio | Recorrido de los escenarios con el comité de crisis y los equipos | Semestral |
| Conmutación de transportes | Corte controlado de cada transporte en un sitio piloto y en el datacenter | Semestral |
| Conmutación de clústeres | Cambio forzado del firewall activo en casa matriz y datacenter | Semestral |
| Simulación de pérdida del datacenter principal | Operación desde el datacenter de contingencia para procesos en línea y por lotes | Anual (mínimo exigido por la norma) |
| Revisión del plan | Actualización de contactos, procedimientos y tiempos | Anual y después de cada cambio relevante o prueba |

*Calendario de pruebas del plan de continuidad.*

Cada prueba genera un informe con los tiempos medidos, las desviaciones respecto del RTO y del RPO y un plan de corrección, que se presenta al comité de riesgo operacional.

## 3.17 Plan de recuperación ante desastres (DRP)

El DRP describe cómo se recuperan los servicios de red y de seguridad cuando se pierde el datacenter principal, y cómo se vuelve a la operación normal. Se apoya en el datacenter de contingencia, que la norma exige ubicar de forma que no quede expuesto a los mismos riesgos que el sitio principal y que, idealmente, opere en modo activo-activo (CMF, s.f.-c).

### 3.17.1 Objetivos de recuperación

| Componente | RTO | RPO | Mecanismo |
|---|---|---|---|
| Conectividad de los sitios con el datacenter de contingencia | 15 min | No aplica | Túneles y sesiones BGP preestablecidos hacia el hub secundario |
| Salida a Internet y canales digitales | 30 min | No aplica | Bloque propio anunciado desde el datacenter de contingencia |
| Políticas y perfiles de seguridad | 15 min | 24 h | Misma plantilla aplicada desde FortiManager |
| Registro de eventos | 1 h | 15 min | FortiAnalyzer secundario con reenvío de registros |
| Configuración de los equipos de red | 4 h | 24 h | Respaldo diario y revisiones en FortiManager |

*Objetivos de recuperación de los servicios de red.*

### 3.17.2 Arquitectura del sitio de contingencia

- **Túneles permanentes hacia ambos hubs.** Cada sitio construye sus túneles también hacia el hub secundario, de modo que la conmutación no depende de levantar túneles en el momento del desastre.
- **Preferencia BGP.** Los sitios asignan mayor preferencia local a las rutas aprendidas del hub principal; las del secundario quedan instaladas como respaldo y toman el control en cuanto desaparecen las primeras.
- **Bloque propio desde ambos datacenters.** El datacenter de contingencia también anuncia 203.0.113.0/24, con el camino alargado (AS-path prepend) para que Internet prefiera el sitio principal mientras esté disponible.
- **Enlace entre datacenters.** Un enlace dedicado o la propia MPLS transporta la replicación de datos y el reenvío de registros entre ambos sitios.
- **Disponibilidad de la infraestructura.** La norma fija para la infraestructura de los sitios de procesamiento una disponibilidad de al menos 99,98 %, equivalente a unas 1,6 horas de indisponibilidad al año.

### 3.17.3 Procedimiento de recuperación

1. **Declaración.** El comité de crisis declara el desastre con la información del equipo de redes y de los responsables de las aplicaciones.
2. **Verificación de la conmutación de red.** El equipo de redes confirma que los sitios usan el hub secundario: túneles activos, sesiones BGP establecidas y rutas instaladas.
3. **Activación de servicios.** Los equipos de aplicaciones activan las réplicas en el datacenter de contingencia según sus propios planes.
4. **Internet y canales digitales.** Se verifica que el bloque propio se anuncia desde el sitio de contingencia, se retira el prepend si el sitio principal no responde y se habilitan las publicaciones de la DMZ.
5. **Seguridad y registro.** Se confirma que las políticas, los perfiles y el envío de registros operan en el sitio de contingencia.
6. **Comunicaciones y reportes.** El coordinador informa a la CMF y, si corresponde, al CSIRT Nacional, y activa el plan de comunicaciones.
7. **Monitoreo reforzado.** Se monitorean los SLA, la carga del hub secundario y los eventos de seguridad hasta el retorno a la normalidad.

### 3.17.4 Retorno a la normalidad

1. Restablecer y validar la infraestructura del datacenter principal sin tráfico productivo.
2. Resincronizar datos y configuraciones desde el sitio de contingencia.
3. Restituir la preferencia del hub principal en una ventana aprobada por el comité de cambios, de forma gradual por grupos de sitios.
4. Volver a anunciar el bloque propio con su preferencia normal y verificar los canales digitales.
5. Documentar la contingencia, los tiempos reales y las lecciones aprendidas, y actualizar el plan.

### 3.17.5 Respaldo y restauración de configuraciones

Las configuraciones de todos los equipos de red se respaldan a diario y se conservan fuera del sitio, con prueba de restauración trimestral. En la maqueta, la restauración se practicó después de cada incidente a partir de los respaldos versionados del 23 y del 29 de noviembre de 2026; el Anexo B contiene la configuración completa necesaria para reconstruir cada equipo.
