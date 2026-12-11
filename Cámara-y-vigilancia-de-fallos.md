# Cámara y vigilancia de fallos

## 📷 Ver la cámara en directo

El botón **📷 Cámara** abre el vídeo en directo de la impresora. Va por la nube de Anycubic, así que necesita internet, y el navegador solo lo permite por **HTTPS**:

- **En la app de Android** funciona siempre, en casa y fuera.
- **En el navegador**, ábrela desde la dirección `https://….ts.net` de [[Tailscale|Fuera-de-casa-con-Tailscale]]. En la dirección `http://192.168…` de casa la página avisa de ello.

## Fotos durante la impresión

Mientras imprime, el PC saca una **foto cada 5 minutos** con un Chrome oculto (o Edge si no hay Chrome; tarda unos 10 s):

- La página y el widget de la app la enseñan bajo el progreso.
- **Al terminar** saca otra: el aviso de "terminada" lleva **la foto real de la pieza**.
- **🎞️ Así se imprimió**: las fotos de las 5 últimas impresiones, pasando como un vídeo.

Si no hay navegador o la cámara no contesta, todo sigue igual, sin foto.

> ¿Por qué un navegador oculto? La cámara de la Kobra 4 es vídeo WebRTC (Agora): solo un navegador con el vídeo abierto llega a ver un fotograma.

## Vigilancia de fallos (experimental)

Con **Vigilar fallos con la cámara** en las opciones del programa, mientras imprime el PC saca una foto **cada 90 s** y la compara con las anteriores. Si ve:

- **una maraña de hilos** ("espaguetis"), o
- **un cambio grande que se queda en el mismo sitio** (pieza despegada o movida)

en **dos fotos seguidas**, te avisa con la foto y los botones **⏸️ Pausar** e **Ignorar**. *Ignorar* la hace menos estricta para el resto de esa impresión. Con **Pausar sola si ve un fallo** pausa sin preguntar; **nunca detiene**: decides tú al ver la foto.

### Hasta dónde llega

Es una comparación de imágenes sencilla, **sin inteligencia artificial**: mira solo la zona de la cama, ignora los primeros minutos y no avisa por una sola foto rara.

- En pruebas simuladas avisó en ~1 de cada 3 fallos y dio una falsa alarma en ~1 de cada 10 tramos normales. Aún no se ha ajustado con fallos reales; por eso **por defecto solo avisa**.
- No ve los fallos lentos, y una mano dentro o un cambio fuerte de luz pueden parecer un fallo.
- Guarda lo que mide de cada foto en `trabajo\fotos\<impresión>\vigilancia.jsonl`, para ajustarla con impresiones reales.
