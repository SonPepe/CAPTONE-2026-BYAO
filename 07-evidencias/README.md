# Evidencias del laboratorio

Capturas de la maqueta citadas en el informe. La columna "Figura" indica su número en el informe final.

| Figura | Archivo | Vista previa | Descripción |
|---|---|---|---|
| 3 | [ev_topologia_lab_v2.png](ev_topologia_lab_v2.png) | ![](ev_topologia_lab_v2.png) | Topología de la maqueta en EVE-NG: casa matriz (izquierda), operadores GTD y Claro (centro) y datacenter (derecha). Fuente: captura propia del laboratorio. |
| 6 | [ev_ipsec_bank.png](ev_ipsec_bank.png) | ![](ev_ipsec_bank.png) | Túneles IPsec activos en la casa matriz: TO-DC-CLARO y TO-DC-GTD hacia 203.0.113.1 y TO-DC-MPLS hacia 172.16.20.2. Fuente: captura propia del laboratorio. |
| 7 | [ev_ipsec_dc.png](ev_ipsec_dc.png) | ![](ev_ipsec_dc.png) | Monitor IPsec del hub: una instancia dial-up por transporte, identificada por el peer ID de la casa matriz. Fuente: captura propia del laboratorio. |
| 8 | [ev_sla_bank.png](ev_sla_bank.png) | ![](ev_sla_bank.png) | Medición del SLA en la casa matriz: 0 % de pérdida y latencias de 8 a 11 ms en los tres túneles. Fuente: captura propia del laboratorio. |
| 9 | [ev_uso_bank.png](ev_uso_bank.png) | ![](ev_uso_bank.png) | Uso de los miembros SD-WAN en la casa matriz: los tres túneles llevan tráfico de forma simultánea. Fuente: captura propia del laboratorio. |
| 10 | [ev_rutas_dc.png](ev_rutas_dc.png) | ![](ev_rutas_dc.png) | Tabla de rutas del hub: 10.200.50.0/24 aprendida por BGP a través de HUB-GTD, HUB-CLARO y HUB-MPLS (ECMP). Fuente: captura propia del laboratorio. |
| 11 | [ev_bgp_dc.png](ev_bgp_dc.png) | ![](ev_bgp_dc.png) | Vecinos eBGP del hub y anuncio de 203.0.113.0/24 (izquierda); topología lógica del clúster del datacenter con sus interfaces SD-WAN, túneles y gestión (derecha). Fuente: captura propia del laboratorio. |
| 11 | [ev_logica_dc.png](ev_logica_dc.png) | ![](ev_logica_dc.png) | Vecinos eBGP del hub y anuncio de 203.0.113.0/24 (izquierda); topología lógica del clúster del datacenter con sus interfaces SD-WAN, túneles y gestión (derecha). Fuente: captura propia del laboratorio. |
| 12 | [ev_sla_dc.png](ev_sla_dc.png) | ![](ev_sla_dc.png) | SLA de la salida a Internet del datacenter: WAN-CLARO y WAN-GTD con 0 % de pérdida y latencias de 13 a 14 ms. Fuente: captura propia del laboratorio. |
| 13 | [ev_regla_dc.png](ev_regla_dc.png) | ![](ev_regla_dc.png) | Regla SD-WAN INTERNET del datacenter: mejor calidad por latencia entre WAN-GTD y WAN-CLARO. Fuente: captura propia del laboratorio. |
| 15 | [ev_politicas_dc.png](ev_politicas_dc.png) | ![](ev_politicas_dc.png) | Políticas del datacenter en la maqueta, con los perfiles de seguridad aplicados a cada una. Fuente: captura propia del laboratorio. |
| 16 | [ev_pf_av.png](ev_pf_av.png) | ![](ev_pf_av.png) | Perfil de antivirus en la maqueta. Fuente: captura propia del laboratorio. |
| 17 | [ev_pf_web.png](ev_pf_web.png) | ![](ev_pf_web.png) | Perfil de filtro web en la maqueta. Fuente: captura propia del laboratorio. |
| 18 | [ev_pf_dns.png](ev_pf_dns.png) | ![](ev_pf_dns.png) | Perfil de filtro DNS en la maqueta. Fuente: captura propia del laboratorio. |
| 19 | [ev_pf_app.png](ev_pf_app.png) | ![](ev_pf_app.png) | Perfil de control de aplicaciones en la maqueta. Fuente: captura propia del laboratorio. |
| 20 | [ev_pf_ips.png](ev_pf_ips.png) | ![](ev_pf_ips.png) | Perfil de IPS en la maqueta. Fuente: captura propia del laboratorio. |
| 21 | [ev_pf_ssl.png](ev_pf_ssl.png) | ![](ev_pf_ssl.png) | Perfil de inspección SSL en la maqueta. Fuente: captura propia del laboratorio. |
| 22 | [ev_banner_fgt.png](ev_banner_fgt.png) | ![](ev_banner_fgt.png) | Aviso legal previo al inicio de sesión en la interfaz web de los FortiGate. Fuente: captura propia del laboratorio. |
| 23 | [ev_ha_status.png](ev_ha_status.png) | ![](ev_ha_status.png) | Estado del clúster de la casa matriz: FTG-BANK-01 primario (prioridad 250) y FTG-BANK-02 secundario (128), sincronizados. Fuente: captura propia del laboratorio. |
| 24 | [ev_ha_conf.png](ev_ha_conf.png) | ![](ev_ha_conf.png) | Configuración de alta disponibilidad: activo-pasivo, session pickup, monitoreo de LACP-AGG y heartbeat por port10. Fuente: captura propia del laboratorio. |
| 25 | [ev_logica_bank.png](ev_logica_bank.png) | ![](ev_logica_bank.png) | Topología lógica del clúster de la casa matriz: FTG-BANK-01 activo, FTG-BANK-02 en espera y los tres túneles SD-WAN. Fuente: captura propia del laboratorio. |
| 26 | [ev_ipsec_bank_mon.png](ev_ipsec_bank_mon.png) | ![](ev_ipsec_bank_mon.png) | Monitor IPsec de la casa matriz: tres túneles activos con tráfico entrante y saliente. Fuente: captura propia del laboratorio. |
| 27 | [ev_interfaces_bank.png](ev_interfaces_bank.png) | ![](ev_interfaces_bank.png) | Interfaces de FTG-BANK-01: agregado LACP-AGG, VLAN de transporte, túneles y segmentos. Fuente: captura propia del laboratorio. |
| 28 | [ev_mpls_inactivo.png](ev_mpls_inactivo.png) | ![](ev_mpls_inactivo.png) | Túnel TO-DC-MPLS inactivo durante la falla de IS-IS, con TO-DC-CLARO y TO-DC-GTD operativos. Fuente: captura propia del laboratorio. |
| 29 | [ev_export_error.png](ev_export_error.png) | ![](ev_export_error.png) | Fallas de exportación de EVE-NG por autenticación de consola (izquierda) y configuración de arranque de los nodos (derecha). Fuente: captura propia del laboratorio. |
| 29 | [ev_startup.png](ev_startup.png) | ![](ev_startup.png) | Fallas de exportación de EVE-NG por autenticación de consola (izquierda) y configuración de arranque de los nodos (derecha). Fuente: captura propia del laboratorio. |
