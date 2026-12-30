# HDRI Creator — Pipeline Tool (Beta)

Herramienta de pipeline desarrollada por **[Miichi Estudio](https://miichi-estudio.com)** para fusionar secuencias de exposición RAW (`.DNG`) capturadas en set con cámaras 360° y generar mapas de iluminación HDRI físicamente calibrados en **32-bit float**, listos para producción 3D y VFX.

![Interfaz de Fusión y Calibración](HDRI_CREATOR_01.jpeg)

![Interfaz de Generación y Exportación HDRI](HDRI_CREATOR_02.jpeg)

![Interfaz de Visualización por mapa de calor fotométrico](HDRI_CREATOR_09.jpg)


## Características principales
- **Procesamiento RAW nativo (`.DNG`):** Lectura directa de secuencias *bracketing* (ej. Insta360 X3 de 9 exposiciones) conservando el rango dinámico lineal real capturado en locación.
- **Calibración de color y balance de blancos:** Herramienta interactiva **Pick WB** directamente en el visor equirectangular y soporte para guardar/cargar configuraciones por proyecto mediante **Presets JSON**.
- **Normalización física:** Salida lineal calibrada lista para iluminar sin ajustes destructivos.
- **Formatos de exportación:** Soporte para **`.EXR` (32-bit / 16-bit Half)** y **`.HDR`**.
- **Compatibilidad:** Optimizado para **Arnold, V-Ray, Octane y Blender**.

## Descarga e instalación (Windows 10/11)
1. Ve a la sección **Releases** en la barra lateral derecha de este repositorio (o descarga desde la página oficial de [HDRI Creator en Miichi Estudio](https://www.miichi-estudio.com/assets/pages/Software.html)).
2. Descarga el archivo **`.ZIP`** de la última versión beta.
3. Extrae el contenido y ejecuta el instalador o el ejecutable principal.
4. Actualizar el software después de instalar

## Configuración recomendada en motores 3D

### Maya / Arnold
- **Nodo:** `aiSkyDomeLight`
- **Color Space:** `Raw` (o `scene-linear Rec.709-sRGB`)
- **Exposure:** `0` como punto de partida base.

### Blender (Cycles)
- **Nodo:** `Environment Texture` conectado al `Background` del *World*.
- **Color Space:** `Linear Rec.709` (o `Non-Color`).

### V-Ray / Octane
- Cargar en el *Dome Light* / *Texture Environment* con **Gamma `1.0`** (espacio lineal).

## Reporte de errores y feedback
Esta herramienta se encuentra en **fase Beta** y forma parte de nuestro flujo diario de producción. Si encuentras algún error o tienes sugerencias de mejora, por favor abre un reporte en la pestaña **[Issues](../../issues)** de este repositorio indicando:
- Modelo de cámara 360° utilizado.
- Formato y cantidad de exposiciones.
- Descripción o captura del problema.

---
Desarrollado en Bogotá, Colombia por **[Miichi Post S.A.S.](https://miichi-estudio.com)** · Especialistas en 3D, VFX y Producción Audiovisual.
