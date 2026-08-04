# Guapísimos Peluquería Canina — Landing Page

Página nueva, propia y **gratuita** para alojar en GitHub Pages. No depende de `usdtmaker.com` ni de ninguna plataforma de terceros — el código es 100% tuyo.

## Qué incluye
- Diseño **glassmorphism**: paneles translúcidos con efecto de vidrio esmerilado sobre un fondo con manchas de color difuminadas, en la gama azul/negro/blanco de tu logo.
- Logo real integrado (header, hero y footer).
- Sección de servicios en formato "ticket" con tus 6 paquetes reales (spa mini, medianas, grandes, pelo corto, gatos, y servicios adicionales).
- Sección **Antes / Después** con slider interactivo (arrastrar para comparar).
- Galería lista para tus fotos reales.
- Sección "Conócenos" con espacio reservado para video (institucional o reel de Instagram/YouTube).
- Sección **Tips de cuidado canino** tipo acordeón, con consejos reales de grooming.
- Reservas con **dos pestañas**: formulario rápido a WhatsApp (horario 8 AM–3 PM, formato 12h), y un panel para conectar un **calendario en vivo (Calendly, gratis)** cuando quieras evitar dobles reservas.
- Botón de **Waze** y de Google Maps en la sección de ubicación.
- Botón flotante de WhatsApp.
- Mapa embebido con tu dirección real.
- Diseño responsivo (se ve bien en celular y computador).

## 1. Personalizar antes de publicar

Abre `index.html` con cualquier editor de texto (o el editor de archivos de GitHub) y busca estos puntos:

| Qué cambiar | Dónde buscar en el archivo |
|---|---|
| **Tu logo** | ✅ Ya integrado. El archivo `logo.png` está en la carpeta y se usa en el header, el hero y el footer. Si quieres cambiarlo, solo reemplaza `logo.png` por tu nuevo archivo con el mismo nombre. |
| **Colores** | ✅ Ya ajustados a la gama azul/negro/blanco de tu logo. Si quieres afinar el tono exacto, edita las variables al inicio del `<style>` (`--gold`, `--gold-deep`, `--sage`, `--sage-deep`, `--blush`) — todas están en formato `#RRGGBB`. |
| **Fotos antes/después** | Busca `id="antes-despues"`. Hay un comentario justo arriba de `.ba-grid` con las instrucciones exactas: cambia el `style="background:..."` de `.ba-before` y `.ba-after` por `background-image:url('fotos/tu-foto.jpg')`. |
| **Video de "Conócenos"** | Busca `id="conocenos"`. Ahí hay un comentario `<!-- Para agregar tu video real... -->` con dos opciones ya escritas: (A) un archivo `.mp4` propio, o (B) un video embebido de YouTube/Instagram. Solo descomenta y reemplaza el `div.video-frame` por el bloque que corresponda. |
| **Fotos de la galería** | Busca `id="galeria"`. Crea una carpeta `fotos/` con tus imágenes y reemplaza cada `<div class="gallery-item">` por `<div class="gallery-item filled" style="background-image:url('fotos/tu-foto.jpg')"></div>` |
| **Tips de cuidado** | Busca `id="tips"`. Cada `<details class="tip-item">` es una pregunta — edita el `<summary>` (pregunta) y el `<p>` (respuesta), o agrega más bloques copiando el patrón. |
| **Calendario en vivo** | Busca `id="reservar"` → `calendar-placeholder`. Justo arriba hay un comentario con el paso a paso para conectar Calendly gratis (crear cuenta, crear tipo de evento, pegar tu link). Mientras no lo actives, esa pestaña muestra un aviso informativo — no rompe nada. |
| **Servicios y precios** | Busca `id="servicios"`. Cada bloque `<div class="ticket">...</div>` es un servicio — edita el nombre, la lista de incluidos, el precio y la duración. |
| **Horario de citas del formulario** | Busca `id="time"`. Es un selector con franjas de 30 min entre 8:00 AM y 3:00 PM en formato 12 h — agrega, quita o cambia las `<option>` si necesitas otra franja. |
| **Número de WhatsApp** | Busca `WHATSAPP_NUMBER` cerca del final del archivo (en el `<script>`), y también `wa.me/573045304836` (aparece en el botón flotante y en el footer). Ya está puesto tu número público (304 530 4836), verifícalo. |
| **Waze** | Busca `ul.waze.com` en la sección de ubicación. Ya tiene la coordenada de tu local — si algún día te mudas, genera un nuevo enlace desde la app de Waze (botón compartir ubicación) y reemplázalo. |
| **Dirección y horario** | Busca `id="ubicacion"`. Ya están puestos con los datos públicos (Cra 29 #33-73, Bucaramanga; lun–sáb 8:00 am–7:00 pm) — confírmalos y ajústalos si cambiaron. |
| **Instagram** | Busca `instagram.com/guapisimospeluqueriacanina` en el footer, ya apunta a tu cuenta real. |

> Todo el sitio es un solo archivo (`index.html`), así que puedes editarlo directamente desde la web de GitHub sin instalar nada.

## 2. Publicar gratis en GitHub Pages

1. Crea una cuenta en [github.com](https://github.com) si no tienes una.
2. Crea un repositorio nuevo, público, con el nombre que quieras (ej. `guapisimos-web`).
3. Sube estos archivos (`index.html`, `logo.png`, y tu carpeta `fotos/` si agregas fotos reales):
   - Opción fácil: en la página del repositorio, clic en **"Add file" → "Upload files"**, arrastra los archivos y confirma con **"Commit changes"**.
4. Ve a **Settings → Pages** (menú lateral del repositorio).
5. En "Build and deployment", en **Source**, selecciona **"Deploy from a branch"**.
6. En **Branch**, elige `main` y la carpeta `/ (root)`, luego **Save**.
7. Espera 1–2 minutos. Tu página quedará publicada en:
   `https://TU-USUARIO.github.io/NOMBRE-DEL-REPOSITORIO/`

Ese enlace es el que puedes poner en tu bio de Instagram, reemplazando el de `usdtmaker.com`.

## 3. (Opcional) Dominio propio

Si más adelante quieres algo como `www.guapisimos.com`, puedes comprar un dominio (ej. en Namecheap o GoDaddy) y conectarlo a GitHub Pages gratis desde la misma sección **Settings → Pages → Custom domain**.

## Notas
- El efecto "glass" usa `backdrop-filter: blur()`, soportado por todos los navegadores modernos (Chrome, Safari, Edge, Firefox reciente). En navegadores muy antiguos, los paneles simplemente se ven como fondo semitransparente sin desenfoque — no rompe el diseño.
- No se usa `localStorage` ni almacenamiento del navegador — el formulario solo arma un enlace de WhatsApp, así que funciona igual en cualquier hosting estático gratuito (GitHub Pages, Netlify, Vercel, etc.), no solo en GitHub Pages.
- Todos los datos de contacto (dirección, teléfono, horario) se tomaron de fuentes públicas o de lo que me indicaste — revísalos y corrígelos si algo cambió.
