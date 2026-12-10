<div align="center">

# ⬢ Obsidian

**Crea, importa y exporta modpacks de Minecraft desde tu móvil.**
Modrinth + CurseForge en una sola app Android.

</div>

---

## ✨ Qué incluye

| | |
|---|---|
| 🔎 **Dos fuentes** | Busca en **Modrinth** y **CurseForge** con un selector. Puedes mezclar ambas en el mismo pack. |
| 📦 **Todo tipo de contenido** | Mods, texturas (resource packs), shaders, datapacks y modpacks base. |
| 🎚️ **Filtros** | Versión de Minecraft (releases, snapshots y betas), loader (Fabric, Forge, NeoForge, Quilt), orden y paginación. |
| ♾️ **Opción "Todos"** | `Versión: Todas` y `Loader: Todos` para explorar sin filtros. |
| 🔀 **Ambos** | Modo "Ambos": mezcla resultados de Modrinth y CurseForge en una sola lista. |
| 🧊 **Iconos del modpack** | 12 iconos pixel-art originales (césped, diamante, obsidiana…) o tu propia foto. |
| 🚀 **Zalith / Mojo** | Botón para guardar `icon.png` (Zalith, sin verificar) y para copiar el icono en base64 (Mojo: el campo `icon` de `launcher_profiles.json` es base64). El `.mrpack` incluye `overrides/icon.png`. |
| 🔗 **Dependencias automáticas** | Añade las dependencias obligatorias de cada mod (se puede desactivar). |
| ⇅ **Elige versión exacta** | Cambia la versión de cualquier archivo del pack con un toque. |
| 📥 **Importar** | `.mrpack` (Modrinth) y `.zip` (CurseForge `manifest.json`). Conserva configs y overrides. |
| 📤 **Exportar** | `.mrpack` (ligero, con enlaces) o `.zip` (con todos los archivos, carpetas listas para `.minecraft`). |
| 🖼️ **Imagen 1:1 del modpack** | Sube tu foto (se recorta cuadrada) o elige uno de 12 iconos pixel-art originales. Se guarda como `icon.png`. |
| 📚 **Mis modpacks** | Crea, importa, abre y borra varios modpacks; cada uno con su versión, loader e imagen. |
| 🟣 **Interfaz oscura** | Diseño inspirado en Modrinth, en morado obsidiana. |

## 📱 Instalar el APK (sin PC)

1. Crea un repositorio nuevo en GitHub.
2. **Add file → Upload files** y sube `obsidian-v2.zip` (sin descomprimir).
3. **Add file → Create new file**, escribe la ruta `.github/workflows/apk.yml` y pega el contenido del workflow incluido.
4. Entra a la pestaña **Actions → Build Obsidian APK** y espera ~5 minutos.
5. Descarga `Obsidian.apk` desde **Releases → Obsidian (última versión)** o desde los *Artifacts* del run.
6. Instálalo (permite "instalar apps de orígenes desconocidos").

> Si prefieres subir las carpetas sueltas (`www/`, `assets/`, `package.json`, `capacitor.config.json`, `.github/`), el mismo workflow las compila directamente.

## 🔑 CurseForge

La API de CurseForge necesita una clave gratuita: <https://console.curseforge.com>.
En `www/index.html` busca la constante `CFKEY` y pon tu clave.

> ⚠️ La clave queda dentro del APK. Si compartes el APK públicamente, regenera la clave después de probarlo.

## 🧩 Cómo funciona

- App web (HTML/JS) empaquetada con **[Capacitor](https://capacitorjs.com)**.
- `CapacitorHttp` hace las peticiones de forma nativa (sin bloqueos CORS).
- **[JSZip](https://stuk.github.io/jszip/)** lee y crea los `.mrpack` / `.zip`.
- Los archivos exportados se guardan con el menú *Compartir* del teléfono.
- Los mods de CurseForge no pueden ir como enlace en un `.mrpack` (el formato solo admite Modrinth/GitHub), por eso se incrustan en `overrides/`.

## ⚠️ Notas

- Para exportar `.mrpack` hay que elegir versión y loader concretos (no "Todos").
- En Forge/NeoForge escribe la versión del loader; en Fabric/Quilt se rellena sola.
- Algunos autores de CurseForge bloquean descargas de terceros: ese mod puede fallar.
- Al importar un `.zip` de CurseForge, todos los archivos se tratan como mods.

## 🗂️ Estructura

```
obsidian/
├── www/index.html         ← toda la app
├── assets/                ← icono y splash (se generan los iconos Android en CI)
├── capacitor.config.json
├── package.json
└── .github/workflows/apk.yml
```

## 📄 Licencia

Proyecto personal. Minecraft es marca de Mojang/Microsoft. No afiliado a Modrinth ni CurseForge.
