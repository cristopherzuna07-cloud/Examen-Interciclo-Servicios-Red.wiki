# 2. Servicio de Nombres de Dominio (DNS - BIND)

## 2.1. Validación de Configuración y Arranque del Servicio
Se instaló el servidor **BIND (`named`)** y se configuró la zona directa para el dominio **`zuna.lab`**, apuntando los registros `ns1.zuna.lab`, `web.zuna.lab` y `ssh.zuna.lab` hacia `192.168.0.10`. Se validó la sintaxis antes de habilitar el servicio y abrir el puerto en el firewall:

    named-checkconf
    named-checkzone zuna.lab /var/named/zuna.lab.zone
    firewall-cmd --permanent --add-service=dns
    firewall-cmd --reload
    systemctl enable --now named
    systemctl status named --no-pager

### Evidencia 3: Verificación de Zona DNS y Estado de `named`
![Servicio BIND activo y firewall configurado](https://raw.githubusercontent.com/cristopherzuna07-cloud/Examen-Interciclo-Servicios-Red/main/evidencias/3.png)

---

## 2.2. Validación de Resolución desde Cliente Windows
Desde la consola CMD en Windows, se ejecutaron consultas `nslookup` apuntando al servidor DNS `192.168.0.10` para comprobar la resolución de los subdominios **`web.zuna.lab`** y **`ssh.zuna.lab`**:

    nslookup web.zuna.lab 192.168.0.10
    nslookup ssh.zuna.lab 192.168.0.10

### Evidencia 4: Resolución DNS Exitosa desde Cliente Windows
![Pruebas nslookup desde cliente Windows](https://raw.githubusercontent.com/cristopherzuna07-cloud/Examen-Interciclo-Servicios-Red/main/evidencias/4.png)