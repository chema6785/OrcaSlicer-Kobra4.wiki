# Fuera de casa con Tailscale

[Tailscale](https://tailscale.com) es una VPN gratuita para uso personal que conecta tu móvil con tu PC estés donde estés, **sin abrir puertos en el router**. Con ella:

- la página funciona fuera de casa;
- la cámara funciona en el navegador (necesita HTTPS);
- los avisos traen el botón **📷 Ver cámara**;
- la página aparece en el menú "Compartir" de Android al instalarla desde Chrome.

## 1. En el PC

- Descarga Tailscale de **tailscale.com/download** e instálalo.
- Inicia sesión (vale tu cuenta de Google). Su icono junto al reloj debe poner *Connected*.

## 2. En el móvil

- Instala **Tailscale** desde Google Play o la App Store.
- Inicia sesión **con la misma cuenta** que en el PC y acepta crear la VPN.

## 3. Activa HTTPS en Tailscale (una sola vez, imprescindible)

Sin esto, el programa se queda en "Configurando Tailscale…".

- Entra en **login.tailscale.com/admin/dns** (o, en Tailscale del PC, **Open admin console → DNS**).
- Comprueba que **MagicDNS** está activado.
- Más abajo, en **HTTPS Certificates**, pulsa **Enable HTTPS** y confirma.

## 4. En Kobra 4 Server

- Con el servidor en marcha, marca **Acceso desde fuera de casa (Tailscale, HTTPS)**. La primera vez puede tardar hasta un minuto.
- En *Actividad* debe salir "Accesible desde fuera de casa en https://….ts.net", y el QR cambia a esa dirección.
- Si se queda en "Configurando Tailscale…", revisa el paso 3, desmarca la casilla y vuelve a marcarla.

## 5. En el móvil, una sola vez

- Abre la dirección `https://….ts.net` en **Chrome** (escaneando el QR). La primera vez tarda unos segundos mientras se crea el certificado.
- Entra con la contraseña y, en el menú ⋮, pulsa **Añadir a pantalla de inicio** o **Instalar app**.
- En la [[App de Android|App-de-Android]], pon esa dirección en "fuera de casa".

Desde entonces funciona en casa y fuera, siempre que Tailscale esté activo en el móvil y el PC encendido.

> **No abras puertos en el router** para esto: la página quedaría expuesta a todo internet.
