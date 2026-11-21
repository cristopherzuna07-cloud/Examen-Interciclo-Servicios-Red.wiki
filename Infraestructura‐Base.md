# 1. Arquitectura e Infraestructura Base

## 1.1. Identidad del Servidor, Direccionamiento IP y Conectividad
Se estableció una identidad única para el nodo servidor (`srv-zuna-rodriguez`), una dirección IPv4 estática (`192.168.0.10/24`) y se verificó la conectividad externa mediante pruebas ICMP:

```bash
hostnamectl set-hostname srv-zuna-rodriguez
whoami && hostname && ip -4 addr show enp0s3
ping -c 10 8.8.8.8