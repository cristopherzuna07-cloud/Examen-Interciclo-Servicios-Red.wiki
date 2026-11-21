# Examen Interciclo: Administración y Servicios de Red en CentOS Stream

Documentación técnica integral de la implementación, aseguramiento (**SELinux** y **Firewalld**) y validación de servicios de red empresariales en un entorno Linux **CentOS Stream**.

## Equipo de Trabajo
* **Integrantes:** Cristopher Zuña & Fabian Rodriguez
* **Asignatura:** Administración de Sistemas / Servicios de Red
* **Sistema Operativo Servidor:** CentOS Stream
* **Sistema Operativo Cliente:** Windows 10/11 (CMD, Navegador Web y MobaXterm)

## Parámetros de Red e Infraestructura

| Parámetro | Valor Configurado |
| :--- | :--- |
| **Hostname del Servidor** | `srv-zuna-rodriguez` |
| **Dirección IPv4 Estática** | `192.168.0.10/24` |
| **Dominio Local Autorizado** | `zuna.lab` |
| **FQDN Servidor Web** | `web.zuna.lab` (`http://web.zuna.lab`) |
| **FQDN Administración Remota** | `ssh.zuna.lab` (Puerto TCP `2222`) |
| **Estado de SELinux** | `Enforcing` (Política `targeted`) |

## Matriz de Servicios, Puertos y Políticas de Seguridad

| Servicio | Demonio | Protocolo / Puerto | Regla Firewalld | Contexto / Política SELinux |
| :--- | :--- | :--- | :--- | :--- |
| **Resolución de Nombres (DNS)** | `named` (BIND) | TCP/UDP `53` | `--add-service=dns` | `named_zone_t` (`/var/named/zuna.lab.zone`) |
| **Servidor Web (HTTP)** | `httpd` (Apache) | TCP `80` | `--add-service=http` | `httpd_sys_content_t` (`/var/www/html`) |
| **Administración Remota (SSH/SCP)** | `sshd` (OpenSSH) | TCP `2222` | `--add-port=2222/tcp` | `ssh_port_t` (Puerto personalizado `2222`) |

> **Nota de Auditoría:** Todas las configuraciones críticas fueron respaldadas preventivamente en `/root/backups_interciclo/` antes de su modificación y validadas desde un nodo cliente Windows mediante `nslookup`, navegador web y **MobaXterm**. Utilice el panel lateral derecho (**Pages**) para navegar por cada módulo técnico y sus evidencias.