# Contexto del Proyecto: RETO04 (Despliegue Infraestructura ASIR)

## 1. Objetivo y Contexto
Despliegue en máquinas virtuales de la infraestructura corporativa de una empresa de servicios de infraestructura, auditorías de red y alojamiento seguro de servidores.
- **Estado general:** Fase de diseño completada. Inicio del despliegue real en máquinas virtuales.
- **Equipo (Administradores del dominio / `sysadmin`):** Joel, Unax, Hugo e Iker.

## 2. Topología de Red y VLANs
- **WAN / ISP:** `10.0.0.0/30` (R-CORE `.1`, R-ISP `.2`) | Red Teletrabajo externa: `200.0.0.0/24` (Laptop `.1`).
- **DMZ:** `172.16.0.0/24` (SW-DMZ)
- **VLAN 10 (ADMIN):** `192.168.10.0/24` — Dirección, Contabilidad, RRHH, Secretaría.
- **VLAN 20 (SISTEMAS):** `192.168.20.0/24` — Admin. Sistemas, Redes/Seguridad, Desarrollador, Helpdesk.
- **VLAN 30 (COMERCIAL):** `192.168.30.0/24` — Gestores comerciales, Atención al cliente.
- **VLAN 40 (INVITADOS):** `192.168.40.0/24` — Visitas y dispositivos personales (sin acceso a dominio ni carpetas).
- **VLAN 50 (SERVIDORES):** `192.168.50.0/24` — Servidores internos (SW-SERVIDORES).
- **VLAN 99 (GESTIÓN):** `192.168.99.0/24` — Gestión exclusiva de switches: SW-CENTRAL (`.1`), SW-SERVIDORES (`.2`), SW-USUARIOS (`.3`).

## 3. Inventario de Servidores (Rocky Linux Minimal)
Todos los servidores usan **Rocky Linux (ISO Minimal, sin GUI)**, instalación por `dnf` (BaseOS, AppStream, EPEL) y **SELinux activo**. Puestos cliente: **Windows 11**.

| Servidor | Red / VLAN | IP Fija | Servicio Principal | RAID | Responsable | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| WEB-NGINX | DMZ | `172.16.0.1` | Web corporativa (NGINX) | RAID 1 | TODO | Pendiente VM |
| OPENVPN | DMZ | `172.16.0.2` | Acceso remoto VPN (certificados) | RAID 1 | TODO | Pendiente VM |
| DNS-DHCP | VLAN 50 | `192.168.50.1` | DNS local y DHCP | RAID 1 | TODO | Pendiente VM |
| SAMBA | VLAN 50 | `192.168.50.2` | Samba AD DC y archivos (AGDLP) | RAID 1 + RAID 5 | TODO | Pendiente VM |
| MYSQL | VLAN 50 | `192.168.50.3` | Base de datos relacional (MySQL) | RAID 1 + RAID 5 | TODO | Pendiente VM |
| NAS | VLAN 50 | `192.168.50.4` | Backups centralizados | RAID 5 | TODO | Pendiente VM |
| NAGIOS | VLAN 50 | `192.168.50.5` | Monitorización (Nagios) | RAID 1 + RAID 5 | TODO | Pendiente VM |
| GLPI | VLAN 50 | `192.168.50.6` | Ticketing (GLPI) | RAID 1 | TODO | Pendiente VM |

### Esquema de Particionado (LVM obligatorio en servidores)
- `/boot`: 1 GB.
- `/` (Raíz): Solo SO y binarios.
- `/var`: Volumen lógico aislado (obligatorio para web NGINX, bases de datos MySQL y logs de Nagios).
- `swap`: Partición dedicada.
- `/datos` o `/srv`: Volumen lógico de gran capacidad (exclusivo para SAMBA y NAS).

## 4. Estructura de Base de Datos (MySQL - `192.168.50.3`)
Tablas definidas en el modelo relacional:
- `Departamentos` (`id_departamento`, `nombre_departamento`, `vlan_asociada`)
- `Equipos_Red` (`id_equipo_red`, `id_departamento` FK, `nombre_dispositivo`, `tipo_equipo`, `ip_gestion`)
- `Empleados` (`id_empleado`, `id_departamento` FK, `nombre`, `puesto`, `email`, `telefono`)
- `Inventario_Puestos` (`id_puesto_hw`, `id_empleado` FK, `tipo_equipo`, `so_puesto`, `ip_puesto`, `numero_serie`)
- `Servidores` (`id_servidor`, `nombre_servidor`, `ip_privada`, `so_instalado`, `servicio_principal`, `ubicacion_dmz`)
- `Copias_Seguridad` (`id_backup`, `id_servidor` FK, `tipo_backup`, `frecuencia`, `destino_nas`)
- `Clientes` (`id_cliente`, `razon_social`, `cif`, `email`, `telefono`, `direccion`)
- `Servicios` (`id_servicio`, `nombre_servicio`, `precio_base`)
- `Contratos` (`id_contrato`, `id_cliente` FK, `id_servicio` FK, `fecha_inicio`, `fecha_fin`, `estado`)
- `Facturas` (`id_factura`, `id_cliente` FK, `id_contrato` FK, `importe_total`, `fecha_emision`, `estado_pago`)
- `Tickets_Incidencias` (`id_ticket`, `id_cliente` FK, `id_empleado` FK, `id_servidor` FK, `asunto`, `prioridad`, `estado`)

*Regla de cuentas BBDD:* No usar `root` desde aplicaciones. Crear usuarios dedicados con permisos DDL/DML limitados (`user_glpi`, `user_nagios`, etc.).

## 5. Seguridad, Usuarios y Bastionado (Obligatorio)
- **Samba AD DC (AGDLP):**
  - Nomenclatura de cuentas: `inicial_nombre.apellido`.
  - Grupos Globales: `GG_Direccion_Admin` (VLAN 10), `GG_Sistemas_Operaciones` (VLAN 20), `GG_Comercial_Marketing` (VLAN 30).
  - Grupos Dominio Local: `DL_Carpeta_*_RW` / `DL_Carpeta_*_RO`. Sin permisos de denegación explícitos. Dirección tiene solo lectura en Comercial.
- **SSH en Rocky Linux (`/etc/ssh/sshd_config.d/`):**
  - Solo claves `ed25519` (contraseñas deshabilitadas).
  - `PermitRootLogin no`. Acceso restringido al grupo `sysadmin` (con `sudo`).
  - Desactivar X11, port forwarding y agent forwarding.
  - `firewalld`: puerto 22 permitido **solo** desde VLAN 20 (`192.168.20.0/24`) y subred VPN + **Fail2ban** activo.
- **OpenVPN (`172.16.0.2`):**
  - Autenticación por certificados digitales únicos por trabajador (revocables).
  - Enrutamiento por perfil: Comerciales solo acceden a GLPI; Administradores acceden a VLAN 20, VLAN 50 y VLAN 99. Sin VPN desde exterior solo se ve la web (`172.16.0.1`).
- **Dispositivos de red (Cisco):** SSH v2 (RSA 2048), Telnet deshabilitado, gestión en VLAN 99 con ACL en líneas VTY permitiendo solo VLAN 20 y VPN.

## 6. Reglas del Equipo para Claude
- **Diarios de seguimiento:** Antes de responder o proponer configuraciones, leer siempre los archivos de `diario/` (`joel.md`, `unax.md`, `hugo.md`, `iker.md`) para conocer el estado real de las VMs de cada integrante y detectar posibles incongruencias con este documento (IPs, puertos, usuarios, rutas). Si se detecta alguna, avisarlo antes de continuar.
- Documentación y mensajes de commit en **español**; identificadores de código, scripts y configuración en **inglés**.
- **Nunca** subir archivos `.env`, claves privadas ni contraseñas al repositorio.
- Antes de proponer configuraciones, verificar que no contradicen las IPs, VLANs, rutas LVM ni reglas de firewall de este documento.
- **Pendiente por definir:** Nombre definitivo de la empresa y dominio interno (ej. `empresa.local`).

## 7. Estado Actual y Decisiones Técnicas
| Fecha | Integrante | Cambio / Decisión |
| :--- | :--- | :--- |
| 2026-12-15 | Equipo | Carga inicial de arquitectura base desde documentación RETO03/RETO04. |
| 2026-12-15 | Equipo | Cerradas definiciones clave: Nagios para monitorización (`192.168.50.5`), VLAN 99 para gestión de switches y GLPI para ticketing (`192.168.50.6`). |
