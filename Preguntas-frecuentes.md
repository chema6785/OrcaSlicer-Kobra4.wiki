# Preguntas frecuentes

## Problemas

**La página dice "Sin respuesta del PC".**
Comprueba que Kobra 4 Server está abierto (por ejemplo, tras reiniciar el PC) y que el móvil está en el mismo wifi o con Tailscale activo.

**El programa dice que el token no vale / ha caducado.**
Iniciar sesión en otro Orca o en otro programa con tu cuenta de Anycubic caduca el token anterior. Con Kobra 4 Server abierto, abre el fork de OrcaSlicer y entra en la pestaña **Dispositivo**: Orca le pasa el token nuevo solo ("🔑 Token de Anycubic tomado de Orca").

**El móvil sigue viendo una versión antigua.**
Solo debe haber **un** Kobra 4 Server abierto. Las versiones nuevas cierran solas las copias anteriores; si no, ciérralas desde el icono junto al reloj (clic derecho → Salir).

**La cámara no se ve en el navegador.**
Necesita HTTPS: ábrela desde la dirección de [[Tailscale|Fuera-de-casa-con-Tailscale]] o desde la [[app de Android|App-de-Android]].

**Tailscale se queda en "Configurando…".**
Falta activar HTTPS en la consola de Tailscale (paso 3 de [[Fuera de casa con Tailscale|Fuera-de-casa-con-Tailscale]]).

**Un 3MF de MakerWorld no lamina.**
El servidor reintenta solo con los arreglos conocidos. Si aun así falla, el motivo sale en *Actividad*.

**Algo falla y no sé por qué.**
La página muestra el motivo del error. Los errores inesperados salen en *Actividad* y se guardan con todos los detalles en `%LOCALAPPDATA%\Kobra4Server\trabajo\errores.log`. Ese archivo es lo que hay que mirar (o adjuntar al pedir ayuda).

## Dudas

**¿Necesito el PC encendido?**
Para laminar, sí. Para ver la impresora, la cámara o imprimir algo que ya está en tu nube, la app de Android tiene un **modo sin PC**.

**¿Puede imprimir sola sin que yo confirme?**
No. Antes de imprimir siempre se confirma en el móvil que **la cama está libre**. La cola tampoco empieza sola.

**¿Por qué no puedo reimprimir desde el historial?**
Porque lo que se manda a imprimir es un archivo temporal que la impresora borra al terminar. Usa [[Mis impresiones|Mis-impresiones-y-gasto]], que guarda el G-code en el PC.

**¿Cuenta el gasto de lo que imprimo desde otros sitios?**
Sí: sale del historial de la impresora, así que cuenta todo (Slicer Next, la app, el USB…).

**¿Funciona con otras impresoras?**
Está hecho y probado para la **Kobra 4 con ACE 2 Pro**. Otras Anycubic con Anycubic Cloud podrían funcionar en parte, sin garantía.

## Seguridad

- La **contraseña** protege la página; elígela tú si la vas a usar fuera de casa.
- `config.json` guarda tu token de Anycubic (y, si los pones, el de Home Assistant y la clave de Thingiverse): **no lo compartas ni lo subas a internet**.
- El fork de Orca entra con la clave de `orca_bridge.json`, que cambia cada vez que se abre el servidor y solo vale desde el mismo PC.
- Los botones *Pausar* / *Ignorar* del aviso de fallo llevan una clave de un solo uso.
- **No abras puertos en el router**: usa Tailscale.

## Limitaciones

- Las piezas se colocan siempre automáticamente.
- El multicolor automático solo funciona con 3MF de OrcaSlicer o Bambu Studio.
- La nube tarda unos segundos en leer cada archivo; el servidor reintenta solo.
- La vigilancia de fallos es experimental.
