# Calibrar filamentos

## ¿Hace falta?

Los perfiles de la Kobra 4 ya traen valores medidos por Anycubic. Por ejemplo, el **Anycubic PLA** con boquilla de 0,4:

| Ajuste | Valor de fábrica |
|---|---|
| Ratio de flujo | 0,98 |
| Pressure advance | activado, 0,034 |
| Velocidad volumétrica máxima | 12 mm³/s |

Con el filamento de Anycubic suelen ir bien: **si imprime bien, no hace falta calibrar**.

Merece la pena calibrar:

- con **filamentos de otras marcas** (heredan los mismos valores aunque sean distintos);
- si ves **defectos**: superficies de arriba ásperas o con huecos (flujo), esquinas abultadas o costuras marcadas (pressure advance);
- si quieres **imprimir más rápido**: los 12 mm³/s son prudentes, y la [[revisión del G-code|Revisión-del-G-code]] te dirá si vas al límite.

## Cómo calibrar (OrcaSlicer del PC)

Las pruebas están en el menú **Calibración** de OrcaSlicer. Cada una es una impresión pequeña: miras cuál salió mejor y apuntas el número. Hazlas con el perfil del filamento que calibras.

1. **Temperatura** (opcional): una torre con tramos a distintas temperaturas. El tramo con mejores puentes y menos hilos → filamento → *Temperatura de la boquilla*.
2. **Ratio de flujo**: pasada 1, eliges el cuadrado con la superficie de arriba más lisa; pasada 2, afinas. → filamento → *Ratio de flujo*.
3. **Pressure advance**: patrón o líneas; eliges dónde las esquinas o líneas quedan más limpias. → filamento → activa *Pressure advance* y escribe el valor.
4. **Velocidad volumétrica máxima**: un vaso que va acelerando. Mides a qué altura empieza a fallar y aplicas la fórmula de Orca (usa un poco menos). → filamento → *Velocidad volumétrica máxima*.

Las pruebas se mandan a imprimir como cualquier otra cosa (confirmando que la cama está libre).

> La *calibración de flujo* del diálogo de imprimir es otra cosa: la hace la propia impresora en cada impresión y no sustituye a la prueba 2.

## Guardar la calibración en Spoolman

Si usas Spoolman y el plugin de Orca (ver [[OrcaSlicer del PC|OrcaSlicer-del-PC]]):

1. En el panel del plugin, **Crear perfiles de mis bobinas**.
2. Elige el perfil **«Spoolman · …»** de ese filamento, calibra y escribe los valores.
3. Pulsa **Guardar calibración**: se guardan en el filamento de Spoolman (campo «Ajustes de Orca»), aparte para cada perfil de impresora.

La próxima vez que crees los perfiles ya salen con esos valores. Basta con calibrar **una vez por filamento**: otra bobina del mismo filamento usa los mismos valores.

## ¿La Kobra 4 hace caso del pressure advance?

OrcaSlicer escribe el pressure advance y las aceleraciones con comandos de Klipper (`SET_PRESSURE_ADVANCE`, `SET_VELOCITY_LIMIT`). Algunos usuarios de otras Anycubic con firmware KobraOS dicen que su impresora los ignora y solo entiende los antiguos (`M900`, `M204`). **En la Kobra 4 aún no está comprobado.**

Para saberlo, imprime la **torre de pressure advance**: si las esquinas cambian con la altura, la Kobra 4 lo entiende; si todos los tramos salen iguales, lo ignora.
