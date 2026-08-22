# Verificación y Diagnóstico de Red

**Autor:** [Nombre del integrante]

## 1. Problema

La falta de un procedimiento estandarizado para auditar servicios activos e interfaces de red genera:

- [Argumento: dificultad para detectar servicios no autorizados o vulnerables]
- [Argumento: tiempos de respuesta lentos ante incidentes de conectividad]
- [Argumento: falta de trazabilidad en auditorías de seguridad]

## 2. Propuesta: Kit de herramientas de diagnóstico estandarizado

### a) Verificar interfaces activas

```bash
ip a
ip link show
```

### b) Verificar conectividad de extremo a extremo

```bash
ping -c 4 8.8.8.8
traceroute google.com
```

### c) Identificar puertos abiertos

```bash
# Localmente
sudo ss -tulnp

# Escaneo de red con nmap
sudo nmap -sT -p- 192.168.1.0/24
```

### d) Auditar servicios en ejecución

```bash
systemctl list-units --type=service --state=running
sudo netstat -tulnp
```

### e) Verificar resolución DNS

```bash
dig google.com
nslookup google.com
```

## 3. Conclusión

[Explicar cómo estandarizar este set de comandos permite a InnovaCloud Solutions auditar su red de forma consistente y detectar problemas de conectividad rápidamente.]
