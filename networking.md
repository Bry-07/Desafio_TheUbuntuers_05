# Solución de Configuración de Red

**Autor:** [Nombre del integrante]

## 1. Problema

El modo de red **NAT** por defecto en VirtualBox limita la comunicación entre máquinas virtuales y otros recursos corporativos, ya que cada VM queda aislada detrás de su propio NAT y solo puede iniciar conexiones hacia afuera, no recibirlas ni comunicarse directamente con otras VMs o con la red interna del cliente.

## 2. Modos de red en VirtualBox

| Modo | Descripción | Uso recomendado |
|---|---|---|
| **NAT** | La VM accede a internet a través del host, pero está aislada del resto de la red y de otras VMs. | Uso individual sin necesidad de comunicación entre equipos. |
| **Puente (Bridged)** | La VM se conecta directamente a la red física del host, obteniendo su propia IP como si fuera un equipo más de la LAN. | Cuando la VM necesita ser accesible desde toda la red corporativa. |
| **Red Interna (Internal Network)** | Las VMs se comunican entre sí de forma aislada, sin acceso a internet ni al host. | Entornos de laboratorio o pruebas cerradas entre VMs. |

### Modo propuesto: [Puente / Red Interna — elegir según justificación]

[Justificar la elección según las necesidades de comunicación de InnovaCloud Solutions.]

## 3. Configuración de IP estática con Netplan

```bash
# Identificar la interfaz de red
ip a

# Editar el archivo de configuración de Netplan
sudo nano /etc/netplan/00-installer-config.yaml
```

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: no
      addresses:
        - 192.168.1.50/24
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses: [8.8.8.8, 8.8.4.4]
```

```bash
# Validar y aplicar la configuración
sudo netplan try
sudo netplan apply

# Verificar la nueva IP asignada
ip a
```

## 4. Conclusión

[Explicar cómo el modo de red elegido junto con la IP estática resuelve el problema de comunicación entre VMs y recursos corporativos.]
