# Lumiere Server

El servidor de **Lumiere**, un visor de fotos y video para Mac. Se instala en el Mac que tiene tus
fotos y deja que Lumiere las vea rápido, en casa o a distancia, sin subir nada a la nube: tus
fotos van directo de tu servidor a tu Mac.

Aquí están solo los instaladores. **[Descarga la última versión](https://github.com/Carlink/lumiere-server/releases/latest)**.

## Instalar

1. Descarga `Lumiere-Server-<versión>.pkg` en el Mac que tiene las fotos.
2. Ábrelo con **clic derecho → Abrir** (todavía no está firmado por un desarrollador de Apple, y
   macOS rechaza el doble clic la primera vez; en macOS 15 o posterior: Ajustes del Sistema →
   Privacidad y seguridad → «Abrir de todos modos»).
3. Continuar → Instalar. No pide contraseña: se instala solo para tu usuario.
4. Se abre su página en tu navegador: le pones nombre, eliges qué carpetas compartir y conectas tu
   Mac tecleando un **código de 6 dígitos** en Lumiere (Ajustes → Servidores → Agregar servidor).

Queda funcionando en segundo plano, arranca solo al iniciar sesión y pone su icono en la barra de
menús, desde donde se abre su página.

## Actualizar

El servidor mira aquí si hay una versión nueva (al arrancar, al abrir su página y cuando se lo
pides) y la instala con un clic desde su página o su icono de menú. También puedes abrir el
instalador nuevo encima del anterior: conserva tus carpetas y los dispositivos conectados.

Las versiones 0.3.0 y anteriores no encuentran las nuevas por sí mismas: instala una vez la
última versión a mano.

## Desinstalar

Icono de la barra de menús → «Desinstalar Lumiere Server…». Pregunta antes de quitar nada y puede
conservar la configuración. Si la app del servidor ya no está, usa `Desinstalar-Lumiere-Server.zip`.
Tus fotos y videos nunca se tocan.

## Permisos de macOS

- La primera vez que el servidor entra a Escritorio, Documentos, Descargas o a un disco externo,
  macOS pregunta: **Permitir**.
- Con discos externos conviene darle **Acceso total al disco**; su página dice si lo tiene y abre
  ese panel de Ajustes.
- Mientras no tenga firma de desarrollador, macOS trata cada versión como una app nueva: después
  de actualizar puede volver a pedir esos permisos.

## Requisitos

Mac con Apple silicon y macOS 14 o posterior.

## Qué hace y qué no

- Solo **lee** las carpetas que eliges. Nunca cambia ni borra tus fotos; «Mover a la papelera»
  existe solo si tú lo enciendes, y manda a la Papelera de ese Mac.
- Cada dispositivo tiene su propia llave, que puedes quitar cuando quieras, y Lumiere comprueba la
  identidad del servidor en cada conexión.
- No pasa tus fotos por servidores de terceros.

## Comprobar una descarga

Cada versión trae `SHA256SUMS.txt`:

```bash
shasum -a 256 -c SHA256SUMS.txt
```

---

Incluye FFmpeg (LGPL 2.1 o posterior) sin modificar, para las miniaturas de algunos formatos de
video; su licencia y la versión exacta van dentro de la app (`Contents/Resources`), y su código
está en <https://ffmpeg.org/releases/>.

© 2026 Carlos Castro & Claude
