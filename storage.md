# Solución de Almacenamiento

**Autor:** [William Antonio Hernández Iraheta]

## 1. Problema

Los fallos de disco en el servidor principal de InnovaCloud Solutions están causando pérdida de datos por falta de redundancia. Justificación de por qué esto es crítico para la continuidad del negocio:

- [Argumento 1: impacto en disponibilidad del servicio]
- [Argumento 2: costo de recuperación / tiempo de inactividad]
- [Argumento 3: riesgo reputacional / legal]

## 2. Propuesta: RAID [1 / 5 / 10]

### Justificación de la elección

[Explicar por qué este nivel de RAID es el más adecuado — tolerancia a fallos, rendimiento, costo en discos, etc.]

### Implementación con `mdadm`

```bash
# Instalar mdadm
sudo apt update && sudo apt install mdadm -y

# Crear el arreglo RAID (ejemplo con 2 discos para RAID 1)
sudo mdadm --create --verbose /dev/md0 --level=1 --raid-devices=2 /dev/sdb /dev/sdc

# Verificar el estado del arreglo
cat /proc/mdstat
sudo mdadm --detail /dev/md0

# Formatear y montar
sudo mkfs.ext4 /dev/md0
sudo mkdir -p /mnt/raid
sudo mount /dev/md0 /mnt/raid

# Guardar configuración para que persista al reiniciar
sudo mdadm --detail --scan | sudo tee -a /etc/mdadm/mdadm.conf
sudo update-initramfs -u
```

## 3. Cómo resuelve la necesidad del cliente

[Explicar cómo la redundancia elegida evita la pérdida de datos y mejora la continuidad del negocio.]
