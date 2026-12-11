# Kobra 4 Server

**Imprime en tu Anycubic Kobra 4 con ACE 2 Pro desde el móvil, con el PC laminando por ti.**

Kobra 4 Server es un proyecto gratuito de **chema6785** formado por cuatro piezas que trabajan juntas:

| Pieza | Qué hace | Dónde se usa |
|---|---|---|
| **Kobra4Server.exe** | Programa de Windows: lamina tus modelos con OrcaSlicer y los manda a la impresora por Anycubic Cloud. Sirve la página del móvil. | PC |
| **La página del móvil** | Desde el navegador o la app: enviar modelos, ver la impresora, el ACE, la cámara, el gasto… | Móvil |
| **La app de Android** | La misma página como app, con avisos, widget, "Compartir", lector NFC de bobinas y un modo **sin PC**. | Móvil |
| **El fork de OrcaSlicer** | OrcaSlicer con la Kobra 4 integrada: imprime por la nube, muestra las bobinas y el gasto, y trae un plugin que revisa el G-code. | PC |

```
Móvil ──(página, "Compartir" o carpeta)──▶ PC con Kobra 4 Server ──(OrcaSlicer lamina)──▶ G-code
      ──▶ Anycubic Cloud ──▶ Kobra 4 (imprime ya, o se queda en la nube)
```

## ¿Qué puedo hacer con él?

- 📱 **Mandar un modelo desde el móvil** (archivo, enlace de Printables/Thingiverse o "Compartir" de Android), verlo en 3D, laminarlo y lanzarlo. → [[Enviar e imprimir|Enviar-e-imprimir]]
- 🔍 **Revisar el G-code antes de imprimir**: caudal, rayas de vibración, enfriamiento, primera capa, vuelco, soportes… y arreglarlo con un botón. → [[Revisión del G-code|Revisión-del-G-code]]
- 🖨️ **Controlar la impresora**: progreso, pausa, detener, ranuras del ACE, secador. → [[Impresora y ACE|Impresora-y-ACE]]
- 📷 **Ver la cámara** y recibir la foto de la pieza al terminar; vigilancia de fallos experimental. → [[Cámara y vigilancia de fallos|Cámara-y-vigilancia-de-fallos]]
- ⭐ **Reimprimir sin volver a laminar**, cola de impresiones y **lo que gastas en filamento** cada mes. → [[Mis impresiones y gasto|Mis-impresiones-y-gasto]]
- 🧵 **Saber cuánto filamento te queda** en cada bobina, con o sin Spoolman, y dar de alta bobinas Anycubic **por NFC**. → [[Bobinas y Spoolman|Bobinas-y-Spoolman]]
- 🏠 **Sensores en Home Assistant** para tus automatizaciones. → [[Home Assistant|Home-Assistant]]
- 🔔 **Avisos en el móvil** al laminar, empezar y terminar. → [[Avisos]]
- 🌍 **Usarlo fuera de casa** de forma segura. → [[Fuera de casa con Tailscale|Fuera-de-casa-con-Tailscale]]
- 💻 **Sacar más partido a OrcaSlicer en el PC**: bobinas en el diálogo de imprimir, plugin de revisión y perfiles de filamento desde Spoolman. → [[OrcaSlicer del PC|OrcaSlicer-del-PC]]

## Empieza aquí

1. [[Instalación]]: en 10 minutos tienes el PC y el móvil funcionando.
2. [[Enviar e imprimir|Enviar-e-imprimir]]: tu primera impresión desde el móvil.
3. ¿Palabras raras? Mira el [[Glosario]].
4. ¿Algo no va? [[Preguntas frecuentes|Preguntas-frecuentes]].

## Requisitos

- Una **Anycubic Kobra 4** (con o sin ACE 2 Pro) y una cuenta de **Anycubic Cloud**.
- Un **PC con Windows** encendido cuando quieras laminar (para Linux/Mac hay una versión con Python: [[Carpeta vigilada y recetas|Carpeta-vigilada-y-recetas]]).
- Un **móvil** (cualquier navegador; la app es solo para Android).
- Opcional: Tailscale, ntfy, Home Assistant con Spoolman.

> El PC es quien lamina y habla con la nube: tiene que estar encendido con Kobra 4 Server abierto. Para lo que no necesita laminar (ver la impresora, la cámara, imprimir algo que ya está en la nube) la app de Android tiene un **modo sin PC**.

## Seguridad, ante todo

**Nunca se imprime sin que confirmes en el móvil que la cama está libre.** El servidor comprueba que la impresora está conectada y libre, pero no puede ver si queda una pieza encima.
