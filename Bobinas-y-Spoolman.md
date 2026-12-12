# Bobinas y Spoolman

Kobra 4 Server lleva la cuenta de **cuánto filamento queda en cada bobina** y avisa antes de imprimir si no llega. Hay dos formas: a mano, o con **Spoolman**.

## Sin Spoolman: gramos a mano

En **✏️ Editar ranuras**, toca una ranura y pon los gramos de la bobina al cargarla (1 kg = 1000).

- Cada impresión los va restando, también las mandadas desde Slicer Next o la pantalla (se asignan a la ranura con el mismo material y el color más parecido).
- Se ven como "~X g" en cada ranura.
- Antes de imprimir avisa si alguna ranura no tiene bastante (**⚠️ Filamento justo**).

## Con Spoolman

[Spoolman](https://github.com/Donkie/Spoolman) es un inventario de bobinas gratuito. Kobra 4 Server lo usa en vez de los gramos a mano, tanto si lo tienes como **complemento de Home Assistant** (conexión: ver [[Home Assistant|Home-Assistant]]) como **instalado por su cuenta en el PC** (abajo).

### Instalar Spoolman en el PC (sin Home Assistant)

*Desde la versión 31.* Si no usas Home Assistant:

1. Instala **[Docker Desktop](https://www.docker.com/products/docker-desktop/)** y ábrelo una vez.
2. En **PowerShell**, ejecuta una sola vez:
   ```
   docker run -d --name spoolman --restart unless-stopped -p 7912:8000 -v spoolman_data:/home/app/.local/share/spoolman -e TZ=Europe/Madrid ghcr.io/donkie/spoolman:latest
   ```
3. Abre **http://localhost:7912** en el navegador: es Spoolman. Arranca solo cada vez que se abre Docker.
4. En Kobra 4 Server: **Home Assistant, Spoolman y Thingiverse…** → en *Spoolman sin Home Assistant* escribe `http://localhost:7912` (deja vacío lo de Home Assistant) → **Probar conexión** (debe decir cuántas bobinas tiene) → **Guardar** y reinicia el servidor.

Funciona todo igual que con Home Assistant: ranuras, gasto, NFC, lista de la compra y perfiles de Orca. Solo los sensores de Home Assistant quedan apagados. Si Spoolman está en otro equipo de casa (un NAS, una Raspberry Pi), pon su dirección, por ejemplo `http://192.168.1.20:7912`.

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

Necesita Spoolman, un móvil con NFC encendido y, normalmente, el PC. Si Home Assistant no responde en ese momento, la bobina queda **en espera** ⏳ y se añade sola cuando vuelva la conexión.

**Sin el PC:** en ⚙️ Ajustes de la app, marca *Spoolman sin el PC*. La app copia la conexión a Spoolman la próxima vez que encuentre el PC, y desde entonces da de alta bobinas y muestra el stock directamente. Si Spoolman está instalado en el propio PC, la app solo llega a él con el PC encendido (en casa o por Tailscale).

## Perfiles de filamento y calibración en OrcaSlicer

Con el plugin de Orca puedes **crear un perfil de filamento por cada bobina** de Spoolman y **guardar la calibración** (flujo, pressure advance, velocidad volumétrica máxima) en Spoolman. Ver [[OrcaSlicer del PC|OrcaSlicer-del-PC]] y [[Calibrar filamentos|Calibrar-filamentos]].
