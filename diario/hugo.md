# Diario de Hugo

## 2026-12-15 — SRV-03 (Rocky Linux: NAS + Nagios)
- **Hecho:**
  - VM creada en VirtualBox con 4 GB de RAM, 2 CPU y adaptador puente.
  - ISO usada: Rocky Linux 10.2 Minimal (`Rocky-10.2-x86_64-minimal.iso`), en el controlador IDE.
  - Cinco discos virtuales en el controlador SATA (`SRV-03-1.vdi` a `SRV-03-5.vdi`, Port Count 5): dos de 30 GB para el RAID 1 del sistema y tres de 20 GB para el RAID 5 de datos.
  - Instalador arrancado y los 5 discos seleccionados en *Destino de la instalación* con particionado personalizado.
  - Pruebas de particionado en `/boot` (RAID1, xfs) y `BIOS Boot` de 2 MiB en `sda` y `sdb`, pero se borraron por error y hay que rehacerlas.
  - Estado de la VM guardado a mitad del instalador. **La instalación aún no ha empezado**, porque el instalador no aplica nada hasta pulsar *Comenzar instalación*.
- **Datos clave para el resto:**
  - Hostname previsto: `srv-03`.
  - IP prevista en clase: `172.16.45.79/24` (la última de mi rango, aún sin configurar). Es una adaptación al entorno de clase; las IPs del diseño (`192.168.50.4` NAS y `192.168.50.5` Nagios) no cambian en `CLAUDE.md`.
  - En clase, NAS y Nagios compartirán esa IP.
  - Esta VM aloja solo **NAS + Nagios (VLAN 50)**. OpenVPN irá en otra VM (DMZ).
  - Discos previstos:
    - `sda` y `sdb` (30 GB): `BIOS Boot` de 2 MiB en cada uno, `/boot` de 1 GiB en RAID 1 y un RAID 1 como volumen físico LVM.
    - `sdc`, `sdd` y `sde` (20 GB): RAID 5 con LVM para `/datos`.
  - Esquema LVM previsto en el grupo `rlm`: `/` 9 GiB, `/var` 12 GiB y `swap` 2 GiB, con unos 5 GiB libres para ampliar `/var` (logs de Nagios).
  - Incongruencia con Joel: él usó Rocky 10.3 y yo 10.2. Se actualizará con `dnf update` tras instalar.
  - Aprendizaje del instalador: si el LVM o un RAID muestra "sda y otros 4" en *Dispositivo(s)*, está usando los 5 discos. Hay que dejar solo `sda` y `sdb` con **Modificar…**. En la lista de sistemas de archivos no aparece "Volumen físico (LVM)" si el punto de montaje está relleno.
- **Pendiente / Bloqueos:**
  - Rehacer el particionado: `BIOS Boot` en `sda` y `sdb`, `/boot` en RAID 1 y el RAID 1 con LVM (`rlm`) con `/`, `/var` y `swap`. Hay que comprobar que el RAID 1 queda solo en `sda` y `sdb`.
  - Crear el RAID 5 en `sdc`, `sdd` y `sde` con el volumen `/datos` para los backups.
  - Configurar la red: necesito la **puerta de enlace y el DNS** de la red de clase (`ipconfig /all`) y comprobar con `ping` que `172.16.45.79` está libre.
  - Crear el usuario administrador y el grupo `sysadmin`, y bloquear root.
  - Bastionar SSH (solo claves `ed25519`, sin root, solo grupo `sysadmin`), con `firewalld` y Fail2ban permitiendo el puerto 22 solo desde `172.16.45.0/24`.
  - Dejar SELinux en Enforcing.
  - Instalar y configurar los servicios NAS (backups) y Nagios.
  - Decisión de grupo: dónde va OpenVPN y si SRV-01 y SRV-03 mezclan zonas DMZ y VLAN 50. Anotarlo en la sección 6 de `CLAUDE.md` ("Pendiente por definir").
