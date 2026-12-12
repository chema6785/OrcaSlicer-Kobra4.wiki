# Bobinas y Spoolman

Kobra 4 Server lleva la cuenta de **cuánto filamento queda en cada bobina** y avisa antes de imprimir si no llega. Hay dos formas: a mano, o con **Spoolman**.

## Sin Spoolman: gramos a mano

En **✏️ Editar ranuras**, toca una ranura y pon los gramos de la bobina al cargarla (1 kg = 1000).

- Cada impresión los va restando, también las mandadas desde Slicer Next o la pantalla (se asignan a la ranura con el mismo material y el color más parecido).
- Se ven como "~X g" en cada ranura.
- Antes de imprimir avisa si alguna ranura no tiene bastante (**⚠️ Filamento justo**).

## Con Spoolman

[Spoolman](https://github.com/Donkie/Spoolman) es un inventario de bobinas gratuito. Kobra 4 Server lo usa en vez de los gramos a mano.

### Instalar Spoolman en el PC

*Desde la versión 31.* Se instala en el mismo PC que Kobra 4 Server, con su propio instalador (sin Docker ni nada más):

1. Descarga **`Spoolman-Setup.exe`** de las [Releases](https://github.com/chema6785/OrcaSlicer-Kobra4/releases) y ábrelo. No pide ser administrador.
2. Deja marcada la casilla del **cortafuegos** (Windows pedirá permiso): así el móvil llega a Spoolman en casa.
3. Al terminar, Spoolman arranca solo con Windows, sin ventana. Para verlo: menú Inicio → **Spoolman** (abre `http://localhost:7912` en el navegador; la primera vez tarda unos segundos).

**En Kobra 4 Server no hay que configurar nada:** lo encuentra solo (en el registro sale "🧵 Spoolman encontrado"). Para comprobarlo: **Spoolman y Thingiverse…** → **Probar conexión**, que dice cuántas bobinas tiene.

Tus bobinas se guardan aparte, en `%LOCALAPPDATA%\Spoolman`, con una copia de seguridad cada noche, y se conservan si desinstalas o actualizas Spoolman. Si ya tienes Spoolman en otro equipo de casa (un NAS, una Raspberry Pi), escribe su dirección en **Spoolman y Thingiverse…**, por ejemplo `http://192.168.1.20:7912`.

- **Cada ranura se asocia a una bobina de Spoolman** en *✏️ Editar ranuras*: solo salen las bobinas que tienes, y el material y el color de la ranura se ponen solos.
- **Al terminar cada impresión**, los gramos reales (del historial de la nube, repartidos por ranura) se restan de esa bobina en Spoolman. Si Spoolman no responde, se guardan y se mandan después.
- **📦 Stock**: lo que te queda por material y color, y la **🛒 lista de la compra** con los colores por debajo del límite (250 g por defecto). Cuando un color baja del límite te llega un aviso (una vez).
- **Filamento justo** cuenta también las bobinas de la estantería del mismo material y color: si con ellas llega, solo avisa de que la tengas a mano; si ni con ellas, pregunta antes de imprimir.
- Al elegir la ranura de cada color de un modelo pintado se ven las **bobinas en stock** más parecidas.
- La app guarda una copia del stock para verlo con el PC apagado.

### 🔗 Enlace solo al cargar una bobina

Cada minuto el servidor mira las ranuras. Cuando cargas una bobina en el ACE:

- Si en Spoolman hay **una sola** de ese material y color libre, la enlaza a la ranura y te avisa.
- Si hay varias, te avisa para que elijas tú.
- Al sacar una bobina, la ranura se desenlaza.

(La nube de Anycubic solo dice material y color, no qué bobina exacta es.) Para apagarlo: `"spoolman_autolink": false` en `config.json`.

## 🏷️ Bobinas Anycubic por NFC

Las bobinas de Anycubic llevan una **etiqueta RFID** con material, color, peso y temperaturas. Con la [[App de Android|App-de-Android]]:

1. Abre la app y acerca la parte de atrás del móvil a la etiqueta (en el lateral del carrete).
2. Sale una tarjeta con el material, el color, el peso y las temperaturas.
3. Escribe los gramos que le quedan si no está nueva y, si la vas a cargar ya, elige la ranura.
4. Pulsa **➕ Añadir a Spoolman**.

El servidor crea la bobina (y, la primera vez, el fabricante Anycubic y ese filamento) con el **nombre de color oficial de Anycubic** (Orange, Peach Pink, Spring Leaf…) y su código SKU. Leer **la misma etiqueta otra vez** encuentra su bobina en vez de repetirla: sirve también para decir "esta va en la ranura 3".

Necesita Spoolman, un móvil con NFC encendido y, normalmente, el PC. Si Spoolman no responde en ese momento, la bobina queda **en espera** ⏳ y se añade sola cuando vuelva la conexión.

**Sin el PC:** en ⚙️ Ajustes de la app, marca *Spoolman sin el PC*. La app copia la dirección de Spoolman la próxima vez que encuentre el PC, y desde entonces da de alta bobinas y muestra el stock directamente. Como Spoolman está en el PC, sirve con Kobra 4 Server cerrado, pero el PC tiene que estar encendido (en casa o por Tailscale).

## Perfiles de filamento y calibración en OrcaSlicer

Con el plugin de Orca puedes **crear un perfil de filamento por cada bobina** de Spoolman y **guardar la calibración** (flujo, pressure advance, velocidad volumétrica máxima) en Spoolman. Ver [[OrcaSlicer del PC|OrcaSlicer-del-PC]] y [[Calibrar filamentos|Calibrar-filamentos]].
