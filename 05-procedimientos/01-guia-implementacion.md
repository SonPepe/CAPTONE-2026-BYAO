# Guía de implementación paso a paso

> Documento generado a partir del informe final del proyecto. Las referencias a secciones, figuras, tablas y salidas de consola corresponden a la numeración del informe (`01-informe/`). Las claves aparecen como marcadores, por ejemplo `<psk-GTD>`.

## 3.20 Guía de implementación paso a paso

Esta guía describe el orden en que se implementó la maqueta, que es también el orden recomendado para producción: primero la red de transporte, luego los equipos del banco y finalmente las funciones de seguridad. Cada paso indica su objetivo, un extracto comentado de la configuración y los comandos para verificarlo. Las claves se reemplazan por marcadores con el nombre del secreto, como `<psk-GTD>` o `<clave-ISIS-CORE>`: un mismo marcador en dos extractos indica que ambos extremos deben usar la misma clave; la configuración completa de cada equipo está en el Anexo B.

### 3.20.1 Preparación del entorno

| Elemento | Detalle |
|---|---|
| Plataforma | EVE-NG sobre VMware, con unos 44 GB de RAM asignados en un anfitrión de 64 GB |
| Imágenes | FortiGate VM64-KVM con FortiOS 6.2.3, Cisco IOSv 15.9 para routers e IOSvL2 15.2 para switches |
| Gestión | Nube NAT de EVE-NG en 192.168.52.0/24 (VLAN 1001), conectada al TIS-CORE-01 |
| Salida a Internet | Nube NAT conectada a GTD Gi0/10 por DHCP |
| Orden de encendido | Routers de los operadores, switches, FortiGate primarios y luego secundarios, para que cada clúster elija su primario según la prioridad |

*Preparación del entorno del laboratorio.*

### 3.20.2 Núcleo IS-IS de GTD con autenticación

**Objetivo.** Construir el IGP del operador entre GTD, las PE y las CPE, con autenticación MD5 en las interfaces y en la instancia. Extracto de GTD.

```
key chain ISIS-CORE
 key 1
  key-string <clave-ISIS-CORE>
!
interface GigabitEthernet0/1
 description CORE | MPLS-GTD-B Gi0/0
 ip address 10.100.0.2 255.255.255.252
 ip router isis CORE
 mpls ip
 isis network point-to-point
 isis authentication mode md5
 isis authentication key-chain ISIS-CORE
!
router isis CORE
 mpls ldp sync
 net 49.0001.0102.5500.0002.00
 is-type level-2-only
 authentication mode md5 level-2
 authentication key-chain ISIS-CORE level-2
 metric-style wide
 log-adjacency-changes
 passive-interface Loopback0
```

*Extracto de configuración: núcleo IS-IS de GTD con autenticación. Fuente: configuración del laboratorio (Anexo B); claves reemplazadas por marcadores.*

| Línea o bloque | Función |
|---|---|
| key chain ISIS-CORE | Define la clave compartida que usan todas las interfaces y la instancia. |
| isis network point-to-point | Evita la elección de DIS en enlaces de dos equipos y acelera la adyacencia. |
| isis authentication … (interfaz) | Autentica los hellos: sin la clave no se forma adyacencia. |
| authentication … level-2 (instancia) | Autentica los LSP: un equipo sin clave no puede inyectar rutas. |
| net 49.0001.0102.5500.0002.00 | Área 49.0001 e identificador derivado del loopback 10.255.0.2. |
| passive-interface Loopback0 | Anuncia el loopback sin formar adyacencias en él. |

**Verificación.** `show isis neighbors`, `show ip route isis`. Cada router debe ver a sus vecinos en estado UP y aprender los loopbacks 10.255.0.0/24 de todo el núcleo. Si un extremo no tiene la misma clave, la adyacencia no se forma: fue la causa del incidente descrito en la sección 3.22.5.

### 3.20.3 MPLS y LDP

**Objetivo.** Distribuir etiquetas para los loopbacks, de modo que el tráfico VPNv4 viaje conmutado por etiquetas entre las PE. Extracto de GTD.

```
mpls label protocol ldp
mpls ldp neighbor 10.255.0.1 password <clave-LDP>
mpls ldp neighbor 10.255.0.3 password <clave-LDP>
mpls ldp session protection
no mpls ldp advertise-labels
mpls ldp advertise-labels for LDP-LOOPBACKS
!
ip access-list standard LDP-LOOPBACKS
 permit 10.255.0.0 0.0.0.255
!
mpls ldp router-id Loopback0 force
```

*Extracto de configuración: mPLS y LDP. Fuente: configuración del laboratorio (Anexo B); claves reemplazadas por marcadores.*

| Línea o bloque | Función |
|---|---|
| mpls ldp neighbor … password | Autentica la sesión LDP con cada vecino. |
| mpls ldp session protection | Mantiene la sesión LDP si cae el enlace directo y existe otro camino. |
| advertise-labels for LDP-LOOPBACKS | Solo anuncia etiquetas para los loopbacks, que son los next-hop de VPNv4. |
| mpls ldp router-id Loopback0 force | Fija el identificador LDP en el loopback, estable ante caídas de interfaces. |
| mpls ldp sync (en IS-IS) | Evita usar un enlace hasta que LDP tenga etiquetas en él. |

**Verificación.** `show mpls ldp neighbor`, `show mpls forwarding-table`. Las sesiones LDP deben aparecer operativas con GTD como vecino de ambas PE, y la tabla de reenvío debe tener etiquetas para los loopbacks de las PE.

### 3.20.4 VRF BANCO y MP-BGP VPNv4

**Objetivo.** Entregar al banco una VPN de capa 3 entre la casa matriz y el datacenter, aislada del resto de los clientes del operador. Extracto de MPLS-GTD, la PE del datacenter.

```
vrf definition BANCO
 description Cliente Banco YAO
 rd 10.255.0.3:100
 address-family ipv4
  route-target export 65000:100
  route-target import 65000:100
!
interface GigabitEthernet0/0.100
 encapsulation dot1Q 100
 vrf forwarding BANCO
 ip address 172.16.20.1 255.255.255.248
!
router bgp 65000
 no bgp default ipv4-unicast
 neighbor 10.255.0.2 remote-as 65000
 neighbor 10.255.0.2 password <clave-iBGP-RR>
 neighbor 10.255.0.2 update-source Loopback0
 address-family vpnv4
  neighbor 10.255.0.2 activate
  neighbor 10.255.0.2 send-community extended
 address-family ipv4 vrf BANCO
  network 172.16.20.0 mask 255.255.255.248
```

*Extracto de configuración: vRF BANCO y MP-BGP VPNv4. Fuente: configuración del laboratorio (Anexo B); claves reemplazadas por marcadores.*

| Línea o bloque | Función |
|---|---|
| rd 10.255.0.3:100 | Hace única la ruta del cliente dentro del operador. |
| route-target 65000:100 | Define qué VRF importa la ruta: ambas PE exportan e importan el mismo valor. |
| vrf forwarding BANCO | Asocia la subinterfaz del cliente a su tabla de rutas aislada. |
| no bgp default ipv4-unicast | Evita activar IPv4 global en sesiones que solo deben transportar VPNv4. |
| send-community extended | Transporta los route-target, que viajan como comunidades extendidas. |
| network … (VRF) | Anuncia el /29 del sitio dentro de la VPN. |

**Verificación.** `show bgp vpnv4 unicast all summary`, `show ip route vrf BANCO`, `ping vrf BANCO 172.16.10.2`. Cada PE debe aprender el /29 de la otra a través del reflector GTD, y el ping dentro de la VRF debe alcanzar la interfaz WAN-MPLS del FortiGate del otro sitio.

### 3.20.5 Internet de los operadores y eBGP con el banco

**Objetivo.** Entregar Internet al datacenter con eBGP filtrado en ambos sentidos. Extracto de INET-GTD; INET-CLARO aplica la misma lógica con el AS 65100.

```
router bgp 65000
 neighbor 198.51.100.10 remote-as 65010
 neighbor 198.51.100.10 password <clave-eBGP-GTD>
 address-family ipv4
  network 198.51.100.8 mask 255.255.255.252
  neighbor 198.51.100.10 activate
  neighbor 198.51.100.10 default-originate
  neighbor 198.51.100.10 prefix-list CLIENTE-BANCO-IN in
  neighbor 198.51.100.10 route-map SOLO-DEFAULT out
!
ip prefix-list CLIENTE-BANCO-IN seq 10 permit 203.0.113.0/24
ip prefix-list DEFAULT seq 10 permit 0.0.0.0/0
route-map SOLO-DEFAULT permit 10
 match ip address prefix-list DEFAULT
```

*Extracto de configuración: internet de los operadores y eBGP con el banco. Fuente: configuración del laboratorio (Anexo B); claves reemplazadas por marcadores.*

| Línea o bloque | Función |
|---|---|
| remote-as 65010 y password | Sesión eBGP con el banco autenticada con MD5. |
| default-originate | Entrega la ruta por defecto al banco. |
| prefix-list CLIENTE-BANCO-IN in | Solo acepta del banco su bloque propio; cualquier otra ruta se descarta. |
| route-map SOLO-DEFAULT out | Solo envía la ruta por defecto; el banco no recibe la tabla de Internet. |

**Verificación.** `show ip bgp summary`, `show ip bgp neighbors 198.51.100.10 received-routes`, `show ip bgp neighbors 198.51.100.10 advertised-routes`. El operador debe recibir solo 203.0.113.0/24 y anunciar solo 0.0.0.0/0. En el FortiGate, `get router info bgp summary` muestra ambas sesiones establecidas.

### 3.20.6 Switches: troncales, LACP y Rapid-PVST

**Objetivo.** Conectar el clúster FortiGate a la agregación con enlaces agregados y una topología de capa 2 predecible. Extracto de CORE-AGG-01.

```
spanning-tree mode rapid-pvst
spanning-tree vlan 1,100,200-201,500,510,520,530,540,550,560,570 priority 24576
!
interface Port-channel10
 description Po10 | FTG-BANK port1-port2
 switchport trunk allowed vlan 100,200,201,500,510,520,530,540,550,560,570,580
 switchport trunk encapsulation dot1q
 switchport mode trunk
!
interface GigabitEthernet2/0
 channel-group 10 mode active
!
interface GigabitEthernet0/2
 switchport access vlan 510
 switchport mode access
 spanning-tree portfast edge
 spanning-tree bpduguard enable
```

*Extracto de configuración: switches: troncales, LACP y Rapid-PVST. Fuente: configuración del laboratorio (Anexo B); claves reemplazadas por marcadores.*

| Línea o bloque | Función |
|---|---|
| rapid-pvst y priority 24576 | CORE-AGG-01 es raíz de todas las VLAN; CORE-AGG-02 usa 28672 como respaldo. |
| trunk allowed vlan … | Solo transporta las VLAN de transporte y de segmentos, no la VLAN 1. |
| channel-group 10 mode active | LACP activo hacia port1 y port2 del FortiGate (agregado LACP-AGG). |
| portfast edge y bpduguard | El puerto de usuario pasa a reenvío de inmediato y se bloquea si recibe BPDU. |

**Verificación.** `show etherchannel summary`, `show spanning-tree root`, `show interfaces trunk`. Po10 y Po1 deben aparecer en uso con sus dos miembros, y CORE-AGG-01 como raíz de las VLAN de la casa matriz.

### 3.20.7 FortiGate: agregado, VLAN y alta disponibilidad

**Objetivo.** Crear el agregado LACP, las subinterfaces VLAN de transporte y de segmentos, y el clúster activo-pasivo. Extracto de FTG-BANK-01.

```
config system interface
    edit "LACP-AGG"
        set type aggregate
        set member "port1" "port2"
    next
    edit "WAN-MPLS"
        set ip 172.16.10.2 255.255.255.248
        set allowaccess ping
        set role wan
        set interface "LACP-AGG"
        set vlanid 100
    next
end
config system ha
    set group-id 20
    set group-name "HA-BYAO"
    set mode a-p
    set password <clave-HA>
    set hbdev "port10" 0
    set session-pickup enable
    set override disable
    set priority 250
    set monitor "LACP-AGG"
end
```

*Extracto de configuración: fortiGate: agregado, VLAN y alta disponibilidad. Fuente: configuración del laboratorio (Anexo B); claves reemplazadas por marcadores.*

| Línea o bloque | Función |
|---|---|
| type aggregate con port1 y port2 | Agregado LACP hacia el switch; tolera la caída de un enlace. |
| subinterfaces con vlanid | Transporte (100, 200, 201) y segmentos (500 a 580) sobre el mismo agregado. |
| group-id 20 | Identificador del clúster; distinto en cada sitio para no compartir la MAC virtual. |
| session-pickup enable | Sincroniza las sesiones para que la conmutación no las corte. |
| monitor LACP-AGG | Si el agregado del primario cae, el clúster conmuta. |
| priority 250 | El primario tiene prioridad mayor que el secundario (128). |

**Verificación.** `get system ha status`, `diagnose netlink aggregate name LACP-AGG`, `get system interface`. El clúster debe mostrar los dos equipos sincronizados con FTG-BANK-01 como primario, y el agregado con sus dos miembros activos.

![Topología lógica del clúster de la casa matriz: FTG-BANK-01 activo, FTG-BANK-02 en espera y los tres túneles SD-WAN.](img/ev_logica_bank.png)

*Topología lógica del clúster de la casa matriz: FTG-BANK-01 activo, FTG-BANK-02 en espera y los tres túneles SD-WAN.*

### 3.20.8 Túneles IPsec del hub y del spoke

**Objetivo.** Construir un túnel por transporte, con el hub aceptando conexiones dial-up identificadas por peer ID.

```
# Hub (FTG-DC-01)
config vpn ipsec phase1-interface
    edit "HUB-GTD"
        set type dynamic
        set interface "LB-PUBLICA"
        set mode aggressive
        set peertype one
        set net-device disable
        set proposal des-sha256
        set add-route disable
        set dpd on-idle
        set dhgrp 14
        set auto-discovery-sender disable
        set peerid "INET-GTD"
        set psksecret <psk-GTD>
    next
end
# Spoke (FTG-BANK-01)
config vpn ipsec phase1-interface
    edit "TO-DC-GTD"
        set interface "WAN-GTD"
        set mode aggressive
        set net-device enable
        set proposal des-sha256
        set localid "INET-GTD"
        set dpd on-idle
        set dhgrp 14
        set auto-discovery-receiver disable
        set remote-gw 203.0.113.1
        set psksecret <psk-GTD>
    next
end
```

*Extracto de configuración: túneles IPsec del hub y del spoke. Fuente: configuración del laboratorio (Anexo B); claves reemplazadas por marcadores.*

| Línea o bloque | Función |
|---|---|
| type dynamic en LB-PUBLICA | El hub acepta conexiones entrantes en la loopback pública, sin conocer la IP del spoke. |
| peertype one + peerid / localid | Dos túneles llegan a la misma IP; el peer ID selecciona la fase 1 correcta. |
| net-device disable (hub) | Todas las instancias dial-up comparten una interfaz, lo que simplifica el BGP por rango. |
| add-route disable | IPsec no inserta rutas; las aporta BGP. |
| des-sha256 | Limitación de la licencia de evaluación; en producción AES-256 con IKEv2. |
| remote-gw 203.0.113.1 | El spoke apunta a la loopback pública del hub, alcanzable por GTD y por Claro. |
| auto-discovery-sender / receiver disable | Sin atajos entre sitios: todo el tráfico pasa por el hub, como exige el modelo centralizado. Se deshabilitaron después del respaldo, porque venían de la etapa ADVPN. |

**Verificación.** `get vpn ipsec tunnel summary`, `diagnose vpn ike gateway list`. Los tres túneles deben aparecer activos en el spoke y como instancias dial-up en el hub (Figura 26).

![Monitor IPsec de la casa matriz: tres túneles activos con tráfico entrante y saliente.](img/ev_ipsec_bank_mon.png)

*Figura 26 del informe. Monitor IPsec de la casa matriz: tres túneles activos con tráfico entrante y saliente.*

### 3.20.9 BGP del overlay

**Objetivo.** Intercambiar rutas sobre cada túnel, con el hub aceptando vecinos por rango y entregando la ruta por defecto. Extracto de FTG-DC-01.

```
config router bgp
    set as 65010
    set router-id 172.20.60.1
    set ebgp-multipath enable
    set ibgp-multipath enable
    config neighbor-group
        edit "SPOKES-GTD"
            set capability-default-originate enable
            set remote-as 65010
            set route-map-out "RM-OVERLAY-OUT"
            set route-reflector-client enable
        next
    end
    config neighbor-range
        edit 1
            set prefix 10.200.255.0 255.255.255.192
            set neighbor-group "SPOKES-GTD"
        next
    end
    config network
        edit 3
            set prefix 172.20.10.0 255.255.255.192
        next
    end
end
```

*Extracto de configuración: bGP del overlay. Fuente: configuración del laboratorio (Anexo B); claves reemplazadas por marcadores.*

| Línea o bloque | Función |
|---|---|
| neighbor-range y neighbor-group | Cualquier spoke con IP en el rango forma sesión sin configurarse uno por uno. |
| capability-default-originate | Entrega la ruta por defecto a los spokes. |
| route-map-out RM-OVERLAY-OUT | Impide enviar el bloque propio y la ruta por defecto de los operadores por el overlay. |
| config network | Anuncia los segmentos del datacenter (entradas 3 a 11) y la red de gestión del laboratorio. |
| ibgp-multipath | Instala las rutas aprendidas por los tres túneles como caminos de igual costo. |

**Verificación.** `get router info bgp summary`, `get router info routing-table bgp`, `get router info bgp neighbors 10.200.255.2 advertised-routes`. El hub debe tener tres sesiones con la casa matriz, y la casa matriz debe ver la ruta por defecto y los nueve segmentos del datacenter por tres caminos (Salida de consola 1).

### 3.20.10 eBGP del datacenter con los operadores y bloque propio

**Objetivo.** Anunciar el bloque propio a GTD y a Claro, aceptar de ellos solo la ruta por defecto e impedir que esas rutas pasen al overlay. Extracto de FTG-DC-01.

```
config router prefix-list
    edit "PL-PI-BANCO"
        config rule
            edit 1
                set prefix 203.0.113.0 255.255.255.0
            next
        end
    next
    edit "PL-DEFAULT"
        config rule
            edit 1
                set prefix 0.0.0.0 0.0.0.0
            next
        end
    next
end
config router route-map
    edit "RM-ISP-OUT"
        config rule
            edit 1
                set match-ip-address "PL-PI-BANCO"
            next
        end
    next
    edit "RM-ISP-IN"
        config rule
            edit 1
                set match-ip-address "PL-DEFAULT"
            next
        end
    next
    edit "RM-OVERLAY-OUT"
        config rule
            edit 1
                set action deny
                set match-ip-address "PL-PI-BANCO"
            next
            edit 2
                set action deny
                set match-ip-address "PL-DEFAULT"
            next
            edit 3
            next
        end
    next
end
config router bgp
    config neighbor
        edit "198.51.100.9"
            set description "ISP-GTD"
            set remote-as 65000
            set route-map-in "RM-ISP-IN"
            set route-map-out "RM-ISP-OUT"
            set password <clave-eBGP-GTD>
        next
    end
    config network
        edit 1
            set prefix 203.0.113.0 255.255.255.0
        next
    end
end
config router static
    edit 1
        set dst 203.0.113.0 255.255.255.0
        set comment "Ancla BGP bloque PI"
        set blackhole enable
    next
end
```

*Extracto de configuración: eBGP del datacenter con los operadores y bloque propio. Fuente: configuración del laboratorio (Anexo B); claves reemplazadas por marcadores.*

| Línea o bloque | Función |
|---|---|
| PL-PI-BANCO y PL-DEFAULT | Listas exactas: solo el /24 propio y solo la ruta por defecto. |
| RM-ISP-OUT | Hacia cada operador solo sale el bloque propio; el banco nunca anuncia redes de otros. |
| RM-ISP-IN | Desde cada operador solo se acepta la ruta por defecto. |
| RM-OVERLAY-OUT | Niega el bloque propio y la ruta por defecto de los operadores hacia los spokes y permite el resto (regla 3 vacía). |
| network 203.0.113.0/24 | Origina el bloque propio en BGP. |
| static blackhole | Mantiene el /24 en la tabla de rutas para que BGP pueda anunciarlo aunque solo exista la loopback /32. |
| ebgp-multipath | Instala la ruta por defecto de ambos operadores como caminos de igual costo. |

**Verificación.** `get router info bgp neighbors 198.51.100.9 advertised-routes`, `get router info bgp neighbors 198.51.100.9 received-routes`, `get router info routing-table all`. Cada operador debe recibir solo 203.0.113.0/24 y entregar solo 0.0.0.0/0; la tabla del datacenter debe mostrar la ruta por defecto por WAN-GTD y WAN-CLARO. El vecino de Claro (192.0.2.9, AS 65100) usa las mismas listas y mapas.

### 3.20.11 SD-WAN de salida a Internet en el datacenter

**Objetivo.** Elegir para la navegación centralizada el operador con mejor calidad, medida hacia un destino externo. Extracto de FTG-DC-01.

```
config system virtual-wan-link
    set status enable
    config members
        edit 1
            set interface "WAN-CLARO"
        next
        edit 2
            set interface "WAN-GTD"
        next
    end
    config health-check
        edit "Default_Gmail"
            set server "gmail.com"
            set interval 1000
            set recoverytime 10
            set members 1 2
            config sla
                edit 1
                    set latency-threshold 250
                    set jitter-threshold 50
                    set packetloss-threshold 2
                next
            end
        next
    end
    config service
        edit 1
            set name "INTERNET"
            set mode priority
            set dst "all"
            set src "all"
            set health-check "Default_Gmail"
            set priority-members 2 1
        next
    end
end
```

*Extracto de configuración: sD-WAN de salida a Internet en el datacenter. Fuente: configuración del laboratorio (Anexo B); claves reemplazadas por marcadores.*

| Línea o bloque | Función |
|---|---|
| members sin gateway | Los miembros usan la ruta por defecto que entrega cada operador por eBGP. |
| health-check Default_Gmail | Mide latencia, jitter y pérdida hacia un destino real de Internet por ambos operadores. |
| recoverytime 10 | Un miembro recuperado espera diez sondas buenas antes de volver a usarse, para evitar oscilaciones. |
| mode priority | Best Quality: elige el miembro con mejor latencia medida. |
| priority-members 2 1 | Ante calidad equivalente, prefiere WAN-GTD y luego WAN-CLARO. |

**Verificación.** `diagnose sys virtual-wan-link health-check Default_Gmail`, `diagnose sys virtual-wan-link service`. Ambos miembros deben aparecer vivos y la regla INTERNET debe mostrar como seleccionado al miembro de menor latencia (Figuras de la sección 3.9.4).

### 3.20.12 SD-WAN, health-check y reglas

**Objetivo.** Agrupar los túneles, medir su calidad cada segundo y dirigir cada zona por el camino adecuado. Extracto de FTG-BANK-01.

```
config system virtual-wan-link
    set status enable
    config members
        edit 1
            set interface "TO-DC-GTD"
        next
        edit 2
            set interface "TO-DC-CLARO"
        next
        edit 3
            set interface "TO-DC-MPLS"
        next
    end
    config health-check
        edit "SLA_HUB_DC"
            set server "10.200.255.254"
            set interval 1000
            set failtime 3
            set members 1 2 3
            config sla
                edit 1
                    set latency-threshold 150
                    set jitter-threshold 50
                    set packetloss-threshold 2
                next
            end
        next
    end
    config service
        edit 3
            set name "Z-CRITICA"
            set mode sla
            set dst "all"
            set src "GRP-Z-CRITICA"
            config sla
                edit "SLA_HUB_DC"
                    set id 1
                next
            end
            set priority-members 3 1 2
        next
    end
end
```

*Extracto de configuración: sD-WAN, health-check y reglas. Fuente: configuración del laboratorio (Anexo B); claves reemplazadas por marcadores.*

| Línea o bloque | Función |
|---|---|
| members 1, 2 y 3 | Los tres túneles forman la interfaz SD-WAN. |
| server 10.200.255.254 | La sonda mide hasta la loopback LB-HEALTH del hub: el camino completo. |
| interval 1000 y failtime 3 | Una sonda por segundo; tres pérdidas marcan el miembro caído. |
| config sla | Umbrales de latencia, jitter y pérdida que definen si un miembro cumple. |
| config sla con SLA_HUB_DC id 1 | La regla evalúa a cada miembro contra los umbrales del health-check. |
| mode sla con priority-members 3 1 2 | Lowest Cost (SLA): la zona crítica usa la MPLS mientras cumpla, luego GTD y luego Claro. |

**Verificación.** `diagnose sys virtual-wan-link health-check`, `diagnose sys virtual-wan-link service`. Los tres miembros deben aparecer vivos y dentro del SLA, y cada regla debe mostrar el miembro seleccionado según su estrategia.

### 3.20.13 Zonas, objetos y políticas

**Objetivo.** Agrupar los segmentos en zonas y permitir solo los flujos definidos en la matriz. Extracto de FTG-DC-01.

```
config system zone
    edit "Z-DC-DATOS"
        set interface "SRV-BBDD" "SRV-BACKUP"
    next
end
config firewall service custom
    edit "SVC-SQL"
        set tcp-portrange 1433 1521 3306 5432
    next
end
config firewall policy
    edit 7
        set name "APP-A-BBDD"
        set srcintf "Z-DC-PROD"
        set dstintf "Z-DC-DATOS"
        set srcaddr "NET-SRV-APP"
        set dstaddr "NET-SRV-BBDD"
        set action accept
        set service "SVC-SQL"
        set utm-status enable
        set ssl-ssh-profile "custom-deep-inspection"
        set ips-sensor "IPS-SERVIDORES"
        set logtraffic all
    next
end
```

*Extracto de configuración: zonas, objetos y políticas. Fuente: configuración del laboratorio (Anexo B); claves reemplazadas por marcadores.*

| Línea o bloque | Función |
|---|---|
| config system zone | Las políticas se escriben contra la zona; agregar una VLAN no exige tocarlas. |
| SVC-SQL | Servicio propio con los puertos de SQL Server, Oracle, MySQL y PostgreSQL. |
| srcaddr y dstaddr | Limitan la política al segmento de aplicación y al de bases de datos. |
| ips-sensor IPS-SERVIDORES | Bloquea firmas orientadas a servidores en el tráfico permitido. |
| logtraffic all | Registra cada sesión, permitida o no, para la trazabilidad. |

**Verificación.** `diagnose debug flow filter addr <IP>`, `diagnose debug flow trace start 10`. El seguimiento del flujo debe mostrar la política que acepta el tráfico permitido y la denegación implícita para el resto.

### 3.20.14 Endurecimiento del acceso en equipos Cisco

**Objetivo.** Aplicar el estándar de acceso administrativo a switches y routers. Extracto de CORE-AGG-01; las líneas vty 5 a 15 repiten la configuración de las 0 a 4.

```
service password-encryption
enable secret 9 <hash scrypt>
username admin privilege 15 secret 9 <hash scrypt>
username operaciones privilege 15 secret 9 <hash scrypt>
username soporte privilege 5 secret 9 <hash scrypt>
aaa new-model
aaa authentication login default local
aaa authorization console
aaa authorization exec default local
login block-for 120 attempts 5 within 60
login on-failure log
login on-success log
no ip http server
ip ssh time-out 60
ip ssh version 2
ip ssh server algorithm encryption aes128-ctr aes192-ctr aes256-ctr
ip access-list standard ACL-GESTION
 permit 10.200.50.0 0.0.0.255
 permit 172.20.60.0 0.0.0.255
 permit 192.168.52.0 0.0.0.255
 deny   any log
privilege exec all level 5 show
line vty 0 4
 access-class ACL-GESTION in
 logging synchronous
 transport input ssh
```

*Extracto de configuración: endurecimiento del acceso en equipos Cisco. Fuente: configuración del laboratorio (Anexo B); claves reemplazadas por marcadores.*

| Línea o bloque | Función |
|---|---|
| secret 9 | Contraseñas con hash scrypt (tipo 9), ingresadas con algorithm-type scrypt. |
| usuarios admin, operaciones y soporte | Una cuenta por rol: administración y operación con privilegio 15, soporte con privilegio 5. |
| ssh server algorithm encryption | Solo cifrados AES en modo contador para SSH. |
| privilege exec all level 5 show | El usuario soporte ejecuta todos los show sin poder configurar. |
| aaa authorization console | Aplica los privilegios del usuario también en la consola. |
| login block-for | Bloquea el acceso 120 s tras cinco fallas en 60 s. |
| access-class y transport input ssh | Solo redes de gestión y solo SSH en las líneas vty. |

**Verificación.** `show users`, `show ip ssh`, `show login`, `show access-lists ACL-GESTION`. Un intento de Telnet debe rechazarse, un SSH desde una red no autorizada debe aparecer como coincidencia en la línea deny de la ACL y el usuario soporte no debe poder entrar al modo de configuración.

### 3.20.15 DHCP de usuarios y gestión fuera de banda

**Objetivo.** Entregar direcciones a los usuarios y deshabilitar el acceso de gestión fuera de banda de la casa matriz. Extracto de FTG-BANK-01.

```
config system dhcp server
    edit 1
        set dns-service specify
        set default-gateway 10.200.51.1
        set netmask 255.255.255.0
        set interface "LAN-USUARIOS"
        config ip-range
            edit 1
                set start-ip 10.200.51.10
                set end-ip 10.200.51.254
            next
        end
        set dns-server1 8.8.8.8
        set dns-server2 8.8.4.4
    next
end
config system interface
    edit "port9"
        set status down
    next
end
```

*Extracto de configuración: dHCP de usuarios y gestión fuera de banda. Fuente: configuración del laboratorio (Anexo B); claves reemplazadas por marcadores.*

| Línea o bloque | Función |
|---|---|
| ip-range desde .10 | Reserva las primeras direcciones para equipos con IP fija. |
| dns-service specify | Entrega los DNS de Google en lugar del propio FortiGate. |
| port9 status down | La casa matriz solo se administra a través del overlay; desaparece la ruta conectada a 192.168.52.0/24. |

**Verificación.** `execute dhcp lease-list`, `diagnose sniffer packet any 'host 10.200.51.10' 4`. La estación debe recibir 10.200.51.10 y su tráfico debe salir por un túnel y volver por el mismo (Salida de consola 2).
