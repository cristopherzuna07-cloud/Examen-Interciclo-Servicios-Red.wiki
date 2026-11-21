# 3. Servidor Web (Apache HTTPD)

## 3.1. Despliegue y Contenido Institucional
Se instaló el servidor web **Apache (`httpd`)**, respaldando previamente su configuración original (`/etc/httpd/conf/httpd.conf`). Posteriormente, se publicó el documento raíz en `/var/www/html/index.html` identificando a los integrantes del equipo y el dominio asignado:

    <!DOCTYPE html>
    <html lang="es">
    <head><meta charset="UTF-8"><title>Examen Interciclo S01</title></head>
    <body>
      <h1>Servidor Web CentOS Stream - Examen Interciclo S01</h1>
      <p><strong>Integrantes:</strong> Cristopher_Zuna y Fabian_Rodriguez</p>
      <p><strong>Dominio:</strong> http://web.zuna.lab (192.168.0.10)</p>
    </body>
    </html>

## 3.2. Seguridad con SELinux, Firewalld y Verificación Web
Se restauró el contexto de seguridad (`httpd_sys_content_t`) sobre `/var/www/html`, se habilitó el tráfico HTTP en `firewalld` y se verificó el acceso desde el navegador en Windows mediante **`http://web.zuna.lab`**:

    restorecon -Rv /var/www/html
    firewall-cmd --permanent --add-service=http
    firewall-cmd --reload
    systemctl enable --now httpd

### Evidencia 5: Visualización de `http://web.zuna.lab` en Navegador
![Página web cargada mediante DNS](https://raw.githubusercontent.com/cristopherzuna07-cloud/Examen-Interciclo-Servicios-Red/main/evidencias/5.png)