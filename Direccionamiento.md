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
|
