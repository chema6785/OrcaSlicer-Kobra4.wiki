# Cómo está hecho

Para curiosos. El código está en la carpeta `tools/kobra4_server` del repositorio; la app en `tools/kobra4_android`.

## Principios

- **Python con solo la librería estándar**: sin dependencias que instalar (el `.exe` se compila con PyInstaller).
- **La app de Android en Java puro**, sin librerías.
- **Se compila en GitHub Actions**: cada cambio genera `Kobra4Server.exe` y `Kobra4.apk`.

## Piezas

| Archivo | Qué hace |
|---|---|
| `k4server.py` | Los trabajos (cola, laminar, subir, imprimir), la página del móvil y la API. |
| `k4gui.py`, `autodetect.py` | El programa de Windows: encuentra Orca y el token, QR, Tailscale, bandeja. |
| `anycubic_cloud.py` | Cliente de Anycubic Cloud: puerto en Python del cliente del fork (`AnycubicCloud.cpp`). |
| `slicing.py` | Lamina con la línea de comandos del fork y gestiona los perfiles de la Kobra 4. |
| `gcode_check.py`, `motion.py`, `overhangs.py` | La revisión del G-code, la simulación de la velocidad real (como Klipper) y la detección de voladizos. |
| `preview.py` | Dibuja la imagen del modelo a partir del G-code. |
| `library.py` | Mis impresiones, precios y gasto mensual. |
| `homeassist.py`, `winhttp.py` | Spoolman (en este PC, lo encuentra solo, o en su dirección); SSL de Windows de respaldo. |
| `spoolman_installer/` | `Spoolman-Setup.exe`: Spoolman con su propio Python, arranque oculto con Windows. |
| `spools.py`, `nfc_spools.py`, `ace_watch.py` | Gramos por bobina, alta por NFC, humedad del ACE y enlace solo de bobinas. |
| `failwatch.py` | La vigilancia de fallos con la cámara. |
| `orca_bridge.py`, `orca_presets.py` | El puente con el fork de Orca y los perfiles de filamento desde Spoolman. |
| `orca_plugin/kobra4_review_any.py` | El plugin de OrcaSlicer. |
| `model_links.py` | Enlaces de Printables y Thingiverse. |
| `viewer.py` | El visor 3D de la página (WebGL, sin librerías). |
| `gen_settings_schema.py` | Los ~420 ajustes de Orca en español, sacados del propio código del fork. |
| `upstream_watch.py` | Cada lunes mira las novedades de OrcaSlicer y avisa en un issue. |
| `test_k4server.py` | Los tests (sin red). |

En el fork (C++): `src/slic3r/Utils/Kobra4Bridge.cpp` y el diálogo de imprimir.

## Créditos y licencias

- **OrcaSlicer** y el fork de la Kobra 4 de **JeyciHouses1986**, en el que se basa este.
- **anycubic-cloud-api** (GPL-3.0+), para parte de las llamadas a Anycubic Cloud.
- **pyGCodeDecode** (MIT, FAST-LB at KIT): el planteamiento de la simulación de velocidad de `motion.py`, reescrito sin librerías.
- El formato de las etiquetas NFC de Anycubic es el descrito por la comunidad.

## Contribuir

¿Un fallo o una idea? Abre un *issue* en el repositorio, con el archivo `errores.log` si es un error.
