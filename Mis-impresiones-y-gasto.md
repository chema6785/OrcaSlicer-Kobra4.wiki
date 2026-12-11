# Mis impresiones, cola y gasto

## ⭐ Mis impresiones

Todo lo que laminas se guarda en el PC: el **G-code**, su **imagen**, el tiempo, los gramos y las opciones. Así puedes **reimprimir sin volver a laminar**:

1. Busca la impresión (hay un **🔎 buscador**).
2. Pulsa **🔁 Imprimir otra vez**: vuelve a *Trabajos* lista.
3. Elige la ranura de cada color si hace falta y pulsa *Imprimir* (o *A la nube*).

- Se guardan las **30 últimas**. Las que fijes con **📌 Fijar** no se borran nunca; **🗑️** borra una.
- Ves cuántas veces la has impreso y lo que cuesta.
- Si tienes cuenta de Anycubic, cada una se sube también a tu nube (☁️), para imprimirla desde la app **con el PC apagado**. Al borrarla aquí se borra de la nube.
- Se guardan en `%LOCALAPPDATA%\Kobra4Server\guardados`.

¿Por qué hace falta esto? Porque el historial de la impresora **no permite reimprimir**: los archivos que se mandan a imprimir son temporales y la impresora los borra al terminar.

## 🧾 Cola

Con **➕ Cola** vas apuntando impresiones guardadas. Cuando acaba una, el aviso dice cuál es la siguiente. Retira la pieza y pulsa **Cama libre → imprimir la siguiente**. **La cola nunca empieza sola**: siempre confirmas que la cama está libre.

## 💶 Filamento y gasto

1. Pon el **precio por kilo** de cada material (PLA, PETG, ABS…).
2. Verás lo que cuesta cada pieza al laminarla, en *Trabajos* y en *Mis impresiones*.
3. Arriba sale **lo gastado este mes**, y debajo los meses anteriores con gramos y número de impresiones.

Si un material no tiene precio propio se usa el de su base (el PLA-CF usa el del PLA).

El gasto sale del **historial de la impresora**, así que cuenta **todo** lo que imprime, lo mande quien lo mande (Kobra 4 Server, Slicer Next, la app o el USB). La impresora dice cuántos milímetros de filamento gastó de verdad (en las canceladas, solo lo que llegó a usar) y el servidor los pasa a gramos según el material. Se calcula con los precios de hoy.
