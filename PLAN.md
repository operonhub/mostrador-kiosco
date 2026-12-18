# Mostrador — caja y finanzas para el kiosco

> Nombre de trabajo. Demo: `index.html` en esta carpeta (datos de ejemplo en el navegador).
> PIN demo: Sofi 1111 · Caro 2222 · Dueño 0000.

## Diagnóstico Operon

| | |
|---|---|
| **Tipo** | App web / herramienta interna (PWA) |
| **Complejidad** | Media (Alta si sumamos ARCA y QR de Mercado Pago) |
| **Stack sugerido** | Igual que Papelera Roma: HTML + JS vanilla, PWA instalable, Supabase, deploy en Vercel |
| **Riesgo principal** | Que se caiga internet en el kiosco y no puedan cobrar → la caja tiene que funcionar **offline** |
| **Dependencias del cliente** | Lista de productos (aunque sea el Excel del proveedor), equipo de la caja, CUIT + clave fiscal si quiere facturar |

**Diferencia clave con Papelera Roma:** allá todo es público y sin login. Acá se maneja plata y hay empleadas → **login por PIN, roles y permisos en la base (RLS)**. Una empleada no puede ver finanzas ni cambiar precios.

---

## 1. Módulos

### Caja (lo que usan las empleadas)
- Ingreso con PIN de 4 dígitos por persona (queda registrado quién vendió y quién cerró).
- **Apertura de turno** con el cambio inicial.
- Agregar productos de 3 formas:
  1. **Lector de código de barras USB/Bluetooth** ← la recomendada. Funciona como un teclado: escanea, escribe el código y "Enter". Cero configuración, instantáneo.
  2. **Cámara del celular/tablet** (para cuando no hay lector, o para cargar mercadería).
  3. **Buscador por nombre** + **fichas grandes** de "Más vendidos" (lo que no tiene código o se vende suelto).
- **Monto libre** para cargas SUBE, fotocopias, caramelos sueltos, "varios".
- **Cobro** con medio de pago (efectivo con cálculo de vuelto, MP QR, débito, crédito, transferencia).
- **Ticket**: imprimir en térmica de 58 mm o mandar por WhatsApp. Por defecto "no válido como factura".
- Casilla **"Emitir factura C (ARCA)"** por venta (con un valor por defecto que elige el dueño).
- **Ingresos/egresos de caja** (pagar al proveedor con plata de la caja, retiro del dueño).
- **Cierre de turno**: el sistema dice cuánto efectivo *debería* haber, la empleada carga lo que contó, queda la diferencia.

### Tickets (todos; la empleada ve solo los de su turno)
- Lista de todas las ventas con buscador por número o producto y filtro por medio de pago.
- Desde ahí se reimprime o se reenvía cualquier ticket.
- **Anular una venta:** el dueño puede siempre; la empleada solo en los 15 minutos siguientes y dentro de su turno. Queda registrado el motivo y quién la anuló, y el stock vuelve.

### Compras de mercadería (todos)
- La empleada registra lo que trae el proveedor: escanea los productos y pone cantidad y costo unitario.
- **Suma stock automáticamente.**
- Si el costo subió, actualiza el costo y le avisa al dueño para que revise el precio de venta.
- Forma de pago:
  - Efectivo de la caja: se descuenta solo del cierre.
  - Transferencia.
  - A pagar: queda en cuenta corriente con el proveedor hasta que se marca como pagada.
- El dueño ve cuánto se compró en el mes y cuánto les debe a los proveedores.

### Productos (solo el dueño)
- Alta escaneando el código → busca primero en **nuestra base**, después en **Open Food Facts** (gratis, tiene muchos productos argentinos con foto; probado en la demo con una Coca-Cola de 2,25 L real). Solo queda poner costo, precio y stock.
- **Carga con foto + IA**: foto de la góndola, la heladera o **la factura del proveedor** → la IA devuelve la lista (nombre, marca, tamaño, categoría) y el dueño confirma precios. *(En la demo está simulado.)*
- **Aumento masivo de precios** por categoría y % (clave con la inflación: llega la lista nueva y en 10 segundos está todo actualizado).
- Importar Excel/CSV del proveedor.
- Stock mínimo y alerta de reposición.

### Finanzas (solo el dueño, también desde su celular)
- Ventas de hoy / 7 / 30 días, contra el período anterior.
- Compras de mercadería del período.
- Ganancia bruta estimada (si se cargan costos).
- Ventas por hora (para saber cuándo poner más gente).
- Medios de pago.
- Lo que más se vende y lo que hay que reponer.
- **Historial de cierres de caja con la diferencia por turno y por empleada.**
- Cuánto se facturó en ARCA (útil para no pasarse de la categoría del monotributo).

---

## 2. Cobranza: qué hardware conviene

| Opción | Velocidad | Costo | Comentario |
|---|---|---|---|
| **Lector USB/Bluetooth + PC o tablet** | Instantáneo | Bajo (un lector básico alcanza) | **Recomendada para la caja** |
| Cámara del celular/tablet | 1–2 s por producto | $0 | Bien como respaldo y para cargar stock. Hay que sumar una librería para que ande en todos los navegadores (en Chrome de Android ya anda nativo) |
| Teclado / buscador | Lento | $0 | Para lo que no tiene código |

**Impresora de tickets:** térmica de 58 mm. Por USB en una PC imprime directo desde el navegador. Por Bluetooth desde Android hace falta un puente (app tipo RawBT o Web Bluetooth). Hay que definir el equipo antes de comprar.

---

## 3. Base de datos: Supabase y alternativas gratis

**Cuánto ocupa:** ~300 ventas por día → ~110.000 ventas por año. Con detalle e índices son unos 100 MB por año. Las fotos de productos comprimidas (~30 KB × 1.000) son ~30 MB. **Entra holgado en cualquier plan gratis.**

| Opción | Gratis | Contras |
|---|---|---|
| **Supabase en la cuenta del cliente** ✅ | 500 MB DB + 1 GB fotos | Se pausa después de 7 días sin uso. Un kiosco que abre todos los días no se pausa nunca |
| Supabase en la cuenta de Operon | Igual | ⚠️ El plan gratis permite **2 proyectos activos por organización**, y ya tenemos CRM, Reservas, Papelera… No escala |
| Cloudflare D1 + Workers | 5 GB, no se pausa nunca | Hay que escribir la API a mano (sin auth ni panel listo). Es la opción "gratis para siempre" si un día tenemos muchos kioscos |
| Firebase (Firestore) | Cuota diaria de lecturas | Cobra por lectura y es NoSQL. Para reportes de finanzas es incómodo |
| Solo en el dispositivo (IndexedDB) | Total | El dueño no ve nada desde su casa. Si se rompe la PC, se pierde todo. No sirve |

**Recomendación:** Supabase, con un proyecto **en una cuenta a nombre del kiosco** (la creamos con él). Costo de infraestructura: $0. El código es el mismo para todos los kioscos; cada cliente tiene su base. Si algún día lo vendemos a 20 kioscos, migramos a una base multi-cliente (Supabase Pro o D1).

**Offline (obligatorio):** la app es una PWA que guarda el catálogo en el dispositivo y pone las ventas en cola (IndexedDB). Si se corta internet se sigue cobrando, y las ventas se sincronizan cuando vuelve la conexión. Lo único que necesita internet es facturar en ARCA y el QR de MP; esas facturas quedan pendientes y se emiten después.

### Tablas (borrador)
`usuarios (pin_hash, rol)` · `productos (codigo, nombre, categoria, precio, costo, stock, minimo, favorito, foto)` · `turnos (apertura, monto_inicial, cierre, esperado, contado, abrió, cerró)` · `ventas (nro, turno, usuario, total, medio, pagó_con)` · `venta_items` · `movimientos_caja` · `compras` · `compra_items` · `proveedores` · `facturas (venta, tipo, punto_venta, nro, cae, vto)` · `historial_precios` · `catalogo_operon (codigo, nombre, marca, foto)` ← compartido entre clientes.

---

## 4. Facturación ARCA (opcional por venta)

- Si es monotributista emite **Factura C** a consumidor final (en montos chicos sin datos del cliente).
- **Directo contra los web services de ARCA** (WSAA + WSFEv1): gratis, pero el certificado digital del cliente tiene que vivir en un backend seguro (Edge Function de Supabase o función de Vercel), **nunca en el navegador**. Necesitamos que dé de alta un punto de venta "web service" y nos delegue el servicio con su clave fiscal (lo hace él; nosotros lo guiamos).
- **Con un intermediario** (AfipSDK, TusFacturas, etc.): menos trabajo y mantenimiento, pero tiene costo mensual (hay que verificar precios actuales).
- El ticket de la factura lleva CAE, vencimiento y el QR de ARCA.
- ⚠️ Qué vender sin factura es decisión del dueño con su contador. Nosotros le damos la casilla y el reporte de cuánto facturó; no lo asesoramos en eso.

---

## 5. La base de productos propia (la ventaja de Operon)

Cada producto que carga cualquier cliente (código + nombre + marca + foto buena) se guarda en un **catálogo Operon compartido** (sin precios ni stock, que son de cada kiosco). El kiosco 1 carga 800 productos a mano; el kiosco 5 escanea y casi todo ya aparece. Cadena de búsqueda: catálogo Operon → Open Food Facts → foto + IA → carga a mano.

---

## 6. Etapas y tiempos (estimados)

| Fase | Qué incluye | Tiempo |
|---|---|---|
| 0. Demo | Esta demo para mostrarle al dueño y ajustar | ✅ hecha |
| 1. MVP | Login por PIN, caja con lector, productos, aumento masivo, turnos y cierres, panel de finanzas, Supabase, PWA offline, ticket imprimible/WhatsApp | 2–3 semanas |
| 2. Carga inteligente | Cámara en todos los navegadores, Open Food Facts, foto + IA, importar Excel del proveedor, catálogo Operon | 1–2 semanas |
| 3. ARCA | Factura C por web service, reintentos offline, reporte para el monotributo | 1–2 semanas (depende de los trámites del cliente) |
| 4. Extras | QR de Mercado Pago con confirmación automática, alertas de cierre por WhatsApp al dueño, stock por proveedor | a definir |

**Precio:** ver `NOTAS-INTERNAS.md` (no se sube al repo).

---

## 7. Lo que hay que preguntarle al dueño

1. ¿En qué equipo cobran hoy? (¿PC, tablet, celular?) ¿Tienen lector de códigos o impresora térmica?
2. ¿Cuántos productos maneja más o menos? ¿Los proveedores le mandan listas en Excel?
3. ¿Es monotributista? ¿Qué categoría? ¿Ya factura electrónico con algo (el facturador de ARCA, Mercado Pago)?
4. ¿Cuántos turnos y empleadas hay? ¿Quién abre y quién cierra?
5. ¿Le cobran con QR de Mercado Pago? ¿Con qué posnet?
6. ¿Quiere controlar stock en serio (contar mercadería) o solo saber qué reponer?
