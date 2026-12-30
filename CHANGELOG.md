# Bitácora de cambios — FindeRust

Este proyecto sigue **Versionado Semántico (SemVer: `MAYOR.MENOR.PARCHE`)** y el formato *Keep a Changelog*.

---

## [0.9.2] — 2026-12-30
### Corregido
- **Vista Rápida (Espacio) en archivos de la nube (OneDrive / Google Drive / iCloud) sin bloqueos:** al presionar **Espacio** sobre un archivo que aún está *En la nube* (`SF_DATALESS`), FindeRust ya nunca bloquea el hilo principal esperando a QuickLook; ahora muestra una ventana flotante no bloqueante (*Descargando desde la nube…* con botón **Cancelar**), descarga el archivo en segundo plano y abre automáticamente la Vista Rápida al terminar.
- **Protección contra congelamiento al navegar con flechas o mantener Espacio:** se ignoran repeticiones de tecla al mantener presionada la barra espaciadora y se evita enviar archivos *solo en la nube* a `QLPreviewPanel` al mover la selección.

---

## [0.9.1] — 2026-12-30
### Mejorado
- **Buscador Global y Calculadora (`QuickSearchWindowController` + `search.rs`):**
  - El motor en Rust ahora omite `~/Library`, `DerivedData`, `node_modules`, `.venv`, etc. al buscar desde el directorio de usuario (`~`), reduciendo el tiempo de búsqueda a milisegundos y priorizando coincidencias exactas y por prefijo.
  - Añadido selector de alcance (**Todo mi usuario (`~`)** vs **Carpeta actual**), indicador de carga con tiempo de respuesta en `ms`, tarjeta de ejemplos rápidos al abrir (`factura`, `text:palabra`, calculadora) y navegación completa por teclado (`↑`/`↓`, `Enter`, `Esc`).

---

## [0.9.0] — 2026-12-30
### Añadido
- **Guía interactiva asistida con desenfoque Spotlight (`GuidedTourOverlayView`):** recorrido guiado paso a paso (9 pasos) que aplica desenfoque nativo de macOS sobre la ventana dejando iluminada y enfocada cada zona real de FindeRust (Pestañas, Barra de ruta estilo Windows, Acciones rápidas y Cortar opaco, Buscador, Herramientas Pro/Doble Panel/WizTree, Barra lateral con Nubes y Árbol de carpetas, Lista ultrarrápida con Filtros y Panel de detalles).
- **Accesos rápidos al tour:** se inicia automáticamente la primera vez (o justo después del asistente de permisos) y puede repetirse en cualquier momento desde **Ayuda → Guía interactiva de FindeRust… (`⌘?`)**, **FindeRust → Guía interactiva…**, el icono de la barra de menú o **Configuración → Sistema y Logs**.
- **Navegación por teclado en la guía:** soporta `→` / `Enter` / `Espacio` para avanzar, `←` para retroceder y `Esc` para salir.

---

## [0.8.0] — 2026-12-30
### Añadido
- **Verificador y descargador propio de actualizaciones (`UpdateManager`):** detecta nuevas versiones desde `wilking2k7/FindeRust-Releases` al iniciar y de forma manual (*FindeRust → Buscar actualizaciones…* o *Configuración → Sistema y Logs*), descargando el instalador `.pkg` directamente con barra de progreso sin ir a GitHub.
- **Asistente de permisos en el primer inicio (`OnboardingWindowController`):** guía al usuario la primera vez que abre FindeRust para conceder *Acceso total al disco* y elegir si desea usarlo en lugar de Finder.
- **Bitácora de cambios oculta con atajo secreto `⌃⌘B`:** la opción de bitácora permanece oculta para usuarios normales; al presionar **Control + Command + B** se muestra/abre y al volver a presionar se cierra y oculta.

---

## [0.7.5] — 2026-12-29
### Añadido
- **Selector de icono de la aplicación (6 iconos incluidos)** en *Configuración (`⌘,`) → Apariencia → Icono de la aplicación (Dock)*: **Clásico** (por defecto), **Liquid Glass**, **Friendly Split**, **Metallic Rust**, **Fluent Aqua** y **Terminal**, con cambio en vivo en el Dock y guardado persistente.

---

## [0.7.4] — 2026-12-29
### Mejorado
- **Nuevo icono original híbrido (`AppIcon.icns`):** combina la silueta de carpeta ámbar-cobre (espíritu Explorador + Rust) con cuerpo frontal dividido en dos tonos de azul y emblema geométrico minimalista estilo macOS.

---

## [0.7.3] — 2026-12-29
### Añadido
- Insignia **`v0.7.3 · by Wilkin J.M`** en la esquina superior derecha de la ventana (clic para abrir la Bitácora de cambios).

### Corregido
- **Cálculo de tamaño de carpetas al instante:** añadida cancelación inmediata en Rust (`fr_cancel_dir_sizes` con `AtomicU64`), struct tipado `DirSizeEntry` y exclusión de la raíz `/` para evitar que un escaneo anterior bloquee carpetas como *Descargas*.

---

## [0.7.2] — 2026-12-29
### Mejorado
- **Cálculo ultrarrápido de tamaño de carpetas en paralelo (`fr_dir_sizes_batch`):** calcula el tamaño de todas las carpetas visibles simultáneamente en todos los núcleos de Apple Silicon desde Rust con consumo mínimo de RAM (< 100 KB), usando solo `lstat` (sin descargar archivos de Google Drive/OneDrive) e indicador `…` mientras calcula.

---

## [0.7.1] — 2026-12-29
### Añadido
- Archivo `VERSION` como fuente única de verdad para el versionado semántico de compilaciones e instaladores `.dmg`.
- Bitácora completa `CHANGELOG.md` empaquetada dentro de `FindeRust.app`.
- Ventana nativa **Bitácora de cambios (Changelog)** accesible desde el menú *FindeRust* y desde *Configuración → Sistema y Logs*.

---

## [0.7.0] — 2026-12-29
### Añadido
- **Vista en Columnas estilo macOS Finder (`⌘⇧3`)** sobre `NSBrowser` nativo (Miller Columns), alternable junto con *Detalles* y *Cuadrícula* (`⌘⇧2`).
- **Barra de filtros rápidos en 1 clic:** *Todos · Carpetas · Imágenes · Docs / PDF · Videos · Hoy*.
- **Mini-Consola integrada colapsable (`⌘⇧T`):** ejecuta comandos `zsh` en la carpeta activa con salida en vivo.
- **Instalador distributable `.dmg`:** script `scripts/package_dmg.sh` generando `build/FindeRust-0.7.0.dmg` (3.7 MB).

---

## [0.6.0] — 2026-12-29
### Añadido
- **Detector de archivos duplicados (SHA-256) en Rust** en 3 fases (tamaño → hash parcial 64 KB → SHA-256 completo) con envío de duplicados a la Papelera en 1 clic.
- **Búsqueda dentro del contenido de archivos (`text:palabra`)** en Rust para texto, código, JSON y Markdown.
- **Vista previa rica en panel derecho:** miniaturas reales de PDFs y videos con `QLThumbnailGenerator` + previsualización en vivo de código/texto.
- **Restauración automática de sesión y pestañas** al reabrir la app, **`⌘1..9`** para cambiar de pestaña y **`⌘ + doble clic`** en carpetas para abrir en nueva pestaña.
- **Arrastrar y soltar sobre el árbol lateral** (carpetas, nubes y Papelera).
- **Comparar carpetas en Doble Panel** resaltando diferencias y archivos faltantes.
- **Detector automático de Terminales y Editores instalados** (*Terminal, iTerm2, Warp, Ghostty, VS Code, Cursor, Sublime Text, Zed, Xcode*).
- **Iniciar con macOS automáticamente (*Launch at Login*)** mediante `SMAppService`.
- **Suite de pruebas unitarias en Rust (`cargo test`)** cubriendo operaciones de archivos, ZIP, duplicados, búsqueda y calculadora.

---

## [0.5.3] — 2026-12-29
### Añadido
- **Gesto Pull-to-Refresh en trackpad (estilo iPhone):** deslizar con dos dedos hacia abajo en el tope superior fuerza la actualización de archivos, nube y tamaños.
- **Monitor en tiempo real para carpetas de la nube** (actualiza cada 2 s solo mientras ves Google Drive / OneDrive / iCloud).
- **Cálculo automático de tamaño de carpetas en segundo plano** con caché ligero (< 50 KB) y toggle en *Configuración → Usabilidad*.

---

## [0.5.2] — 2026-12-29
### Mejorado
- **Descarga en la nube 100% asíncrona sin bloquear la interfaz:** al dar doble clic en un archivo `☁ En la nube`, muestra un spinner circular animado (`Descargando…`) y lo abre automáticamente al finalizar.

---

## [0.5.1] — 2026-12-29
### Añadido
- **Enumeración de carpetas en la nube sin descargar archivos** mediante `FileProvider` (evita falsos "carpeta vacía").
- Acciones de clic derecho **`☁ Descargar ahora (Mantener en este Mac)`** y **`☁ Liberar espacio (Quitar descarga local)`**.

---

## [0.5.0] — 2026-12-29
### Añadido
- **Columna real `Estado en la nube`** leyendo el flag APFS/FileProvider `SF_DATALESS` desde Rust (`✓ En este Mac`, `☁ En la nube`, `↻ Sincronizando`).
- **Selector de 10 columnas configurables** al clic derecho sobre el encabezado (*Estado en la nube, Modificación, Creación, Último acceso, Tipo, Tamaño, Extensión, Etiquetas, Permisos*).

---

## [0.4.6] — 2026-12-29
### Corregido
- Eliminadas lecturas anticipadas sobre carpetas protegidas por TCC (`Desktop`, `Downloads`, `Documents`, `Pictures`, `Music`, `Movies`) al arrancar y al revisar permisos.

---

## [0.4.5] — 2026-12-29
### Añadido
- **Detección en vivo de `.dmg` y discos USB** (`didMountNotification` / `didUnmountNotification`) y **botón `⏏` Expulsar** en la barra lateral.

---

## [0.4.4] — 2026-12-29
### Añadido
- **Modo residente en segundo plano** con icono en la barra superior de macOS.
- **Atajos globales desde cualquier app** (Carbon, sin requerir Accesibilidad): **`⌥⌘E`** (abrir FindeRust) y **`⌥⌘F`** (Buscador global + calculadora).
- Sincronización automática de `/Applications/FindeRust.app` en cada compilación.

---

## [0.4.3] — 2026-12-29
### Mejorado
- Insignias explícitas **`✓ Habilitado`** / **`Pendiente`** en *Permisos de macOS* con detección real POSIX y actualización automática al volver desde Ajustes del Sistema.

---

## [0.4.2] — 2026-12-29
### Añadido
- **Personalizador de sonidos por acción** con todos los sonidos del sistema (`/System/Library/Sounds/`) y Finder, con preescucha al instante.
- Atajo **`⌘⌥C`** (*Copiar como ruta* estilo Finder) junto a `⌘⇧C`.

---

## [0.4.1] — 2026-12-29
### Corregido
- Sonidos empaquetados dentro de `FindeRust.app/Contents/Resources/Sounds/` reproducidos con `AVAudioPlayer`.
- Menú renombrado a **`Configuración…`** y alineación superior corregida en las páginas de Configuración.

---

## [0.4.0] — 2026-12-29
### Añadido
- **Ventana de Configuración (`⌘,`)** rediseñada con barra lateral de 5 secciones al estilo Ajustes de macOS + WinRust.
- **Centro de Permisos de macOS** (*Acceso total al disco*, *Archivos y carpetas*, *Accesibilidad*) con enlaces directos a Ajustes del Sistema.
- Sonidos nativos de Finder al borrar, vaciar Papelera, copiar, mover y deshacer.

---

## [0.3.2] — 2026-12-29
### Añadido
- **Copia instantánea APFS (`clonefile(2)`)** en < 1 ms + copia paralela multi-hilo con buffers de 1 MB.
- **Analizador de disco paralelo** multi-hilo en Rust.
- **Sistema de Logs y Rendimiento (`⌘⇧L`)** en `~/Library/Logs/FindeRust/finderust.log` con hook de pánicos y visor en vivo.
- **`performKeyEquivalent`** para todos los atajos nativos de Finder (`⌘⌫`, `⌘⌥⌫`, `⌘⇧⌫`, `⌘⌥V`, `⌘↓`, `⌘↑`, `⌘⇧G`, `⌘⇧H/D/O/A`, `⌘⌥L`).
- Envío real a la Papelera (`NSWorkspace.recycle`) + **Deshacer con `⌘Z`** restaurando y seleccionando el archivo en su carpeta original + anclaje de selección tras borrar.

---

## [0.3.0] — 2026-12-29
### Añadido
- **Personalizador Pro:** 11 tarjetas de estilos WinRust, 7 selectores de color semántico (`NSColorWell`), Looks guardados y modo automático Claro/Oscuro.
- **Perfiles de Usabilidad (Windows / macOS / Mezclado)** con renombrado inline por clic lento, `Enter`/`Tab`/`Backspace` configurables y modo Cortar/Pegar.
- **Diálogo de progreso de copia/movimiento** (%, MB/s, pausar/cancelar), **Banner de Papelera**, **Renombrado masivo (`F2`)**, **Carpetas fijadas** y **Doble Panel (`⌘⇧S`)**.
- **WizTree Disk Analyzer (`⌘⌥D`)**, **Buscador global + Calculadora (`⌘⇧F`)** y **PhotoView**.

---

## [0.2.0] — 2026-12-29
### Añadido
- **Icono nativo `AppIcon.icns`** (píxeles exactos 1:1, firmado y sellado) y **opción reversible para reemplazar Finder** (`NSFileViewer`).
- **Sección NUBE Y RED** en el panel lateral (*AirDrop*, *Google Drive*, *OneDrive*, *iCloud Drive* y *Conectar al servidor `⌘K`*).
- **Sistema multidioma en vivo** (*Español, English, Português, Français, Deutsch*).
- Barra de ruta con selección instantánea al clic y funciones nativas de Finder (etiquetas de color reales, *Abrir con…*, *Compartir/AirDrop*, *Duplicar*, *Drag & Drop*, `DirectoryWatcher`).

---

## [0.1.0] — 2026-12-29
### Añadido
- Versión inicial híbrida (**motor en Rust + interfaz nativa Swift/AppKit**) inspirada en `HuhDept/WinRust`: pestañas, barra de ruta editable, árbol de carpetas expandible, volúmenes con barra de espacio, copiar ruta, cortar/pegar, Quick Look, navegación `.zip` y SHA-256.
