---
name: meta-ads-optimizacion-escalado
description: Revisa campañas Meta Ads de DyMel (COP, contra entrega, WhatsApp API y landing Shopify) y recomienda qué pausar, mantener, duplicar y cuánto subir presupuesto. Solo recomienda; nunca cambia campañas sin aprobación.
---

# Optimización y escalado de campañas Meta Ads (DyMel)

Úsala cuando el usuario pida: "revisa mis campañas", "qué apago", "qué escalo", "cuánto le subo",
"optimiza", "corte del día", "cómo van los testeos", "esta campaña ya está para escalar",
o cualquier decisión de cortar / mantener / escalar en Meta Ads.

> **Regla de oro: esta skill SOLO RECOMIENDA.** Nunca llames `ads_update_entity`,
> `ads_duplicate_entity`, `ads_activate_entity` ni ninguna herramienta que cambie la cuenta
> sin que el usuario apruebe ese cambio concreto (entidad + acción + valor). Una aprobación
> vale solo para los cambios que se listaron en ese momento.

Las reglas marcadas **regla del usuario** son suyas y no se cambian sin que él lo pida.
Las marcadas **criterio base** son umbrales estándar que el usuario no ha fijado; aplícalos,
pero dilo cuando una decisión dependa de uno de ellos.

---

## 1. Contexto del negocio (cómo trabaja DyMel)

- País: Colombia. Moneda de las cuentas: **COP**. Zona horaria: America/Bogota.
- Modelo: dropshipping **contra entrega (COD)** con Dropi, por **dos canales**:
  - **WhatsApp:** campañas Ventas (`OUTCOME_SALES`) optimizando a **conversaciones de mensajes
    iniciadas** (`messaging_conversation_started_7d`); el bot Chatea Pro cierra la venta. Meta casi
    nunca reporta compras ni `purchase_roas` confiables: el resultado es una **conversación**, no
    una venta. Reglas: secciones 3 y 4.
  - **Landing (Shopify, formulario contra entrega):** campañas Ventas optimizando a **compra** del
    píxel. Meta sí ve el pedido, pero un pedido web no es una venta entregada. Reglas: sección 9,
    que para estas campañas reemplaza 3.2–3.3 y las reglas C1–C5 y C7.
- **Antes de juzgar, identifica el canal de cada campaña** (por el nombre `(MSJ-API)` / `(WEB)`
  o por el evento de optimización del conjunto). El CPA por margen, el test, C6, C8–C10 y todo el
  escalado son iguales para los dos canales.
- Estructura de testeo (regla del usuario): **ABO**, un producto por campaña, **40.000 COP/día**
  por campaña repartidos en 2 conjuntos de **20.000 COP/día**: `FOTOS` y `VIDEOS`, cada uno con
  **≥ 3 anuncios** y **un ángulo por anuncio** (los mismos ángulos en los dos conjuntos).
- Cada cuenta publicitaria se comporta distinto: compara siempre contra las referencias de la
  misma cuenta (3.1), no contra otra cuenta, aunque sea el mismo producto.
- Nomenclatura: `TST_ABO_(MSJ-API)_ | PRODUCTO_VD+FT | _ (dd-mm-aa)`.
  `TST` = testeo. Las campañas escaladas siguen en ABO; nombre sugerido `ESC_ABO_(MSJ-API)_ | PRODUCTO | _ (dd-mm-aa)`.
  Para landing, nombre sugerido `TST_ABO_(WEB)_ | PRODUCTO_VD+FT | _ (dd-mm-aa)` y `ESC_ABO_(WEB)_ …`.
- Cuentas: "DyMel Agencia" (703798346104966) es la de trabajo; "DyMel Store (Read-Only)"
  (1087595987255677) es solo lectura; existe una tercera (3660718240864649).
  Si no está claro, pregunta cuál revisar.

## 2. Datos que necesitas antes de decidir

### 2.1 De Meta (lee siempre, en este orden)
1. `ads_get_ad_accounts` si no sabes la cuenta.
2. `ads_get_ad_entities` nivel `campaign`, filtro `effective_status IN [ACTIVE]`,
   campos: `name, daily_budget, amount_spent, results, cost_per_result, ctr,
   outbound_clicks_ctr, cpm, frequency, purchase_roas, delivery, effective_status`.
   Ventanas: `last_3d` y `last_7d` (y `yesterday` para el corte diario).
   **Nunca decidas con `today`**: el día está incompleto.
3. Para cada campaña con gasto: nivel `adset` y nivel `ad` (filtro `campaign.id IN [...]`)
   con los mismos campos + `learning_stage_info` en ad set.
4. Para tendencia de días: `time_increment: "1"` con `last_7d`.
5. Si hay que juzgar creativos: `video_p25/p50/p75_watched_actions`,
   `video_thruplay_watched_actions` y `ads_get_creatives`.
6. Campañas a landing: agrega `actions` y `cost_per_action_type` (de ahí salen `link_click`,
   `landing_page_view`, `initiate_checkout` y `purchase`), `inline_link_clicks`,
   `cost_per_inline_link_click` y `purchase_roas`. Confirma los nombres con `ads_get_field_context`.
7. Sigue las `next_actions` de solo lectura que devuelva la herramienta.

### 2.2 Fuera de Meta (pídelos al usuario si no los tienes; no los inventes)
| Dato | Para qué | Valor por defecto si no lo da |
|---|---|---|
| Precio de venta del producto (COP) | margen | — obligatorio |
| Costo del producto en Dropi (COP) | margen | — obligatorio |
| Flete promedio (COP) | margen | 19.000 (Excel de costeo del usuario) |
| Gastos administrativos / comisión | margen | 10% del precio (Excel de costeo del usuario) |
| % de entrega efectiva (no devueltos) | ajustar COD | **40%** real a nov-2026 (dato del usuario; cambió a Chatea Pro para subirlo). Calcula siempre también con 60% y 75% para mostrar la meta |
| % de pedidos confirmados que se despachan (no cancelados) | ajustar | 87% (criterio base hasta tener el dato de Chatea Pro) |
| Pedidos confirmados por campaña/producto en la ventana | CPA real | — pedirlo (Chatea Pro / Dropi) |
| Tasa conversación → pedido | si no hay pedidos | 5% (histórico de la cuenta, ver 3.1) |
| Pedidos web por campaña (Shopify) y cuántos confirmó el bot | CPA real web | — pedirlo (Shopify / Dropi; ProductMaker `list_store_orders`, solo lectura) |
| Conversión de landing esperada (compras ÷ visitas) | señal temprana web | 5% si el precio < 100.000 COP; 3,5% si 100.000–250.000 (referencia de mercado; usa la real con ≥ 300 visitas) |
| % de entrega y de confirmación de pedidos web | CPA web | los mismos de WhatsApp hasta medirlos aparte; mídelos por canal |

El usuario costea con un Excel propio ("Costeo producto"): costo + flete 19.000 +
"seguro de devoluciones" 10% del flete + CPA estimado + 10% gastos administrativos.
Ese "seguro" de 1.900 COP **subestima las devoluciones** contra entrega: usa la fórmula
de la sección 3, que sí reparte el costo de los devueltos y el CPA gastado en ellos.

Si hay herramientas de Dropi/ProductMaker conectadas, puedes leer pedidos de ahí (solo lectura)
y mostrar de dónde salió cada número.

## 3. Cálculos (muéstralos siempre)

```
Costo de devoluciones por pedido entregado = (1 − %entrega) / %entrega × Flete

Utilidad antes de pauta por pedido ENTREGADO =
    Precio − Costo producto − Flete − 10% × Precio − Costo de devoluciones por entregado

CPA de equilibrio (por pedido CONFIRMADO en el chat) =
    Utilidad antes de pauta × %entrega × %despacho

CPA objetivo   = 60% del CPA de equilibrio   (deja ~40% de la utilidad para el negocio)
CPA máximo     = 100% del CPA de equilibrio  (por encima se pierde plata)
Tope de cordura: el CPA objetivo nunca por encima del 20% del precio.

Costo por conversación objetivo = CPA objetivo × tasa conversación→pedido
Costo por conversación máximo   = CPA máximo  × tasa conversación→pedido

CPA real    = Gasto / pedidos confirmados
ROAS real   = (pedidos confirmados × precio) / gasto        ← ROAS bruto
ROAS de equilibrio = Precio / CPA de equilibrio
```

Usa **CPA real** cuando haya pedidos; si no, usa **costo por conversación** como señal
temprana. `purchase_roas` de Meta solo es referencia: con WhatsApp no mide ventas reales.

**No uses bandas fijas por precio ni un % fijo del precio como CPA.** El flete fijo
(19.000) pesa mucho más en productos baratos, así que el CPA que aguanta un producto
depende de su margen y de la tasa de entrega. CPA de equilibrio por pedido confirmado
(87% de despacho) según % de entrega:

| Precio | Costo | 40% entrega (hoy) | 60% entrega | 75% entrega |
|---|---|---|---|---|
| 69.900 | 25.000 | pierde aun sin pauta | 3.300 | 8.200 |
| 99.900 | 40.000 | 800 | 9.500 | 16.000 |
| 139.900 | 68.500 | 3.400 | 13.400 | 20.900 |
| 199.900 | 90.000 | 14.800 | 30.400 | 42.100 |
| 249.900 | 110.000 | 23.500 | 43.500 | 58.400 |

CPA objetivo = 60% de esa cifra. Con 40% de entrega casi ningún producto de menos de
~200.000 COP es rentable: **la palanca número uno es subir la entrega**, no la pauta.
Cuando el CPA de equilibrio salga por debajo de ~8.000 COP, dilo claramente: ese producto no
aguanta pauta en Meta con la entrega actual (subir precio, armar combo o mejorar entrega).
Pide al usuario su % de entrega actualizado en cada revisión semanal.

### 3.1 Referencias reales de la cuenta DyMel Agencia (últimos 90 días al 29-11-2026)

Compras según el evento de compra que llega por WhatsApp API (puede quedarse corto):

| Campaña | Gasto | Costo/conv. | Conv. → compra | CPA Meta | CPM |
|---|---|---|---|---|---|
| Amplificador de pantalla (ago) | 1.730.849 | 959 | 5,7% | 16.970 | 5.207 |
| Cemento acrílico x2 (sep) | 801.978 | 847 | 1,9% | 44.550 | 6.368 |
| Combo cargador + rache (oct) | 239.088 | 3.065 | 9,0% | 34.160 | 6.231 |
| Tests TST nov (8 productos) | ~430.000 | 1.700–4.800 | casi 0 registradas | — | 6.700–28.800 |

Lectura: la tasa conversación → compra real ronda **2–9% (usa 5%)**, no el 8% del Excel,
y el costo por conversación de los tests recientes es **2–5× más caro** que el de agosto.
Con 5% de cierre, cada 1.000 COP de costo por conversación suman 20.000 COP de CPA.
Por eso el corte por costo por conversación es la señal temprana más útil:

```
Costo por conversación máximo = CPA máximo × tasa de cierre
  ej. producto de 139.900: 20.900 × 5% ≈ 1.050 COP
Costo por conversación objetivo = CPA objetivo × tasa de cierre
  ej. producto de 139.900: 12.600 × 5% ≈ 630 COP
```

CPM no es CPA: el CPM (costo por mil impresiones) solo se vigila como síntoma (regla C10).
Si el usuario los mezcla, acláralo con amabilidad.

En adelante, **CCM** = costo por conversación máximo del producto (calculado arriba).

### 3.2 Chequeo de cordura del CCM (referencia de mercado 0,5–1,5%)

Los cursos de optimización dan como referencia un costo por mensaje de WhatsApp entre
**0,5% y 1,5% del precio de venta**. Aquí **no es la regla** (el CCM sale del margen), solo un chequeo:
- CCM por margen < 0,5% del precio → el producto casi no aguanta pauta con la entrega actual; dilo.
- Tope: el CCM nunca pasa de 20% del precio × tasa de cierre. Con 5% de cierre eso es **1% del precio**,
  así que la parte alta del rango (1,5%) solo aplica si el bot cierra ≥ 7,5% de las conversaciones.
- Ej. 139.900 COP: CCM 1.050 = 0,75% del precio → dentro del rango.

### 3.3 Embudo de WhatsApp: dónde está la fuga

Lee el embudo **en orden** (impresiones → clics → conversaciones → pedidos → pedidos confirmados
→ entregados) y no optimices una métrica aislada. El primer eslabón que falla es el que se arregla.

| Eslabón | Métrica | Referencia | Si falla, el problema está en |
|---|---|---|---|
| Alcance | CPM | < 12.000 COP y ≤ 2× la media de la cuenta (hoy ~6.000) | Competencia o audiencia cara. Si el producto no rinde, cambiar de producto; si tiene potencial, oferta más fuerte (combo, regalo, precio) |
| Atracción | CTR de enlace | ≥ 2% sano; 1–2% mejorable; < 1% con ≥ 2.000 impresiones = pausar | Creativo: gancho de los 3 primeros segundos, imagen, oferta |
| Clic → chat | Costo por conversación | ≤ CCM del producto | Creativo u oferta; si el CTR es bueno y aun así sale caro, mira el CPM |
| Chat → pedido | Tasa de cierre (pedidos ÷ conversaciones) | ~5% (cuenta); < 3% = alerta | Bot, oferta o precio (Chatea Pro), **no el anuncio**: no apagues anuncios por esto, revisa los chats |
| Pedido → entrega | % de entrega | 40% hoy, meta 60–75% | Confirmación, dirección, transportadora |
| Saturación | Frecuencia 7d | < 2 | > 2: preparar creativos o ángulos nuevos; > 2,5 con caída de CTR = fatiga (C9) |

La tasa de cierre es el equivalente de la "conversión de landing" de las campañas a web: si los
anuncios traen conversaciones baratas y no hay pedidos, la fuga está en el chat.

## 4. Reglas de corte (qué PAUSAR)

Evalúa a nivel **anuncio** primero, luego conjunto, luego campaña.

**Valle de la muerte:** los días 1 y 2 de una campaña nueva casi siempre dan pérdida; sirven para
que el algoritmo aprenda y para buscar el punto de equilibrio. Por eso en esos días se **podan
anuncios** (C0–C5), pero la campaña no se juzga por rentabilidad antes del cierre del día 3 (C6),
salvo el corte temprano C6b.

| # | Situación | Acción | Estado |
|---|---|---|---|
| C0 | A las 24 h se evalúa cada anuncio con el gasto de ayer completo | Revisión de anuncios (aplica C1–C5) | regla del usuario |
| C1 | Anuncio con gasto < 3 × CCM | Sin datos suficientes: ESPERAR | regla del usuario |
| C2 | Gasto ≥ 3 × CCM y 0 conversaciones | Pausar anuncio | regla del usuario |
| C3 | Gasto ≥ 5 × CCM y < 5 conversaciones | Pausar anuncio | regla del usuario |
| C4 | ≥ 5 conversaciones: costo/conv > 1,5 × CCM → pausar; entre CCM y 1,5 × CCM → zona gris; ≤ CCM → mantener; ≤ 60% del CCM → posible ganador | Según el caso | regla del usuario |
| C5 | CTR de enlace < 1% con ≥ 2.000 impresiones | Pausar creativo (el gancho no funciona) | criterio base |
| C6 | Test de 40.000 COP/día; 3 días (≈120.000) sin venta → apagar | Pausar campaña (producto no valida) | regla del usuario |
| C6b | Corte temprano: al cierre del día 2 (≈80.000) con 0 pedidos **y** costo por conversación > CCM | Recomendar apagar sin esperar el día 3 | criterio base |
| C7 | Anuncio con pedidos atribuibles (Chatea Pro dice por qué anuncio llegó): gasto ≥ 2 × CPA máximo y 0 pedidos | Pausar anuncio aunque sus conversaciones salgan baratas | criterio base |
| C8 | CPA real > CPA máximo durante 2 días seguidos con ≥ 3 pedidos | Pausar o bajar presupuesto 20% | criterio base |
| C9 | Frecuencia 7d > 2,5 **y** CTR cayó > 30% vs. sus primeros 3 días | Fatiga: pausar anuncio y pedir creativo nuevo | criterio base |
| C10 | CPM > 12.000 COP o > 2 × el CPM medio de la cuenta, sin mejor CTR | Diagnóstico (3.3): oferta más fuerte o cambiar de producto; no pausar solo por esto | criterio base |

Ej. producto de 139.900 (CCM 1.050): un anuncio con 2.500 COP gastados espera (C1); con 3.200 y
0 conversaciones se pausa (C2); con 5.300 y 3 conversaciones se pausa (C3).

C7 adapta la regla de "importe gastado" del método web (gastó 10–20% del precio sin compra →
apagar). Aquí se usa 2 × CPA máximo y no 1 ×, porque con 5% de cierre un anuncio sano puede
necesitar ~20 conversaciones para su primer pedido y cortar antes mata ganadores por mala suerte.

Zona gris (entre objetivo y máximo): **mantener 24–48 h más** y no tocar.

## 5. Reglas de escalado (qué SUBIR o DUPLICAR)

**Meta de ganador del usuario:** un producto ganador llega a **20 ventas entregadas al día**.
Eso es una meta de escala, no un criterio para el test: con 40.000 COP/día ningún producto da
20 pedidos (sería un CPA de 2.000). Pedidos confirmados diarios que necesita para 20 entregadas:
**50 con 40% de entrega, 34 con 60%, 27 con 75%** (÷ 0,87 si hay cancelaciones antes del
despacho). Presupuesto diario aproximado para la meta = pedidos necesarios × CPA objetivo
(ej. 139.900 con 75%: 27 × 12.600 ≈ 340.000 COP/día). Muéstralo cuando se hable de escalar.

Criterio para pasar de test a escalado (validación, criterio base):
- ≥ 3 pedidos confirmados en los 3 días de test con CPA real ≤ CPA objetivo, y
  ≥ 2 días con datos completos.
- Si aún no hay pedidos registrados pero el costo por conversación ≤ objetivo, mantener en
  test; no escalar sin pedidos.

**Reglas de escalado del usuario (obligatorias):**
- Se escala **en ABO**, nunca en CBO ni Advantage+ de campaña.
- El presupuesto se sube **cada 48 h, como máximo +20%** por conjunto. Nunca recomiendes
  más, aunque el CPA sea muy bueno.
- Un solo cambio por conjunto cada 48 h.

Escalera de presupuesto **por conjunto** desde el test de 20.000 COP/día (+20% cada 48 h,
redondeado a miles): 20.000 → 24.000 → 29.000 → 35.000 → 42.000 → 50.000 → 60.000 → 72.000
→ 86.000 → 103.000 → 124.000 → 149.000 → 179.000 → 215.000 → 258.000 → 310.000 → 372.000
(unos 32 días para pasar de 20.000 a ~370.000 en un conjunto).
Para llegar antes a la meta de 20 ventas/día, se suma escalado horizontal (E3/E7): más conjuntos
ABO, cada uno subiendo su propia escalera.

**Peaje de mercado (criterio base):** mientras se escala, reserva ~**10% del gasto** a testear
productos y ángulos nuevos. Es el costo de comprar datos del mercado; sin eso, cuando el ganador
se fatigue no habrá reemplazo.

| # | Situación | Acción recomendada | Estado |
|---|---|---|---|
| E1 | CPA real ≤ CPA objetivo y pasaron ≥ 48 h desde el último cambio | Subir **+20%** el conjunto (siguiente escalón) | regla del usuario |
| E2 | CPA real entre objetivo y máximo | Mantener presupuesto; no subir | criterio base |
| E3 | Ganador estable ≥ 4 días | Escalado horizontal en ABO: duplicar el conjunto ganador con su presupuesto actual (otro público o público abierto) en una campaña `ESC_ABO_` | criterio base |
| E4 | Un anuncio concentra > 60% de las conversaciones del conjunto | Duplicar ese anuncio a un conjunto ABO nuevo | criterio base |
| E5 | Tras subir presupuesto el CPA sube > 30% en 48 h | Volver al escalón anterior | criterio base |
| E6 | Ganador con frecuencia 7d > 2 | Antes de subir otro escalón, pedir 2–3 creativos nuevos del mismo ángulo | criterio base |
| E7 | Ángulo ganador claro (a veces, a criterio del usuario) | Conjunto ABO mixto nuevo con 3 anuncios del ángulo ganador: 1 carrusel, 1 video, 1 foto | regla del usuario |

Respeta el presupuesto mínimo diario de la cuenta (3.316 COP) y redondea a miles.

## 6. Formato de la respuesta

**Orden de revisión diaria** (con datos de `yesterday`, y `last_3d` para tendencia):
0. Separa las campañas por canal: WhatsApp (secciones 3–4) o landing (sección 9).
1. CPM y CTR: ¿el anuncio se ve y se clickea a buen costo?
2. Corte de anuncios a 24 h: WhatsApp, costo por conversación vs. CCM (C1–C5); landing, costo por
   visita vs. CVM y compras (W1–W5).
3. ¿Dónde está la fuga? WhatsApp: pedidos y tasa de cierre del chat (3.3, C7). Landing: velocidad
   y conversión de la página, y confirmación de pedidos (9.2, W6–W7).
4. CPA real vs. objetivo y máximo (C6, C8).
5. Frecuencia: > 2 refrescar antes de que se sature (C9, E6).
6. Escalado de lo que quedó vivo (E1–E7).

1. **Resumen** en 2–3 líneas: gasto del periodo, pedidos, CPA real vs. objetivo, la decisión principal.
2. **Tabla de números** (la base de todo): CPA de equilibrio, objetivo, máximo, costo por
   conversación objetivo/máximo, y qué datos fueron supuestos.
3. **Tabla de decisiones**, una fila por entidad:

| Entidad (nivel) | Gasto | Conv. | Costo/conv. | Pedidos | CPA real | CTR | Frec. | Decisión | Regla | Confianza |
|---|---|---|---|---|---|---|---|---|---|---|

   En landing: Conv. = visitas a la página y Costo/conv. = costo por visita; agrega las columnas
   Compras, Vel. landing y Conv. landing.
   Decisión ∈ {PAUSAR, MANTENER, ESPERAR, SUBIR +X% (de A a B COP), DUPLICAR, REFRESCAR CREATIVO}.
   Confianza baja si hay < 5 conversaciones o datos supuestos.
4. **Cambios propuestos** numerados, listos para aprobar, p. ej.
   `1. Pausar anuncio "Video 2" (id …) — regla C2.`
   `2. Subir conjunto "…" de 40.000 a 48.000 COP/día — regla E1.`
   Termina preguntando: "¿Apruebas los cambios 1, 2…? Puedo aplicarlos uno por uno."
5. Si el usuario aprueba: aplica **solo** los números aprobados, verifica releyendo la entidad
   y reporta el antes/después.

## 7. Qué NO hacer

- No decidir con `today` ni con menos de ~24 h de gasto en un anuncio nuevo.
- No tratar `purchase_roas` de Meta como ventas reales en campañas de WhatsApp.
- No tratar una compra web de Meta como venta: cuenta solo lo confirmado y entregado (9.1).
- No mezclar WhatsApp y landing en la misma campaña: el CPA de cada canal debe leerse aparte.
- No apagar un conjunto en aprendizaje solo por un mal día si sigue en zona gris.
- No optimizar una métrica aislada: lee el embudo completo (3.3).
- No usar un % fijo del precio como CPA o CCM: el % del precio es solo chequeo (3.2) y tope (20%).
- No inventar precio, costo, flete ni pedidos: pídelos o marca el supuesto.
- No cambiar nada en la cuenta sin aprobación explícita del cambio concreto.

## 8. Datos que se actualizan con el tiempo

Reglas confirmadas por el usuario el 29-11-2026: CPA por margen (sección 3), entrega 40%,
test 40.000/día × 3 días en 2 conjuntos FOTOS/VIDEOS de 20.000/día con ≥ 3 anuncios y un ángulo
por anuncio, anuncios a las 24 h con corte por 3 × y 5 × CCM, ganador = 20 ventas entregadas/día,
escalado en ABO con +20% máximo cada 48 h, a veces con conjunto mixto (carrusel, video, foto).

Adoptado del método de optimización (curso, 29-11-2026) como criterio base: valle de la muerte,
peaje de mercado 10%, chequeo 0,5–1,5% del CCM, embudo de diagnóstico, CTR ≥ 2% como sano,
CPM < 12.000, frecuencia > 2 como alerta, C7 por pedidos atribuidos y la pista de landing
(sección 9): el usuario confirmó el 29-11-2026 que también va a vender por landing.
Los umbrales W1–W7 son criterio base hasta tener datos web propios.

En cada revisión pide, si cambió: % de entrega real y % de cancelación (Chatea Pro / Dropi),
y los pedidos confirmados por producto. Con esos datos recalcula la tabla de la sección 3.

## 9. Pista de landing: campañas a sitio web (Shopify, contra entrega)

Para campañas optimizadas a **compra** del píxel (formulario contra entrega en Shopify).
Aplican igual: CPA por margen (sección 3), C0, C6, C6b, C8–C10 y todo el escalado (sección 5).
Esta sección reemplaza 3.2–3.3 y C1–C5 y C7. Estructura de test igual que en WhatsApp
(2 conjuntos FOTOS/VIDEOS de 20.000/día, ≥ 3 anuncios, un ángulo por anuncio).

### 9.1 Cálculos

```
Compra web (formulario) ≠ venta. Solo cuenta como pedido confirmado si el bot logístico lo confirma.
CPA máximo por compra web = CPA de equilibrio (sección 3) usando el % de entrega y el % de
    despacho de los pedidos WEB (los que el bot no logra confirmar cuentan como cancelados).
Tope: CPA objetivo ≤ 20% del precio  (equivale a ROAS de Meta ≥ 5, la referencia del curso).

CLE (conversión de landing esperada) = 5% si precio < 100.000 COP; 3,5% si 100.000–250.000;
      con ≥ 300 visitas usa la conversión real de esa landing.
CVM (costo por visita máximo)  = CPA máximo  × CLE
CVO (costo por visita objetivo) = CPA objetivo × CLE

CPA real web        = Gasto / pedidos web confirmados
ROAS real entregado = ROAS de Meta × % confirmación × % entrega
ROAS de Meta de equilibrio = Precio / (CPA de equilibrio × % confirmación)
```

Ej. 139.900 COP con 75% de entrega: CPA máximo 20.900; CLE 3,5% → CVM ≈ 730 COP (0,52% del
precio) y CVO ≈ 440 COP. Chequeo igual que en 3.2: la referencia de mercado del costo por visita
es 0,5–1,5% del precio; si el CVM por margen sale por debajo de 0,5%, el producto casi no aguanta
pauta con la entrega actual.

Medir en Meta con columnas personalizadas (Columnas → Personalizar columnas → Crear → Más →
Métrica personalizada), y dejar la columna **Compras** siempre visible:
- **Velocidad de landing** = visitas a la página de destino ÷ clics en el enlace × 100
- **Conversión de landing** = compras ÷ visitas a la página de destino × 100

### 9.2 Embudo de landing: dónde está la fuga

| Eslabón | Métrica | Referencia | Si falla, el problema está en |
|---|---|---|---|
| Alcance | CPM | < 12.000 COP y ≤ 2× la media de la cuenta | Igual que 3.3: oferta más fuerte o cambiar de producto |
| Atracción | CTR de enlace | ≥ 2% sano; < 1% con ≥ 2.000 impresiones = pausar | Creativo: gancho, imagen, oferta |
| Costo del clic | CPC de enlace | Sin umbral fijo: es consecuencia | CTR bajo, creativo poco atractivo, oferta débil o CPM alto |
| Carga | Velocidad de landing | ≥ 75% | Peso de imágenes y videos, apps o plugins de sobra, carga en celular |
| Visita | Costo por visita | ≤ CVM (ref. 0,5–1,5% del precio) | CTR, velocidad o CPM |
| Compra | Conversión de landing | ≥ 5% (< 100.000 COP); ≥ 3,5% (100.000–250.000) | Producto, oferta, precio, landing o confianza (reseñas, garantía, "pagas al recibir" visible) |
| Confirmación | Pedidos confirmados ÷ compras web | < 70% = alerta (criterio base) | Pedidos falsos o de curiosos, formulario sin validación, bot logístico lento |
| Entrega | % entrega web | Mídelo aparte de WhatsApp | Dirección, transportadora |
| Saturación | Frecuencia 7d | < 2 | Igual que C9 / E6 |

### 9.3 Reglas de corte de landing (anuncio a las 24 h, regla C0)

| # | Situación | Acción | Estado |
|---|---|---|---|
| W1 | Gasto < 3 × CVM | Sin datos suficientes: ESPERAR | criterio base (adapta C1) |
| W2 | Gasto ≥ 3 × CVM y 0 visitas a la página | Pausar anuncio | criterio base (adapta C2) |
| W3 | ≥ 20 visitas y costo por visita > 1,5 × CVM | Pausar anuncio | criterio base (adapta C4) |
| W4 | Gasto ≥ 1 × CPA máximo, 0 compras **y** (CTR < 1% o costo por visita > CVM) | Pausar anuncio | criterio base (regla del curso: gastó 10–20% del precio sin compra) |
| W5 | Gasto ≥ 2 × CPA máximo y 0 compras | Pausar anuncio siempre | criterio base |
| W6 | Velocidad de landing < 75% con ≥ 50 clics | El problema es la página: arreglarla antes de cortar creativos | criterio base |
| W7 | Conversión de landing < 60% de la CLE con ≥ 100 visitas | Problema de landing u oferta: no apagues anuncios con costo por visita ≤ CVM; cambia la landing o la oferta | criterio base |

Ej. 139.900 (CVM 730, CPA máximo 20.900): con 2.000 COP gastados espera (W1); con 22.000, 0
compras y costo por visita de 900 se pausa (W4); con 42.000 y 0 compras se pausa siempre (W5).

Por qué W5 usa 2 × y no 1 ×: con una conversión de 3,5% y el costo por visita en el máximo, un
anuncio sano da en promedio 1 compra por cada CPA máximo gastado, y aun así 1 de cada 3 veces no
vende nada en ese tramo. Con 1 × solo se corta si además los indicadores previos están mal (W4).

### 9.4 Comparar canales

Un mismo producto puede correr en WhatsApp y en landing, siempre en campañas separadas.
Compara el **CPA real entregado** de cada canal (gasto ÷ pedidos entregados) y pon el presupuesto
de escalado donde sea menor. La meta de 20 ventas entregadas/día suma los dos canales.