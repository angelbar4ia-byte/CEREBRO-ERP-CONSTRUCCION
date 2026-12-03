```
órgano:     reconocimiento del primer artefacto de muro (tabique confinado)
capa:       III — Historia
pregunta:   ¿qué hacía la app antes del PR 223 para un muro de tabique confinado y qué le faltaba?
tiempo:     se registró así
corte:      2026-12-03
verificado: lectura del código contra origin/main (PR 219); [V] verificado, [S] supuesto
```

# Reconocimiento: «el primer artefacto muro» (muro de tabique confinado)

Fecha de lectura: 2026-12-02. App leída contra `origin/main` de control-avance (HEAD `afb28958`, PR #219), vía `git archive origin/main` a una copia en el scratchpad (no se tocó ningún repo). Cerebro leído en `/home/user/cerebro-erp-construccion`.
Marcas: **[V]** verificado en código, datos o ejecutando el dominio puro con `python3 -I`; **[S]** supuesto o no comprobado.

## 0. Resumen en diez líneas

1. La app ya sabe **medir** un muro (largo × altura × caras, con vanos, uniones y zonas de losa) y ya sabe **contar** castillos y cadenas desde una plantilla (Artefacto) y mandarlos a conceptos por nivel, ubicación y escalón de altura.
2. **El muro dibujado no trae solo sus conceptos.** La mampostería (EST-02010) sale únicamente del enlace que el usuario eligió al trazar (la actividad del árbol); la plantilla NO la toma ni la elige. Castillos y cadenas sí salen de la plantilla, pero solo si antes se hizo a mano todo el cableado (elementos en base, sus conceptos por contexto, partidas en el árbol en el mismo nivel y etapa).
3. **Dos catálogos paralelos de castillos.** K-1 a K-8 y BAP viven en código (`estructura_de_catalogo.py`, con EST-10010..10013 y EST-02110 ya mapeados), pero las plantillas usan filas de `elemento_parametrico` (base). No hay semilla: ningún migration ni cargador inserta `elemento_parametrico` ni `elemento_concepto`. [V]
4. Las **cadenas** (CE/CD) no tienen concepto precargado: EST-02310, EST-02320 y BAP-01100 no aparecen en ningún archivo de código, migración ni test de la app. [V: `grep` sin resultados]
5. **Ni repello, ni fino, ni boquilla, ni firme, ni dalas sobre vano, ni puertas/ventanas como conceptos** salen del muro dibujado. Repello y fino pueden salir con enlaces adicionales o revestimientos manuales; boquilla y dalas, en ningún camino. [V]
6. Las tomas de castillos/cadenas **no se rehacen** al editar altura, geometría, enlace o nivel del muro; sí al elegir/cambiar plantilla y al poner/quitar vanos. Hay botón y endpoint «sincronizar». [V]
7. Con varios niveles, la toma general se escribe en **cada actividad de la obra que tiene el mismo concepto** (solo los espacios la reparten). Riesgo de doble conteo entre niveles. [V en lectura; sin test que lo cubra]
8. El valor por defecto del panel «Muro · medir por» es **2 caras** (`cara2`): correcto para repello, **duplica** la mampostería EST-02010. [V]
9. Ejemplo 10 m × 3.00 m con puerta y ventana: la app da exactamente los números del catálogo para mampostería (26.67 m²), K-1 (5 pza → EST-10010 ×5 y EST-02110 15 ml) y cadena (10 ml por cadena), **si** el cableado previo existe. [V con el dominio]
10. Primera entrega realista: un PR de «semilla/puente» (elementos y conceptos del confinado listos) + un PR de «el muro suma todo con un solo gesto» + correcciones de conteo (nivel, rehacer tomas). Detalle en §5.

---

## 1. Inventario: qué hace hoy la app para un muro de tabique confinado

### 1.1 Trazo → altura → medición (backend, `origin/main`)

| Paso | Qué hace | Dónde | Estado |
|---|---|---|---|
| Trazar el muro | Línea con grosor y alineación; el trazo guarda `muro_plantilla_id` (opcional, al nacer) | `adapters/api/v1/cuantificacion.py` (`muro_plantilla_id`, ~l.248), migración 0133 | [V] |
| Escala | Gate: no se traza sin escala | PR #215 | [V] |
| Enlace de la medición | **El usuario elige la actividad** (mampostería, p. ej. EST-02010) y la línea nace con `conversion {modo:'area', mide, alt…}`; una sola función de base calcula: `app.cantidad_conversion` (última versión 0138) | `database/migrations/20260814000138_conversion_por_tramos.sql`, `frontend/src/cuantificador/trazoPeticion.ts` | [V] |
| Altura | Cadena: altura explícita del trazo (partes o `alt`) > zona de losa (tramos/partes por cara) > `muro_plantilla.altura_m` > constante de herramienta 3.00 m. No lee `altura_estandar`. Lo ya guardado conserva su altura (Q1; respaldo 2.6 m en SQL si la conversión vieja no trae `alt`) | `cuantificacion_sql.py::_altura_base_con_origen` (l.355), `cuantificar.py::altura_del_muro` (l.1410), `_con_altura_base` (l.685), `alturaDeHerramienta.ts` | [V] |
| Caras | `eje` (1 cara), `cara1`, `cara2`; defecto del panel = `cara2` | `trazoPeticion.ts::opcionesDeMuroIniciales` (l.154) | [V] |
| Largo útil | Eje con pendiente; las uniones recortan: `union` (medio grosor del otro) y `empalme` (solape); `conexion` no recorta | SQL `app.cantidad_conversion`, 0111, D-629 | [V] |
| Vanos | Puerta, ventana, cancel, arco, paso y castillo restan `ancho × alto × piezas` por cara contada; con partes de altura solo lo que cae en partes que suman; en tramos cada vano cae en el tramo de su `posicion_m`. **El antepecho no cuenta salvo con partes.** Los de `llega_al_piso` restan también del largo (modo `largo`/`pza`) | SQL (el mismo archivo), `GestionarVanos` (`cuantificar.py` l.1422) | [V] |
| Castillo y vanos | En la medición del muro **los castillos sembrados SÍ restan** (ancho × alto × caras); solo la fachada por bandas los excluye. Un castillo estimado (confinado) no resta | SQL; `fachada_por_bandas.py`; `area_de_muro` (l.1397, excluye castillo solo para la base de la regla «total») ; test `test_colocar_plantilla_endtoend` (30 − 2×0.15×3) | [V]. **No coincide con la frase «todos restan salvo castillo»: eso es solo la fachada.** |
| Zonas de losa | Aplicar zona al muro: altura única, partes por cara o tramos lógicos en un solo trazo | `aplicar_zona_al_muro.py`, 0137, 0138 | [V] |
| Nivel / etapa del muro | Se **infieren de la actividad (o nodo del árbol) del primer enlace vigente**; sin enlace queda `None` y nada se descarta | `elementos_parametricos_sql.py::contexto_de_trazo` (l.386) | [V] |

### 1.2 Artefacto (plantilla) y lo que hace con ella

- Modelo: `muro_plantilla` con tipo (`confinado`, `con_cadena`, `tabique`), material (`tabique_rojo`, `block_hueco`, `sillar_amarillo`, `cantera_rosa`), ubicación (interior, fachada_a/b, pretil, barda, personalizada) con caras A/B, partes de altura (cuerpo, enrase, pretil, cadena; `suma` sí/no), `altura_m`, `elementos` (instancias castillo/cadena/muro), acabado, prototipo/planta. `domain/cuantificacion/muro_plantilla.py`, `muro_ubicacion.py`, `muro_tipo.py`. [V]
- Estados: toda plantilla nace **por validar**; solo Control de obra valida; Costos propone; una validada cambia → versión nueva y los trazos medidos conservan la anterior. [V] `validar_contra_matriz`: parte sin concepto bloquea; parte doble, parte fuera de matriz, concepto propuesto y elemento provisional avisan; material sin concepto (block hueco) bloquea. [V]
- **La validación no condiciona nada**: `elegir_en_trazo` y las tomas no preguntan si la plantilla está validada; una «por validar» suma igual (solo avisa). [V: ninguna consulta filtra `validacion`]
- Elegir la plantilla en un trazo (`PUT /trazos/{id}/muro/plantilla`) copia tipo, material, ubicación, acabado y `plantilla_id` al trazo y rehace las tomas. **No** copia las partes de altura, **no** crea el enlace de la mampostería, **no** coloca vanos. [V: `plantillas_de_muro.py::elegir_en_trazo`]
- Las **partes de la plantilla** (cuerpo/enrase/pretil/cadena con caras) solo sirven en la vista previa y la validación; el trazo toma partes de la tarjeta «Altura por partes» (precargadas 0–1.2, 1.2–2.3, cerramiento 2.3–2.5 que no suma, enrase 2.5–3) o de «Aplicar zona al muro». [V]
- Plantillas por prototipo: Oro PB/PA como ejemplo «por confirmar», varios castillos con regla (separación y extremos, solo extremos, por ml, total del prototipo), global 1 y 2 plantas. `prototipos_de_muro.py`. [V]

### 1.3 Castillos y cadenas: conteo → conceptos → presupuesto

Conteo (`domain/cuantificacion/colocacion_de_plantilla.py`):
- Castillo con separación: `⌈largo ÷ sep⌉ + 1` (mínimo 2); extremos: 2; por ml: `largo × piezas/ml`; total: `total_m × m² neto ÷ base_m2 ÷ alto`. El estimado `por_ml`/`total` puede tener fracción. Estimados nunca restan de la mampostería. Los ubicados se siembran como vanos `castillo` (con `elemento_uid`) y restan. Castillos sembrados a mano del mismo K se descuentan de los estimados (sin contar dos veces). [V]
- Separación por defecto de estimados sin separación propia: driver `separacion_castillos` de la obra (3.00 m de partida según test). [V]
- Cadena: **1 instancia = el largo del eje del muro en ml** (sin descontar vanos, sin recorte por uniones, sin pendiente). `z_m` y `posicion` (desplante/cerramiento) se guardan pero no cambian la cantidad. [V: `colocar_plantilla`, `largo_del_eje`]
- Dalas (cerramiento sobre vanos, repisón bajo vanos) existen como subcategorías y `clase_de_elemento` las trata como «cadena»: contarían todo el largo del muro, no los vanos. [V; riesgo si alguien las pone en una plantilla]

Concepto que paga cada parte (`conceptos_de_elemento.py`, `colocacion_de_plantilla.py::conceptos_de_instancia`, `conceptos_de_lo_colocado.py`):
- Tabla `elemento_concepto` (0112/0128): por elemento, concepto, unidad (`pza`/`ml`), qué toma (acero/estribos/alambre/concreto/cimbra), contexto (nivel mín/máx, ubicación pretil/barda) y escalón `alto_hasta_m`. Regla: primer escalón cuyo «hasta» alcanza el alto; si rebasa usa el último y avisa. [V]
- Si el Paramétrico enlazó la ranura `elemento:{ref}:{acero|colado|completo}` en la capa, manda el enlace; si no, manda el concepto del contexto. [V]
- El concepto **solo cuenta** si existe en el árbol de la obra (partida) en ese nivel y etapa (`partida_en_capa`); si no: «falta_partida», avisa y no suma. Concepto propuesto (sin autorizar): no cuenta. Unidad no admitida: no cuenta. [V]
- Escritura: `SincronizarTomas` (`tomas_de_elemento.py`) junta castillos colocados + castillos estimados + cadenas + losas/rellenos/escaleras/cimientos y llama `aplicar_tomas`, que fija `actividad_matriz.cantidad_medida` (origen `elemento`) en **cada actividad de la obra** con ese concepto; solo se reparte por partida cuando el muro tiene espacio. Lo medido con trazos directos manda sobre lo tomado. [V]
- Disparadores de la sincronización: elegir/desligar plantilla, editar plantilla por validar, colocar/retirar castillos y cualquier vano o unión/muro (`GestionarVanos._cambiar`), borrar trazo, cambios de elemento/concepto/driver, espacios; botón «Sincronizar» (`POST /obras/{id}/tomas/sincronizar`). **No**: aplicar conversión/altura, reemplazar enlace (cambiar de nivel), mover/girar trazos, registrar un muro ya con plantilla (B7: «no se rehace en cada edición del trazo»). [V]

Catálogo de castillos en código vs base:
- `estructura_de_catalogo.py` define K-1..K-8, KA-1, CD-1/CE-1 aparentes y forjadas con sus escalones (K-1: 1.00→EST-10013, 1.50→EST-10012, 4.00→EST-10010, 6.00→EST-10011; colado EST-02110 por m) y los calcula con la receta de acero (módulos, traslape, puntas). Es calculadora y conciliación contra el catálogo (tarjeta «Estructura»), y propone versiones de concepto (0131). **No crea filas en `elemento_parametrico` ni en `elemento_concepto`.** [V: migración 0131 lo dice; `grep insert into elemento_parametrico` solo en repos de alta manual]
- Las plantillas resuelven `ref` contra `elemento_parametrico` (castillo/cadena) o contra la biblioteca de muros (EST-02010… y BAP-01010). [V: `plantillas_de_muro.py::_normalizar`]

Mampostería (EST-02010 etc.):
- `muro_tabique.py` calcula el elemento por m²: 50 pza y 0.0446 m³ por m² = catálogo (EST-02010 = 50 y 0.0447). EST-02011 desde el nivel 3. EST-02020 (21 cm) da 86 pza (≠ catálogo, se muestra). Aparejos nuevos propuestos con clave provisional. [V, ejecutado]
- Es una **calculadora de insumos por m²**; no alimenta tomas. La mampostería del presupuesto sale del enlace del trazo (la actividad elegida). El material de la plantilla solo valida («tabique_rojo → EST-02010») y hay ranuras `mamposteria:{material}` y `acabado:{capa}:{cara}` en el Paramétrico **que ningún cálculo consume** (solo `elemento:*` entra en `conceptos_de_instancia`). [V: `grep resolver_ranura`]

Acabados:
- `muro_acabado` (gris/blanca/pintura × interior/fachada) clasifica y **no cambia lo medido**. Repello/fino salen de: (a) un enlace adicional del mismo trazo con `mide: cara2`, o (b) «Revestimientos del muro»: una línea aparte con concepto, cara y altura que mide largo × altura **sin descontar los vanos del muro** (la línea de revestimiento no hereda vanos; el SQL descuenta los vanos del propio trazo). La fachada por bandas es solo informativa. [V]

Pantallas (frontend `src/cuantificador/`): pestañas Presupuesto, Planos, Mediciones, Trazos, Elementos (`PantallaDeElementos`), Artefacto (`elementos/PantallaDeArtefacto.tsx`, 819 líneas), Paramétrico (`PantallaParametrica`); detalle del muro: `ClasificacionDeMuro`, `AlturaPorPartes`, `VanosDelTrazo`, `UnionesDelMuro`, `ColocacionDeLaPlantilla`, `CambioDePlantilla`, `RevestimientosDelMuro`, `FachadaPorBandas`, `ZonasDeLosa`. [V]

Migraciones relevantes: 0110 caras/partes; 0111 uniones; 0124 tipo/acabado; 0125 revestimiento; 0126 vano castillo; 0127–0132 biblioteca, conceptos por contexto, insumos, autorización, propuestas, correcciones; 0133 plantilla y ubicación; 0134 drivers y enlaces de ranura; 0135 vano como instancia; 0136 prototipos; 0137/0138 zonas y tramos; 0141 propuesta de driver y número de nivel; 0143+ espacios. No existen 0139/0140. [V]

---

## 2. Recorrido real de un usuario hoy (muro confinado → presupuesto)

Prerrequisitos que se hacen **una vez por obra/organización** y que hoy son **manuales** [V salvo lo marcado]:

| # | Prerrequisito | Quién | Observación |
|---|---|---|---|
| P1 | Presupuesto cargado: partidas (concepto, nivel, etapa) para EST-02010, EST-02110, EST-1001x y la cadena, en el nivel/etapa donde se mide | Costos/Control | Sin partida: «falta_partida», no cuenta |
| P2 | Crear en Elementos (base) K-1 y las cadenas (CE-1, CD-1) como `elemento_parametrico` en categorías castillos/cadenas | Costos/Control | No existe semilla; el K-1 «de código» no es el mismo objeto |
| P3 | Dar de alta, por elemento, sus conceptos por contexto: acero por pieza con 4 escalones (EST-10013/12/10/11), colado por ml (EST-02110), cadena por ml; autorizar si son nuevos | Costos propone, Control autoriza | Un concepto propuesto no cuenta |
| P4 | Crear la plantilla en Artefacto (tipo confinado, material tabique_rojo, ubicación, altura base, castillos con regla, cadenas) y **validarla** (Control) | Costos/Control | La validación no bloquea el uso (solo avisa) |
| P5 | Niveles con `numero_de_nivel` explícito si hay saltos (el cargador debe traerlo) | Control | F5/0141 |

Recorrido por muro:

1. **Presupuesto → elegir la actividad** de mampostería (EST-02010 en el nivel correcto). *Manual.* El nivel/etapa del muro se infieren de aquí.
2. Panel «Muro · medir por»: cambiar **Eje** (el defecto es 2 caras y duplicaría los m² de EST-02010) y revisar altura (propuesta: artefacto > herramienta 3.00). *Manual y fácil de errar.*
3. Trazar la línea (grosor, alineación). Si ya se eligió la plantilla antes de trazar, el trazo la guarda al nacer. *Manual.*
4. Elegir la plantilla en el trazo (o ya vino). *Automático desde aquí:* se rehacen las tomas → castillos estimados y cadenas alimentan sus conceptos (si P1–P3 están).
5. Colocar vanos (puerta, ventana…) en el detalle del muro, con ancho/alto/posición. *Manual.* Cada vano recalcula m² y rehace tomas (la regla «total» usa m² netos).
6. Uniones con muros vecinos (conexión, unión a tope, empalme, fusión). *Manual*; recortan la mampostería, **no** las cadenas ni los castillos.
7. Altura por zona de losa: «Aplicar al muro» si hay zonas dibujadas. *Manual, explícito.* No rehace tomas.
8. Revisar «Colocación»: qué piezas y qué concepto paga cada parte, o por qué no cuenta (avisos). *Automático.*
9. Repellos/finos: añadir **otro enlace** a ese trazo con `cara2` o dibujar «Revestimiento». *Manual por concepto.* Boquillas: **no hay camino**.
10. Si se cambió altura, nivel, geometría o enlace después: pulsar «Sincronizar» (o forzarlo con un vano). *Manual.*
11. Presupuesto → `GET /obras/{id}/cuantificacion`: la `cantidad_medida` de cada actividad = trazos directos o tomas (lo directo manda).

Qué es automático hoy: conteo de castillos por regla, cadena = largo, escalón por altura, concepto por nivel/ubicación, descuento de castillos sembrados al estimar, rehacer tomas al elegir plantilla/vanos, avisos de partida faltante y de concepto sin autorizar, versión de plantilla.

---

## 3. Brechas entre «un muro dibujado que suma sus conceptos correctos» y lo construido

Impacto: **A** = el presupuesto sale mal o vacío sin que se note; **M** = obliga a trabajo manual o a pasos propensos a error; **B** = refinamiento.

### A (rompen o falsean la cantidad)

| ID | Brecha | Evidencia |
|---|---|---|
| A1 | **La mampostería no sale del artefacto.** El concepto del muro (EST-02010/02011/02020/BAP-01010/EJ-840) lo fija solo la actividad elegida al trazar; el material de la plantilla no lo elige, ni cambia EST-02010→EST-02011 por nivel 3 (esa regla vive en la calculadora, no en el enlace). Ranura `mamposteria:*` sin consumidor | `muro_ubicacion.MATERIALES_DE_MURO`, `_alertas` solo valida; `grep resolver_ranura` |
| A2 | **Castillos y cadenas dependen de cableado manual sin semilla**: elementos en base, conceptos por contexto (4 escalones K-1 + colado + cadenas) y partidas del árbol. La biblioteca de código con los mapeos correctos no se vuelca a la base. Sin eso el muro «suma 0» y solo avisa | `elementos_parametricos_sql.py` solo altas manuales; migración 0131 |
| A3 | **Cadenas sin concepto mapeado**: EST-02310 (cerramiento/intermedia 15×20), EST-02320 (CE2 15×25) y BAP-01100 (desplante CD-1) no existen en el código; no hay decisión de cuál paga desplante y cuál cerramiento en un confinado de tabique | `grep` vacío; catálogo `CATALOGO_DE_MATRICES` |
| A4 | **Doble conteo entre niveles/etapas**: la toma general se escribe en toda actividad con el mismo concepto; `partida_en_capa` solo filtra si cuenta, no dónde se escribe | `aplicar_tomas` (cuantificacion_sql.py l.1811) |
| A5 | **Tomas desactualizadas** tras cambiar altura, conversión, nivel (reemplazar enlace), mover el trazo o registrar un muro con plantilla; nadie avisa | `cuantificar.py` (solo `_cambiar` llama a tomas), `tomas_de_elemento.py` docstring B7 |
| A6 | **Medida por defecto `cara2`** en el panel de muro: sobre un concepto m² de mampostería duplica la cantidad | `trazoPeticion.ts` l.154 |
| A7 | **Nivel del castillo/cadena = nivel de la actividad del primer enlace**: sin enlace o con el nivel equivocado se elige el concepto equivocado (o ninguno) sin que el muro lo sepa | `contexto_de_trazo` |

### M (trabajo manual o pasos aislados)

| ID | Brecha |
|---|---|
| M1 | Acabados (repello 3.00/+3.00, fino, boquilla): cada concepto es un enlace o revestimiento manual; la línea de revestimiento **no descuenta los vanos del muro** (sobrecuenta); no hay selección por altura (ALB-01010 ≤3.00 vs ALB-01012 +3.00; ACA-01010 vs ACA-01020) más que la fachada por bandas informativa |
| M2 | Boquillas (ACA-01050/51/52, ACA-01060/70/71/72): sin cálculo (perímetro de vano por cara) |
| M3 | Dalas sobre vano y repisón: sin colocación; si se ponen en una plantilla cuentan todo el largo |
| M4 | Castillos junto a vanos (jambas) y esquinas/uniones: la regla es solo por separación/extremos del eje; no se ubican según puertas, ventanas ni uniones; castillo «por tramo» (muro con zonas) no existe: cuenta por muro completo |
| M5 | Cadena no descuenta vanos (¿el desplante se interrumpe en puertas?) ni recorta uniones; usa largo del eje sin pendiente |
| M6 | Partes de la plantilla (cerramiento que no suma, enrase) no se aplican al trazo; el usuario las teclea o usa precargadas |
| M7 | Plantilla «por validar» suma igual; validación no es compuerta |
| M8 | Escalones de castillo: la selección usa solo `alto` (no alto + puntas): un K-1 de 3.60 m paga EST-10010 («hasta 4.00») aunque la receta pida 4.1 m de armex y un módulo de 6.00 m. Escalones 2.00/3.00 (Q30) y >6.00 m (Q27) sin concepto |
| M9 | Firme (EST-01151), losa de cimentación, desplante en cimiento: fuera del muro (otro alcance) |
| M10 | Puertas/ventanas solo restan; no generan concepto (carpintería) — Q70 pendiente |
| M11 | Unificar «nivel»: `numero_de_nivel` no es único (pendiente en D-658) |
| M12 | Drivers: el valor de `separacion_castillos` en obra puede mover el conteo de estimados no fijados |

### B

B1 Block hueco y cantera rosa sin concepto/elemento (bloquean validación). B2 Muro de 42, sardinel, petatillo (Q101–Q103). B3 m² por planta de los demás prototipos (B3). B4 Q92–Q95 forjada. B5 `propuesta_de_estructura` vs `correccion_de_catalogo` por unificar. B6 Cambiar plantilla a varios muros a la vez. B7 Regla vieja del castillo («con cadena» sin plantilla) por retirar.

---

## 4. Números esperados (muro-ejemplo)

### 4.1 Muro
`M-1`: eje 10.00 m, altura 3.00 m (planta baja, nivel 1), grosor 0.15, interior, tabique rojo, **confinado**. Vanos: puerta P-01 0.90 × 2.10; ventana V-01 1.20 × 1.20 (antepecho 0.90). Castillos K-1 (15×15, armex 10×10-4) estimados «cada 3.00 m y extremos». Cadenas: de cerramiento (CE-1, 15×20) y de desplante (CD, 15×20), cada una a todo el largo. Sin uniones.

### 4.2 A mano, con el catálogo (`1-mundo/opus`)

| Concepto (clave) | Cantidad | Cuenta |
|---|---|---|
| EST-02010 Muro de 14 cm | 30.00 − 1.89 − 1.44 = **26.67 m²** | por el eje |
| (insumos del catálogo) | tabique 50 pza/m² → 1,333.5 pza; MEZ-07010 0.0447 m³/m² → 1.192 m³; MOE-02010 26.67 m² | |
| EST-10010 K1 acero armex hasta 4.00 | ⌈10/3⌉+1 = **5 pza** (armex 0.6667 × 5 = 3.33 pza; alambre 0.0659 × 5 = 0.33 kg) | alto 3.00 ≤ 4.00 |
| EST-02110 Castillo K1 colado | 5 × 3.00 = **15.00 ml** (concreto 0.023625 m³/m → 0.354 m³; alambre 0.211 kg/m → 3.17 kg; clavo 2½ 0.255 kg; clavo 4 0.30 kg; tablas 0.15 pza) | |
| Cadena de cerramiento: EST-02310 (CE-1 15×20) | **10.00 ml** (concreto 0.0315 m³/m → 0.315 m³; armex 10×15 0.1833 pza/m → 1.83 pza) | clave **por confirmar** (A3) |
| Cadena de desplante: BAP-01100 (CD-1 15×20, armex 10×15-4) | **10.00 ml** | clave **por confirmar**; en los presupuestos reales (Zafiro, Rubí…) BAP-01100 aparece solo ~4–5 m y no hay una cadena de desplante en los muros de tabique |
| ALB-01010 Repellado muro ≤3.00 (interior, 2 caras) | 2 × 26.67 = **53.34 m²** | si las dos caras llevan repello |
| ACA-01010 Finas interiores ≤3.00 | **53.34 m²** | si lleva fino |
| ACA-01050 Boquilla | puerta 0.90 + 2 × 2.10 = 5.10 m; ventana 4 × 1.20 = 4.80 m → **9.90 m por cara** | sin camino en la app |

Referencia de importes con precios **del catálogo** (no de la app; solo para orden de magnitud): EST-02010 26.67 × 387.00 = 10,321.29; EST-02110 15 × 178.98 = 2,684.70; EST-10010 5 × 95.01 = 475.05; EST-02310 10 × 236.05 = 2,360.50; BAP-01100 10 × 239.95 = 2,399.50; ALB-01010 53.34 × 128.22 = 6,839.25; ACA-01010 53.34 × 71.71 = 3,825.01.

Sanidad contra datos reales: en el presupuesto Zafiro 1.0, EST-02010 279 m² con EST-02110 126.9 m, EST-02120 68.4 m y EST-02310 120 m, repello 434 + 33 m² (proporciones del mismo orden que el ejemplo: ≈0.45 ml de K-1 por m² de muro, ≈0.43 ml de cadena por m²). [V: `CATALOGO_DE_PRESUPUESTO.csv`]

### 4.3 Lo que da la app (contrastado con pruebas existentes y con el dominio puro)

| Concepto | App | Cómo se verificó |
|---|---|---|
| Mampostería, enlace `mide: eje` | **26.67 m²** (misma fórmula que el test: 30 − vanos; `zz-flujo-completo`: 30 − 2 = 28 con puerta 1×2; `test_colocar_plantilla`: 30 − 2×0.15×3 = 29.1 con castillos sembrados) | tests + lectura del SQL [V]; **no ejecuté Postgres** |
| Mampostería, enlace `mide: cara2` (defecto) | 20 × 3 − 3.33 × 2 = **53.34 m²** (doble) | lectura del SQL [V] |
| Castillos K-1 estimados `sep_m = 3` | **5 piezas, 15 ml** | ejecuté `colocar_plantilla` [V] |
| Concepto por escalón | `EST-10010 pza 5`, `EST-02110 ml 15` | ejecuté `conceptos_de_instancia` con los 5 conceptos de K-1 y partidas en el árbol [V] |
| Cadena (cada una) | **10 ml** `EST-02310`-equivalente | ejecuté `colocar_plantilla` + `conceptos_de_instancia` [V] |
| Receta K-1 a 3.00 m (calculadora) | armex 0.6667 pza (= EST-10010), alambre 0.06 kg (catálogo 0.0659); colado = EST-02110 | `calcular_elemento("K-1", 3.0)` [V] |
| EST-02010 (calculadora) | 50.0 pza y 0.0446 m³ (catálogo 0.0447) | `calcular_muro_de_tabique` [V] |
| Acero armex en kg | sin dato (el armex no trae peso en catálogo) | advertencia del cálculo [V] |
| Repello/fino 53.34 | solo con enlace adicional `cara2` (53.34) o revestimiento manual (sin descontar vanos: 2 × 10 × 3 = 60 m²) | lectura [V] |
| Boquillas, dalas, desplante-cadena concepto | **no hay** | [V] |

Diferencias a señalar: (i) la app coincide con el catálogo en mampostería, castillos y cadena **si el cableado manual está hecho**; (ii) hay tres puntos donde puede diferir de lo «correcto»: castillos no restan de la mampostería en confinado (restan en «muros y cadena»), cadenas no restan vanos ni uniones, y revestimiento sin descuento de vanos.

---

## 5. Plan por fases pequeñas (un PR cada una)

Orden propuesto, con dependencias y lo que decide el usuario.

| Fase | Contenido | Depende de | Decisión del usuario |
|---|---|---|---|
| **F0 · Cerebro** | Registrar la decisión de «primer artefacto muro» (alcance de la primera entrega, mapa concepto↔parte), corregir en MODELO/CATALOGOS la tabla «parte → concepto» y la frase de vanos (restan todos; castillo según tipo de muro y de fachada) | — | Confirmar alcance (Q-A, Q-B, Q-C) |
| **F1 · Puente de catálogo (seed idempotente)** | Cargar a base, sin precios, K-1..K-8 + CE/CD (de `estructura_de_catalogo`) como `elemento_parametrico` con sus `elemento_concepto` (escalones EST-1001x, colado EST-02110, cadenas); lo que no existe en catálogo nace «propuesto». Verificable con una prueba de carga + conciliación | — | Qué clave paga desplante y cuál cerramiento (Q-A); autorización por Control |
| **F2 · «El muro suma su mampostería»** | La plantilla elige el concepto de mampostería por material y nivel (EST-02010/02011; sillar BAP-01010) y, al trazar con plantilla, crea el enlace con `mide: eje` y la altura base; quita el defecto `cara2` para m² de muro; avisa si la actividad elegida no coincide con la plantilla | F1 | Si el muro nace con enlace automático o se ofrece; qué hacer si la actividad del árbol ya tiene otro |
| **F3 · Nivel/etapa y rehacer tomas** | Rehacer tomas al aplicar conversión/altura, reemplazar enlace, transformar y al registrar; nivel/etapa del muro explícitos (no inferidos de la actividad) y reparto de la toma general por partida (no a toda actividad con ese concepto) | F2 | Cómo se define nivel/etapa del muro (campo propio vs árbol) |
| **F4 · Cadenas bien contadas** | Cadena de desplante y de cerramiento con su regla (descontar vanos o no, recorte de uniones, pendiente); dala sobre vano y repisón con colocación por vano | F1 | Q-D (desplante interrumpido en puertas), Q-E (dalas) |
| **F5 · Castillos por reglas del muro** | Castillos en jambas de vanos y esquinas/uniones; por tramo (zonas de losa); restar o no del m² en confinado | F3 | Q-F (qué restar), Q-G (jambas) |
| **F6 · Acabados desde el muro** | Repello/fino/boquilla alimentados por el muro con la banda de altura (≤3.00 / +3.00 / 4.20) y descuento de vanos; consumir las ranuras `acabado:*` | F2, F3 | Q-H (qué caras y capas por defecto) |
| **F7 · Validación como compuerta** | Plantilla por validar suma con aviso fuerte o no suma; compuerta configurable | F2 | Q-I |
| **F8 · E2E del primer artefacto muro** | Un spec que dibuje el muro del ejemplo, ponga vano y compruebe 26.67 m², 5 pza/15 ml y cadenas; y un backend `test_primer_muro_endtoend` con los números de §4 | F1–F4 | — |

Camino mínimo para «un muro dibujado suma sus conceptos»: **F1 + F2 + F3(parcial: rehacer tomas) + F8**. Acabados y dalas pueden ir después sin bloquear.

---

## 6. Preguntas abiertas, por impacto

### 6.1 Nuevas, para el primer artefacto muro

1. **Q-A (alto).** ¿Qué concepto paga la cadena de **cerramiento** y cuál la de **desplante** en un muro confinado de tabique? Candidatos: EST-02310 (CE-1 15×20, «intermedia» en el catálogo), EST-02320 (CE2 15×25 con varilla) y BAP-01100 (CD-1 15×20). En los presupuestos reales casi no hay desplante en muros de tabique.
2. **Q-B (alto).** ¿Los castillos del confinado restan de la mampostería (como en «muros y cadena») o no (hoy)? ¿El castillo resta una cara o ambas?
3. **Q-C (alto).** ¿El concepto de mampostería sale del artefacto (material + nivel) y crea el enlace al trazar, o el usuario sigue eligiendo la actividad?
4. **Q-D (alto).** ¿La cadena de desplante se interrumpe en puertas (descuento de vano)? ¿La de cerramiento cubre todo el largo o solo hasta el vano más alto?
5. **Q-E (medio).** ¿Dalas sobre vano y repisón entran en la primera entrega? ¿Qué concepto del catálogo las paga?
6. **Q-F (medio).** ¿Castillos en jambas de puertas/ventanas y esquinas se agregan a la regla por separación? ¿Cuántos por puerta?
7. **Q-G (medio).** Cuando el muro tiene zonas (3.00 y 4.20), ¿los castillos y las cadenas se cuentan por tramo y con qué concepto/escalón?
8. **Q-H (medio).** Acabados: por defecto, ¿repello y fino en ambas caras interiores? ¿Se descuentan siempre los vanos y qué pasa con las boquillas?
9. **Q-I (medio).** ¿Una plantilla «por validar» debe sumar al presupuesto o solo avisar?
10. **Q-J (medio).** ¿Cómo se fija el nivel y la etapa del muro: de la actividad elegida (hoy) o campo propio del trazo?
11. **Q-K (bajo).** ¿Qué hace el escalón de K-1 con alto + puntas (3.60 m → ¿EST-10010 o EST-10011)? ¿Se crean 2.00/3.00 m (Q30)?

### 6.2 Q17–Q28 de la especificación (`preguntas_abiertas`)

| Q | Tema | Estado |
|---|---|---|
| Q17 | Familia Cimbra: ¿incluye clavos y alambre o solo madera? | **Sin resolver** (la familia Cimbra existe, D-647/0129; el criterio de qué incluye no aparece en MEMORIA) |
| Q19 | Mano de obra por tipo de actividad y base (kg, ml, m², m³, pza) | **Sin resolver** (PLAN lo deja abierto; el elemento sale sin mano de obra) |
| Q20 | Subcategorías de dalas, trabes, columnas, castillos de pretil | **Sin resolver** (la app usa la propuesta; solo cadenas viene del usuario) |
| Q22 | Puntas de 40 diámetros y 50 cm en armex | **Parcial**: D-655 D6 deja el anclaje de 40 d como sugerencia con aviso; el estructurista no confirmó |
| Q24 | Escalones de entrepiso de 4.00 y 6.00 m | **Parcial**: D-647/D-650 los traen como nuevos «propuestos» sin precio; falta autorizarlos |
| Q27 | Castillo >6.00 m, escalones 9.00 y 12.00 | **Sin resolver** (la app avisa; PLAN §3) |
| Q28 | Bastón: corte, pago, gancho/traslape | **Resuelta por D-655** (E1 corte a módulos con gancho, largo incluye 2 ganchos de 12 d; E2 traslape >6 m sí; E3/E4 por construir). Q30 y Q31 siguen abiertas (escalones 2.00/3.00 y destajo de EST-10010..13) |

Otras abiertas que tocan al muro: Q70 (vanos como elementos), Q92–Q95 (forjada), Q101–Q103 (42/sardinel/petatillo), Q104–Q109 (concreto, zapata corrida), supuestos del sillar (junta 2 cm, desperdicio 5 %), unicidad de `numero_de_nivel`, T-2 con Costos, D2/D3/D4/D9/D13.

### 6.3 Decididas por la app (para no volver a preguntarlas)
Q1 (lo guardado conserva altura, D-653), Q2 (sillar → confinado con material sillar, D-654 C1), Q3 y F3 (Control autoriza drivers), Q9 (versión nueva y trazos conservan anterior), Q5 (castillo de pretil: estimado como confinado), C3 (parte sin concepto bloquea), C4 (actualizar a versión vigente), F5 (nivel explícito), F1 (fachada por bandas informativa). Q4 y Q8 (castillo vs cadena sin descontar volumen) no tienen respuesta registrada.

---

## 7. Límites de este reconocimiento

- No ejecuté Postgres ni la UI: las cifras de §4.3 de la mampostería salen de leer `app.cantidad_conversion` y de los tests existentes; las de castillos y cadenas salen de ejecutar el dominio puro (`colocar_plantilla`, `conceptos_de_instancia`, `calcular_elemento`, `calcular_muro_de_tabique`) con `python3 -I` sobre la copia de `origin/main`.
- No comprobé si la base de producción ya tiene elementos y conceptos creados a mano (A2 es un hecho de código, no de datos).
- La afirmación «el nivel se infiere del primer enlace» y la de «la toma general escribe en todas las actividades» vienen de leer las consultas SQL y `aplicar_tomas`; no hay test que las ejercite con dos niveles.
- Los precios citados son del catálogo OPUS del cerebro; la app no inventa ni usa precios en estos cálculos.

Archivos de trabajo (copia de lectura de `origin/main` y scripts): `/tmp/claude-0/-home-user/a84e22b8-c90a-5456-9d53-e906ddaa7306/scratchpad/ca/`, `calc.py` a `calc5.py`.
