# 4. Administración Remota y Transferencia Segura (SSH y SCP)

## 4.1. Endurecimiento de OpenSSH (Puerto `2222`) y Auditoría de Respaldos
Para mitigar ataques automatizados contra el puerto estándar `22`, se reconfiguró el demonio `sshd` en `/etc/ssh/sshd_config` para escuchar exclusivamente en el puerto TCP **`2222`**, registrando el puerto en **SELinux** (`semanage`) y habilitándolo en **Firewalld**. Además, se verificaron los respaldos `.bak` de todos los servicios críticos:

    semanage port -a -t ssh_port_t -p tcp 2222
    firewall-cmd --permanent --add-port=2222/tcp
    firewall-cmd --reload
    systemctl restart sshd
    ls -l /root/backups_interciclo/ && systemctl status sshd --no-pager

### Evidencia 6: Auditoría de Respaldos y Escucha en Puerto `2222`
![Respaldos y servicio sshd escuchando en puerto 2222](https://raw.githubusercontent.com/cristopherzuna07-cloud/Examen-Interciclo-Servicios-Red/main/evidencias/6.png)

---

## 4.2. Conexión SSH y Transferencia de Archivos por SCP en MobaXterm
Desde el cliente **MobaXterm** en Windows, se estableció una sesión remota utilizando el dominio **`ssh.zuna.lab`** en el puerto **`2222`** con el usuario `cristopher`. Adicionalmente, se validó la transferencia bidireccional de archivos mediante el protocolo **SCP** (`scp -P 2222`):

    # Subida de archivo desde el cliente hacia el servidor
    scp -P 2222 desde_cliente.txt cristopher@ssh.zuna.lab:/home/cristopher/

    # Descarga de archivo desde el servidor hacia el cliente
    scp -P 2222 cristopher@ssh.zuna.lab:/home/cristopher/desde_servidor.txt .

### Evidencia 7: Sesión SSH y Transferencias SCP (Subida y Descarga al 100%)
![Sesión SSH y transferencias SCP en MobaXterm](https://raw.githubusercontent.com/cristopherzuna07-cloud/Examen-Interciclo-Servicios-Red/main/evidencias/7.png)