# SRV-01: instalación de Rocky Linux, NGINX, MySQL y GLPI

- **Fecha:** 2026-12-15
- **Responsable:** Joel
- **Servicios:** NGINX, MySQL, PHP-FPM y GLPI (ticketing)

> Este documento no contiene contraseñas. Donde aparece `<CONTRASEÑA_...>` hay que poner la real al ejecutar el comando, sin guardarla en el repositorio.

## 1. Resumen

| Elemento | Valor |
|---|---|
| Hostname | `srv-01` |
| Sistema operativo | Rocky Linux 10.3 Minimal (sin entorno gráfico) |
| Virtualización | VirtualBox, arranque BIOS (EFI desactivado) |
| Discos | 2 de 30 GB en RAID 1 |
| IP | `172.16.45.39` (provisional) |
| Servidor web | NGINX |
| Base de datos | MySQL 8.4 |
| PHP | 8.3 con PHP-FPM |
| Ticketing | GLPI 12.0.3 |
| Acceso a GLPI | `http://172.16.45.39` |

## 2. Máquina virtual

- 2 CPU y 4 GB de RAM (valores recomendados).
- Dos discos de 30 GB en el controlador SATA.
- EFI desactivado.
- La CPU del equipo anfitrión debe ser x86-64-v3, requisito de Rocky Linux 10.

## 3. Particionado, RAID 1 y LVM

Se configura en el instalador: **Destino de la instalación**, los dos discos marcados, configuración **Personalizada** y esquema **LVM**.

| Punto de montaje | Tamaño | Tipo | Dispositivo |
|---|---|---|---|
| `biosboot` | 1 MiB | Partición estándar | `sda1` |
| `biosboot` | 1 MiB | Partición estándar | `sdb1` |
| `/boot` | 953 MiB | RAID 1 | `md126` (`sda3` + `sdb3`) |
| `/` | 9,3 GiB | LVM sobre RAID 1 | `rlm-root` en `md127` |
| `/var` | 14 GiB | LVM sobre RAID 1 | `rlm-var` en `md127` |
| `swap` | 1,9 GiB | LVM sobre RAID 1 | `rlm-swap` en `md127` |

`md127` está formado por `sda2` + `sdb2` y contiene el grupo de volúmenes `rlm`.

Pasos:

1. Crear los puntos de montaje con el botón **+**.
2. En `/boot`, elegir tipo de dispositivo **RAID** y nivel **RAID1**.
3. En `/`, pulsar **Modificar** en el grupo de volúmenes, marcar los dos discos y elegir **RAID1**. Se aplica también a `/var` y `swap`, porque comparten grupo.
4. Crear un segundo `biosboot` y asignarlo solo a `sdb`.

**Por qué este diseño**

- **RAID 1:** el servicio sigue funcionando si falla un disco.
- **`/var` aparte:** contiene GLPI, las bases de datos de MySQL y los registros. Si se llena, no bloquea la raíz.
- **LVM:** permite ampliar los volúmenes más adelante.

**Incidencia resuelta:** el instalador avisó de que faltaba una partición `biosboot` en `sdb`. Con `/boot` en RAID 1 hace falta una en cada disco.

Comprobación:

```bash
lsblk
cat /proc/mdstat
```

Resultado: `md126` y `md127` en `[2/2] [UU]`, es decir, con los dos discos sincronizados.

## 4. Preparación del sistema

```bash
sudo dnf update -y
sudo dnf install -y nano wget tar bash-completion policycoreutils-python-utils
```

## 5. Instalación de los servicios

```bash
sudo dnf install -y nginx mysql8.4-server \
  php-cli php-fpm php-mysqlnd php-gd php-intl php-mbstring php-xml php-bcmath \
  php-ldap php-opcache php-pecl-zip
sudo systemctl enable --now nginx mysqld php-fpm
```

## 6. MySQL

```bash
sudo mysql_secure_installation
sudo mysql -u root -p
```

```sql
CREATE DATABASE glpi CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'user_glpi'@'localhost' IDENTIFIED BY '<CONTRASEÑA_USER_GLPI>';
GRANT ALL PRIVILEGES ON glpi.* TO 'user_glpi'@'localhost';
EXIT;
```

`user_glpi` solo tiene permisos sobre la base de datos `glpi` y solo puede conectarse desde el propio servidor.

## 7. GLPI

```bash
cd /tmp
wget https://github.com/glpi-project/glpi/releases/download/12.0.3/glpi-12.0.3.tgz
sudo tar -xzf glpi-12.0.3.tgz -C /var/www/
sudo chown -R apache:apache /var/www/glpi
```

El propietario es `apache` aunque el servidor web sea NGINX, porque PHP-FPM se ejecuta con ese usuario en Rocky Linux.

## 8. SELinux

SELinux se mantiene en modo **Enforcing**.

```bash
sudo semanage fcontext -a -t httpd_sys_rw_content_t "/var/www/glpi/(config|files|marketplace)(/.*)?"
sudo restorecon -R /var/www/glpi
sudo setsebool -P httpd_can_network_connect on
sudo setsebool -P httpd_can_network_connect_db on
sudo setsebool -P httpd_can_sendmail on
```

| Ajuste | Para qué sirve |
|---|---|
| `httpd_sys_rw_content_t` | Permite a GLPI escribir solo en `config`, `files` y `marketplace` |
| `httpd_can_network_connect` | Conexiones de red salientes desde PHP |
| `httpd_can_network_connect_db` | Conexión con una base de datos en otro servidor |
| `httpd_can_sendmail` | Envío de avisos por correo |

## 9. PHP

Archivo `/etc/php.d/99-glpi.ini`:

```ini
upload_max_filesize = 20M
post_max_size = 20M
max_execution_time = 60
max_input_vars = 5000
memory_limit = 256M
session.cookie_httponly = On
date.timezone = Europe/Madrid
```

## 10. NGINX

Archivo `/etc/nginx/conf.d/glpi.conf`:

```nginx
server {
    listen 80 default_server;
    server_name srv-01.local;
    root /var/www/glpi/public;
    client_max_body_size 20M;

    location / {
        try_files $uri /index.php$is_args$args;
    }

    location ~ ^/index\.php$ {
        fastcgi_pass unix:/run/php-fpm/www.sock;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }
}
```

La raíz web es `public`, así que `config` y `files` no son accesibles desde el navegador.

```bash
sudo nginx -t
sudo systemctl restart php-fpm nginx
```

## 11. Firewall

```bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
sudo firewall-cmd --list-services
```

## 12. Instalador web de GLPI

1. Abrir `http://172.16.45.39` en el navegador.
2. Revisar los requisitos. Salieron dos avisos no obligatorios: la extensión `sodium` no instalada (GLPI trae un sustituto) y dos ajustes de SELinux, cubiertos en el apartado 8.
3. Configurar la conexión:
   - Servidor SQL: `localhost`
   - Usuario SQL: `user_glpi`
   - Contraseña: la definida en el apartado 6
   - Base de datos: `glpi`
4. Esperar a que se creen las tablas.

Resultado: la pantalla de acceso de GLPI carga correctamente.

## 13. Comprobaciones

```bash
cat /etc/rocky-release
cat /proc/mdstat
systemctl is-active nginx mysqld php-fpm
getenforce
sudo firewall-cmd --list-services
ip -br a
```

## 14. Solución de problemas

| Síntoma | Qué revisar |
|---|---|
| Error 502 | `sudo systemctl status php-fpm` |
| Error 403 o de permisos | `sudo ausearch -m avc -ts recent` |
| Otro error web | `sudo tail /var/log/nginx/error.log` |
| "Access denied" en MySQL | Usuario y contraseña de `user_glpi` |

## 15. Pendiente

**Seguridad de GLPI**

- [ ] Cambiar las contraseñas de `glpi`, `tech`, `normal` y `post-only`.
- [ ] Borrar el instalador:

```bash
sudo rm /var/www/glpi/install/install.php
```

**Usuarios del sistema**

- [ ] Crear el grupo `sysadmin` y el usuario `joel`:

```bash
groupadd sysadmin
useradd -m -G wheel,sysadmin joel
passwd joel
```

- [ ] Comprobar `sudo whoami` con `joel` y, solo si responde `root`, bloquear root:

```bash
sudo passwd -l root
```

**Resto**

- [ ] Asignar una IP fija.
- [ ] Bastionar SSH: solo clave, sin root y solo grupo `sysadmin`.
- [ ] Crear los perfiles de GLPI: Super-Admin, Técnico y usuario base.
- [ ] Publicar la web corporativa en NGINX.
- [ ] Decidir si MySQL se queda en SRV-01 o pasa a un servidor aparte.
