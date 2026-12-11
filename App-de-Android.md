# App de Android

Es la misma página del móvil dentro de una app, con funciones extra. Para laminar sigue haciendo falta el PC.

## Qué añade

- **Encuentra el PC sola** en el wifi de casa, sin escanear el QR.
- **"Compartir" desde cualquier app** (Drive, Descargas, el navegador…), también en casa sin Tailscale. Compartir un enlace lo pone en "enlace directo".
- **Avisos propios** (laminado, imprimiendo, terminada, errores) con la imagen del modelo y el botón **📷 Ver cámara**, sin instalar ntfy.
- **El progreso siempre a la vista**: una notificación fija con porcentaje, tiempo y capa, y un **widget** con lo mismo y la última **foto de la cámara** (tocarla abre el directo). El widget lleva **⏸️ Pausa / ▶️ Reanudar** y **⏹️ Detener** (este pide confirmación).
- **La cámara** funciona en casa y fuera, con cualquier dirección.
- **🏷️ Lector NFC** de bobinas Anycubic (ver [[Bobinas y Spoolman|Bobinas-y-Spoolman]]).

## Modo "sin PC"

Cada vez que conecta con el PC, la app guarda el token de Anycubic y la página de la cámara. Si luego **no encuentra el PC**, abre **"Kobra 4 · sin PC"**, que habla directamente con Anycubic Cloud:

- La impresora: estado, temperaturas, progreso con pausa, reanudar y detener.
- Las ranuras del ACE, el secador y el cambio de material y color de una ranura, con el aviso de humedad.
- La **cámara**.
- Tus **G-code de la nube** para imprimirlos (ranura automática o la que elijas, nivelar antes y confirmación de cama libre).
- **⭐ Mis impresiones** (copiadas del PC cada vez que lo encuentra), el **historial** y los gramos de cada bobina.
- La notificación fija y el widget siguen funcionando, y avisa cuando termina, se cancela o se pausa (¿filamento acabado?).
- Con *Spoolman sin el PC* activado: alta de bobinas por NFC y stock al momento.

Para laminar algo nuevo hace falta el PC.

## Instalarla

1. Descarga **`Kobra4.apk`** desde GitHub: **Actions → Build Kobra 4 Android app → la última ejecución → Artifacts** (viene en un ZIP).
2. Ábrela en el móvil. Android pedirá permiso para instalar apps de ese origen: acéptalo. Como no viene de Google Play puede avisar de que es de un desarrollador desconocido: **Instalar de todas formas**.
3. Al abrirla busca el PC. Pon la **contraseña** de la página y, si usas Tailscale, la dirección `https://….ts.net` en "fuera de casa" (si Tailscale ya estaba activo en el PC, se rellena sola).
4. Acepta los **avisos**. Para el widget: mantén pulsada la pantalla de inicio → Widgets → Kobra 4.

Las versiones nuevas se instalan **encima** de la anterior sin perder los ajustes.

## Ajustes

**⚙️ Ajustes de la app**, abajo del todo en la página: direcciones, contraseña, avisos y *Spoolman sin el PC*.

La notificación fija es la que mantiene la app al tanto de la impresora. Si te molesta, silencia el canal "Estado de la impresora" en los ajustes de Android, o apaga los avisos en la app.

> Con *Spoolman sin el PC*, el token de Home Assistant queda guardado en el móvil. Si pierdes el móvil, bórralo en tu perfil de Home Assistant → Seguridad. Al desmarcar la opción la app lo olvida.
