# Mostrador — guía para trabajar en el repo

Demo de caja y finanzas para un kiosco (proyecto de Operon). Plan completo en `PLAN.md`.

## Estructura
- **Todo está en `index.html`:** CSS en `<style>` y JS en `<script>`. No hay build ni npm.
- Única dependencia externa: **jsPDF** por CDN (para el ticket PDF), más Google Fonts.
- Datos en `localStorage` con la clave `mostrador-demo-v2`. Si cambiás la forma de los datos, subí la versión de la clave para que se regeneren los datos de ejemplo (`seed()`).
- Las vistas son funciones `renderX()`: Caja, Tickets, Compras, Productos y Panel (Finanzas). Los modales se arman con `modal(html)`.
- Roles: `empleada` ve Caja, Tickets (solo su turno) y Compras. `dueno` ve todo.

## Diseño
- Estética "kiosco": amarillo de cartel (`--yellow`), toldo rayado rojo (`.awning`), bordes negros con sombra dura (`--hard`), precios con forma de etiqueta (`.tag`) y carrito con forma de ticket de papel.
- Fuentes: Bricolage Grotesque (títulos), Inter (texto), IBM Plex Mono (números). Usá siempre las variables CSS, nunca colores sueltos.
- En celular (`max-width:900px`) las pestañas van abajo y el carrito se pliega en una barra. **Probá siempre a 375 px**, además de en la compu.
- Texto en español rioplatense (voseo), sin jerga técnica.

## WhatsApp
- "PDF por WhatsApp" usa el menú de compartir del teléfono (`navigator.share` con el archivo), igual que Electric Pana. En la compu descarga el PDF y abre WhatsApp Web. No hay API de WhatsApp.

## Deploy
- Push a `main` y Vercel publica solo en https://mostrador-kiosco.vercel.app.
- `PLAN.md` no se publica en la web (`.vercelignore`). `NOTAS-INTERNAS.md` (precios) no se sube al repo (`.gitignore`).
