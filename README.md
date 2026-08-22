# The Ubuntuers 05 — Consultoría TI para InnovaCloud Solutions

## Sobre nosotros
**The Ubuntuers 05** es la firma de consultoría en TI contratada por **InnovaCloud Solutions** para diagnosticar y resolver los problemas críticos de su infraestructura de red, almacenamiento, gestión de software y diagnóstico de servicios.

## Integrantes del equipo

| Nombre | Rol / Área a cargo |
|---|---|
| William Hernández | Almacenamiento (storage.md) |
| Joel Recinos      | Gestión de paquetes (packages.md) |
| Daniela Torres    | Configuración de red (networking.md) |
| Joel Recinos      | Diagnóstico (diagnostics.md) |
| Bryan Anaya       | Coordinación / README |

## Resumen ejecutivo del caso

InnovaCloud Solutions presentaba cuatro problemáticas críticas:

1. **Almacenamiento** — fallos de disco sin redundancia, riesgo de pérdida de datos.
2. **Gestión de software** — instalación manual de paquetes, inconsistencias de versión.
3. **Red de desarrollo** — modo NAT por defecto en VirtualBox, dificulta comunicación entre VMs.
4. **Diagnóstico y control** — falta de estandarización para verificar servicios y conectividad.

Nuestra propuesta integral aborda cada punto en un documento independiente:

- 📄 [storage.md](./storage.md) — Solución de almacenamiento (RAID5)
- 📄 [packages.md](./packages.md) — Gestión de paquetes (repositorio espejo apt)
- 📄 [networking.md](./networking.md) — Configuración de red (VirtualBox + Netplan)
- 📄 [diagnostics.md](./diagnostics.md) — Verificación y diagnóstico de red

## Enlaces de entrega

- 🎥 Video de la defensa: [[El enlace al video aquí](https://drive.google.com/file/d/1pIGlO0FOKTjt2yawNQ2NHG1x8ohdsVNS/view?usp=sharing)]
- 📁 Repositorio: [[El enlace dirigirá a este mismo repo](https://github.com/Bry-07/Desafio_TheUbuntuers_05.git)]

## Cómo usar este repositorio

Cada archivo `.md` sigue el mismo formato: **Problema → Propuesta → Comandos/Ejemplos**, y cada sección está firmada por el integrante que la redactó.

## Hecho por - Bryan Anaya
