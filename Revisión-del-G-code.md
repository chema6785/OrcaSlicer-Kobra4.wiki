# Revisión del G-code

Antes de imprimir, Kobra 4 Server **lee el G-code laminado** (lo que de verdad va a hacer la impresora, no solo el perfil) y avisa de lo que puede salir mal. Si algo tiene arreglo, lo propone y lo aplica con un botón.

La revisión sale encima de los botones de cada trabajo en la página del móvil, y también **dentro de OrcaSlicer** con el plugin (ver [[OrcaSlicer del PC|OrcaSlicer-del-PC]]).

## Velocidad real, no la del perfil

La revisión **simula la impresora** (firmware Klipper): la aceleración de cada tipo de línea, la velocidad en las esquinas y el tramo mínimo a velocidad constante. En tramos cortos y curvas la velocidad real es más baja que la que pone el G-code. El tiempo que calcula se parece al de Orca en un ~3 %.

## Qué revisa

| Revisión | Qué mira | Por qué importa |
|---|---|---|
| **Soportes** | Si se laminó sin soportes, mide lo que cuelga en el aire con la pieza tal como está orientada. | Sin apoyo, los voladizos se caen. Arreglo: **Añadir soportes en árbol**. |
| **Caudal** | El pico real de mm³/s frente a la velocidad volumétrica máxima del filamento, con un gráfico por altura. | Si se pasa, la boquilla no funde a tiempo: subextrusión. |
| **Perímetro externo** | Cuánto se imprime dentro de tus **bandas de rayas (VFA)**, por defecto 45–65 y 90–110 mm/s. | A esas velocidades la impresora vibra y deja rayas en las paredes. Propone la velocidad más parecida a la tuya que las evita. |
| **Enfriamiento** | Capas más rápidas que el tiempo mínimo de capa; ventilador adecuado al material. | Capas que no enfrían se deforman o quedan blandas. |
| **Primera capa** | Velocidad real, altura y ancho de línea, temperatura de cama, ventilador. | De la primera capa depende que la pieza se pegue. |
| **Temperatura** | Dentro del rango del filamento y suficiente para el caudal medio. | A más caudal, más temperatura para fundir bien. |
| **Hilos y techo** | Retracción para el material, demasiadas retracciones, techos demasiado finos. | Hilos entre piezas, huecos o "almohadillado" arriba. |
| **Vuelco** | Altura de cada pieza frente al lado más estrecho de su base; avisa desde 3:1. | Piezas altas y estrechas se caen a mitad. |
| **Costura** | El modo de costura y hacia qué lado queda. | Una costura aleatoria o delante se nota. |

## Se respetan tus perfiles

El G-code se compara con **los perfiles de la Kobra 4 que elegiste** (con tus cambios): ventilador, retracción, temperatura de cama para tu placa, rango de boquilla. Si no los sigue (típico de un 3MF mal procesado), avisa y el arreglo vuelve a poner el valor del perfil. Solo lo que los perfiles no dicen usa valores orientativos por material.

Si escribes en **🧵 Datos del fabricante** lo que pone la etiqueta de tu bobina (boquilla y cama mín–máx), eso manda sobre el perfil.

## Arreglar y relaminar

Marca los arreglos que quieras y pulsa **🔧 Arreglar y relaminar**. Al terminar, la tarjeta dice qué cambió (valor original → nuevo), qué avisos quedan y cuánto cambian **tiempo, filamento y coste** ("+4 min · +1,2 g · +0,02 €").

- **↩️ Original** / **↩️ Todo al original**: deshace un ajuste o todos.
- Puedes escribir tu propio valor y **🔁 Relaminar con estos valores**.
- **💾 Usar siempre**: guarda los ajustes en el atajo, para que los próximos modelos salgan ya bien.

Con modelos de la carpeta vigilada o impresiones guardadas no se puede relaminar (el modelo ya no está): ahí solo avisa.

## Tus propias bandas de rayas (VFA)

Cada impresora vibra a sus propias velocidades. Para encontrar las de la tuya:

1. En OrcaSlicer del PC, imprime **Calibración → VFA**.
2. Apunta a qué velocidades salen rayas.
3. En la página, en **🔍 Revisión del G-code**, escríbelas así: `50-70, 95-105` (vacío para no revisarlas).

Al guardarlas se vuelven a revisar los trabajos que esperan.

## Si la revisión encuentra avisos

Con **Imprimir ya**, un aviso ⚠️ **detiene la impresión**: el trabajo se queda en *Trabajos* y te llega una notificación. Decides tú: imprimir igual, arreglar y relaminar, o descartar.
