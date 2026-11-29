# Configuraciones de los equipos

Configuración completa de los catorce equipos de la maqueta, idéntica al Anexo B del informe. Corresponde al respaldo del 29 de noviembre de 2026 más los cambios aplicados después (ver abajo).

| Equipo | Sitio | Plataforma y rol | Archivo | Líneas |
|---|---|---|---|---|
| FTG-BANK-01 | Casa matriz | FortiGate VM64-KVM, FortiOS 6.2.3, clúster HA de la casa matriz (spoke SD-WAN) | [FTG-BANK-01.conf](casa-matriz/FTG-BANK-01.conf) | 4742 |
| CORE-AGG-01 | Casa matriz | Cisco IOSvL2 15.2, agregación de la casa matriz, raíz STP | [CORE-AGG-01.txt](casa-matriz/CORE-AGG-01.txt) | 235 |
| CORE-AGG-02 | Casa matriz | Cisco IOSvL2 15.2, agregación de la casa matriz, respaldo STP | [CORE-AGG-02.txt](casa-matriz/CORE-AGG-02.txt) | 226 |
| FTG-DC-01 | Datacenter | FortiGate VM64-KVM, FortiOS 6.2.3, clúster HA del datacenter (hub SD-WAN) | [FTG-DC-01.conf](datacenter/FTG-DC-01.conf) | 6764 |
| TIS-CORE-01 | Datacenter | Cisco IOSvL2 15.2, núcleo del datacenter, raíz STP | [TIS-CORE-01.txt](datacenter/TIS-CORE-01.txt) | 244 |
| TIS-CORE-02 | Datacenter | Cisco IOSvL2 15.2, núcleo del datacenter, respaldo STP | [TIS-CORE-02.txt](datacenter/TIS-CORE-02.txt) | 237 |
| GTD | Operador GTD | Cisco IOSv 15.9, router P y route reflector (CS-GTD-CORE-0001) | [GTD.txt](operador-gtd/GTD.txt) | 423 |
| MPLS-GTD-B | Operador GTD | Cisco IOSv 15.9, PE de la L3VPN hacia la casa matriz (CS-GTD-MPLS-1001) | [MPLS-GTD-B.txt](operador-gtd/MPLS-GTD-B.txt) | 271 |
| MPLS-GTD | Operador GTD | Cisco IOSv 15.9, PE de la L3VPN hacia el datacenter (CS-GTD-MPLS-1002) | [MPLS-GTD.txt](operador-gtd/MPLS-GTD.txt) | 285 |
| INET-GTD-B | Operador GTD | Cisco IOSv 15.9, CPE de Internet de la casa matriz (CS-GTD-INET-2001) | [INET-GTD-B.txt](operador-gtd/INET-GTD-B.txt) | 258 |
| INET-GTD | Operador GTD | Cisco IOSv 15.9, CPE de Internet del datacenter con eBGP (CS-GTD-INET-2002) | [INET-GTD.txt](operador-gtd/INET-GTD.txt) | 273 |
| CLARO | Operador Claro | Cisco IOSv 15.9, route reflector y peering con GTD (CS-CLA-CORE-0001) | [CLARO.txt](operador-claro/CLARO.txt) | 282 |
| INET-CLARO-B | Operador Claro | Cisco IOSv 15.9, CPE de Internet de la casa matriz (CS-CLA-INET-3001) | [INET-CLARO-B.txt](operador-claro/INET-CLARO-B.txt) | 258 |
| INET-CLARO | Operador Claro | Cisco IOSv 15.9, CPE de Internet del datacenter con eBGP (CS-CLA-INET-3002) | [INET-CLARO.txt](operador-claro/INET-CLARO.txt) | 273 |

## Cómo restaurar

- **Cisco (IOSv e IOSvL2):** salida de `show running-config`. Copie el archivo completo, péguelo en modo `configure terminal` y guarde con `write memory`. Los banners usan `^C` como delimitador.
- **FortiGate (FortiOS 6.2.3):** respaldo completo. Restaure con *System > Configuration > Restore* o pegue por bloques `config … end` en la CLI.
- **Clústeres HA:** FTG-BANK-02 y FTG-DC-02 no se incluyen porque sincronizan su configuración con el primario. Configure en el secundario solo `config system ha` con prioridad 128 y el mismo grupo.

## Cambios posteriores al respaldo

- **FTG-BANK-01:** servidor DHCP en LAN-USUARIOS (10.200.51.10 a .254, DNS 8.8.8.8 y 8.8.4.4), port9 deshabilitado y `auto-discovery-receiver` deshabilitado en los tres túneles.
- **FTG-DC-01:** anuncio BGP de los nueve segmentos del datacenter (`config network`, entradas 3 a 11) y `auto-discovery-sender` deshabilitado en los tres túneles del hub. La solución es hub-and-spoke centralizada, sin ADVPN.

## Credenciales

- Las contraseñas administrativas aparecen como hash, que no se puede revertir: scrypt (tipo 9) en Cisco y SH2 en FortiGate.
- Las claves de los protocolos se guardan de forma reversible porque el equipo necesita recuperarlas: tipo 7 en IS-IS, LDP y BGP de los routers, y ENC en IPsec, BGP y HA de los FortiGate. Son exclusivas del laboratorio y no se reutilizan en producción.
- El contenido de las claves privadas de los certificados locales de los FortiGate se reemplazó por una marca; el equipo las regenera.
- En GTD, la interfaz GigabitEthernet0/15 aparece repetida por la cantidad de interfaces asignadas al nodo en EVE-NG; no afecta la configuración.
