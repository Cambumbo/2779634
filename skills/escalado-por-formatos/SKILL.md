---
name: escalado-por-formatos
description: Decide si un producto de DyMel ya puede escalar (regla de la mitad del CPA) y arma el escalado con varios formatos de anuncio validados que se sacan de DropKiller, no con variaciones del mismo video.
---

# Escalado por formatos validados (DyMel)

Método tomado del video "Cómo ESCALAR un producto de dropshipping 2027" (Juan Vargas,
youtube.com/watch?v=HF7JBaS859Q) y adaptado a DyMel: dropshipping en Colombia, Meta Ads en
COP, venta contra entrega por WhatsApp (bot de Chatea Pro) y por landing de Shopify,
entrega real cercana al 40%.

La idea del método en una frase: **un producto se escala cuando su CPA está muy por debajo
del máximo que aguanta, y se escala con más presupuesto y más FORMATOS de anuncio distintos
(ya validados por otros en otros países), no con 40 variaciones del mismo video.**

Esta skill es de lectura y recomendación. No crea, pausa ni sube presupuestos en Meta sin que
el usuario lo pida explícitamente.

## Cuándo usarla

- "¿Ya puedo escalar este producto?", "quiero escalar X", "el producto se me cae al escalar".
- "Búscame anuncios validados / formatos nuevos para escalar X".
- "¿Qué formatos le faltan a mi producto?".

Para revisar campañas día a día (pausar, mantener, subir) usa `meta-ads-optimizacion-escalado`.
Para convertir los formatos encontrados en guiones y piezas usa `brief-creativos-dymel` y
`edicion-video-dymel-store`. Esta skill decide **si** se escala y **con qué creativos**.

## Reglas fijas del usuario (mandan sobre el video)

- Producto siempre con su **ID de Dropi** (en tablas y títulos).
- Test: 40.000 COP/día por 3 días; sin venta se apaga. Anuncios se evalúan a las 24 h.
- Ganador = más de 20 pedidos al día.
- Escala **en ABO**, presupuesto **+20% máximo cada 48 h** por conjunto, 20.000 COP/día por
  conjunto de partida. A veces escala con un conjunto mixto de 3 anuncios (carrusel, video,
  foto) del ángulo ganador.
- Un ángulo por anuncio.

El video usa CBO y sube +20% cada 24 h. **No lo recomiendes**: en DyMel se queda ABO y 48 h.

## Paso 1. Datos que necesitas

Pídelos si no los tienes; no los inventes:

1. Producto, **ID de Dropi**, precio de venta, costo del proveedor, flete (por defecto 19.000).
2. % de entrega real (hoy ~40%) y % de despacho (por defecto 87%).
3. Gasto y pedidos confirmados de los últimos 3 a 7 días (Meta + Dropi o Chatea Pro).
4. Qué anuncios tiene corriendo hoy y de qué formato es cada uno.
5. Una foto pública del producto (URL de Dropi o de Shopify) para buscar por imagen.

Lee Meta con el conector `Meta_ads_Dymel` (cuenta principal "DyMel Agencia"
703798346104966): `ads_get_ad_entities` a nivel anuncio con gasto, conversaciones iniciadas,
CPM, CTR y frecuencia.

## Paso 2. ¿Ya puede escalar? (la regla de la mitad)

En el video: el CPA máximo es el 20% del precio y **solo se escala si el CPA real está por
debajo del 10%**, es decir, en la mitad del máximo. Si está entre el 15% y el 20% no se
escala: se busca el cuello de botella.

En DyMel el "máximo" no es un % fijo del precio, porque el flete y la entrega del 40% se comen
el margen. Usa el CPA de equilibrio de la skill `meta-ads-optimizacion-escalado`, sección 3:

```
Costo devoluciones por entregado = (1 − %entrega) / %entrega × Flete
Utilidad antes de pauta (por entregado) = Precio − Costo − Flete − 10% × Precio − Costo devoluciones
CPA de equilibrio (por pedido confirmado) = Utilidad antes de pauta × %entrega × %despacho

Umbral para escalar = el MENOR entre:
   50% del CPA de equilibrio      (la "mitad" del video)
   10% del precio de venta        (la regla literal del video)

CPA real = Gasto / pedidos confirmados   (de al menos 3 días)
```

Muestra siempre la cuenta. Ejemplo con 199.900 COP, costo 90.000, flete 19.000, 40% de
entrega: equilibrio ≈ 14.800, mitad = 7.400, 10% del precio = 19.990, umbral = **7.400 COP por
pedido confirmado**.

| Resultado | Veredicto | Qué hacer |
|---|---|---|
| CPA real ≤ umbral, con ≥ 3 pedidos y ≥ 2 días con datos | **Listo para escalar** | Paso 3 y 4 |
| Umbral < CPA real ≤ CPA de equilibrio | **No escalar todavía** | Diagnóstico del cuello de botella (abajo) |
| CPA real > CPA de equilibrio | **Pierde plata** | Reglas de corte de `meta-ads-optimizacion-escalado` |
| Sin pedidos aún | **Sin datos** | Terminar el test de 3 días; no escalar con solo conversaciones |

Por qué tan estricto: al escalar, el CPA sube. Si arranca en la mitad del máximo hay espacio
para que suba sin pasar a pérdida; si arranca cerca del máximo, al subir presupuesto se pasa
y toca apagar el anuncio que funcionaba.

### Diagnóstico cuando no llega al umbral

El video lo resume así: si duplicas la conversión con la misma inversión, el CPA se cae a la
mitad. Busca la métrica que más se aleja de lo sano y ataca esa sola:

| Métrica | Sano (referencia) | Si está mal, es problema de |
|---|---|---|
| CPM | < 12.000 COP | Público saturado o creativo de baja calidad |
| CTR (enlace) | ≥ 2% | Gancho del creativo |
| Costo por conversación | ≤ CCM del producto | Creativo + segmentación |
| Conversación → pedido (WhatsApp) | ≥ 5% | Bot de Chatea Pro, oferta o precio |
| Conversión landing (Shopify) | ≥ 3,5% | Página: velocidad, oferta, formulario |
| % de entrega | subirlo de 40% | Validación de dirección y confirmación |

Con entrega al 40%, la palanca más fuerte casi siempre es la entrega: pasar de 40% a 60% sube
el CPA de equilibrio a más del doble (ver tabla de la sección 3 de
`meta-ads-optimizacion-escalado`). Dilo cuando aplique.

## Paso 3. Revisar la diversidad de formatos

Errores que el video señala:

- **Muchas variaciones del mismo video** (mismo video con otro texto, otra canción, otra voz,
  otro título) ponen a competir los anuncios entre sí en Meta, se canibalizan y encarecen.
  Con IA es fácil sacar 40 variaciones; eso es justo lo que no hay que hacer.
- Lo que sí funciona es **varios formatos distintos**: cada formato impacta al cliente de una
  forma diferente, no se siente repetitivo y amplía el público que puede comprar.

Reglas para DyMel:

1. Máximo **2 variaciones** (de gancho) por creativo base. Más que eso es otro formato o nada.
2. Para escalar, el producto debe tener **al menos 4 formatos distintos** corriendo o listos.
3. Dentro de un mismo formato se pueden probar **ángulos distintos** (un ángulo por anuncio);
   eso sí suma, porque cambia el mensaje, no solo el empaque.

Formatos de referencia (los del video y la taxonomía de DropKiller, `list_creative_formats`):

| Formato | Slug DropKiller | Ejemplo del video |
|---|---|---|
| VSL (carta de venta en video) | `vsl` | Video largo que cuenta el problema y la solución |
| Informativo / educativo | `educational`, `voiceover_broll` | "Lo que pasa dentro de tu cuerpo cuando..." |
| Animación tipo Pixar / IA | `animation` (producción `ai_generated`) | Personajes animados contando la historia |
| Médico / experto / clínica | `expert_authority` | Alguien con bata explicando |
| Advertorial / noticiero | `news_broadcast` | Formato de nota de prensa |
| Testimonio | `testimonial`, `testimonial_mashup` | Cliente contando su resultado |
| 3D interno / "calavera" | `animation`, `educational` | Animación del hueso o la articulación por dentro |
| Demo de producto | `product_demo` | El producto en uso |
| Antes y después | `before_after` | Resultado visible |

Haz una tabla "formatos que ya tiene / formatos que le faltan" con lo que corre hoy.

## Paso 4. Conseguir anuncios ya validados (DropKiller + Biblioteca de Meta)

El video no inventa creativos: toma los que **ya llevan 7 días o más activos** en otro país
(si un anuncio lleva una semana gastando y sigue prendido, se está pagando solo) y los adapta a
Colombia, siempre que nadie los esté pautando ya en Colombia.

Hazlo en este orden, con el conector `DropKiller`:

**4.1 Qué ya corre en Colombia (para NO copiarlo).**
`search_ads` con `q` = nombre del producto o el problema que soluciona,
`countryCodes: ["CO"]`, `status: "ACTIVE"`, `maxStaleDays: 7`, `includeTotal: true`.
Anota los anunciantes y creativos que ya están en Colombia. Esos no se traen.
Complementa con la Biblioteca de anuncios de Meta (`ads_library_search` del conector de Meta)
filtrando Colombia.

**4.2 Anuncios del producto por imagen en otros países.**
`semantic_search_ads` con `imageUrl` = foto pública del producto (y `query` con el nombre),
`status: "ACTIVE"`, `broadcastDuration: "validated"` (7 a 30 días) y luego `"evergreen"`
(30 o más). Repite por país con `countryCode`: PE, MX, EC, CL, GT, PA, CR, PY, BO.
Descarta los que tengan `staleDays` > 7 (no se han visto prendidos hace rato).
Si el usuario solo tiene la foto en el chat, pídele el enlace de la imagen; si buscas por texto,
avisa que el resultado es aproximado.

**4.3 Store Radar: las tiendas que pautan el mismo producto.**
De los resultados de 4.2 saca las tiendas (o búscalas con `search_stores` por dominio o nombre).
Quédate con las tiendas con muchos anuncios activos (≥ 50; las de 7 a 13 no sirven tanto).
Para cada una, `list_store_ads` con `status: "ACTIVE"`, `minActiveDays: 7`,
`sort: "active_days_desc"`, y si hace falta `search_ads` con `landingDomain` de la tienda +
`keywords` del producto, para quedarte solo con los anuncios de ESE producto.
El video llegó así a más de 200 anuncios validados de un solo producto sumando 5 tiendas.

**4.4 Leer lo que dicen los videos.**
`get_ad_transcripts` por `adId` o por `storeId` para sacar el gancho de los primeros 3 s y el
guion completo (con traducción al español si viene de otro idioma). Para piezas de imagen usa
`get_ad_creatives` y clasifícalas con `staticFormats`.

**4.5 Filtrar y priorizar.**
- Quita los que ya corren en Colombia (4.1).
- Quita duplicados (mismo guion en varias tiendas cuenta una vez; `adsTotal` alto = muy probado).
- Agrupa por formato y elige **1 o 2 por formato**, priorizando más días activos, más copias
  (`collationCount`) y anunciante con muchos anuncios activos.
- Revisa que la promesa se pueda decir en Colombia (nada de curas médicas ni garantías que
  Meta rechace) y que el producto de Dropi sea el mismo del anuncio.

Si un video sirve para descargarlo, va a
`/mnt/project-files/espionaje/<producto>-<id-dropi>/videos/` (el host cdndropkiller.com está
permitido; facebook.com no).

## Paso 5. Plan de escalado

Con el producto aprobado en el paso 2 y los formatos del paso 4:

1. **Escala vertical** del conjunto ganador: escalera +20% cada 48 h (20.000 → 24.000 →
   29.000 → 35.000 → 42.000 → 50.000 ...), un cambio por conjunto cada 48 h. Si tras subir el
   CPA sube más de 30% en 48 h, vuelve al escalón anterior.
2. **Escala por formatos (lo nuevo del video):** nueva campaña `ESC_ABO_` con un conjunto por
   formato nuevo (20.000 COP/día cada uno), 1 a 3 anuncios del mismo formato con ángulos
   distintos. Que cada anuncio gaste poco no importa: si está validado, trae ventas.
3. **Conjunto mixto** (cuando el usuario lo quiera): 3 anuncios del ángulo ganador, carrusel +
   video + foto.
4. Cada formato nuevo se juzga igual que un test: a las 24 h con la regla de corte por costo por
   conversación de `meta-ads-optimizacion-escalado` / `brief-creativos-dymel`.
5. Reserva ~10% del gasto para seguir testeando productos y ángulos nuevos.

Muestra la meta: pedidos confirmados que hacen falta para 20 entregados/día con la entrega
actual (50 al 40%, 34 al 60%, 27 al 75%) y el presupuesto aproximado = pedidos × CPA real.

## Formato de la respuesta

1. **Veredicto** en una línea: "Listo para escalar", "No escalar todavía: el cuello es X",
   "Pierde plata" o "Sin datos", con el producto y su ID de Dropi.
2. **Cuenta del CPA**: equilibrio, umbral y CPA real.
3. **Formatos**: tabla de los que tiene y los que le faltan.
4. **Anuncios validados encontrados**: tabla

   | # | Formato | País | Días activos | Tienda / anunciante | Gancho (3 s) | ¿Ya en CO? | Enlace |
   |---|---|---|---|---|---|---|---|

   Usa el `appUrl` de DropKiller y el `externalUrl` cuando exista.
5. **Plan de los próximos 7 días**: qué conjuntos crear, con qué presupuesto, qué subir y cuándo.
6. **Supuestos** que usaste (entrega, despacho, flete) y qué dato real falta.

## Qué NO hacer

- No escalar con el CPA cerca del máximo, aunque venda.
- No sacar más de 2 variaciones del mismo video para "escalar".
- No traer a Colombia un creativo que alguien ya está pautando en Colombia.
- No usar anuncios con menos de 7 días activos como "validados".
- No pasar a CBO ni subir presupuesto cada 24 h (aunque el video lo haga).
- No tocar Meta sin que el usuario lo pida.
