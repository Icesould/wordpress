# Traspaso: tienda en línea de tecnología con WordPress + WooCommerce (LocalWP)

> Pega este archivo completo en la nueva sesión de Claude Code que corre en mi PC.
> Adjunta también el documento original **"Estructura_completa_de_la_tienda_en_línea.md"**, que es la especificación completa.

## Quién soy y qué quiero

- Quiero montar una **tienda en línea de productos de tecnología** usando **WordPress + WooCommerce**.
- Todo debe ser **gratis** mientras se construye: se desarrolla en **LocalWP** (en mi PC) y solo se pasará a un hosting de pago cuando la tienda esté lista para abrir.
- Hablo español. Explícame los pasos de forma clara y pídeme confirmación antes de cambios grandes.

## Decisiones ya tomadas

| Decisión | Respuesta |
| --- | --- |
| Qué se vende | Tecnología (necesita especificaciones: marca, modelo, capacidad, color, garantía) |
| Dónde se entrega | Todo Nicaragua |
| Cómo se cobra | Tarjeta |
| Moneda | Córdobas (NIO) y dólares (USD) |
| Quién administra | Yo solo, por ahora |
| Entorno | LocalWP en mi PC (Windows, equipo "ICE-Desck") |

### Pendiente de decidir

- **Moneda de cobro.** WooCommerce cobra en una sola moneda. Opciones:
  - Cobrar en una (USD o NIO) y **mostrar la otra como referencia** ("$120 ≈ C$4,400"), con un mini plugin propio y el tipo de cambio editable en el panel.
  - Usar el plugin gratuito **CURCY – Multi Currency** (revisar los límites de la versión gratis).
  - Conviene que la moneda de cobro sea la misma en que la pasarela del banco paga. **Pregúntame antes de configurarla.**

## Contexto importante

- **Pago con tarjeta en Nicaragua:** Stripe **no** está disponible. Opciones:
  - **PayPal**, con el plugin oficial gratuito "WooCommerce PayPal Payments". Hay que verificar que una cuenta de Nicaragua pueda **recibir** pagos.
  - **La pasarela del banco local**, por ejemplo BAC Credomatic. Cobra comisión y requiere trámite.
  - Mientras tanto, en LocalWP usar **pagos de prueba** (por ejemplo "Pagos por cheque" o "Transferencia" renombrados para pruebas) para poder probar el flujo completo.
- **Envíos:** zonas por departamento de Nicaragua (por ejemplo Managua y Resto del país), más retiro en tienda. Verificar si WooCommerce trae los departamentos de Nicaragua; si no, usar zonas por país o código postal.
- La especificación original propone Next.js + Supabase. **Eso se descarta:** WordPress + WooCommerce cubre base de datos, login, carrito, pedidos y panel. Las reglas técnicas del documento (precios calculados en el servidor, copia del precio en el pedido, stock en una transacción) ya las resuelve WooCommerce.
- Existe un sitio en WordPress.com (**icemoney4.wordpress.com**, plan gratuito) con una página "Inicio" en borrador. **No es parte de este proyecto**: el plan gratuito no permite plugins, por eso se eligió LocalWP.

## Qué cubre WooCommerce y qué plugins gratuitos usar

**Incluido en WooCommerce (sin plugins extra):** catálogo, categorías, marcas, variantes, ficha de producto, pestaña de especificaciones (atributos visibles), carrito, compra como invitado, estados de pedido, correos automáticos, "Mi cuenta", inventario por variante, aviso de poco stock, importación por CSV, cupones, reseñas, reportes, rol "Gestor de tienda", rastreo de pedido sin cuenta (shortcode `[woocommerce_order_tracking]`), y bloques de filtros por precio, atributo y disponibilidad.

**Plugins gratuitos propuestos:**

| Función | Plugin |
| --- | --- |
| Tema compatible | Storefront o Astra |
| Buscador con sugerencias (foto y precio) | FiboSearch |
| Favoritos | YITH WooCommerce Wishlist |
| "Avísame cuando llegue" | Back In Stock Notifier |
| Empresa de envío y número de guía | Advanced Shipment Tracking |
| Login con Google | Nextend Social Login |
| Verificación en dos pasos | Two-Factor |
| Copias de seguridad | UpdraftPlus |
| SEO, sitemap y datos estructurados | Yoast SEO o Rank Math |

Se deja para más adelante: carrito abandonado, búsqueda tolerante a errores de escritura y recomendaciones.

## Plan de trabajo (fases)

1. **Base:** verificar que el sitio de LocalWP funciona; instalar WooCommerce y el tema; configurar país (Nicaragua), moneda, idioma español, logo, colores, encabezado y pie.
2. **Catálogo:** categorías de tecnología (por ejemplo celulares, laptops, accesorios, audio), atributos globales (marca, capacidad, color, garantía), 10 productos de prueba con variantes (de preferencia importados por CSV), buscador y filtros.
3. **Compra:** zonas y tarifas de envío por departamento, retiro en tienda, método de pago de prueba y correos de pedido.
4. **Seguimiento y apertura:** número de guía en los pedidos, páginas legales (términos, privacidad, envíos, devoluciones), página de ayuda y la lista de pruebas antes de abrir del documento original.
5. **Crecimiento:** favoritos, aviso de stock, cupones y reseñas.

## Primeros pasos para ti (la nueva sesión)

1. Confirma en qué carpeta estás y que es la de mi sitio de LocalWP (normalmente `...\Local Sites\<nombre-del-sitio>\app\public`, con `wp-config.php` dentro).
2. Revisa qué hay: versión de WordPress, si WooCommerce ya está instalado, tema activo y plugins.
3. Comprueba si puedes usar **WP-CLI**. En LocalWP se usa desde **"Open site shell"**; si no te funciona desde tu terminal, dime qué comandos pegar ahí.
4. Pregúntame la **moneda de cobro** (ver "Pendiente de decidir") y después propón cómo hacer la fase 1.
