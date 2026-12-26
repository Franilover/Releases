# Garlia — Descargas

Este repositorio reúne las versiones compiladas y públicas de Garlia. El código fuente y los proyectos editables permanecen en sus repositorios privados.

## Elegir producto

Hay dos aplicaciones con versiones independientes. El número de una no corresponde al de la otra.

### Garlia Game

Juego desarrollado con Godot.

- **Tag pública:** `game-vX.Y.Z`
- **Título del release:** `Garlia Game vX.Y.Z`

| Plataforma | Arquitectura | Archivo |
|---|---|---|
| Android | ARM64 | `Garlia-Game-vX.Y.Z-Android-arm64.apk` |
| Linux | x86_64 | `Garlia-Game-vX.Y.Z-Linux-x86_64.zip` |
| Windows | x86_64 | `Garlia-Game-vX.Y.Z-Windows-x86_64.zip` |

### Garlia Web

Aplicación Android generada con Tauri.

- **Tag pública:** `web-vX.Y.Z`
- **Título del release:** `Garlia Web vX.Y.Z`
- **Paquete:** APK universal con ARM64, ARMv7, x86 y x86_64.

| Plataforma | Arquitecturas | Archivo |
|---|---|---|
| Android | ARM64, ARMv7, x86, x86_64 | `Garlia-Web-vX.Y.Z-Android-universal.apk` |

## Descargar

[Ver todas las versiones publicadas](https://github.com/Franilover/Releases/releases).

En cada release, revisa el título para elegir **Garlia Game** o **Garlia Web**. Las tags públicas empiezan por `game-` o `web-`, respectivamente.

## Verificar descargas

Cada paquete incluye su propio archivo `.sha256`.

En Linux, desde la carpeta donde descargaste los archivos:

```bash
sha256sum -c Garlia-Game-vX.Y.Z-Linux-x86_64.zip.sha256
sha256sum -c Garlia-Game-vX.Y.Z-Windows-x86_64.zip.sha256
sha256sum -c Garlia-Game-vX.Y.Z-Android-arm64.apk.sha256
sha256sum -c Garlia-Web-vX.Y.Z-Android-universal.apk.sha256
```

En Windows PowerShell puedes calcular la huella con:

```powershell
Get-FileHash .\archivo-descargado -Algorithm SHA256
```

Compara el resultado con el contenido del archivo `.sha256` correspondiente.

## Instalación

- **Windows:** extrae el ZIP y ejecuta `Garlia.exe`.
- **Linux:** extrae el ZIP, concede permiso de ejecución con `chmod +x Garlia.x86_64` y ejecuta el archivo.
- **Android:** instala el APK correspondiente al producto. Game ofrece un paquete ARM64; Web ofrece un APK universal.

## Versiones anteriores

Los releases ya publicados conservan sus tags, enlaces y nombres de archivo originales. La nomenclatura `game-v…` / `web-v…` y los nombres versionados se aplican a las próximas publicaciones.
