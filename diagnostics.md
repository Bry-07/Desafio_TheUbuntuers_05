# Verificación y Diagnóstico de Red

**Autor:** [Joel Eliseo Recinos Benitez]

## 1. Problema

La falta de un procedimiento estandarizado para auditar servicios activos e interfaces de red genera:

* La dificultad para detectar servicios no autorizados o vulnerables en los servidores.
* Tiempos de respuesta más lentos ante incidentes o problemas de conectividad.
* Falta de trazabilidad y seguimiento durante las auditorías de seguridad.

## 2. Propuesta: Kit de herramientas de diagnóstico estandarizado

### a) Verificar interfaces activas

```bash
ip a
ip link show
```

Estos comandos permiten verificar las interfaces de red disponibles y su estado.

### b) Verificar conectividad de extremo a extremo

```bash
ping -c 4 8.8.8.8
traceroute google.com
```

`ping` permite comprobar si existe conectividad, mientras que `traceroute` permite observar la ruta que siguen los paquetes hasta el destino.

### c) Identificar puertos abiertos

```bash
# Localmente
sudo ss -tulnp

# Escaneo de red con nmap
sudo nmap -sT -p- 192.168.1.0/24
```

`ss` permite revisar los puertos y conexiones que están activos localmente. `nmap` permite realizar un escaneo de los puertos de los equipos de la red.

### d) Auditar servicios en ejecución

```bash
systemctl list-units --type=service --state=running
sudo netstat -tulnp
```

`systemctl` permite identificar los servicios que están actualmente en ejecución. `netstat` permite revisar conexiones y puertos utilizados por el sistema.

### e) Verificar resolución DNS

```bash
dig google.com
nslookup google.com
```

Estos comandos permiten comprobar que la resolución de nombres DNS esté funcionando correctamente.

## 3. Conclusión

La estandarización de estas herramientas permite a InnovaCloud Solutions revisar de forma ordenada las interfaces, la conectividad, los puertos, los servicios y la resolución DNS. Esto facilita la detección rápida de problemas y permite mantener un procedimiento consistente para el diagnóstico y la auditoría de la red.
