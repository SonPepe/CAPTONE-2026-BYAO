# Imágenes de los nodos

Las imágenes no se publican porque sus licencias no permiten redistribuirlas. Esta tabla indica qué imagen usa cada nodo y dónde se obtiene.

| Nodo | Imagen | Origen | Carpeta en EVE-NG |
|---|---|---|---|
| FortiGate (4 nodos) | FortiGate VM64-KVM, FortiOS 6.2.3 | Portal de soporte de Fortinet, descargas de imágenes VM para KVM; licencia de evaluación | `/opt/unetlab/addons/qemu/fortinet-FGT-v6.2.3/virtioa.qcow2` |
| Routers (8 nodos) | Cisco IOSv 15.9 | Cisco Modeling Labs (imágenes de referencia) | `/opt/unetlab/addons/qemu/vios-<versión>/virtioa.qcow2` |
| Switches (4 nodos) | Cisco IOSvL2 15.2 | Cisco Modeling Labs (imágenes de referencia) | `/opt/unetlab/addons/qemu/viosl2-<versión>/virtioa.qcow2` |
| Workstation-01 | Windows | Imagen propia del equipo | `/opt/unetlab/addons/qemu/win-<versión>/virtioa.qcow2` |

EVE-NG reconoce el tipo de nodo por el prefijo de la carpeta (`fortinet-`, `vios-`, `viosl2-`, `win-`). Después de copiar las imágenes, ejecute:

```
/opt/unetlab/wrappers/unl_wrapper -a fixpermissions
```

> Pendiente: confirmar los nombres exactos de las carpetas con `ls /opt/unetlab/addons/qemu/` en la máquina de EVE-NG.
