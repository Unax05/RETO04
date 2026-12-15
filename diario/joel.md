# Diario de Joel

<!--
Plantilla (copiar debajo, una entrada por sesión de trabajo, la más reciente arriba):

## [YYYY-MM-DD] — [VM o Servicio]
- **Hecho:** Qué se ha instalado o configurado y ya funciona.
- **Datos clave para el resto:** IPs, puertos abiertos, usuarios creados, rutas o cambios respecto a `CLAUDE.md`.
- **Pendiente / Bloqueos:** Qué falta o de qué compañero depende.

No incluir contraseñas, claves privadas ni archivos .env.
-->
## 2026-12-15 — SRV-01 (Rocky Linux: NGINX + MySQL + GLPI)
- **Hecho:**
  - VM creada en VirtualBox con Rocky Linux 10.3 Minimal y dos discos de 30 GB.
  - RAID 1 por software en los dos discos, comprobado en `[UU]`: `md126` para `/boot` y `md127` para el LVM.
  - LVM en el grupo `rlm`: `/` (9,3 GB), `/var` (14 GB) y `swap` (1,9 GB).
  - `biosboot` en ambos discos, necesario para que el arranque no dependa de uno solo.
  - NGINX, MySQL 8.4 y PHP-FPM 8.3 instalados con `dnf`.
  - GLPI 12.0.3 instalado como sistema de tickets y accesible desde el navegador.
- **Datos clave para el resto:**
  - Hostname: `srv-01`
  - IP actual: `172.16.45.39` (provisional, puede cambiar)
  - Acceso a GLPI: `http://172.16.45.39`
  - Puertos abiertos en el firewall: 22 (SSH) y 80 (HTTP)
  - Base de datos: `glpi`, usuario `user_glpi` (solo desde `localhost`)
  - Ruta de GLPI: `/var/www/glpi` (propietario `apache`, con el que corre PHP-FPM)
  - Configuración de NGINX: `/etc/nginx/conf.d/glpi.conf`
  - Ajustes de PHP: `/etc/php.d/99-glpi.ini`
  - SELinux en modo Enforcing: no desactivarlo
- **Pendiente / Bloqueos:**
  - Cambiar las contraseñas por defecto de GLPI y borrar `install/install.php`.
  - Crear el usuario administrador `joel` y el grupo `sysadmin`, y después bloquear root.
  - Asignar IP fija (depende de que nos den una libre del rango).
  - Bastionar SSH: solo clave, sin root y solo grupo `sysadmin`.
  - Crear los perfiles de GLPI: Super-Admin, Técnico y usuario base.
  - Publicar la web corporativa en NGINX.
  - Decidir en grupo si MySQL se queda en SRV-01 o va en un servidor aparte, porque la web del proyecto y el PDF no coinciden.
