# Garlia — Descargas

Repositorio público de las versiones compiladas de Garlia. Aquí se publican los instaladores y paquetes; el proyecto editable y su código fuente se mantienen en privado.

## Descargar

[**Descargar la última versión**](https://github.com/Franilover/Releases/releases/latest)

Cada versión completa incluye:

| Plataforma | Archivo |
|---|---|
| Windows 64 bits | `Garlia-Windows-x86_64.zip` |
| Linux 64 bits | `Garlia-Linux-x86_64.zip` |
| Android ARM64 | `Garlia-Android-arm64.apk` |

Cada descarga incluye un archivo `.sha256` para verificar su integridad.

## Instalación

- **Windows:** extrae el ZIP y ejecuta `Garlia.exe`.
- **Linux:** extrae el ZIP, concede permiso de ejecución con `chmod +x Garlia.x86_64` y ejecuta el archivo.
- **Android:** instala el APK en un dispositivo ARM64. La versión de prueba usa firma de depuración y no está destinada a Google Play.

## Verificar archivos

En Linux, dentro de la carpeta de descargas:

```bash
sha256sum -c Garlia-Linux-x86_64.zip.sha256
sha256sum -c Garlia-Windows-x86_64.zip.sha256
sha256sum -c Garlia-Android-arm64.apk.sha256
```

En Windows PowerShell puedes comparar el valor de `Get-FileHash -Algorithm SHA256` con el contenido del archivo correspondiente.

## Versiones

[Ver todas las versiones y sus notas](https://github.com/Franilover/Releases/releases).
