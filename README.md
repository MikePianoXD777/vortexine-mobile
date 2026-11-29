# Vortexine's Mobile

ROM experimental basada en **LineageOS 23.2** (Android 16), con la interfaz de Vortexine: launcher propio, Centro de control, Vortex Player y Vortexine Tempo, en la paleta del Obsidian de Mike.

> **No oficial.** No tiene relación con LineageOS ni con Xiaomi. Úsala bajo tu propio riesgo.

> ## ⚠️ Antes de instalar: lee todos los pasos
>
> Instalar una ROM **borra tu teléfono** y necesita el bootloader desbloqueado. Si te saltas un paso, flasheas
> una imagen que no es o usas otro modelo, el teléfono puede quedar sin arrancar. **Si nunca has instalado una
> ROM, lee todos los pasos antes de empezar** y respalda lo que no quieras perder. Se ofrece **tal cual, sin
> garantía**: la instalas bajo tu propia responsabilidad.

## Teléfonos

| Teléfono | Código | Estado |
|---|---|---|
| POCO M5s / Redmi Note 10S | `rosemary` | En pruebas |

## Actualizaciones

El actualizador del sistema (Ajustes → Sistema → Actualizaciones) lee `ota/<código>.json` de este repo. Cada versión se publica como Release con su zip.

## Instalar por primera vez (rosemary)

1. Bootloader desbloqueado y MIUI con Android 13.
2. En fastboot: `fastboot flash dtbo dtbo.img`, `fastboot flash lk lk.img` y `fastboot flash boot boot.img`.
3. En el recovery: Factory reset → Format data, luego Apply update → Apply from ADB, y `adb sideload <zip>`.
