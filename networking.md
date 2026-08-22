[10:32, 22/8/2026] RamosSPL: # Solución para la Configuración de Red (networking.md)

*Autor:* Daniela Jazmin Torres Ramos  
*Proyecto:* Solución de Infraestructura - InnovaCloud Solutions  
*Materia:* Servidores en Plataformas Libres (SPL404)  

---

## 1. Problema: Limitaciones del Modo NAT en un Entorno Colaborativo

En la arquitectura actual de *InnovaCloud Solutions, las máquinas virtuales de desarrollo utilizan el modo de red predeterminado **NAT (Network Address Translation)* de VirtualBox. Esto genera varios inconvenientes técnicos críticos:

* *Incapacidad de Comunicación Inter-VM:* Las máquinas virtuales no pueden conectarse entre sí de forma directa, impidiendo el despliegue de entornos distribuidos (ej. un servidor web en una VM conectándose a una base de datos en otra VM).
* *Sin Acceso Directo desde la Red Corporativa:* Los desarrolladores y administradores no pueden acceder a los servicios expuestos por la VM desde la red física local sin configurar reglas manuales de redirección de puertos (Port Forwarding).
* *Direccionamiento Dinámico Repetido:* Las VMs reciben direcciones IP idénticas desde el servidor DHCP virtual de VirtualBox (generalmente 10.0.2.15), lo que imposibilita el enrutamiento de red y la resolución de nombres.

---

## 2. Propuesta: Análisis de Modos de Red y Selección

### Comparativa Técnica de Modos en VirtualBox:

1. *NAT (Network Address Translation):* Aísla la VM de la red externa. Solo permite salida a Internet hacia afuera, pero bloquea las conexiones entrantes y la comunicación entre máquinas virtuales.
2. *Red Interna (Internal Network):* Permite comunicación exclusiva entre VMs conectadas al mismo switch virtual dentro de VirtualBox, pero bloquea completamente el acceso a la red física e Internet.
3. *Adaptador Puente (Bridged Adapter):* Conecta la interfaz virtual directamente a la tarjeta de red física del equipo host. La VM se convierte en un nodo real dentro de la subred corporativa con su propia dirección IP.

### Selección de la Solución:
Se propone cambiar el adaptador de red de las máquinas virtuales al modo *Adaptador Puente (Bridged)*. Esto permitirá que cada máquina virtual obtenga una dirección IP única y visible dentro de la LAN de la empresa, habilitando la comunicación directa entre las VMs, el acceso SSH desde las estaciones de trabajo de los desarrolladores y el despliegue de servicios colaborativos.

---

## 3. Configuración Paso a Paso de IP Estática con Netplan

Para garantizar la estabilidad y disponibilidad constante de los servicios de desarrollo en el servidor Linux, se configurará una IP estática mediante *Netplan*.

### Paso 1: Identificar la interfaz de red activa
```bash
ip link show                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        sudo nano /etc/netplan/01-netcfg.yaml
[10:32, 22/8/2026] RamosSPL: contenido estructurado en formato YAML                network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s3:
      dhcp4: no
      addresses:
        - 192.168.1.50/24
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses:
          - 1.1.1.1
          - 8.8.8.8
[10:33, 22/8/2026] RamosSPL: Aplicar y validar la configuración                       # Asignar permisos estrictos de lectura/escritura únicamente al propietario
sudo chmod 600 /etc/netplan/01-netcfg.yaml

# Probar la configuración antes de hacerla permanente
sudo netplan try

# Aplicar los cambios en el sistema
sudo netplan apply

# Verificar que la IP estática haya sido asignada a la interfaz
ip addr show enp0s3

# Probar la conectividad con la puerta de enlace e Internet
ping -c 4 192.168.1.1
ping -c 4 1.1.1.1
