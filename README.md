# Examen-Final-Redes-ITLA

Proyecto final de Fundamentos de Enrutamiento (`FE TI-202 2026-C2`) en Cisco Packet Tracer: topología (`.pkt`), segmentación VLAN, enrutamiento inter-VLAN, redundancia HSRP, servicios DHCP, seguridad de capa 2, EtherChannel LACP y scripts CLI. **Manuel Eduardo Maria** (Matrícula: `2026-0519`)[cite: 2, 3]

## Descripción del Proyecto

Este proyecto consiste en el diseño, implementación y verificación de una infraestructura de red empresarial simulada en **Cisco Packet Tracer** para el **ITLA** (Prof. Onel Luis Pelegrino), integrando segmentación mediante VLANs, enrutamiento estático y entre VLANs, alta disponibilidad con HSRP, asignación dinámica vía DHCP, seguridad perimetral en switches y conectividad inalámbrica gestionada mediante WLC y APs (`AP-BIBLIOTECA` y `AP-LOBBY`)[cite: 2, 3].

## Alcance técnico implementado

* **Conmutación, Agregación y STP:** Segmentación en `SMC1`, `SW1`, `SW2`, `SW3` y `SW4` (incluyendo VLANs de datos, gestión/nativa y `blackhole` `777`), agregación de enlaces **LACP** (`channel-group 1` / `po1`) y `SW2` configurado como **Root Primary** (`spanning-tree vlan 300,500,999 root primary`)[cite: 2, 3].
* **Enrutamiento Estático y Redundancia HSRP:** Enrutamiento estático entre `SMC1`, `R1`, `R2`, `R3-DHCP` y salida predeterminada (`0.0.0.0/0`) hacia el ISP (`209.165.200.226`), junto con **HSRP** (`standby version 2`) en `R1` y `R2` para las VLANs `300` y `500`, donde `R2` actúa como **Router Activo** (`priority 150`, `preempt`)[cite: 2, 3].
* **Servicios DHCP y DNS:** Pools DHCP configurados en `R3-DHCP` para las VLANs `2`, `3`, `4`, `5`, `6`, `300` y `500` con servidor DNS `5.19.74.131`, direcciones excluidas y `ip helper-address` hacia `5.19.75.97` (desde `SMC1`), `5.19.75.101` (desde `R1`) y `5.19.75.105` (desde `R2`)[cite: 2, 3].
* **Seguridad en Capa 2 y Acceso Remoto:** **SSHv2** (`itla.local`, usuarios `Admin` y `20260519`) y banners con nombre y matrícula en los equipos; **DHCP Snooping**, **Dynamic ARP Inspection (DAI)**, **Port-Security** (`sticky`, `violation shutdown`), **PortFast**, **BPDU Guard** y puertos no utilizados en `shutdown` / VLAN `777`[cite: 2, 3].
* **Topología, Scripts y Evidencias:** Respaldo de configuraciones CLI por dispositivo, archivo `.pkt` de Packet
