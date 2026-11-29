---
name: meta-ads-optimizacion-escalado
description: Revisa las campañas de Meta Ads de DyMel (Colombia, contra entrega, WhatsApp API) y recomienda qué pausar, qué mantener, qué duplicar y cuánto subir presupuesto según CPA, ROAS, CTR y frecuencia. Solo recomienda; nunca cambia campañas sin aprobación.
---

# Optimización y escalado de campañas Meta Ads (DyMel)

Úsala cuando el usuario pida: "revisa mis campañas", "qué apago", "qué escalo", "cuánto le subo",
"optimiza", "corte del día", "cómo van los testeos", "esta campaña ya está para escalar",
o cualquier decisión de cortar / mantener / escalar en Meta Ads.

> **Regla de oro: esta skill SOLO RECOMIENDA.** Nunca llames `ads_update_entity`,
> `ads_duplicate_entity`, `ads_activate_entity` ni ninguna herramienta que cambie la cuenta
> sin que el usuario apruebe ese cambio concreto (entidad + acción + valor). Una aprobación
> vale solo para los cambios que se listaron en ese momento.

Los valores marcados **[SUPUESTO]** son una primera versión. Cuando el usuario dé su regla
real, reemplaza el valor aquí y quita la marca.

---

## 1. Contexto del negocio (cómo trabaja DyMel)

- País: Colombia. Moneda de las cuentas: **COP**. Zona horaria: America/Bogota.
- Modelo: dropshipping **contra entrega (COD)** con Dropi. Las ventas se cierran por
  **WhatsApp API** (bot Chatea Pro), no en un checkout web.
- Las campañas son objetivo Ventas (`OUTCOME_SALES`) optimizando a
  **conversaciones de mensajes iniciadas** (`messaging_conversation_started_7d`).
  Por eso Meta casi nunca reporta compras ni `purchase_roas` confiables: el resultado
  de Meta es una **conversación**, no una venta.
- Estructura de testeo: **ABO**, un producto por campaña, mezcla de video + foto (VD+FT),
  presupuesto de test ~**40.000 COP/día** por campaña.
- Nomenclatura: `TST_ABO_(MSJ-API)_ | PRODUCTO_VD+FT | _ (dd-mm-aa)`.
  `TST` = testeo. Al escalar se sugiere `ESC_` (ABO escalado) o `ESC_CBO_` [SUPUESTO].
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
6. Sigue las `next_actions` de solo lectura que devuelva la herramienta.

### 2.2 Fuera de Meta (pídelos al usuario si no los tienes; no los inventes)
| Dato | Para qué | Valor por defecto si no lo da |
|---|---|---|
| Precio de venta del producto (COP) | margen | — obligatorio |
| Costo del producto en Dropi (COP) | margen | — obligatorio |
| Flete promedio (COP) | margen | 19.000 (Excel de costeo del usuario) |
| Gastos administrativos / comisión | margen | 10% del precio (Excel de costeo del usuario) |
| % de entrega efectiva (no devueltos) | ajustar COD | **40%** real a nov-2026 (dato del usuario; cambió a Chatea Pro para subirlo). Calcula siempre también con 60% y 75% para mostrar la meta |
| % de pedidos confirmados que se despachan (no cancelados) | ajustar | 87% [SUPUESTO] |
| Pedidos confirmados por campaña/producto en la ventana | CPA real | — pedirlo (Chatea Pro / Dropi) |
| Tasa conversación → pedido | si no hay pedidos | 5% (histórico de la cuenta, ver 3.1) |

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

CPM no es CPA: el CPM (costo por mil impresiones) solo se vigila como síntoma (regla C7).
Si el usuario los mezcla, acláralo con amabilidad.

## 4. Reglas de corte (qué PAUSAR)

Evalúa a nivel **anuncio** primero, luego conjunto, luego campaña.

| # | Situación | Acción | Estado |
|---|---|---|---|
| C0 | Regla del usuario: a las 24 h se evalúa cada anuncio | Revisión de anuncios (aplica C1–C3) | regla del usuario |
| C1 | Anuncio gastó ≥ 1 × CPA objetivo y tiene 0 conversaciones | Pausar anuncio | [SUPUESTO] |
| C2 | CTR de enlace < 1% con ≥ 2.000 impresiones | Pausar creativo (gancho no funciona) | [SUPUESTO] |
| C3 | Costo por conversación > 1,5 × máximo en `last_3d` con ≥ 5 conversaciones | Pausar anuncio / conjunto | [SUPUESTO] |
| C4 | Regla del usuario: test de 40.000 COP/día; 3 días (≈120.000) sin venta → apagar | Pausar campaña (producto no valida) | regla del usuario |
| C4b | Corte temprano: al cierre del día 2 (≈80.000) con 0 pedidos **y** costo por conversación > máximo | Recomendar apagar sin esperar el día 3 | recomendado por Claude |
| C5 | CPA real > CPA máximo durante 2 días seguidos con ≥ 3 pedidos | Pausar o bajar presupuesto 30% | [SUPUESTO] |
| C6 | Frecuencia 7d > 2,5 **y** CTR cayó > 30% vs. sus primeros 3 días | Fatiga: pausar anuncio y pedir creativo nuevo | [SUPUESTO] |
| C7 | CPM > 2 × el CPM medio de la cuenta sin mejor CTR | Revisar segmentación/creativo; no pausar solo por esto | [SUPUESTO] |

Zona gris (entre objetivo y máximo): **mantener 24–48 h más** y no tocar.

## 5. Reglas de escalado (qué SUBIR o DUPLICAR)

**Meta de ganador del usuario:** un producto ganador llega a **20 ventas entregadas al día**.
Eso es una meta de escala, no un criterio para el test: con 40.000 COP/día ningún producto da
20 pedidos (sería un CPA de 2.000). Pedidos confirmados diarios que necesita para 20 entregadas:
**50 con 40% de entrega, 34 con 60%, 27 con 75%** (÷ 0,87 si hay cancelaciones antes del
despacho). Presupuesto diario aproximado para la meta = pedidos necesarios × CPA objetivo
(ej. 139.900 con 75%: 27 × 12.600 ≈ 340.000 COP/día). Muéstralo cuando se hable de escalar.

Criterio para pasar de test a escalado (validación):
- ≥ 3 pedidos confirmados en los 3 días de test con CPA real ≤ CPA objetivo [SUPUESTO] y
  ≥ 2 días con datos completos.
- CPA real ≤ CPA objetivo (o costo por conversación ≤ objetivo si aún no hay pedidos, y entonces
  solo escalado suave).
- No más de **un cambio por conjunto cada 48 h** [SUPUESTO] para no reiniciar el aprendizaje.

| # | Situación | Acción recomendada | Estado |
|---|---|---|---|
| E1 | CPA real ≤ CPA objetivo, 2–3 días estable | Escalado vertical: **+20%** de presupuesto cada 48 h | [SUPUESTO] |
| E2 | CPA real ≤ 50% del CPA objetivo y frecuencia < 1,8 | Escalado agresivo: **+40–50%** o duplicar el conjunto con 2× presupuesto | [SUPUESTO] |
| E3 | Ganador estable ≥ 4 días en ABO | Escalado horizontal: duplicar ganadores a una campaña `ESC_CBO_` con 2–3 × la suma de presupuestos | [SUPUESTO] |
| E4 | Un anuncio concentra > 60% de las conversaciones del conjunto | Duplicar ese anuncio a un conjunto nuevo (públicos abiertos / Advantage+) | [SUPUESTO] |
| E5 | Tras subir presupuesto el CPA sube > 30% en 48 h | Volver al presupuesto anterior | [SUPUESTO] |
| E6 | Ganador con frecuencia subiendo (> 2) | Antes de escalar más, pedir 2–3 creativos nuevos del mismo ángulo | [SUPUESTO] |

Respeta el presupuesto mínimo diario de la cuenta (3.316 COP) y redondea a miles.

## 6. Formato de la respuesta

1. **Resumen** en 2–3 líneas: gasto del periodo, pedidos, CPA real vs. objetivo, la decisión principal.
2. **Tabla de números** (la base de todo): CPA de equilibrio, objetivo, máximo, costo por
   conversación objetivo/máximo, y qué datos fueron supuestos.
3. **Tabla de decisiones**, una fila por entidad:

| Entidad (nivel) | Gasto | Conv. | Costo/conv. | Pedidos | CPA real | CTR | Frec. | Decisión | Regla | Confianza |
|---|---|---|---|---|---|---|---|---|---|---|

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
- No apagar un conjunto en aprendizaje solo por un mal día si sigue en zona gris.
- No inventar precio, costo, flete ni pedidos: pídelos o marca el supuesto.
- No cambiar nada en la cuenta sin aprobación explícita del cambio concreto.

## 8. Preguntas abiertas para afinar (pregúntalas mientras trabajas)

Resueltas el 29-11-2026: CPA por margen (sección 3), entrega 40%, test 40.000/día × 3 días,
anuncios a las 24 h, ganador = 20 ventas entregadas/día.

1. ¿Cuántos pedidos en el test te bastan para pasar a escalar? (supuesto: 3)
2. ¿Cuánto subes presupuesto y cada cuánto? ¿Prefieres duplicar o subir?
3. ¿Escalas en CBO, ABO o Advantage+?
4. ¿Qué frecuencia consideras fatiga?
