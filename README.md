# Caissify Studio: downloads

This repository holds the **installers** for [Caissify Studio](https://caissify.com), a desktop chess database. The
source code lives in a separate, private repository; each release is built and uploaded here automatically, so
anyone can download it without a GitHub account.

**Download the latest version:** <https://github.com/lexisvar/caissify_studio_releases/releases/latest>

| System | File |
|---|---|
| macOS, Apple Silicon (M1 and newer) | `Caissify.Studio_<version>_aarch64.dmg` |
| macOS, Intel | `Caissify.Studio_<version>_x64.dmg` |
| Windows 10 and 11 (64-bit) | `Caissify.Studio_<version>_x64-setup.exe` |
| Linux, any distribution | `Caissify.Studio_<version>_amd64.AppImage` |
| Linux, Debian and Ubuntu | `Caissify.Studio_<version>_amd64.deb` |

## What is Caissify Studio?

- Your chess databases on your computer: import PGN files, search, filter, study and edit games. Works without
  internet and without an account.
- Analysis with Stockfish built in, opening names and ECO codes, the moves your own databases played in a position.
- With a free caissify.com account: Caissify DB, the big games database, and your own databases from caissify.com
  (download them to your computer or upload yours).
- In English and Spanish.

## Installing

**macOS:** open the `.dmg` and drag Caissify Studio to Applications. If macOS says it can't check the app, right-click
(or Ctrl+click) it in Applications, choose **Open**, then **Open** again. You only do this once.

**Windows:** the installer is not signed yet, so Windows may show *"Windows protected your PC"*. Click
**More info**, then **Run anyway**.

**Linux:** make the AppImage executable (`chmod +x`) and run it, or install the `.deb` with
`sudo apt install ./Caissify.Studio_<version>_amd64.deb`.

Updates are not automatic yet: download the new version from this page and install it over the old one. Your
databases stay where they are.

## Problems or ideas?

Email **support@caissify.com** with your system and what happened.

---

# Caissify Studio: descargas

Aquí están los **instaladores** de [Caissify Studio](https://caissify.com), una base de datos de ajedrez para
computadora. Descarga la última versión en <https://github.com/lexisvar/caissify_studio_releases/releases/latest>
(la tabla de arriba indica qué archivo corresponde a tu sistema).

- **macOS:** abre el `.dmg` y arrastra Caissify Studio a Aplicaciones. Si macOS dice que no puede comprobar la app,
  haz clic derecho sobre ella en Aplicaciones, elige **Abrir** y otra vez **Abrir**. Solo la primera vez.
- **Windows:** el instalador todavía no está firmado y Windows puede mostrar *"Windows protegió tu PC"*. Haz clic en
  **Más información** y luego en **Ejecutar de todas formas**.
- **Linux:** da permiso de ejecución al AppImage (`chmod +x`) y ábrelo, o instala el `.deb`.

Las actualizaciones aún no son automáticas: descarga la versión nueva aquí e instálala encima. Tus bases de datos no
se tocan. ¿Problemas o ideas? Escribe a **support@caissify.com**.
