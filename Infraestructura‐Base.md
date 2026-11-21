
# 1. Arquitectura e Infraestructura Base

## 1.1. Identidad del Servidor, Direccionamiento IP y Conectividad
Se estableció una identidad única para el nodo servidor (`srv-zuna-rodriguez`), una dirección IPv4 estática (`192.168.0.10/24`) y se verificó la conectividad externa mediante pruebas ICMP:

    hostnamectl set-hostname srv-zuna-rodriguez
    whoami && hostname && ip -4 addr show enp0s3
    ping -c 10 8.8.8.8

### Evidencia 1: Verificación de Hostname, IP Estática y Conectividad
![Estado inicial de red y conectividad](https://raw.githubusercontent.com/cristopherzuna07-cloud/Examen-Interciclo-Servicios-Red/main/evidencias/1.png)

---

## 1.2. Política de Respaldos, SELinux y Zona de Firewall
Antes de modificar cualquier archivo de configuración crítico, se creó el directorio de respaldos preventivos en `/root/backups_interciclo` y se auditó el estado obligatorio de **SELinux** (`Enforcing`) junto con la zona activa de **Firewalld** (`public`):

    mkdir -p /root/backups_interciclo
    getenforce
    firewall-cmd --get-default-zone

### Evidencia 2: Directorio de Respaldos, SELinux y Firewalld
![Verificación de SELinux y Firewalld](https://raw.githubusercontent.com/cristopherzuna07-cloud/Examen-Interciclo-Servicios-Red/main/evidencias/2.png)