# Laboratorio EVE-NG

![Topología de la maqueta](topologia-eve-ng.png)

La maqueta reproduce la casa matriz, el datacenter y las redes de transporte de GTD y Claro con su configuración final.

## Nodos

| Nodo | Rol | Plataforma | Gestión / loopback |
|---|---|---|---|
| FTG-BANK-01 / 02 | Clúster HA de la casa matriz (spoke SD-WAN) | FortiGate VM64-KVM, FortiOS 6.2.3 | LAN-MGMT 10.200.50.1; administración a través del overlay |
| CORE-AGG-01 / 02 | Agregación de la casa matriz | Cisco IOSvL2 15.2 | VLAN 500: 10.200.50.2 / .3 |
| FTG-DC-01 / 02 | Clúster HA del datacenter (hub SD-WAN) | FortiGate VM64-KVM, FortiOS 6.2.3 | LAN-MGMT 172.20.60.1; REDES-MGMT 192.168.52.0/24 (VLAN 1001) |
| TIS-CORE-01 / 02 | Núcleo del datacenter | Cisco IOSvL2 15.2 | VLAN 600: 172.20.60.2 / .3 |
| GTD | Router P y route reflector; salida real a Internet | Cisco IOSv 15.9 | Lo0 10.255.0.2 |
| MPLS-GTD-B / MPLS-GTD | PE de la L3VPN hacia casa matriz / datacenter | Cisco IOSv 15.9 | Lo0 10.255.0.1 / .3 |
| INET-GTD-B / INET-GTD | CPE de Internet GTD | Cisco IOSv 15.9 | Lo0 10.255.0.4 / .5 |
| CLARO | Route reflector de Claro y peering con GTD | Cisco IOSv 15.9 | Lo0 10.254.0.1 |
| INET-CLARO-B / INET-CLARO | CPE de Internet Claro | Cisco IOSv 15.9 | Lo0 10.254.0.3 / .2 |
| Workstation-01 | Estación de prueba en LAN-USUARIOS (VLAN 510) | Windows | CORE-AGG-01 Gi0/2 |
| MGMT y www | Gestión del laboratorio y salida real a Internet | Nubes NAT de EVE-NG | MGMT en TIS-CORE-01 Gi0/3; www en GTD Gi0/10 |

## Recursos

EVE-NG sobre VMware, con unos 44 GB de RAM asignados a la máquina virtual en un anfitrión de 64 GB. Los FortiGate usan licencia de evaluación: un vCPU, cifrado DES (por eso los túneles usan `des-sha256`) y un máximo de cinco políticas.

## Cómo reproducir la maqueta

1. **Imágenes.** Cargue en EVE-NG las imágenes de [imagenes-nodos](imagenes-nodos) y corrija permisos con `/opt/unetlab/wrappers/unl_wrapper -a fixpermissions`.
2. **Laboratorio.** Importe el archivo de [export-eve-ng](export-eve-ng) desde el administrador de archivos de EVE-NG (*Import*).
3. **Encendido.** Encienda en este orden: routers de los operadores, switches, FortiGate primarios y luego secundarios, para que cada clúster elija su primario por prioridad.
4. **Configuración.** Si los nodos no traen su configuración de arranque, cárguela desde [04-configuraciones](../04-configuraciones). La exportación de configuraciones de EVE-NG puede fallar en los equipos con login en consola, como se documenta en el informe.
5. **Verificación.** Siga el [protocolo de pruebas](../05-procedimientos/03-protocolo-pruebas.md): túneles y BGP, SLA, rutas por los tres transportes y navegación desde LAN-USUARIOS.

## Subcarpetas

| Carpeta | Contenido |
|---|---|
| [export-eve-ng](export-eve-ng) | Exportación del laboratorio desde EVE-NG |
| [imagenes-nodos](imagenes-nodos) | Lista de imágenes, carpetas de EVE-NG y dónde obtenerlas |
| [maquina-virtual](maquina-virtual) | Enlace a la máquina virtual completa de EVE-NG |
