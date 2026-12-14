# Lumiere Server

*[Read in English](README.md)*

El servidor de **Lumiere**, un visor de fotos y video para Mac, iPhone y iPad. Se instala en la
computadora o el NAS que tiene tus fotos y deja que Lumiere las vea rápido, en casa o a distancia,
sin subir nada a la nube: tus fotos van directo de tu servidor a tus dispositivos.

Aquí están solo los instaladores. **[Descarga la última versión](https://github.com/Carlink/lumiere-server/releases/latest)**.

## Elige el tuyo

| Dónde viven tus fotos | Descarga |
|---|---|
| Mac (Apple silicon, macOS 14 o posterior) | `Lumiere-Server-<versión>.pkg` |
| Windows 10 u 11 (x64) | `Lumiere-Server-<versión>-windows-x64-setup.exe` |
| Linux (x86_64, aarch64) | `.deb`, `.rpm`, o el `.tar.gz` para cualquier distribución |
| Docker | `ghcr.io/carlink/lumiere-server` o `carliink/lumiere-server` en Docker Hub; `compose.yaml` en cada versión |
| Synology (DSM 7.2 o posterior) | `Lumiere-Server-<versión>-synology-x86_64.spk` / `-aarch64.spk` |

En un Mac o en Windows ninguno pide administrador: el servidor se instala solo para tu usuario.
Al terminar se abre su página en tu navegador: le pones nombre, eliges qué carpetas compartir y
conectas tus dispositivos tecleando un **código de 6 dígitos** en Lumiere (Ajustes → Servidores →
Agregar servidor).

**La primera vez.** Los instaladores de Mac y Windows todavía no están firmados por un
desarrollador. En un Mac, clic derecho → Abrir (en macOS 15 o posterior: Ajustes del Sistema →
Privacidad y seguridad → «Abrir de todos modos»). En Windows, «Windows protegió su PC» → Más
información → Ejecutar de todas formas.

## Actualizar

El servidor mira aquí si hay una versión nueva (al arrancar, al abrir su página y cuando se lo
pides) y la instala con un clic desde su página o su icono. Las versiones 0.3.0 y anteriores no
encuentran las nuevas por sí mismas: instala una vez la última versión a mano.

## Desinstalar

- **Mac:** icono de la barra de menús → «Desinstalar Lumiere Server…». Si la app del servidor ya
  no está, usa `Uninstall-Lumiere-Server.zip` (`Desinstalar-Lumiere-Server.zip` hasta la 0.5.0).
- **Windows:** Configuración → Aplicaciones → Lumiere Server, o «Desinstalar Lumiere Server…» en su icono.
- **Linux:** `sudo apt remove lumiere-server` (o `sudo dnf remove`); el del `.tar.gz`,
  `lumiere-server uninstall`.
- **Synology:** Centro de paquetes → Lumiere Server → Desinstalar.

Pregunta antes de quitar nada y puede conservar la configuración. Tus fotos y videos nunca se tocan.

## Qué hace y qué no

- Solo **lee** las carpetas que eliges. Nunca cambia ni borra tus fotos. Agregar, mover y
  renombrar desde Lumiere, y «Mover a la papelera», existen solo si tú los enciendes, y la
  Papelera es la de esa computadora.
- Cada dispositivo tiene su propia llave, que puedes quitar cuando quieras, y Lumiere comprueba la
  identidad del servidor en cada conexión.
- Tus fotos nunca pasan por servidores de nadie más.

## Comprobar una descarga

Cada versión trae `SHA256SUMS.txt`:

```bash
shasum -a 256 -c SHA256SUMS.txt
```

---

Incluye FFmpeg (LGPL 2.1 o posterior) sin modificar, para las miniaturas de algunos formatos de
video; su licencia y la versión exacta van dentro de cada paquete, y su código está en
<https://ffmpeg.org/releases/>.

© 2026 Carlos Castro & Claude
