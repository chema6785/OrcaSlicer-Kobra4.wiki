# Avisos

Hay dos formas de recibir notificaciones en el móvil. Puedes usar una o las dos.

## Con la app de Android

La [[App de Android|App-de-Android]] trae sus propios avisos: laminado, imprimiendo, terminada, errores, filamento justo, posible fallo… No hay que configurar nada más que aceptar el permiso de notificaciones.

## Con ntfy (Android, iPhone o el navegador)

[ntfy](https://ntfy.sh) es una app gratuita de notificaciones. Funciona también fuera de casa, sin Tailscale.

1. Instala **ntfy** (Google Play o App Store).
2. En la app, pulsa **+** y escribe un **tema** con un nombre que nadie pueda adivinar, por ejemplo `kobra4-tunombre-x7k29q` (quien lo sepa podría leer tus avisos). Deja el servidor por defecto (ntfy.sh) y pulsa **Suscribirse**.
3. En Kobra 4 Server, en *Opciones*, escribe ese mismo nombre en **Avisos en el móvil (tema de ntfy)**.
4. Reinicia el servidor (**Detener → Iniciar**).

En la app de ntfy puedes cambiar el sonido y la prioridad de ese tema.

## Qué avisa

- Un modelo **termina de laminar**, **empieza a imprimirse**, **se sube a la nube** o **falla**.
- La impresión **termina** o **se cancela** (lo comprueba cada minuto, también con impresiones lanzadas desde otro sitio). El de "terminada" lleva la **foto real** de la pieza.
- La [[revisión del G-code|Revisión-del-G-code]] ha encontrado algo y el trabajo espera.
- **Filamento justo**, un color por debajo del límite (🛒), una bobina enlazada sola a una ranura.
- **Posible fallo** detectado por la cámara, con **⏸️ Pausar** e **Ignorar** (ver [[Cámara y vigilancia de fallos|Cámara-y-vigilancia-de-fallos]]).

Los avisos llevan la **imagen del modelo** y tocarlos abre la página. Con Tailscale activado, los de impresión traen además el botón **📷 Ver cámara**.
