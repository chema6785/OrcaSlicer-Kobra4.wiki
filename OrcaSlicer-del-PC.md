# OrcaSlicer del PC

Además de laminar por debajo para el móvil, Kobra 4 Server ayuda cuando usas **el fork de OrcaSlicer** directamente en el PC.

## El fork OrcaSlicer-Kobra4

Es OrcaSlicer con la Kobra 4 integrada:

- **Imprime por Anycubic Cloud** desde la pestaña *Dispositivo* o *Imprimir placa*, con el ACE 2 Pro.
- El diálogo de imprimir trae las 4 opciones de la impresora: **nivelación**, **compensación de resonancia**, **time-lapse** y **calibración de flujo**.
- Perfiles oficiales de la Kobra 4 para todas las boquillas.

## El puente con Kobra 4 Server

Con Kobra 4 Server abierto en el mismo PC, al imprimir desde Orca (*Imprimir placa*) el diálogo muestra:

- **Qué gasta cada ranura del ACE** y cuánto le queda (gramos a mano o de Spoolman). Si no llega, en naranja; si tienes otra bobina del mismo color, te lo dice.
- **Lo que cuesta** el filamento de esa impresión.
- **Humedad**: si un ACE tiene más de la que aguanta el material, con la temperatura y las horas para secarlo.
- La **lista de la compra** y **lo gastado este mes**.
- El enlace **Bobinas y gasto**, que abre la página en el navegador del PC ya dentro.

Al imprimir, Orca le dice al servidor **qué ranuras usa**, así los gramos se restan de las bobinas correctas aunque haya dos del mismo color. Orca también le **pasa su token** de Anycubic al entrar en *Dispositivo*.

Sin Kobra 4 Server abierto, el fork imprime igual y simplemente no muestra nada de esto. Se encuentran por el archivo `%LOCALAPPDATA%\Kobra4Server\orca_bridge.json` (con una clave nueva cada vez, solo válida desde el mismo PC).

## El plugin «Kobra 4 - Revisión del G-code»

El fork trae el sistema de **plugins de OrcaSlicer** (en Python). Nuestro plugin hace dentro de Orca la misma [[revisión del G-code|Revisión-del-G-code]] que la página del móvil.

### Instalarlo

1. Descarga `kobra4_review_any.py` de **[Releases](https://github.com/chema6785/OrcaSlicer-Kobra4/releases)**.
2. En Orca, abre **Plugins**, pulsa la flecha ▾ junto a *Instalar plugin* → **Instalar plugin local** y elige el archivo.
3. **Actívalo** y acepta los permisos que pide: leer `orca_bridge.json`, hablar con Kobra 4 Server en este PC (`127.0.0.1`), usar un hilo y escribir sus perfiles en tu carpeta de perfiles de Orca.

### Usarlo

- **Cada vez que laminas** sale un aviso: «Revisión Kobra 4: todo bien» o los avisos encontrados. **Ver revisión** abre un panel a la derecha.
- **Aplicar arreglos** escribe los ajustes propuestos en el perfil que estás editando (sin guardarlo, como si lo cambiaras a mano). Vuelve a laminar para ver el resultado.
- **Crear perfiles de mis bobinas**: un perfil de filamento **«Spoolman · Fabricante Nombre»** por cada filamento de Spoolman con bobinas. Hereda el perfil de la Kobra 4 de su material y lleva color, temperaturas, precio y la calibración guardada. Aparecen en la lista de filamentos (paquete «Bobinas de Spoolman»). Pulsa otra vez al dar de alta bobinas nuevas.
- **Guardar calibración**: con un perfil «Spoolman · …» calibrado, guarda en Spoolman el flujo, el pressure advance y la velocidad volumétrica máxima (ver [[Calibrar filamentos|Calibrar-filamentos]]).

La revisión la hace Kobra 4 Server: con el servidor cerrado, el aviso lo dice. No mira los soportes que faltan (eso necesita el modelo, no el G-code).

## Guardar el perfil de la impresora

Si cambias ajustes de la impresora, guárdalos con el icono 💾 junto al perfil de impresora (o *Guardar como* para una copia con tu nombre). El token de Anycubic se guarda en el perfil solo al guardarlo; aun así, Kobra 4 Server lo recibe por el puente al abrir *Dispositivo*.
