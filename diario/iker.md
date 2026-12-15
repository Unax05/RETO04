# Diario de Iker

## 2026-12-15 — PC-DIR-01 (Cliente Windows 11 Pro, VLAN 10)
- **Hecho:**
  - VM creada en VirtualBox con Windows 11 Pro (edición necesaria para unirse al dominio Samba AD DC y aplicar GPO).
  - Equipo renombrado a `PC-DIR-01`. Cuenta local de trabajo: `adminlocal`.
  - Adaptador de red en modo Red interna, con nombre `vlan10`.
  - IP estática temporal configurada y comprobada con `ipconfig /all`:
    `192.168.10.50/24`, DNS `192.168.50.1`, DHCP deshabilitado.
  - Puerta de enlace IPv4 corregida: faltaba y se añadió con `New-NetRoute`
    (`0.0.0.0/0` hacia `192.168.10.254`, ruta persistente).
  - Instalados Microsoft Edge y OpenVPN Connect. OpenSSH cliente viene incluido en Windows 11.
  - Los adaptadores `Conexión de área local` (TAP) y `OpenVPN Connect DCO Adapter` aparecen desconectados. Es normal, los crea OpenVPN Connect.
- **Datos clave para el resto:**
  - Hostname: `PC-DIR-01`
  - IP: `192.168.10.50` (provisional). Se evitó `192.168.10.1` porque es la primera del pool DHCP de la VLAN 10.
  - Gateway: `192.168.10.254` | DNS: `192.168.50.1`
  - Red interna de VirtualBox: `vlan10`
  - Según el diseño y la ACL, desde VLAN 10 solo se accede a DHCP/DNS, Samba y GLPI, y a la web `172.16.0.1`. No hay SSH a servidores desde esta VLAN.
  - El diseño de red (`diseñoo_red.pdf`) fija el dominio `zabal.local`, pero `CLAUDE.md` lo sigue marcando como pendiente. Hay que actualizarlo.
  - Joel montó `srv-01` (NGINX + MySQL + GLPI en una sola VM, IP provisional `172.16.45.39`), que no coincide con las VMs separadas de `CLAUDE.md`. Está por decidir en grupo.
- **Pendiente / Bloqueos:**
  - Falta una captura final de `Get-NetIPConfiguration` que muestre `IPv4DefaultGateway: 192.168.10.254`.
  - Hacer snapshot "Cliente-VLAN10-red-configurada".
  - Bloqueado por los compañeros: no hay router/gateway virtual en la red interna `vlan10`, así que `ping 192.168.10.254` fallará hasta que lo haya. Hay que acordar cómo se simula el enrutamiento entre VLANs.
  - Depende de DNS-DHCP (`192.168.50.1`): pasar la tarjeta a DHCP automático y comprobar que `nslookup samba.zabal.local` resuelve a `192.168.50.2`.
  - Depende de Samba AD DC (`192.168.50.2`): unir el equipo a `zabal.local`, iniciar sesión con una cuenta `inicial_nombre.apellido` de `GG_Direccion_Admin` y comprobar que las GPO mapean las unidades de red.
  - Depende de OpenVPN (`172.16.0.2`): importar el certificado `.ovpn` y probar desde la red externa `200.0.0.0/24`.
  - Documentar las pruebas de ACL de la VLAN 10: permitido a DNS-DHCP, Samba, GLPI y web; bloqueado a MySQL, NAS, Nagios y SSH.
