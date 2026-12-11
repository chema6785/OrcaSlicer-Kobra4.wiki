# Enviar e imprimir

Todo empieza en la página del móvil, en **Enviar un modelo**.

## 1. Elige el modelo

- **Un archivo** del móvil: STL, 3MF, OBJ, STEP o un **ZIP** con varios.
- **Un enlace**: directo al archivo, o la **página del modelo** en **Printables** o **Thingiverse**. El PC descarga sus archivos; si hay varios, salen todos marcados para elegir.
  - Thingiverse necesita tu clave gratuita (thingiverse.com/developers → crear app → *App Token*), que se pega en *Home Assistant, Spoolman y Thingiverse…* del programa.
  - **MakerWorld** no deja descargar desde otros programas: bájalo en el móvil y usa **Compartir → Kobra 4** (app de Android) o elige el archivo.
  - Si Printables o Thingiverse rechazan al PC (a veces bloquean programas), el aviso te dirá que hagas lo mismo.
- **"Compartir" de Android**: desde Drive, Descargas o el navegador, elige **Kobra 4** y el archivo llega a la página.

### Visor 3D

Con un STL, OBJ, 3MF o ZIP ves el modelo **en 3D sobre la cama de la Kobra 4** antes de laminar: gira con un dedo, acerca con dos, o usa *Frente*, *Lado* y *Arriba*. Debajo salen las **medidas** y un aviso si no cabe (260 × 260 × 260 mm) o si parece estar en otra unidad. En un ZIP con varios modelos, el botón 👁 enseña cada uno; desmarca los que no quieras y pulsa **Laminar los marcados** (cada uno va a su propia cama).

## 2. Elige cómo imprimirlo

- **Boquilla, calidad y filamento**, con los perfiles oficiales de la Kobra 4. *Según la ranura elegida* pone el perfil del material cargado en esa ranura.
- **Ranura del ACE**: toca la que quieras o deja **Auto**.
- **Más opciones**: soportes (árbol o normales), borde, placa de la cama (PEI texturizada por defecto), relleno, escala y timelapse.
- **⚙️ Todos los ajustes de OrcaSlicer**: más de 400 ajustes en las mismas pestañas que Orca, **en español** y con su ayuda (ⓘ). Tiene **buscador** ("costura", "retracción"…). Lo cambiado se marca en naranja y se puede deshacer (↺).
- **Nivelar la cama antes de imprimir.**
- **Atajos**: rellenan todo de una vez. Hay cuatro de serie y con **💾 Guardar como atajo** creas los tuyos.

La página recuerda tus últimas elecciones.

## 3. Lamina e imprime

| Botón | Qué hace |
|---|---|
| **Laminar y ver** | Lamina y enseña una **imagen del modelo laminado**, el **tiempo** y los **gramos**. Después eliges *Imprimir*, *A la nube* o *Descartar*. |
| **Imprimir ya** | Lamina e imprime. Pide confirmar que **la cama está libre**. Si la revisión encuentra algún aviso ⚠️, **no imprime**: el trabajo espera en *Trabajos* para que decidas. |
| **Solo subir a la nube** | Lamina y lo deja en tu nube de Anycubic. |

El laminado se hace por debajo, sin abrir ventanas en el PC. La misma imagen va dentro del G-code como miniatura para la pantalla de la impresora y la app de Anycubic.

Encima de los botones sale la [[Revisión del G-code|Revisión-del-G-code]], con arreglos de un toque.

## Multicolor y colores → ranuras

Con un 3MF de OrcaSlicer o Bambu Studio pintado en varios colores, cada color va a la ranura del ACE con el **mismo material y el color más parecido** ("3 colores → ranuras 1, 4, 2"). En **🎨 Colores del modelo → ranura del ACE** puedes cambiarlo antes de imprimir (por ejemplo, imprimir en azul y blanco un modelo pensado en rojo y negro) sin volver a laminar, mientras el material sea el mismo.

**Manda el filamento que elijas:** si eliges PLA, todos los colores se laminan con PLA, diga lo que diga el 3MF. En automático, si el 3MF pide un material que no está cargado, se usa el cargado y el trabajo lo indica ("PETG→PLA").

## Varias piezas y varias placas

Todas las piezas (también las de otras placas del 3MF) se ponen en una cama y OrcaSlicer las coloca y gira. Si no caben, cada cama sale como un trabajo aparte ("cama 1 de 2") con su foto, tiempo y filamento.

## 3MF de Bambu Studio y MakerWorld

Se laminan aunque los guardara un Bambu Studio más nuevo que OrcaSlicer, o para otra impresora (P1S, A1…). Se usan **siempre los perfiles de la Kobra 4**, no los del proyecto. Si el proyecto trae un ajuste que OrcaSlicer no acepta, el servidor lo quita y reintenta solo; si no deja etiquetar los objetos, se lamina sin etiquetas (solo se pierde poder saltarse un objeto a mitad).

## Limitaciones

- Las piezas se colocan siempre automáticamente: no se respeta la colocación del 3MF original.
- El multicolor automático solo funciona con proyectos 3MF de OrcaSlicer o Bambu Studio.
- Los STEP y los enlaces no se pueden ver en 3D antes de laminar.
