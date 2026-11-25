# Respaldos de Configuración y Buenas Prácticas

Como medida preventiva antes de modificar los archivos críticos de red y servicios del servidor **`srv-zuna-rodriguez`** (`192.168.0.10`), se creó un directorio centralizado en `/root/backups_interciclo/` para almacenar copias íntegras con marca de tiempo de cada configuración original.

---

## 1. Creación del Directorio de Respaldos

```bash
mkdir -p /root/backups_interciclo
chmod 700 /root/backups_interciclo
```

---

## 2. Inventario de Archivos Respaldados

| Servicio / Módulo | Archivo Original | Copia de Respaldo | Fecha y Hora | Tamaño |
| :--- | :--- | :--- | :--- | :--- |
| **Acceso Remoto (SSH)** | `/etc/ssh/sshd_config` | `sshd_config.2026-11-20_1753.bak` | 20 nov, 17:53 | 3.6 KB |
| **DNS (BIND)** | `/etc/named.conf` | `named.conf.2026-11-21_0755.bak` | 21 nov, 07:55 | 1.7 KB |
| **Web (Apache)** | `/etc/httpd/conf/httpd.conf` | `httpd.conf.2026-11-21_0821.bak` | 21 nov, 08:21 | 12 KB |

---

## 3. Evidencia de Verificación en el Servidor

Comprobación mediante `ls -lh /root/backups_interciclo/` demostrando los permisos, fechas previas a la configuración y tamaños de los respaldos almacenados en el servidor: