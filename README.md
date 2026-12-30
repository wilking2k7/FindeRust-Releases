# FindeRust — Descargas y Actualizaciones Oficiales

**FindeRust** es un explorador de archivos nativo de alto rendimiento para **macOS (Apple Silicon)** creado por **Wilkin J.M**, al estilo del Explorador de Windows y su funcionalidad y forma de usar al estilo Windows con la integración nativa de **macOS Finder** (motor en Rust + interfaz nativa Swift/AppKit, sin Electron).

## Descargar última versión (`v0.7.5`)

Ve a [**GitHub Releases**](https://github.com/wilking2k7/FindeRust-Releases/releases/latest) y elige tu instalador preferido:

- **`FindeRust-0.7.5.dmg`** — Imagen de disco clásica (arrastrar `FindeRust.app` a `Applications`).
- **`FindeRust-0.7.5.pkg`** — Instalador guiado nativo de macOS (instala en `/Applications` y registra el icono automáticamente).

## Requisitos
- **macOS 13.0 o superior** (Apple Silicon `arm64`).

## Características destacadas
- **Motor nativo en Rust:** copia instantánea APFS (`clonefile`), copia paralela multi-hilo, analizador de disco estilo WizTree, detector de duplicados SHA-256, búsqueda en contenido (`text:palabra`), renombrado masivo y navegación `.zip`.
- **Usabilidad configurable:** elige entre **Windows Explorer**, **macOS Finder** o **Mezclado** (`Enter`, `Tab`, `Backspace`, `⌘X`/`⌘V` opaco, `⌘C`/`⌘⌥V`, clic lento para renombrar inline y sonidos nativos personalizables).
- **3 vistas + Doble Panel + Mini-Consola:** Detalles (10 columnas configurables), Cuadrícula, Columnas estilo Finder (`⌘⇧3`), Doble Panel con comparador (`⌘⇧S`) y Mini-Consola (`⌘⇧T`).
- **Nube nativa (`FileProvider`):** columna *Estado en la nube* para Google Drive, OneDrive e iCloud, descarga asíncrona sin congelar la app, *Liberar espacio* y gesto *Pull-to-Refresh* en trackpad.
- **Personalizador semántico:** 11 estilos visuales, 7 selectores de color, Looks guardados, 6 iconos de Dock y 5 idiomas.

Consulta el historial completo en [CHANGELOG.md](CHANGELOG.md).
