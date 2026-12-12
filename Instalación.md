# Instalación

Necesitas tres cosas: **el fork de OrcaSlicer**, **Kobra4Server.exe** en el PC y **el móvil** en el mismo wifi.

## 1. El fork de OrcaSlicer (PC)

Kobra 4 Server lamina con el fork **OrcaSlicer-Kobra4**, que trae la Kobra 4 y la conexión con Anycubic Cloud.

1. Descárgalo de **[Releases](https://github.com/chema6785/OrcaSlicer-Kobra4/releases)** (`OrcaSlicer-Kobra4_Windows_Installer_x64.exe`, o el `.zip` portable) e instálalo o descomprímelo.
2. Añade la impresora **Anycubic Kobra 4** y, en su conexión (icono de señal junto a «Impresora»), pulsa **Log in to Anycubic** e inicia sesión con tu cuenta.
3. Abre la pestaña **Dispositivo**: deberías ver la impresora y el ACE.

> Iniciar sesión en un Orca **caduca el token** de los demás programas que usen tu cuenta. No pasa nada: con Kobra 4 Server abierto, basta con entrar en la pestaña **Dispositivo** del fork y Orca le pasa el token nuevo solo.

## 2. Kobra4Server.exe (PC)

1. Descarga **`Kobra4Server.exe`** de **[Releases](https://github.com/chema6785/OrcaSlicer-Kobra4/releases)**. No hace falta cuenta de GitHub ni instalar Python.
2. Ábrelo. Windows puede avisar porque no está firmado: **Más información → Ejecutar de todas formas**.
3. El programa encuentra solo OrcaSlicer y tu token de Anycubic, y arranca el servidor.

### La ventana del programa

| Zona | Para qué sirve |
|---|---|
| **Iniciar / Detener** | Arranca o para el servidor. **Comprobar impresora** revisa token, estado, ranuras del ACE y recetas. |
| **Conexión** | Normalmente no hay que tocar nada (el token llega desde Orca). **Leer del fork** lee el token guardado en disco y lo prueba antes de usarlo; **Pegar token…** lo pone a mano; **Cambiar…** busca `orca-slicer.exe` si está en otro sitio. |
| **Móvil** | La dirección, el **código QR**, la **contraseña** de la página y el acceso desde fuera de casa. |
| **Opciones** | Nivelar la cama antes de cada impresión, carpeta vigilada, avisos de ntfy, vigilancia de fallos, arrancar con Windows… |
| **Home Assistant, Spoolman y Thingiverse…** | Conexión opcional con tu casa domótica y tus bobinas (ver [[Home Assistant|Home-Assistant]]). |
| **Actividad** | Lo que va pasando con cada trabajo. |

Si cierras la ventana con el servidor en marcha, sigue funcionando junto al reloj (clic derecho → **Salir** para cerrarlo).
La configuración se guarda en `%APPDATA%\Kobra4Server`; los trabajos, fotos e impresiones guardadas en `%LOCALAPPDATA%\Kobra4Server`.

## 3. El móvil

1. Conecta el móvil al **mismo wifi** que el PC.
2. Escanea el **código QR** de la ventana.
3. Entra con la **contraseña** que muestra. No es la de Anycubic: solo protege la página, y puedes cambiarla.
4. En el menú del navegador, **Añadir a pantalla de inicio** la deja como una app.

¿Tienes Android? Instala además la [[App de Android|App-de-Android]]: encuentra el PC sola, tiene avisos, widget y modo sin PC.

## Siguientes pasos

- [[Enviar e imprimir|Enviar-e-imprimir]]: tu primera impresión.
- [[Fuera de casa con Tailscale|Fuera-de-casa-con-Tailscale]]: para usarlo fuera de casa y ver la cámara en el navegador.
- [[Avisos]]: notificaciones en el móvil.
- [[OrcaSlicer del PC|OrcaSlicer-del-PC]]: el plugin de revisión para Orca.

## Actualizar

Descarga la versión nueva y ábrela. El programa **cierra solo** cualquier copia anterior que siga abierta (aunque esté oculta junto al reloj) y "Arrancar con Windows" pasa a abrir la última. Tus ajustes se conservan.
