# Solución de Gestión de Paquetes

**Autor:** [Nombre del integrante]

## 1. Problema

La instalación manual de paquetes en la infraestructura actual genera inconsistencias de versión entre servidores y un alto consumo de ancho de banda, ya que cada equipo descarga los mismos paquetes de forma independiente desde internet.

- [Argumento: inconsistencia de versiones entre entornos]
- [Argumento: riesgo de errores humanos en instalaciones manuales]
- [Argumento: consumo redundante de ancho de banda]

## 2. Propuesta: Repositorio espejo (mirror) local con `apt`

### Beneficios

- **Eficiencia:** todos los servidores descargan del mirror local en red interna, reduciendo consumo de ancho de banda externo.
- **Consistencia:** todos los equipos instalan exactamente las mismas versiones de paquetes.
- **Optimización:** las actualizaciones se sincronizan una sola vez y se distribuyen internamente.

### Implementación

```bash
# Instalar herramienta apt-mirror
sudo apt update && sudo apt install apt-mirror -y

# Configurar las fuentes a espejar
sudo nano /etc/apt/mirror.list
# Agregar, por ejemplo:
# deb-amd64 http://archive.ubuntu.com/ubuntu noble main restricted universe multiverse

# Ejecutar la sincronización inicial del mirror
sudo apt-mirror

# Servir el mirror vía HTTP (usando nginx o apache)
sudo apt install nginx -y
sudo ln -s /var/spool/apt-mirror/mirror /var/www/html/ubuntu

# En cada servidor cliente, apuntar sources.list al mirror local
echo "deb http://[IP-DEL-SERVIDOR-MIRROR]/ubuntu noble main restricted universe multiverse" | sudo tee /etc/apt/sources.list

# Actualizar índices desde el mirror local
sudo apt update
```

## 3. Conclusión

[Explicar cómo esta solución elimina la instalación manual y estandariza versiones en toda la infraestructura del cliente.]
