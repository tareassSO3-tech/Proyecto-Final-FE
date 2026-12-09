# Plan de Direccionamiento IP y Topología Lógica

**Estudiante:** Manuel Eduardo Maria  
**Matrícula:** 2026-0519 (`20260519`)  
**Asignatura:** Fundamentos de Enrutamiento (FE TI-202 2026-C2)

---

## 1. Tabla General de Subredes y VLANs

| VLAN ID | Nombre | Red / Prefijo | Máscara | Gateway / VIP | Rango Excluido DHCP | Servidor DNS | Ubicación / Switch |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **2** | Servidores | `5.19.74.128/25` | `255.255.255.128` | `5.19.74.129` | `.129` – `.138` | `5.19.74.131` | `SMC1` / `SW3` (`Fa0/1-3`) |
| **3** | Empleados | `5.19.74.0/25` | `255.255.255.128` | `5.19.74.1` | `.1` – `.10` | `5.19.74.131` | `SMC1` / `SW3` (`Fa0/4-6`) |
| **4** | Finanzas | `5.19.75.0/27` | `255.255.255.224` | `5.19.75.1` | `.1` – `.10` | `5.19.74.131` | `SMC1` / `SW3` (`Fa0/9`) |
| **5** | TI | `5.19.75.64/27` | `255.255.255.224` | `5.19.75.65` | `.65` – `.74` | `5.19.74.131` | `SMC1` / `SW3` (`Fa0/12`) |
| **6** | WIFI | `5.19.72.0/23` | `255.255.254.0` | `5.19.72.1` | `.1` – `.10` | `5.19.74.131` | `SMC1` / `SW4` (`Gi0/2`, `Fa0/2-3`) |
| **7** | Nativa (Core) | N/A | N/A | N/A | N/A | N/A | Troncales `SMC1` ↔ `SW3` / `SW4` |
| **300** | Docentes/Estudiantes | `5.19.64.0/21` | `255.255.248.0` | `5.19.64.1` (HSRP) | `.1` – `.10` | `5.19.74.131` | `R1` / `R2` / `SW2` (`Fa0/5`) |
| **500** | Académicos | `5.19.75.32/27` | `255.255.255.224` | `5.19.75.33` (HSRP) | `.33` – `.42` | `5.19.74.131` | `R1` / `R2` / `SW1` (`Fa0/9`) |
| **777** | BlackHole | N/A | N/A | N/A | N/A | N/A | Puertos inactivos (`shutdown`) |
| **999** | Nativa (Acceso) | N/A | N/A | N/A | N/A | N/A | Troncales `R1`/`R2` ↔ `SW1`/`SW2` |

---

## 2. Enlaces Punto a Punto (WAN / Tránsito)

| Enlace | Red / Prefijo | Máscara | Dispositivo A (Interfaz / IP) | Dispositivo B (Interfaz / IP) |
| :--- | :--- | :--- | :--- | :--- |
| **R3-DHCP ↔ SMC1** | `5.19.75.96/30` | `255.255.255.252` | `R3-DHCP` (`g0/2/0`): `5.19.75.97` | `SMC1` (`g1/1/1`): `5.19.75.98` |
| **R3-DHCP ↔ R1** | `5.19.75.100/30` | `255.255.255.252` | `R3-DHCP` (`g0/0/0`): `5.19.75.101` | `R1` (`g0/0/0`): `5.19.75.102` |
| **R3-DHCP ↔ R2** | `5.19.75.104/30` | `255.255.255.252` | `R3-DHCP` (`g0/1/0`): `5.19.75.105` | `R2` (`g0/1/0`): `5.19.75.106` |
| **R3-DHCP ↔ ISP** | `209.165.200.224/29` | `255.255.255.248` | `R3-DHCP` (`g0/3/0`): `.225` | `ISP` (`g0/0/0`): `209.165.200.226` |

---

## 3. Direccionamiento por Dispositivo

### `R1` (Router Standby HSRP)
| Interfaz | VLAN / Descripción | Dirección IP | Máscara | Detalles |
| :--- | :--- | :--- | :--- | :--- |
| `g0/0.300` | VLAN 300 (Docentes/Estudiantes) | `5.19.64.2` | `255.255.248.0` | HSRP v2 VIP `5.19.64.1` \| Helper `5.19.75.101` |
| `g0/0.500` | VLAN 500 (Académicos) | `5.19.75.34` | `255.255.255.224` | HSRP v2 VIP `5.19.75.33` \| Helper `5.19.75.101` |
| `g0/0.999` | VLAN 999 (Nativa) | Sin IP | — | `encapsulation dot1q 999 native` |
| `g0/0/0` | Enlace P2P hacia `R3-DHCP` | `5.19.75.102` | `255.255.255.252` | Enlace serial/routed |

### `R2` (Router Activo HSRP)
| Interfaz | VLAN / Descripción | Dirección IP | Máscara | Detalles |
| :--- | :--- | :--- | :--- | :--- |
| `g0/1.300` | VLAN 300 (Docentes/Estudiantes) | `5.19.64.3` | `255.255.248.0` | HSRP v2 VIP `5.19.64.1` (`priority 150`, `preempt`) \| Helper `5.19.75.105` |
| `g0/1.500` | VLAN 500 (Académicos) | `5.19.75.35` | `255.255.255.224` | HSRP v2 VIP `5.19.75.33` (`priority 150`, `preempt`) \| Helper `5.19.75.105` |
| `g0/1.999` | VLAN 999 (Nativa) | Sin IP | — | `encapsulation dot1q 999 native` |
| `g0/1/0` | Enlace P2P hacia `R3-DHCP` | `5.19.75.106` | `255.255.255.252` | Enlace serial/routed |

### `R3-DHCP` (Router Central y Servidor DHCP)
| Interfaz | Descripción | Dirección IP | Máscara |
| :--- | :--- | :--- | :--- |
| `g0/0/0` | Conexión hacia `R1` | `5.19.75.101` | `255.255.255.252` |
| `g0/1/0` | Conexión hacia `R2` | `5.19.75.105` | `255.255.255.252` |
| `g0/2/0` | Conexión hacia `SMC1` | `5.19.75.97` | `255.255.255.252` |

### `SMC1` (Switch Multicapa Core)
| Interfaz | VLAN / Descripción | Dirección IP | Máscara | Detalles |
| :--- | :--- | :--- | :--- | :--- |
| `Vlan2` | VLAN Servidores | `5.19.74.129` | `255.255.255.128` | `ip helper-address 5.19.75.97` |
| `Vlan3` | VLAN Empleados | `5.19.74.1` | `255.255.255.128` | `ip helper-address 5.19.75.97` |
| `Vlan4` | VLAN Finanzas | `5.19.75.1` | `255.255.255.224` | `ip helper-address 5.19.75.97` |
| `Vlan5` | VLAN TI | `5.19.75.65` | `255.255.255.224` | `ip helper-address 5.19.75.97` |
| `Vlan6` | VLAN WIFI | `5.19.72.1` | `255.255.254.0` | `ip helper-address 5.19.75.97` |
| `g1/1/1` | Enlace Routed hacia `R3-DHCP` | `5.19.75.98` | `255.255.255.252` | `no switchport` |
| `Po1` (`g1/0/22-23`) | EtherChannel LACP hacia `SW3` | Trunk | — | Nativa VLAN 7 \| Permitidas `2,3,4,5,6,7` |
| `g1/0/24` | Troncal hacia `SW4` | Trunk | — | Nativa VLAN 7 \| Permitidas `6,7` |

---

## 4. Servidores e Infraestructura Adicional (Topología)

| Dispositivo | Dirección IP | Red / Subred | Rol |
| :--- | :--- | :--- | :--- |
| **Server-PT MAIL** | `5.19.74.130` | `5.19.74.128/25` (VLAN 2) | Correo interno |
| **Server-PT DNS-WEB_INTRANET** | `5.19.74.131` | `5.19.74.128/25` (VLAN 2) | DNS principal y Web/Intranet |
| **Server-PT FTP** | `5.19.74.132` | `5.19.74.128/25` (VLAN 2) | Transferencia de archivos |
| **Server-PT Google** | `8.8.8.8` | `8.8.8.0/24` (ISP) | Prueba de conectividad externa |
