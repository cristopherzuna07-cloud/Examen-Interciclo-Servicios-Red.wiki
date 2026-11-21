# Examen Interciclo: Administración y Servicios de Red en CentOS Stream

Documentación técnica integral de la implementación, aseguramiento (SELinux y Firewalld) y validación de servicios de red empresariales en un entorno Linux **CentOS Stream**.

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
## Índice de Navegación de la Wiki

## Índice de Navegación de la Wiki
1. [1. Arquitectura e Infraestructura Base](https://github.com/cristopherzuna07-cloud/Examen-Interciclo-Servicios-Red/wiki/Infraestructura-Base) — Configuración de red estática, hostname, seguridad base (SELinux/Firewalld) y política de respaldos.
2. [2. Servicio de Nombres de Dominio (DNS - BIND)](https://github.com/cristopherzuna07-cloud/Examen-Interciclo-Servicios-Red/wiki/Servicio-DNS) — Despliegue de zona directa e inversa para `zuna.lab` y pruebas de resolución.
3. [3. Servidor Web (Apache HTTPD)](https://github.com/cristopherzuna07-cloud/Examen-Interciclo-Servicios-Red/wiki/Servidor-Web) — Publicación de sitio web institucional, etiquetado de contexto SELinux y apertura de firewall.
4. [4. Administración Remota y Transferencia Segura (SSH y SCP)](https://github.com/cristopherzuna07-cloud/Examen-Interciclo-Servicios-Red/wiki/Administracion-Remota) — Endurecimiento de OpenSSH en puerto no estándar (`2222`) y transferencia de archivos con MobaXterm.