# Examen-Final-Redes

Proyecto final de redes en Cisco Packet Tracer: topología (`.pkt`), segmentación VLAN, redundancia/enrutamiento, seguridad de capa 2, configuración de WLC/WLANs y scripts de routers y switches. Manuel Eduardo Maria (Matrícula: `[TU_MATRICULA]`)

## Descripción del Proyecto

Este proyecto consiste en el diseño, implementación y verificación de una infraestructura de red empresarial simulada en **Cisco Packet Tracer**, integrando segmentación mediante VLANs, enrutamiento inter-VLAN, alta disponibilidad y enrutamiento, servicios DHCP, seguridad perimetral en switches y conectividad inalámbrica gestionada a través de un Wireless LAN Controller (**WLC**).

## Alcance técnico implementado

* **Conmutación y Segmentación (Capa 2 y Capa 3):** Configuración de VLANs (`[VLAN_INICIO]` a `[VLAN_FIN]`) en switches de acceso (`SW1`–`SW4`) y enrutamiento inter-VLAN mediante interfaces virtuales (**SVI**) o subinterfaces en el switch multicapa `SMC1`.
* **Enrutamiento, Redundancia y Conectividad WAN:** Configuración de enrutamiento y redundancia entre `SMC1`, `R1`, `R2` y `[ROUTER_DHCP_O_EDGE]` (incluyendo HSRP/rutas estáticas según la topología) para garantizar conectividad entre subredes internas, servidores (`[SUBRED_SERVIDORES_CIDR]`) y salida hacia Internet (`8.8.8.8`).
* **Seguridad en Capa 2 y Servicios:** Implementación de medidas como `Port-Security`, `DHCP Snooping` e `Inspection` en puertos de acceso/troncales junto con asignación dinámica de direcciones IP mediante DHCP.
* **Infraestructura Inalámbrica (WLC):** Implementación de redes WLAN (`[WLAN_1]`, `[WLAN_2]`, `[WLAN_3]`) en el segmento `[SUBRED_WLAN_CIDR]` con autenticación `WPA2-PSK` y gestión centralizada de puntos de acceso (`[AP_1]`, `[AP_2]`).
* **Documentación y Scripts:** Respaldo ordenado de las configuraciones CLI por dispositivo dentro de la carpeta `SCRIPTS/` junto con el archivo de topología (`.pkt`) y capturas de verificación en `assets/`.

## Tabla de Direccionamiento (Resumen)

| Segmento / Dispositivo | Red / Subred | Gateway / VIP | Notas |
| :--- | :--- | :--- | :--- |
| VLAN / Red Usuarios | `[192.168.X.0/XX]` | `[192.168.X.1]` | Acceso cableado |
| Red Inalámbrica (WLC) | `[SUBRED_WLAN_CIDR]` | `[GATEWAY_WLAN]` | WLANs con WPA2-PSK |
| Servidores | `[SUBRED_SERVIDORES_CIDR]` | `[GATEWAY_SERVIDORES]` | Servicios internos |
| Enlace WAN / ISP | `[RED_WAN_CIDR]` | `[NEXT_HOP_ISP]` | Salida a `8.8.8.8` |
