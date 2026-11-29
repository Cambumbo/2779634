---
name: radar-producto-ganador
description: Radar diario de producto ganador para dropshipping COD en Colombia/LATAM con 6 métodos de búsqueda en DropKiller, cruce de costo y flete en Dropi, y top 5 con margen, ángulo y hooks de la competencia.
---

# Radar diario de producto ganador

Úsala cuando el usuario pida "el radar de hoy", "qué producto pauto", "top 5 de productos", "búscame productos ganadores", "productos sin escalar", "qué vende en TikTok Shop que no esté en Colombia", "tiendas que la están rompiendo", o abra el día buscando qué testear en Meta Ads.

Idioma: español. País por defecto: **Colombia (CO)**, plataforma **DROPI**. Si el usuario nombra otro país, usa ese código en todos los pasos.

> **Regla fija del usuario:** todo producto que entregues (top 5, descartados o cualquier recomendación) lleva SIEMPRE su **ID de Dropi**, para que lo pegue en el buscador de Dropi. Si no hay ID confirmado, escribe "ID sin verificar".
> Lo marcado **[SUPUESTO]** es un valor por defecto de la v2. Si el usuario da el suyo, úsalo y no preguntes de nuevo.
> Los filtros de los métodos A, B, C, D y E salen del curso de DropKiller de su fundador (Juan Vargas). Úsalos tal cual salvo que el usuario diga otra cosa.

## 0. Elegir método

Si el usuario no dice cuál, muestra este menú en una línea por método y recomienda uno según el día:

| Método | Para qué sirve | Riesgo |
|---|---|---|
| **A. Sin escalar** (por defecto) | Productos nuevos que ya venden y casi nadie tiene | Medio |
| **B. Ventas en movimiento** | Lo que más vende esta semana (validado pero más competido) | Bajo en demanda, alto en saturación |
| **C. TikTok Shop USA → LATAM** | Validados en EE. UU. que aún no llegan o tienen ≤3 proveedores aquí | Medio-alto |
| **D. Espía de anuncios** | Creativos con 7–50 días activos de anunciantes que escalan | Medio |
| **E. Espía de tiendas** | Tiendas LATAM con 300+ anuncios activos y sus productos que más empujan | Medio |
| **F. Arbitraje entre países** | Lo que ya explotó en otro país de LATAM y aquí no | Bajo-medio |

"Radar completo" = A + B + D (y el `daily_radar` de los guardados), mezclados en un solo top 5. Los demás métodos se corren cuando el usuario los pide o como rotación **[SUPUESTO: lunes C, miércoles E, viernes F]**.

## Parámetros (pregunta solo lo que falte, en un solo mensaje)

| Parámetro | Por defecto |
|---|---|
| País / plataforma | CO / DROPI |
| Precio de venta máximo | sin tope |
| Categorías a evitar | ninguna |
| Tasa de entrega COD | **40 %** (dato real del usuario; actualízalo si cambia, p. ej. tras mejorar la confirmación con Chatea Pro) |
| CPA máximo | Se calcula por producto (paso 5), con tope del 20 % del precio de venta |
| Meta de un ganador | **20+ pedidos diarios** |
| Presupuesto de test | 40.000 COP/día por 3 días; si no hay venta se apaga, y cada anuncio se evalúa a las 24 h |
| Ciudad para cotizar flete | **[SUPUESTO]** Bogotá |

## 1. Métodos de búsqueda

### A. Productos sin escalar (regla del fundador: "pocas ventas totales + pocos proveedores")

1. `search_products`: `countryCode`, `platformType: "DROPI"`, `status: "ACTIVE"`, `minTotalSold: 100`, `minStock: 100`, `createdAfter` = hoy − 90 días, `sort: "soldUnitsLast7Days"`, `limit: 100`.
2. Descarta en la respuesta los de `totalSoldUnits` > 2.000 (la herramienta no tiene tope máximo).
3. Variante rápida del prefiltro "Productos sin escalar" de la app: `minSold7d: 10`, `maxSold7d: 120`, `minSold: 120`, `maxSold: 500`, `minStock: 80`.
4. El filtro de la app "veces restockeado 0–5" no existe en el MCP. Para los finalistas, revisa `get_product_history`: si el stock se repuso muchas veces, ya es un producto viejo.

### B. Ventas en movimiento

`find_winning_products` con `window: "7d"`, `limit: 30` y otra llamada con `window: "trending"`, `limit: 20`. Ojo: el top de ventas suele estar saturado. Aplica el filtro de proveedores (paso 2) sin excepción.

### C. TikTok Shop USA → LATAM

1. `search_tiktok_products` por categoría (`list_tiktok_categories`; salud y hogar son buenas) con `sort: "salesVolume"`, `limit: 50`.
2. Quédate con los de **300 a 10.000 unidades vendidas** (menos no está validado, más está saturado).
3. Para cada uno, `semantic_search_products` con `imageUrl` = imagen del producto TikTok y `countryCode` del usuario:
   - Existe con **1–3 proveedores** en Dropi → candidato para testear ya.
   - **No existe** → oportunidad de importar o maquilar; repórtalo aparte como "sin proveedor local", no en el top 5.

### D. Espía de anuncios (Ads Killer)

1. `search_ads`: `countryCodes`, `status: "ACTIVE"`, `minActiveDays: 7`, `maxActiveDays: 50`, `maxStaleDays: 3`, `minAdvertiserActiveAds: 5` **[SUPUESTO: el video dice "varios anuncios"]**, `distinctAdvertisers: true`, `sort: "winner"`, `limit: 50`.
   - Si el usuario da un dolor o nicho ("caída del cabello", "dolor de rodilla"), pásalo en `q`.
   - Si da timeout, reintenta sin `maxStaleDays` ni `minAdvertiserActiveAds` y con `mediaType: "video"`. Lanza `search_ads` de a máximo 2 en paralelo.
2. Ignora anunciantes con un solo anuncio activo.
3. Para cada anuncio bueno, identifica el producto y búscalo en Dropi con `semantic_search_products` (`imageUrl` = imagen del anuncio, `countryCode`).

### E. Espía de tiendas (Store Radar)

1. `search_stores`: `countryCode` (repite en CO, MX, CL, EC, PE si el usuario quiere LATAM), `minActiveAds: 300`, `sort: "activeAds"`, `limit: 20`.
   - Una tienda de marca tiene 100+ anuncios activos y 1–30 productos. Una de dropshipping tiene muchos productos. Para buscar ganadores, usa las de dropshipping.
2. `list_store_ads` o `list_store_products` de las 3–5 mejores → el producto al que más creativos le meten es el que les vende.
3. Busca ese producto en Dropi del país del usuario con `semantic_search_products` (`imageUrl`).

### F. Arbitraje entre países

- **Hacia mi país:** `find_winning_products` en un país vecino (MX, CL, EC, GT, PE) con `window: "30d"` → `semantic_search_products` en mi país. Si aquí vende menos de un 20 % de lo que vende allá y hay proveedor, es candidato.
- **Desde mi país:** si el usuario vende en otro país, haz lo mismo partiendo de lo más vendido en CO.
- Si en el país de origen la tienda que lo vende lleva más de 2 meses pautando el mismo producto, se puede copiar el embudo completo (landing + ángulo).

### Monitoreo diario

Siempre al inicio del radar: `daily_radar` (`days: 1`, o 3 si es lunes) para ver picos, restocks y tiendas seguidas que empezaron a escalar.

## 2. Filtro de proveedores (obligatorio en todos los métodos)

Una venta baja de un proveedor puede esconder un producto vendido miles de veces por otros. Para cada candidato:

- `semantic_search_products` con `imageUrl` = `imageUrl` del producto y `countryCode`, `limit: 20`.
- Cuenta los proveedores distintos que tienen el mismo producto (no las variantes ni los parecidos) y suma sus `totalSoldUnits`.
- **≤ 3 proveedores** → sigue. **4 o más** → descarta o márcalo como "competido".
- Ojo: el mismo proveedor puede salir en varias plataformas con el mismo ID. Eso cuenta como uno solo.

## 3. Saturación en anuncios

`search_ads` con `q` = nombre corto, `countryCodes`, `status: "ACTIVE"`, `maxStaleDays: 7`, `countOnly: true`.
**[SUPUESTO]** 0–2 sin validar · 3–40 zona ideal · 41–150 competido · >150 saturado.

## 4. Costo real y flete en Dropi

El `externalUrl` de DropKiller trae el ID de Dropi (`search=<ID>`). **Regla del usuario:** muestra siempre el ID de Dropi de cada producto (finalistas y descartados), en la tabla y en el título de cada producto, para que lo pegue en el buscador de Dropi. Si no hay ID confirmado, escribe "ID sin verificar".
1. `list_products` con `search` = una palabra del nombre y `get_stock: true`. Confirma el ID y toma el costo de proveedor, el `suggested_price` y el stock.
2. Si es VARIABLE, no elijas la variación: pregunta o márcalo como **[VARIACIÓN SIN CONFIRMAR]**.
3. `search_cities` + `quote_shipping` con `cash_on_delivery: true`, cantidad 1 y `price` = precio de venta propuesto (confirmado por el usuario o por su regla fija).
Si no cotiza, el producto queda como "costo/flete sin verificar".

## 5. Precio, CPA máximo y potencial

Precio propuesto = el mayor entre `suggested_price` y el precio de la competencia, terminado en 900. **[SUPUESTO]** Si no hay referencia: costo × 2,8.

Con entrega `e` = 0,40 (de cada 10 pedidos se cobran 4):

```
ganancia por pedido sin pauta = e × (venta − costo − flete) − (1 − e) × flete_devolución
CPA máximo (punto de equilibrio por pedido) = mínimo entre esa ganancia y 20 % de la venta
```
**[SUPUESTO]** El flete de devolución es igual al de ida.

Reglas:
- Con 40 % de entrega, los productos de menos de unos 200.000 COP casi no dejan margen (139.900 → CPA máx. ≈ 3.400; 199.900 → ≈ 14.800, según costo y flete). Muestra siempre el CPA máximo en COP.
- **Descarta** si el CPA máximo es menor a 10.000 COP **[SUPUESTO: un CPA por pedido realista en Meta COD Colombia]**. Márcalo como "no aguanta pauta con 40 % de entrega".
- **Potencial de 20 pedidos/día:** el mercado debe mostrar demanda. Ventas del mercado por día = suma de `soldUnitsLast7Days` de todos los proveedores del mismo producto (paso 2) ÷ 7. Con ≥ 20/día es un ganador probado. Con 5–20/día y pocos anuncios es una apuesta temprana (típico del método A). Con menos de 5/día, déjalo solo como "sin escalar, a vigilar".
- Si el usuario prefiere ProductMaker, usa `cost_product` en vez de la fórmula.

## 6. Ángulo y hooks (solo para los 5 finalistas)

- `search_ads` del producto con `sort: "winner"`, `mediaType: "video"`, `limit: 5` → mejor anuncio.
- `get_ad_transcripts` (hook de los 3 s y guion) y `get_ad_hooks` (variantes sobre el mismo copy). Si no hay transcripción: `get_ad` o `get_ad_creatives`.
- Escribe el ángulo (1 frase), 2 hooks textuales de la competencia con enlace y 1 hook nuevo con un ángulo que nadie use.

## 7. Puntaje y salida

Puntaje 0–100 **[SUPUESTO]**: CPA máximo 30 % · demanda (pedidos/día del mercado) 25 % · pocos proveedores 15 % · saturación ideal 20 % · facilidad de demo en video 10 %.

```
🎯 Radar <fecha> · <país> · método(s): <A/B/…> · entrega <e> %

| # | Producto | ID Dropi | Método | Pedidos/día mercado | Proveedores | Anuncios activos | Costo | Flete | Venta | CPA máx. | Puntaje |

**1. <Producto> · ID Dropi <ID>** — [DropKiller](appUrl) · [Dropi](externalUrl)
- Por qué: <dato que lo hace ganador>
- Ángulo: <1 frase>
- Hooks competencia: "<hook>" ([anuncio](url)) · "<hook>"
- Hook nuevo: "<hook>"
- Riesgo: <1 línea>
- Test: 40.000 COP/día × 3 días; apaga cada anuncio con CPA > <CPA máx.> a las 24 h y el producto si no hay venta en 3 días.

Oportunidades sin proveedor local (método C): <lista corta>
Descartados: <producto (ID Dropi): motivo>
```

Nunca inventes costos, fletes ni ventas: lo que no salga de una herramienta va como "sin verificar". La IA se equivoca: recuérdale al usuario que abra el enlace de DropKiller del #1 antes de pautar.

## Cierre

Ofrece en una línea guardar los ganadores con `save_item`, para que el `daily_radar` de mañana los vigile, o pasar el #1 a creativos.

## Cuota

Cada método usa unas 10–20 llamadas de DropKiller y el radar completo unas 40. Si `whoami` muestra menos de 100 consultas restantes, corre un solo método y limita la verificación a 5 productos.
