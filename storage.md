# Solución de Almacenamiento

**Autor:** Antonio Iraheta

## 1. Problema

Los fallos de disco en el servidor principal de **InnovaCloud Solutions** están provocando pérdida de datos debido a la falta de redundancia en el almacenamiento.

Esto representa un problema crítico para la continuidad del negocio por las siguientes razones:

* **Impacto en la disponibilidad:** una falla de disco puede provocar la interrupción de servicios y dejar información inaccesible.
* **Costo de recuperación:** la pérdida de información puede requerir tiempo y recursos para recuperar los datos, además de generar períodos de inactividad.
* **Riesgo reputacional y operativo:** la pérdida de información puede afectar la confianza de los clientes y el funcionamiento normal de la empresa.

Por esta razón, se necesita una solución de almacenamiento que permita mantener la disponibilidad de los datos incluso cuando ocurra una falla de hardware.

---

## 2. Propuesta: RAID 5

Se propone implementar **RAID 5** mediante `mdadm` en Linux.

RAID 5 utiliza un mínimo de **tres discos** y distribuye los datos junto con información de paridad entre ellos. Gracias a la paridad, el sistema puede continuar funcionando aunque uno de los discos presente una falla.

### Justificación de la elección

Se seleccionó RAID 5 porque proporciona un buen equilibrio entre **redundancia, capacidad de almacenamiento y tolerancia a fallos**.

Sus principales ventajas son:

* Permite soportar la falla de **un disco** sin perder el acceso a los datos.
* Utiliza **paridad distribuida**, evitando depender de un único disco de paridad.
* Aprovecha mejor la capacidad disponible que RAID 1.
* Requiere como mínimo tres discos.
* Permite reconstruir la información después de reemplazar un disco defectuoso.

Para InnovaCloud Solutions, RAID 5 representa una alternativa adecuada porque mejora la disponibilidad del almacenamiento sin requerir duplicar completamente todos los datos.

### Implementación con `mdadm`

Primero se instala la herramienta necesaria:

```bash
sudo apt update && sudo apt install mdadm -y
```

Se verifican los discos disponibles:

```bash
lsblk
```

Se crea el arreglo RAID 5 utilizando tres discos:

```bash
sudo mdadm --create --verbose /dev/md0 --level=5 --raid-devices=3 /dev/sdb /dev/sdc /dev/sdd
```

Se verifica el estado del arreglo:

```bash
cat /proc/mdstat
sudo mdadm --detail /dev/md0
```

Se crea el sistema de archivos:

```bash
sudo mkfs.ext4 /dev/md0
```

Se crea el punto de montaje:

```bash
sudo mkdir -p /mnt/raid
```

Se monta el RAID:

```bash
sudo mount /dev/md0 /mnt/raid
```

Se verifica que el almacenamiento esté disponible:

```bash
df -h
```

Finalmente, se guarda la configuración del RAID para facilitar su ensamblaje después de un reinicio:

```bash
sudo mdadm --detail --scan | sudo tee -a /etc/mdadm/mdadm.conf
sudo update-initramfs -u
```

### Prueba de tolerancia a fallos

Para comprobar la capacidad de RAID 5 ante una falla, se puede simular que uno de los discos presenta problemas:

```bash
sudo mdadm --manage /dev/md0 --fail /dev/sdd
```

Después se verifica el estado:

```bash
sudo mdadm --detail /dev/md0
```

El arreglo debe aparecer en estado **degradado**, pero los datos deben continuar disponibles.

Posteriormente, al reemplazar el disco defectuoso, se puede agregar el nuevo dispositivo al arreglo:

```bash
sudo mdadm --manage /dev/md0 --add /dev/sde
```

RAID 5 iniciará automáticamente la reconstrucción de los datos y la paridad.

---

## 3. Cómo resuelve la necesidad del cliente

La implementación de RAID 5 permite a **InnovaCloud Solutions** reducir el riesgo de pérdida de información causada por la falla de un disco.

Al distribuir los datos y la paridad entre tres discos, el sistema puede continuar proporcionando acceso a la información aunque uno de ellos falle.

Además, al reemplazar el disco defectuoso, RAID 5 permite reconstruir la información utilizando los datos y la paridad almacenados en los discos restantes.

De esta manera, la solución mejora la **disponibilidad, continuidad del servicio y tolerancia a fallos** del servidor.

Es importante aclarar que RAID 5 proporciona redundancia, pero **no reemplaza las copias de seguridad**, por lo que la empresa debe mantener también un sistema de respaldos independiente.

### Resultado esperado

```text
             RAID 5
              /dev/md0
                 │
       ┌─────────┼─────────┐
       │         │         │
     /dev/sdb  /dev/sdc  /dev/sdd
       │         │         │
       └──── Datos + Paridad ────┘
                 │
              ext4
                 │
             /mnt/raid
```

**RAID 5 permite mantener la disponibilidad de los datos ante la falla de un disco y posteriormente reconstruir el arreglo al reemplazarlo.**

