# Carpeta vigilada y recetas

## Carpeta vigilada

Una forma de mandar modelos sin abrir la página: elige una carpeta en *Opciones* (por ejemplo, dentro de Google Drive) y deja ahí los archivos.

- Se crea una **subcarpeta por receta** (`PLA-estandar`, `PLA-rapido`, `PLA-soportes`, `PETG`); lo que dejes en una se lamina con esa receta.
- **Solo subir a la nube** (por defecto): se lamina y se sube, sin imprimir.
- **Imprimir directamente**: úsalo solo si la cama suele estar libre.
- Los modelos terminados pasan a `procesados/` o `fallidos/`.

## Recetas (atajos)

Vienen cuatro: *PLA 0.4 estándar*, *PLA 0.4 rápido*, *PLA 0.4 con soportes* y *PETG 0.4 resistente*. Desde la página puedes crear las tuyas con **💾 Guardar como atajo**. Las de serie se cambian en `config.json`:

| Campo | Qué es |
|---|---|
| `name` | Nombre que ves en el móvil |
| `folder` | Subcarpeta de la carpeta vigilada |
| `printer`, `process`, `filament` | Perfiles de impresora, proceso y filamento (nombre en el fork o ruta a un `.json` exportado) |
| `slot` | Ranura del ACE (1–8) que usar siempre |
| `color` | Color preferido (`#RRGGBB`): elige la ranura del material con el color más parecido |
| `sparse_infill_density`, `enable_support`, `support_type`, `brim_type` | Cambios sobre el perfil de proceso |
| `scale`, `orient` | Escala (1 = 100 %) y orientación automática |
| `timelapse` | `true` para grabar timelapse |
| `auto_leveling` | `true` para nivelar la cama antes de imprimir |

Sin `slot` ni `color`, cada filamento va a una ranura cargada con el mismo material. Si no hay ninguna, el trabajo falla y dice qué ranuras hay cargadas.

## Sin el programa: Python y línea de comandos

Para Linux, Mac o si prefieres no usar el .exe. Solo necesita **Python 3.9+**, sin librerías extra.

1. Copia `config.example.json` a `config.json` en la carpeta `tools/kobra4_server`.
2. Pon tu token en `anycubic_token` (el campo *API key* de la impresora en el fork, tras "Log in to Anycubic"). Con varias impresoras en la cuenta, pon en `printer` su nombre de la app.
3. Pon una contraseña en `web.password`. Si OrcaSlicer no está en `C:\Program Files\OrcaSlicer`, indica `orca_path`.
4. Comprueba: `python k4server.py --check`
5. Arranca: `python k4server.py` y abre en el móvil `http://IP-del-PC:8765`.

Un solo modelo, sin servidor: `python k4server.py modelo.stl -r "PLA 0.4 estándar" --print`
