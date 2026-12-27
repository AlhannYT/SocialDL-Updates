# 📥 SocialDL - Descargador de Contenido para Redes Sociales

[![Android](https://img.shields.io/badge/Plataforma-Android%207.0%2B%20(arm64)-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://www.android.com/)
[![Flutter](https://img.shields.io/badge/Flutter-3.47%2B%20%2F%20Dart-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev/)
[![Actualizaciones](https://img.shields.io/badge/Distribución-GitHub%20Releases-2ea44f?style=for-the-badge&logo=github&logoColor=white)](https://github.com/AlhannYT/SocialDL-Updates/releases)

Aplicación para **Android** desarrollada con **Flutter + Dart** para descargar videos, audios, imágenes, GIFs y carruseles de las principales redes sociales de forma rápida, 100% local, sin publicidad y sin depender de páginas web externas.

---

## 🚀 Redes Sociales y Formatos Compatibles

| Red Social | Formatos Compatibles |
| :--- | :--- |
| **YouTube** | `MP4` (hasta 1080p HD con audio), `MP3`, `M4A`, **Miniaturas HD** |
| **X (Twitter)** | `MP4`, `MP3`, `.gif`, `JPG` |
| **Instagram** | `MP4` (Reels y videos en carrusel HD), `JPG`, **Carruseles** |
| **Facebook** | `MP4` (HD/SD), `MP3`, `JPG` (fotos únicas y carruseles) |
| **TikTok** | `MP4` (HD sin marca de agua), `MP3`, `JPG` (carruseles de fotos) |
| **Pinterest** | `JPG`, `PNG`, `MP4`, **GIFs**, **Carruseles** |

---

## ✨ Características Principales

- **Interfaz oscura con temas dinámicos por red social:** Barra inferior dedicada a cada plataforma (**YouTube, X, Instagram, Facebook y TikTok**) con colores e iconos propios.
- **Integración con el menú "Compartir" de Android:** Comparte cualquier publicación desde la app de tu red social hacia **SocialDL** y la aplicación seleccionará automáticamente la sección correcta y analizará el enlace.
- **Pegado inteligente en 1 toque:** El botón de pegar detecta la red del enlace en el portapapeles, cambia a la pestaña correspondiente e inicia el análisis automáticamente.
- **Selección múltiple en carruseles:** Marca las imágenes o videos específicos que quieras descargar (o selecciona todo) y descárgalos secuencialmente de arriba hacia abajo viendo el porcentaje en vivo por cada elemento.
- **Ventana de descarga persistente:** Descarga múltiples archivos, calidades o miniaturas del mismo enlace sin volver a analizarlo.
- **Guardado directo en Galería y Música:** Los archivos se guardan automáticamente mediante `MediaStore` en `Pictures/SocialDL`, `Movies/SocialDL` y `Music/SocialDL`, además de mantener un historial local en SQLite.
- **Motor local autónomo (`yt-dlp` + `FFmpeg` + extractores nativos):** Incluye botón en Ajustes para actualizar `yt-dlp` con 1 toque y soporte opcional de `cookies.txt` para publicaciones privadas.
- **Actualizador integrado:** Verifica automáticamente nuevas versiones en este repositorio de GitHub Releases, muestra las novedades, descarga el APK con porcentaje en vivo y abre el instalador de Android al finalizar.

---

## 📱 Requisitos

- **Sistema Operativo:** Android 7.0 (API 24) o superior (optimizado para dispositivos modernos `arm64-v8a` con soporte de páginas de memoria de 16 KB, Android 10–17).
- **Permiso de instalación:** Habilitar *"Instalar aplicaciones desconocidas"* para actualizar directamente desde la app.

---

## 📥 Descarga e Instalación

> [!IMPORTANT]
> Este repositorio aloja los paquetes **APK** precompilados de lanzamiento y sirve como canal oficial de actualizaciones automáticas para **SocialDL**.

1. Descarga el archivo `.apk` más reciente desde la sección de lanzamientos:
   👉 **[Descargar última versión en GitHub Releases](https://github.com/AlhannYT/SocialDL-Updates/releases/latest)**
2. Abre el archivo `SocialDL.vX.Y.Z.apk` en tu teléfono Android y acepta la instalación.
3. A partir de la versión **v1.3.0**, la propia aplicación te avisará en la barra superior cada vez que exista una nueva versión disponible para descargarla e instalarla directamente desde la app.

---

## 👤 Autor

- **Desarrollador:** [AlhannYT](https://github.com/AlhannYT)
- **Canal de Descargas y Actualizaciones:** [SocialDL-Updates](https://github.com/AlhannYT/SocialDL-Updates/releases)
