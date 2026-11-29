# Gestión del proyecto y gobierno de la implementación

> Documento generado a partir del informe final del proyecto. Las referencias a secciones, figuras, tablas y salidas de consola corresponden a la numeración del informe (`01-informe/`). Las claves aparecen como marcadores, por ejemplo `<psk-GTD>`.

## 3.26 Gestión del proyecto y gobierno de la implementación

Esta sección corresponde a la fase G del ciclo ADM y a los dominios de gobierno, interesados y recursos de la guía PMBOK (sección 3.4.1): define quién decide, quién ejecuta y cómo se controla la implementación en producción.

### 3.26.1 Matriz de responsabilidades (RACI)

| Actividad | Gerencia TI | Arquitecto de red | Seguridad | Operaciones | Integrador | Operadores |
|---|---|---|---|---|---|---|
| Aprobación del diseño y del presupuesto | A | R | C | C | I | I |
| Contratación de enlaces | A | C | I | C | I | R |
| Plantillas de FortiManager | I | A | C | C | R | I |
| Políticas y perfiles de seguridad | I | C | A | C | R | I |
| Migración de cada ola | I | A | C | R | R | C |
| Pruebas de aceptación por sitio | I | A | C | R | C | I |
| Pruebas de segmentación PCI DSS | I | C | A | C | R | I |
| Pruebas de BCP y DRP | A | R | R | R | C | C |

*Matriz RACI (R: responsable, A: aprueba, C: consultado, I: informado).*

### 3.26.2 Gestión de cambios

- Todo cambio en producción se presenta al comité de cambios (CAB) con su descripción, su impacto, el plan de pruebas y el procedimiento de reversa.
- Las ventanas de cambio se programan fuera del horario de atención y nunca durante el cierre diario, el cierre de mes ni los días de pago masivo.
- Cada cambio se aplica desde FortiManager o con un script por equipo que comienza verificando el nombre del equipo, lección aprendida en el laboratorio.
- Antes de cada cambio se toma un respaldo y, después, se ejecuta la lista de verificación del sitio.

### 3.26.3 Hitos y entregables

| Mes | Hito | Entregable |
|---|---|---|
| M3 | Diseño de detalle aprobado | Plantillas, plan de direccionamiento y órdenes de compra |
| M8 | Hub y casa matriz en SD-WAN | Datacenter, enlaces de dos operadores y casa matriz migrada |
| M9 | Piloto aprobado | Dos sucursales estables durante cuatro semanas |
| M12, M16 y M20 | Cierre de las olas 1, 2 y 3 | Sucursales migradas y aceptadas |
| M22 | Retiro de MPLS | MPLS solo entre casa matriz y datacenter |
| M24 | Cierre del proyecto | Prueba de segmentación PCI DSS, documentación final y traspaso a operaciones |

*Hitos del proyecto.*

### 3.26.4 Plan de comunicaciones

| Instancia | Participantes | Frecuencia | Contenido |
|---|---|---|---|
| Comité directivo | Gerencia TI, riesgo operacional y jefatura del proyecto | Mensual | Avance, riesgos, presupuesto y decisiones |
| Reunión de seguimiento | Equipo del proyecto e integrador | Semanal | Tareas, bloqueos y próximos cambios |
| Aviso a sucursales | Jefaturas de sucursal | Dos semanas antes de cada migración | Fecha, ventana, impacto esperado y contacto |
| Informe de cierre de ola | Comité directivo | Al cierre de cada ola | Sitios migrados, incidentes y lecciones |

*Plan de comunicaciones del proyecto.*

### 3.26.5 Capacitación y traspaso a operaciones

- **Capacitación técnica** del equipo de operaciones en SD-WAN, FortiManager y FortiAnalyzer, y en los procedimientos de esta guía.
- **Documentación** entregada: diseño final, plantillas, plan de direccionamiento, procedimientos de operación, BCP y DRP, y configuraciones de cada equipo.
- **Período de acompañamiento** de 30 días después de cada ola, con el integrador disponible para atender incidentes.
- **Modelo de soporte** en tres niveles: mesa de ayuda del banco, equipo de redes e integrador, y fabricante u operador según el caso.
