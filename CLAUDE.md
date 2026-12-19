# Mostrador — guía para trabajar en el repo

Demo de caja y finanzas (proyecto de Operon). La rama `main` es la versión genérica de kiosco; la rama `almacen-sabores-caseros` es la adaptación para "El Almacén de los Sabores Caseros". Plan completo en `PLAN.md`.

## Estructura
- **Todo está en `index.html`:** CSS en `<style>` y JS en `<script>`. No hay build ni npm.
- Única dependencia externa: **jsPDF** por CDN (para el ticket PDF), más Google Fonts (Nunito).
- Datos en `localStorage` con la clave `mostrador-almacen-v2`. Si cambiás la forma de los datos, subí la versión de la clave para que se regeneren los datos de ejemplo (`seed()`, determinístico con `mulberry32`).
- Las vistas son funciones `renderX()`: Caja, Tickets, Fiado, Compras, Productos y Finanzas (`renderPanel`). Los modales se arman con `modal(html)`.
- Roles: `empleada` (Norma PIN 1111, Lu PIN 2222) ve Caja, Tickets, Fiado y Compras. `dueno` (Ignacio, PIN 0000) ve todo.
- Venta por peso: productos con `unit:'kg'`, la cantidad se guarda en kg (`pesoModal`: por gramos o por plata).
- Libreta de fiado: saldo = ventas en fiado no anuladas − pagos (`S.fpays`).
- Fotos: `img/p/<EAN>.jpg` (Open Food Facts) e `img/s/<slug>.jpg` (Wikimedia Commons). Créditos en `img/CREDITOS.md`.
- Todo texto del usuario pasa por `esc()` antes de ir a `innerHTML`.

## Diseño
- Identidad del cartel: negro, blanco y verde botella, con cuadrillé verde (`--ging`). Logo dibujado en SVG (`logoSVG`): olla con cucharón y corazones.
- Verde de acción `--go` solo para botones principales (texto negro encima); `--wall` para números positivos. El rojo `--bad` solo para errores.
- Una sola fuente: Nunito, base 17px (lo usa gente de 50-60 años en el mostrador). Usá siempre las variables CSS, nunca colores sueltos.
- Sin lemas ni slogans. Firma de Operon chica en el login.
- En celular (`max-width:900px`) las pestañas van abajo y el carrito se pliega en una barra. **Probá siempre a 375 px y a 1024 px**, además de en la compu.
- Texto en español rioplatense (voseo), sin jerga técnica.

## Extras (simulados en la demo)
- QR de Mercado Pago, factura ARCA y carga por foto aparecen con la etiqueta "Extra": son simulados, no hay conexión real.

## WhatsApp
- "PDF por WhatsApp" usa el menú de compartir del teléfono (`navigator.share` con el archivo). En la compu descarga el PDF y abre WhatsApp Web. No hay API de WhatsApp.

## Deploy
- Push a `main` y Vercel publica solo en https://mostrador-kiosco.vercel.app. Otras ramas generan una vista previa propia.
- `PLAN.md` no se publica en la web (`.vercelignore`). `NOTAS-INTERNAS.md` (precios) no se sube al repo (`.gitignore`).
