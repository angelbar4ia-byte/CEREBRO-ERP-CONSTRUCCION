```
órgano:     mapa de impacto A: niveles, red de muros, vanos, castillos, cadenas y cimentación
capa:       III — Historia
pregunta:   ¿qué hay en el código y qué hay que cambiar para el grupo de geometría del modelo D-659?
tiempo:     se analizó así
corte:      2026-12-04
verificado: lectura de solo lectura de CONTROL-AVANCE contra origin/main b69d2cb3 (PR 226) por un agente; marca lo verificado y lo supuesto
```

# Mapa A · Geometría: niveles, red de muros, vanos, castillos, cadenas, cimentación

Fuente: `origin/main` de /home/user/control-avance (HEAD b69d2cb3, PR 226), leído con `git show`/`git grep`. Modelo: D-659, `MODELO-DEL-CUANTIFICADOR.md` §6, MODELO §7, MODELO §10-MODELO §15.
Marca: **[V]** = verificado en código; **[S]** = supuesto o inferido; **[?]** = pregunta al usuario (ver §7).
Las migraciones citadas van sin el prefijo `20260814000` (p. ej. 0154). La próxima libre es la 0157.

---

## 0. Hallazgos que cambian el plan (leer primero)

1. **[V] `nivel` es un catálogo de la organización, no de la obra.** `create table nivel (id, org_id, clave NIV-…, descripcion, orden, importe, numero_de_nivel)` (0005, 0141). No tiene `obra_id` ni cotas. Las cotas (piso, entrepiso, losa) **no pueden vivir ahí**: dos obras de la misma organización tienen entrepisos distintos. Se necesita una tabla nueva por obra que cuelgue de `nivel` (propuesta `nivel_de_obra`).
2. **[V] El «nivel» que existe con cotas hoy es la zona de losa**, no el nivel: `losa_zona` (0137) cuelga de **`plano_id`** y trae `nivel` (texto libre ≤40), `cota_piso_m`, `altura_libre_m`, `espesor_m`, `uso_de_losa` (`entrepiso|azotea|cimentacion`, 0142/0146). Ocho tablas cuelgan de `losa_zona.id` por `zona_id`: `cimiento_zona`, `zapata_corrida_zona`, `muro_de_concreto_zona`, `relleno_de_zona`, `escalera_de_zona`, `instalacion_hidrosanitaria/gas/electrica_zona`, más la matriz de losa (0142). Por eso la zona **no se puede quitar ni mover** en las primeras fases: hay que añadirle un padre (el nivel de obra) y dejar que la zona siga siendo hija.
3. **[V] No existe una «red de muros».** Un muro es un `trazo` LineString (de dos o más vértices) con `grosor_m` no nulo (`app.cantidad_conversion` lo llama `tipo 'muro'`; sin grosor es `'linea'`). No hay nodos. Lo único que une muros es `trazo_union` (0111): una fila por **extremo** (`ini|fin`) con `op` (`conexion|union|empalme`) y `con_trazo_id`; los candidatos se buscan por cercanía a ≤0.5 m (`RADIO_DE_UNION_M`, `cuantificar.py:165`, `candidatos_de_union` en `cuantificacion_sql.py:960`).
4. **[V] Los castillos «sembrados» son filas de `vano`.** `vano.tipo` incluye `'castillo'` (0126), con `elemento_uid` (0135). `llega_al_piso` es columna generada `tipo <> 'ventana'` (0103), así que **un castillo también resta metros lineales** (`d_ml`) en las conversiones de largo, además de m². Sacar los castillos de `vano` toca la función SQL de la que depende toda cantidad de muro.
5. **[V] No hay herramienta «muro».** La barra (`BarraDeHerramientas.tsx:165-171`) trae `linea`, `polilinea`, etc.; un muro es una línea con grosor, y la plantilla se elige con `muro_plantilla_id` al guardar el trazo (`TrazoPeticion`, `cuantificacion.py:248`). Las E2E de vanos y uniones (`zi`, `zy`, `zo`, `zr`) **dibujan «muros» con la herramienta Línea o con `LINESTRING(0 0, 10 0)` sin grosor** (zo línea 34): endurecer «vano solo sobre muro» las rompe a menos que «muro» se defina como «línea con grosor» y se adapten los fixtures.
6. **[V] Texto desactualizado en el código:** `colocacion_de_plantilla.py` (~l.282) avisa «Los castillos … son estimados: se cuentan pero **no se restan** de la mampostería», pero desde 0154 sí restan (`trazo.muro_castillos_m2`, `app.cantidad_conversion`: `cast_m2`). Es un aviso engañoso al usuario hoy; arreglarlo es un cambio de una línea y debe ir en la primera fase de castillos.
7. **[V] `Cuantificador.tsx` tiene 4 416 líneas** y concentra estado de herramientas, vanos y uniones (`UnionesDelMuro` se monta en la l.2798). Cualquier fase de UI de muros/vanos tiene alto riesgo de conflicto; conviene extraer antes (ver fase B0).

---

## 1. NIVELES como límite (MODELO §10)

### 1.1 Estado actual verificado
| Dónde vive «nivel» | Qué es | Cita |
|---|---|---|
| Tabla `nivel` | Catálogo por organización, `numero_de_nivel` 1..99 (PB=1) explícito, y `app.numero_de_nivel(uuid)` que lo resuelve (si no hay, deduce por `orden` solo si los niveles son consecutivos) | 0005, 0141; `niveles_etapas_sql.py:81-105`; `parametrico_sql.py:258` |
| `actividad.nivel_id`, `etapa_constructiva.nivel_id`, `enlace_ranura.nivel_id`, `espacio.nivel_id`, `cierre_frente.nivel_id`, `incidencia.nivel_id`, `espacio_prototipo.nivel_id` | Ubicación en el árbol de presupuesto y capas de ranura | 0005, 0007, 0050, 0071, 0134, 0143, 0149 |
| `losa_zona.nivel` | Texto libre con cotas relativas a «piso terminado de PB = 0» | 0137; `zonas_de_losa.py:79,196` |
| `trazo.muro_nivel_id` / `muro_etapa_id` | Nivel explícito del muro; si es nulo se **infiere de la actividad del primer enlace** (`nivel_inferido`) | 0154; `elementos_parametricos_sql.py:396-409,447,468,481`; `colocacion_de_muro.py:143,173,201`; `fijar_contexto` |
| `elemento_concepto.nivel_min/nivel_max` | Enteros ≥1 (PB=1): en qué niveles el concepto paga el elemento | 0128; `conceptos_de_lo_colocado.py:42 nivel_para_conceptos` |
| `plano` | **No tiene nivel** (`obra_id, nombre, archivo_url, version, capas, escala`); un plano es lo que el modelo llama «hoja» | 0057, 0069 |
| Cadena de alturas | `elegir_altura(explicita, zona, base, origen)`: **trazo > zona > artefacto (plantilla `altura_m`) > herramienta 3.00 m**; el driver `altura_estandar` ya no la mueve | `zonas_de_losa.py:214`; `cuantificacion_sql.py:364 _altura_base_con_origen`; E2E `zz-altura-del-plano` |
| Mampostería por nivel | `concepto_por_defecto(material, numero_de_nivel)`: tabique rojo → EST-02011 desde el 3.er nivel | `mamposteria_del_muro.py` |

UI: `ZonasDeLosa.tsx` (46 menciones de «nivel»), `ColocacionDeLaPlantilla.tsx` (elige nivel/etapa del muro), `PanelDelArbol.tsx` (edita `numero_de_nivel`). Endpoints: `/planos/{id}/zonas-de-losa`, `/zonas-de-losa/{id}`, `/trazos/{id}/muro/contexto`, `PATCH nivel numero` en `parametrico.py:416`.
E2E que tocan: `zz-zonas-de-losa`, `zz-altura-del-plano`, `zv-altura-por-partes`, `zz-conceptos-por-contexto`, `zz-colocar-plantilla`, `zz-espacios`, `zz-cimentacion`, `zz-zapata-corrida`.

### 1.2 Cambio necesario
- **BD (expand):**
  - `nivel_de_obra(id, org_id, obra_id, nivel_id → nivel, tipo ('cimentacion'|'planta'|'azotea'), cota_piso_m, altura_entrepiso_m, espesor_losa_m, unique(obra_id, nivel_id))`, con RLS igual a `losa_zona` (control_obra escribe, `app.obra_visible`).
  - `plano.nivel_de_obra_id uuid null`.
  - `losa_zona.nivel_de_obra_id uuid null` (la zona pasa a ser subdivisión del nivel). El texto `losa_zona.nivel` se deja como etiqueta heredada hasta el contract.
  - Convención de cota: **la misma de hoy** (piso terminado de PB = 0), para que cota de nivel y `losa_zona.cota_piso_m` sean comparables. Cimentación queda con cota negativa (el check de `losa_zona` permite −30..100).
- **Backend:** casos de uso `GestionarNivelesDeObra` (CRUD + «asignar hoja»); herencia: `contexto_de_muro` resuelve nivel como `muro_nivel_id` explícito → `plano.nivel_de_obra_id` → inferido del enlace (hoy solo los dos extremos). Nueva altura base: `trazo > zona > nivel (altura_entrepiso − espesor_losa) > artefacto > 3.00` **[?1: dónde entra el nivel]**. Nota: la zona guarda **altura libre** (piso a lecho bajo) y el nivel guardaría **entrepiso** (piso a piso) y espesor; la libre se deriva, no se captura dos veces.
- **Contrato/API:** `GET/PUT /obras/{id}/niveles`, `PATCH /planos/{id}` (nivel), campo `nivel_de_obra_id` en la respuesta de zona; el cliente de `frontend/src/api/generado` se regenera (orval).
- **UI:** Planos: selector de nivel por hoja; engrane de nivel con las cotas (un solo dato, dos accesos, MODELO §14); Árbol: solo `numero_de_nivel`; ZonasDeLosa: la zona nace con el nivel de su hoja.
- **Se retira (contract, al final):** el selector de nivel en `ColocacionDeLaPlantilla`, `losa_zona.nivel` texto, y el uso de `trazo.muro_nivel_id` como captura (la columna queda).
- **Cimentación y azotea como niveles:** `tipo` en `nivel_de_obra`. `numero_de_nivel` exige 1..99 (`ck_nivel_numero_de_nivel`) y `nivel_min/max` ≥1, así que **cimentación no puede llevar número negativo**; azotea necesita número propio o nulo **[?2]**. Hoy `nivel_para_conceptos(None)` no descarta conceptos, lo que es seguro para cimentación.

### 1.3 Datos existentes
- Todo nullable: nada de lo guardado cambia. Un muro sin hoja asignada sigue por su `muro_nivel_id` o por inferencia.
- **Backfill asistido, no automático:** proponer por obra «hoja → nivel» a partir de `losa_zona.nivel` (texto libre: no hay forma segura de mapearlo solo) y de `uso_de_losa` (`cimentacion`, `azotea` sí mapean directo). Pantalla de confirmación por obra.
- Las zonas con `uso_de_losa='cimentacion'` se enlazan a un `nivel_de_obra` de tipo cimentación.
- Contract solo cuando todas las obras con planos tengan nivel asignado (consulta de control).

### 1.4 Dependencias
Es la base de todo el grupo: muros (altura vertical), vanos (antepecho sobre piso del nivel), cimentación (nivel propio) y las dos columnas de herramientas filtradas por nivel (grupo de UI/herramientas, MODELO §13). Con el grupo de Espacios: `espacio.nivel_id` ya existe y debe apuntar al mismo nivel (hoy es informativo, 0143).

### 1.5 Riesgos
- **Números que cambian:** si el nivel trae altura y se inserta en la cadena, todo muro sin altura explícita ni zona que hoy cuenta a 3.00 (herramienta) o a la altura de su plantilla cambia al asignar la hoja. Mitigación: la altura del nivel solo aplica cuando está capturada y se muestra el origen (`nivel`), igual que hoy `origen` ∈ `trazo|zona|artefacto|herramienta`. Q1 de 0134 («lo guardado conserva su altura») ya fija esa política: se mantiene.
- E2E `zz-altura-del-plano` (asserta el orden de la cadena) y `zz-zonas-de-losa` cambian si cambia el orden.
- `numero_de_nivel` y `nivel_min/max`: si cimentación/azotea reciben número, cambian los conceptos por contexto de muros existentes.
- Una hoja de instalaciones o estructural en el mismo nivel debe compartir cotas: por eso las cotas van al nivel, no al plano (verificado que `plano` no tiene dónde guardarlas).

---

## 2. RED DE MUROS POR NODOS (MODELO §6) y espacios por recinto (MODELO §7)

### 2.1 Estado actual verificado
- **Trazo de muro:** `trazo` con `geometria` LineString + `grosor_m`, `alineacion`, `muro_altura_m`, `muro_caras`, `muro_cara`, `muro_partes` (0110), `muro_tipo` ∈ `confinado|con_cadena|tabique`, `muro_material`, `muro_ubicacion`, `muro_plantilla_id`, `muro_tipo_por_confirmar` (0133), `muro_nivel_id/etapa_id/castillos_m2` (0154), `espacio_id/espacio_comparte_id/espacio_reparto_pct` (0143), `losa_zona_id` (polígonos, 0137). Una polilínea es **un solo trazo/un solo muro**.
- **Uniones:** `trazo_union` (extremo, op, con_trazo_id; unique(trazo_id, extremo)); API `/trazos/{id}/uniones`, `/uniones/{extremo}`, `/fusion` (`cuantificacion.py:1878-1940`); casos de uso `GestionarVanos.uniones/fijar_union/fusionar` (`cuantificar.py:1657-1720`); SQL `_UNIONES_DE_MURO_SQL` (`cuantificacion_sql.py:62`): `union` resta **medio grosor** del otro muro, `empalme` resta el solape (`ST_Intersection`). `fusionar` junta dos líneas con `ST_LineMerge` y reapunta uniones (`:1009-1073`). UI `UnionesDelMuro.tsx`; E2E `zr-uniones-de-muro`.
- **Plantillas de muro (artefacto):** `muro_plantilla` (0133/0136; versiones, `validacion`), casos de uso `plantillas_de_muro.py`, API `/muro-plantillas…`, `/trazos/{id}/muro/plantilla/{colocacion,colocar,cambio,vigente}`, `colocacion_de_muro.py` (`ColocarElementosDeMuro`), `mamposteria_del_muro.py`, `tomas_de_elemento.py` (rehace tomas al mover/girar/cambiar el muro).
- **Muro por tramos:** `conversion.tramos = [{desde_m, hasta_m, alt|partes}]` dentro de **un** trazo, por zona de losa (0138); `AplicarZonaAlMuro` (`aplicar_zona_al_muro.py`); lo muestra `ConversionDelEnlace.tsx:54,130,233`. No son filas: son un JSON del enlace.
- **Cuerpo continuo D-629:** es la fusión de trazos (`fusionar`), no una estructura de red.
- **Espacios:** `espacio(obra_id, nombre, tipo, nivel_id, area_m2 manual)` + `espacio_nodo` (rama del árbol) (0143); `espacios_por_prototipo` (0149). **No tiene geometría**; el área es un número tecleado. `trazo.espacio_id` asigna manualmente; el muro compartido se reparte con `espacio_comparte_id` + `%`.
- **Acabados:** `muro_tipo_acabado` (0124), `trazo_revestimiento` (0125), ranuras `acabado:{capa}:{ubicacion}` (0134).

### 2.2 Cambio necesario
Decisión de diseño recomendada **[S]**: **un tramo = una fila de `trazo`** (LineString de 2 vértices con grosor). Así todo lo que hoy cuelga de `trazo_id` (enlaces, vanos, plantilla, espacio, revestimientos, tomas, conversión SQL) **sigue funcionando sin tocarse**. Los nodos son una capa nueva encima.
- **BD (expand):** `muro_nodo(id, org_id, plano_id, version_plano, x, y)` y en `trazo`: `nodo_ini_id`, `nodo_fin_id` (nullable, FK `on delete set null`). `trazo_union` queda como override manual mientras convive.
- **Backend:** servicio de nodos: crear/encontrar nodo por tolerancia (la misma 0.5 m de hoy o menor), **mover nodo** = reescribir la geometría de todos los tramos que llegan y disparar el mismo recálculo que hoy hace `_cambiar` + `tomas.de_la_obra_del_trazo`; **tipo de nodo derivado** (extremo, esquina, T, cruce) por grado; reglas de unión por nodo (sustituyen a `trazo_union` cuando el nodo manda).
- **Espacios detectados:** `ST_Polygonize` sobre los tramos de un plano/nivel → recintos candidatos; el espacio gana `geometria` (polígono a ejes) y `plano_id`/`nivel_de_obra_id`; área a ejes y a paño (paño = recinto reducido por medio grosor, `ST_Buffer` negativo). **Línea divisoria:** tramo con `grosor_m` nulo y marca (`muro_tipo='divisoria'` o columna nueva `es_divisoria`) que entra en la polygonización pero **no** genera enlace, cantidad ni acabado. Hay que impedir que la conversión SQL la cuente como `'linea'` (hoy cualquier LineString sin grosor suma largo).
- **Muro activo:** estado de UI (plantilla/tipo/ubicación activos) que se estampa en cada tramo nuevo vía `TrazoPeticion.muro_plantilla_id`. No requiere BD.
- **UI:** herramienta nueva «Trazar muro» (columna Construir), panel del tramo seleccionado (tipo, altura, acabados) y arrastrar nodo; hoy hay `UnionesDelMuro`, `ClasificacionDeMuro`, `CambioDePlantilla`, `ColocacionDeLaPlantilla` que se reorganizan en un solo panel del objeto.
- **Se retira (al final):** `trazo_union` como captura, `fusionar`, los candidatos por cercanía y la UI `UnionesDelMuro`.

### 2.3 Datos existentes
- Polilíneas existentes: **no se parten solas**. Convivencia: un trazo sin `nodo_ini/fin` sigue siendo un «muro legado». Acción explícita opcional «Dividir en tramos» que parte la polilínea por vértice y **migra** vanos (por `posicion_m`, que es distancia sobre el eje), uniones, revestimientos, `espacio_id`, enlace y plantilla al tramo correspondiente. Es la operación más delicada del grupo; si el usuario no la necesita, no se hace en lote.
- Los `tramos` lógicos por zona de losa (0138) siguen siendo JSON del enlace; no se convierten a filas. Cuando el nivel resuelva desniveles por zona, ese JSON se vuelve la forma de guardar un tramo que cruza zonas (**[S]**, es la ruta de menor riesgo).
- `trazo_union` existentes: se importan como nodos solo si el usuario acepta (extremos a ≤0.5 m ya son «candidatos»); si no, quedan como están y siguen recortando.

### 2.4 Dependencias
Nodos antes de: castillos por reglas de esquina/cruce, espacios por recinto, cimentación por nodos y uniones derivadas. Independiente de niveles en BD, pero el trazo de red necesita saber su nivel (la hoja) para filtrar la herramienta. Con otros grupos: Espacios/acabados (cara→espacio), Paramétrico (`espacio` como medición con tipo), UI de herramientas (columnas Medir/Construir, MODELO §13).

### 2.5 Riesgos
- **Doble conteo** al unir en nodos: hoy cada trazo con `union` resta medio grosor del otro; si el nodo y `trazo_union` conviven, se resta dos veces. Una sola fuente por nodo (flag por obra).
- **Números que cambian:** el modelo dice «a ejes» para mampostería; `union` ya recorta medio grosor (no es a ejes puro). Hay que decidir si el nodo recorta o no **[?3]**; mientras no se decida, los nodos no cambian ninguna cantidad.
- `cantidad_conversion` es una función SQL de ~250 líneas redefinida en 0114, 0115, 0138, 0154; **no tocarla** en las fases de nodos (solo leer los mismos campos). Cualquier cambio exige nueva migración que redefina la función completa y copiar los E2E/golden de `backend/tests/golden`.
- Una divisoria que se cuente como línea suma largo (ver arriba).
- Mover un nodo recalcula muchos enlaces/tomas en una transacción: medir rendimiento con una planta de ~60 tramos.
- Plano versionado: `trazo.version_plano` — los nodos deben ser por plano **y versión** (el empalme de versiones `za-empalme-de-versiones` copia trazos).
- E2E que cambian o se reescriben: `zr-uniones-de-muro`, `zz-muro-confinado`, `zz-muros-y-cadena`, `zz-colocar-plantilla`, `zz-artefacto-de-muros`, `zz-artefacto-sillar`, `zz-espacios`, `zj-colocar-elemento`, `zt-clics-de-herramientas`, `zz-parametrico-de-muro`.

---

## 3. VANOS (MODELO §12)

### 3.1 Estado actual verificado
- Tabla `vano` (0103): `trazo_id, clave, tipo (puerta|ventana|cancel|arco|paso|castillo), ancho_m, alto_m, antepecho_m, piezas, posicion_m, llega_al_piso (generada)`; hoja de puerta `bisagra, lado_hoja, apertura_grados` (0113); `elemento_uid` solo para `castillo` (0135); `lado_muro` (en `crear_vano`).
- Catálogo `vano_version` (0117, por organización: `clave, ancho, alto, antepecho`); `vanos_catalogo.py` (`/vanos-version`), semilla en `vanos_version_sql.py`.
- **Dónde se puede colocar:** `admite_vano` = `ST_LineString` **o** `ST_Polygon` (`cuantificacion_sql.py:542`; D-635 «cualquier muro, línea o área»). Castillo: solo línea (`GestionarVanos.agregar`, `cuantificar.py:1510`).
- Efecto en cantidades: `app.cantidad_conversion` resta `ancho×alto×piezas` (m²) y `ancho×piezas` (ml, si `llega_al_piso`); con `partes` de altura resta solo el traslape; con `tramos` cae en el tramo del centro (`posicion_m`).
- API: `POST/GET /trazos/{id}/vanos`, `PUT /vanos/{id}/hoja`, `DELETE /vanos/{id}`, `PATCH /vanos/{id}/{ancho|piezas|posicion}`, `GET /planos/{id}/vanos`.
- UI: `vanos.ts` (`TIPOS_DE_VANO`, rejilla de nueve anclas), `accionesDeVano.ts` (mover/ancho/piezas/hoja/quitar con deshacer), `OpcionesDeVano.tsx`, `VanoElegido.tsx`, `VanosDelTrazo.tsx`, `VanosDelPlano.tsx`, herramienta `vano` en `BarraDeHerramientas`.
- **Puerta/ventana como concepto:** [V] no encontré ninguna columna ni enlace que ligue un `vano` a un concepto (`grep` de vano+concepto en backend sin resultados). El vano solo **resta** de un muro; no genera pieza ni precio.
- E2E: `zi-vano-por-clic`, `zy-vano-decimales`, `zo-hoja-de-puerta`, `zz-muros-y-cadena` (castillos); backend `test_vanos_endtoend.py`.

### 3.2 Cambio necesario
- **Solo sobre tramo de muro:** `admite_vano` pasa a exigir tramo (LineString con `grosor_m` nulo-no-nulo, o `nodo_ini/fin` cuando exista la red). Pegado al tramo con `posicion_m` limitada a `[0, largo]`; teclear distancia a un nodo (`posicion_m` ya existe; la distancia desde el nodo final es `largo − posicion`).
- **Concepto por pieza:** `vano.concepto_id uuid null` (carpintería/cancelería), o tabla `vano_concepto`; la cantidad es `piezas` (unidad `pza`). Nuevo flujo de «tomas» (equivalente al de elementos, `tomas_de_elemento.py`) que cuente el vano en la partida. Depende del catálogo de conceptos de puertas/ventanas **[?4]**.
- **Castillos de jamba opcionales:** opción por plantilla/muro «castillo en jambas» que, al estar activa, añade dos castillos a cada vano; apagada por defecto. Se resuelve en la capa de castillos (MODELO §4), no en `vano`.
- **Sale solo:** hueco en mampostería (ya resta), boquillas por acabado del espacio (grupo de espacios); dala/cerramiento queda para F4 (MODELO §12).
- **Se retira:** vano sobre polígonos/áreas (D-635) para altas nuevas; tipo `castillo` en `vano` (ver §4).
- **UI:** clic sobre tramo con tipo activo (ya es «un clic»); quitar la rejilla de nueve anclas fuera de muro.

### 3.3 Datos existentes
- Vanos sobre áreas/polígonos: **no se borran**; quedan de solo lectura/legado (la función SQL los sigue restando). Consulta previa a ejecutar en la base real **[S: no pude consultar datos]**: cuántos `vano` cuelgan de trazos Polygon o de LineString sin grosor.
- `vano` sin concepto: concepto nulo = comportamiento de hoy (solo resta). Asignación posterior por tipo/versión (`vano_version.concepto_id` como defecto, **[S]**).

### 3.4 Dependencias
Definición de «tramo de muro» (MODELO §2) antes de endurecer. Concepto por pieza depende del catálogo (otro grupo/Costos). Castillos de jamba dependen de la capa de castillos. Antepecho sobre el piso del nivel: no requiere cambio (el antepecho ya es relativo a piso).

### 3.5 Riesgos
- Endurecer la regla rompe E2E `zi`, `zy`, `zo`, `zr` y `test_vanos_endtoend` si no se define «muro» = línea con grosor (fixtures `LINESTRING(0 0,10 0)` sin grosor, zo l.34/83).
- Doble conteo si la puerta se paga por m² de hueco (vano resta del muro) **y** como pieza: son conceptos distintos (muro vs carpintería), pero la partida de acabado/boquilla no debe contar el hueco otra vez.
- `piezas` ya multiplica el descuento; el concepto por pieza usa el mismo campo (consistencia).

---

## 4. CASTILLOS (MODELO §6)

### 4.1 Estado actual verificado
Tres mecanismos que se suman o se descuentan entre sí:
1. **Estimados** (plantilla `confinado`, `elementos[].modo='estimado'`): piezas por regla (`piezas_exactas_de_castillo`, `REGLAS_DE_CASTILLO` en `colocacion_de_plantilla.py`; separación del driver `separacion_castillos`). Se cuentan y, **desde 0154/PR 223**, restan de la mampostería mediante `trazo.muro_castillos_m2` (columna caché que la aplicación mantiene en `tomas_de_elemento.py:325-356` y lee `app.cantidad_conversion` como `cast_m2`; en tramos se prorratea por `frac`).
2. **Sembrados** (plantilla `con_cadena`, `modo='ubicado'`): **filas de `vano` tipo `castillo`** con `elemento_uid`; `GestionarVanos.agregar` los sube hasta la altura del muro y exige plantilla «muros y cadena».
3. **Ubicados por regla** que se «colocan de una vez»: `ColocarElementosDeMuro.colocar/retirar` (`colocacion_de_muro.py:215-265`) crean/borran esas mismas filas de `vano` (extremos o separación, `posiciones_de_castillos`).
Para no contar dos veces: `sembrados_por_tipo` descuenta de los estimados los sembrados del mismo K (`colocacion_de_muro.py:77`; aviso en `colocacion_de_plantilla.py`). Cambiar de plantilla confinada↔con cadena: `ver_cambio/cambiar_plantilla` conserva lo medido (E2E `zz-muros-y-cadena`).
Catálogo: `semilla_de_confinado.py` (K-1..K-8, aparentes KA-1/CDA-1/CEA-1) → `elemento_parametrico` + `elemento_concepto` por contexto (nivel, ubicación, escalón de altura, 0128). Conceptos por castillo colocado: `conceptos_de_lo_colocado.py`.
UI: `ColocacionDeLaPlantilla.tsx` (muestra `descuento_castillos_m2`), `CambioDePlantilla.tsx`, `elementos/SemillaDeConfinado.tsx`, `elementos/TarjetaMuroTabique.tsx`, `PanelDePlantillas`. E2E: `zz-muro-confinado`, `zz-muros-y-cadena`, `zz-artefacto-de-muros`, `zz-colocar-plantilla`.

### 4.2 Cambio necesario
- **Una sola cantidad = castillos visibles.** Tabla `castillo(id, trazo_id/tramo, nodo_id nullable, posicion_m, elemento_ref K-n, origen ('regla'|'manual'|'jamba'), suprimido bool)`. Las reglas (extremos, esquinas, cruces, jambas opcionales, separación máxima) **generan** filas con `origen='regla'`; quitar uno de regla = `suprimido=true` (para que no reaparezca al regenerar); mover = cambiar `posicion_m` y marcar `manual`.
- `muro_castillos_m2` deja de ser caché de «estimados» y se calcula de las filas visibles; `cantidad_conversion` los resta como hoy (sin reescribir la función si se mantiene el mismo campo `cast_m2` alimentado desde las filas).
- «Confinado» / «con cadena» dejan de ser tipos: pasan a reglas activas/apagadas en la plantilla (`muro_plantilla.elementos` JSON) — se reutiliza `muro_tipo` solo como etiqueta heredada.
- Ajuste de **alto**: del nivel (lecho bajo de losa) en lugar de la altura del muro; ya sale de `altura_del_muro`, que hereda la cadena de alturas (MODELO §1).
- **UI:** castillos visibles en el plano, panel del castillo (agregar/quitar/mover), reglas en la biblioteca de Artefacto.
- **Se retira (contract):** `vano.tipo='castillo'` y `vano.elemento_uid`, `sembrados_por_tipo` (ya no hay dos poblaciones), `trazo.muro_tipo_por_confirmar` si aplica, modo `estimado` en `elementos`.

### 4.3 Datos existentes
- **Backfill sin cambiar números (clave):** (a) sembrados: copiar cada `vano tipo='castillo'` a `castillo` con `origen='manual'`; (b) estimados: **materializar** con la misma regla y el mismo conteo actual (`ceil(piezas_exactas − sembrados)`), repartidos a lo largo del eje; solo después activar reglas por nodo (esquina/cruce), que sí pueden cambiar el conteo, detrás de un indicador por plantilla/obra.
- Durante la convivencia, `cantidad_conversion` resta castillos desde ambas fuentes: hay que garantizar que cada castillo exista en **una sola** (migrar y marcar el `vano` origen como «migrado» antes de contar solo las filas nuevas).
- `llega_al_piso` hoy hace que el castillo reste largo (ml): la tabla nueva debe replicar o decidir explícitamente ese efecto **[?5]**.

### 4.4 Dependencias
Para esquina/cruce: nodos (MODELO §2). Para jambas: vanos sobre tramo (MODELO §3). Para alto/lecho: niveles (MODELO §1). Con el grupo de elementos/Artefacto: el castillo ES su concepto (MODELO §2 del modelo; `elemento_concepto`).

### 4.5 Riesgos
- **Números que cambian al usuario:** al pasar a reglas por nodo, un muro confinado que hoy estima por separación puede ganar/perder piezas en esquinas y cruces. Cantidad y también `muro_castillos_m2` (mampostería neta) cambian.
- Doble conteo transitorio (estimados + materializados) si se cuenta antes de apagar el modo estimado.
- Aviso engañoso actual («no se restan») debe corregirse ya (hallazgo 6).
- `app.cantidad_conversion` + `trazo.muro_castillos_m2` son la fuente de la mampostería neta: cualquier desfase entre filas y caché cambia el m² pagado. Prueba golden obligatoria.
- E2E que cambian: `zz-muro-confinado`, `zz-muros-y-cadena`, `zz-artefacto-de-muros`; unit: `test_semilla_de_confinado`, `test_muro_plantilla`, `test_prototipos_de_muro`, `test_primer_artefacto_muro_endtoend`.

---

## 5. CADENAS con concepto definido en la cadena (MODELO §2, MODELO §15 «PR 223»)

### 5.1 Estado actual verificado
- `domain/cuantificacion/semilla_de_confinado.py`: `RANURAS_DE_CADENA` fija tres ranuras de cadena con concepto **propuesto** (`elemento:CE-1:completo`→EST-02310, `CE-2`→EST-02320, `CD-1`→BAP-01100) y `por_confirmar`; el docstring dice «decisión del usuario: lo dicen los drivers del Paramétrico» y deduce los conceptos de `mapa_aprendido.json` (cerebro), no de ningún driver real (ningún driver nombra concepto).
- `enlaces_de_ranura.ranuras_de_cadena()` (`enlaces_de_ranura.py:157`) publica esas ranuras como grupo `cadena` en el Paramétrico (`parametrico.py:254,300`); `enlace_ranura` (0134) guarda el enlace por obra y capa (nivel, etapa, ubicación) con regex `elemento:{clave}:(acero|colado|completo)` — el enlace de ranura **manda** sobre `elemento_concepto`.
- `CargarSemillaDeConfinado` (`application/casos_uso/semilla_de_confinado.py`, `/semilla-de-confinado`) crea los elementos y sus `elemento_concepto` (por contexto); el valor propuesto de la cadena se guarda ahí también (hay una prueba que lo mantiene igual a `RANURAS_DE_CADENA`).
- Cantidad de la cadena: `Instancia(clase='cadena', metros=largo_m)` — el largo del eje del muro (`colocacion_de_plantilla.py:290`); no se traza. Concepto vía `conceptos_de_lo_colocado`/`tomas_de_elemento.py:243`.
- UI: `elementos/SemillaDeConfinado.tsx`, `elementos/EnlacesDeRanuras.tsx`, `PantallaParametrica`; E2E `zz-drivers-conectados`, `zz-parametrico-de-muro`, `zz-muro-confinado`.

### 5.2 Cambio necesario
- **El concepto vive en el elemento-cadena**: la fila `elemento_concepto` de CE-1/CE-2/CD-1 (el elemento ES su concepto) es la única fuente; se **retira** `RANURAS_DE_CADENA` como fuente de verdad y se **elimina** el grupo `cadena` de `ranuras_de_cadena()`/Paramétrico. La semilla pasa a definir el concepto directamente en la cadena (autorizada o `propuesto` con `clave_propuesta`, flujo ya existente de 0128).
- Se conserva `enlace_ranura` como override por obra solo si el usuario lo quiere **[?6]**; si no, las ranuras de cadena de obra se retiran del UI.
- Pregunta abierta heredada: CD-1 propuesto (BAP-01100) está bajo PRETIL, no bajo MURO; el modelo exige decidirlo en la cadena, no en un driver **[?7]**.
- Sin cambio de cantidad (largo del muro) en esta fase; la regla vertical (lecho bajo de la losa) afecta solo la cota, no el metraje.

### 5.3 Datos existentes
- `elemento_concepto` de CE-1/CE-2/CD-1 ya existen (idempotente). Para obras con `enlace_ranura` de `elemento:CE-*` confirmados: migrar a la fila del elemento o conservarlos como override; **no borrar** hasta confirmar. Conteo previo en la base real **[S]**.

### 5.4 Dependencias
Independiente de niveles y nodos; puede ir primero. Se apoya en la unificación de «elemento = concepto» (grupo de elementos/artefactos); después, la cadena de cerramiento «sigue la red de muros» cuando existan tramos (se cuenta por tramo, no por trazo).

### 5.5 Riesgos
- El concepto que hoy paga una cadena puede cambiar si el usuario confirma otro (EST-02310 vs 02320): importe cambia.
- `por_confirmar` se muestra en el Paramétrico; retirarlo borra una alerta visible: avisar.
- E2E `zz-drivers-conectados`, `zz-parametrico-de-muro`, `zz-conceptos-por-contexto` asertan las ranuras de cadena y cambian.

---

## 6. CIMENTACIÓN como red por nodos en su nivel

### 6.1 Estado actual verificado
- Zona con `uso_de_losa='cimentacion'` (0146) + `cimiento_zona` (muro de cimentación de piedra, CIM-01010; `trazo_id` línea, `cota_desplante_m`, `punto_nivel_id`, `cota_corona_m` nula = piso de la zona, `caras`, `dentellon`) y `zapata_corrida_zona` (0152; ZAP-CORRIDA; ancho/peralte/desplante/holgura/acero), ambas **una línea = un cimiento** (trigger `app.una_linea_un_cimiento`, 0152), RLS por zona.
- Casos de uso `cimiento_de_zona.py`, `zapata_corrida_de_zona.py`, `tomas_de_cimientos.py`; API `cimientos.py`, `zapatas_corridas.py` (`/zonas-de-losa/{zona_id}/cimientos|zapatas-corridas` + `/calculo`); dominio `cimiento.py`, `zapata_corrida.py`, `muro_cimentacion.py`, `muro_contencion.py`; UI `CimientosDeLaZona.tsx`, `ZapatasCorridasDeLaZona.tsx`, `elementos/TarjetaMuroCimentacion.tsx`, `TarjetaZapataCorrida.tsx`. Altura = corona − desplante; el piso de PB como cota 0 sale de la zona.
- Cada línea es independiente: **no hay nodos ni red, ni relación con los muros de PB**.
- E2E: `zz-cimentacion`, `zz-zapata-corrida`, `zx-elementos-muro-cimentacion`; backend `test_cimiento_endtoend`, `test_zapata_corrida_endtoend`, tests de dominio.

### 6.2 Cambio necesario
- Cimentación = `nivel_de_obra` tipo `cimentacion` (MODELO §1) con su(s) hoja(s); la zona de cimentación existente queda ligada a ese nivel.
- Los tramos de cimiento/zapata usan la **misma red de nodos** (`muro_nodo`, `trazo.nodo_*`): una línea de cimiento sigue siendo un `trazo`, así `cimiento_zona.trazo_id` y `zapata_corrida_zona.trazo_id` no cambian.
- «Su red debería coincidir con la de PB o copiarse»: acción «copiar red de PB a cimentación» que crea tramos en la hoja de cimentación con los mismos nodos. **Riesgo [S]:** cada plano (hoja) tiene su propia escala y sistema de coordenadas (`plano.escala_m_por_unidad`, `plano_enlace` en 0091); copiar exige que las hojas estén alineadas o una transformación guardada en `plano_enlace`. Verificar `plano_enlace` antes de diseñar la copia.
- Reglas verticales: desplante y altura salen del nivel de cimentación (cota de desplante) hasta el piso de PB (cota del nivel de arriba); `cota_desplante_m` explícita sigue mandando (como hoy «manda sobre la del punto de nivel»).
- Retira (contract): relación obligatoria con zona para cimentación **solo** cuando el nivel sustituya a la zona; las ocho tablas `*_zona` por ahora **se quedan** colgadas de `losa_zona`.

### 6.3 Datos existentes
Sin cambios de datos: cimientos y zapatas conservan `zona_id`, `trazo_id` y cotas. Se enlaza la zona de cimentación a su nivel y se asignan las hojas. Las líneas sin nodo siguen siendo válidas (red legado).

### 6.4 Dependencias
Niveles (MODELO §1) y nodos (MODELO §2) antes; después. Con el grupo de movimiento de tierras/rellenos (`relleno_de_zona`, excavación de la zanja ya incluida en la zapata) y de Espacios (`cimiento_zona.espacio_id`).

### 6.5 Riesgos
Doble conteo cimiento/zapata en la misma línea (el trigger ya lo impide); nodos compartidos entre PB y cimentación mal alineados desplazarían longitudes; el volumen de excavación/relleno es sensible a la holgura de zanja. E2E `zz-cimentacion`, `zz-zapata-corrida` cambian solo de captura de nivel, no de números.

---

## 7. Preguntas al usuario que bloquean fases

1. **[?1]** ¿Dónde entra la altura del nivel en la cadena? Propuesta: `trazo > zona > nivel > plantilla > 3.00`. ¿O la plantilla manda sobre el nivel?
2. **[?2]** Cimentación «bajo el cero» y azotea: ¿qué número de nivel llevan (hoy 1..99, PB=1) y cambian los conceptos por contexto (`nivel_min/max`) de muros existentes? ¿O se resuelven por `tipo` y no por número?
3. **[?3]** En un nodo (esquina/T/cruce), ¿los muros se miden a ejes sin recorte (como dice §7) o se conserva el recorte de medio grosor de la «unión a tope» actual? Esto decide si los números de muros cambian.
4. **[?4]** Puerta/ventana como concepto por pieza: ¿ya existen los conceptos de carpintería/cancelería en el catálogo, y el concepto sale del tipo/versión del vano o se elige por vano?
5. **[?5]** ¿Un castillo debe seguir restando metros lineales (como hoy por `llega_al_piso`) o solo m² de hueco?
6. **[?6]** Cadenas: ¿se permite todavía un override por obra (`enlace_ranura`) o el concepto vive solo en el elemento-cadena?
7. **[?7]** Concepto de la cadena de desplante CD-1: BAP-01100 (hoy bajo PRETIL) u otro/ninguno (va en cimentación).
8. **[?8]** Los muros ya medidos como polilínea: ¿se parten en tramos (acción explícita por obra) o quedan como legado hasta que se redibujen?

---

## 8. Fases propuestas (cada una = un PR)

Tamaño: S ≤ 1 día, M ≈ 2-3 días, L ≥ 4 días. «Mig» = lleva migración (0157+). Todas las que tocan SQL de cantidad exigen golden/regresión numérica.

### Eje Niveles
- **A1 · Nivel de obra (solo datos)** · S/M · Mig. `nivel_de_obra` + `plano.nivel_de_obra_id` + RLS + API CRUD + cliente regenerado + test RLS (`database/tests/test_rls_nivel_de_obra.sql`). Sin cambio de comportamiento. Paralelo con C1, E1.
- **A2 · UI de niveles** · M · sin Mig. Pestañas de nivel con engrane de cotas; Planos asigna hoja→nivel; backfill asistido (propuesta desde `losa_zona.nivel`/`uso_de_losa`). E2E nuevo `zz-niveles`. Después de A1.
- **A3 · El trazo hereda el nivel de su hoja** · M · sin Mig. `muro_nivel_id` → `plano.nivel` → inferido; la altura del nivel entra en la cadena (según [?1]) solo si está capturada. Ajusta `zz-altura-del-plano`, `zz-conceptos-por-contexto`. Después de A2; bloquea con [?1], [?2].
- **A4 · La zona cuelga del nivel** · M · Mig (`losa_zona.nivel_de_obra_id`). Defectos de la zona desde el nivel; el texto `nivel` pasa a etiqueta. `zz-zonas-de-losa`. Después de A3.
- **A5 · Contract de nivel** · S · Mig menor. Retirar selector de nivel del muro y el texto libre; conservar columnas. Solo con la consulta de control en verde. Última.

### Eje Muros
- **B0 · Extraer del `Cuantificador.tsx`** (estado de herramienta de vano/uniones/muro a hooks/componentes) · M · sin Mig. Refactor sin cambio visible; reduce conflictos. Puede ir ya, en paralelo con A1.
- **B1 · Nodos en solo lectura** · M · Mig (`muro_nodo`, `trazo.nodo_ini/fin`). Crear/derivar nodos desde extremos a tolerancia, mostrar la red, sin recortar ni cambiar números. Después de A1 (nivel opcional).
- **B2 · «Trazar muro» con muro activo** · L · sin Mig (usa B1). Herramienta que traza tramos compartiendo nodos y estampa la plantilla activa; nueva E2E; adapta fixtures de `zi/zy/zo/zr` a «muro = línea con grosor». Después de B1.
- **B3 · Mover nodo / editar tramo** · M. Mueve nodo, recalcula enlaces/tomas; panel del tramo. Después de B2.
- **B4 · Uniones derivadas del nodo** · M · quizá Mig (flag por obra). Sustituye `trazo_union` por regla de nodo; requiere [?3]. Después de B3.
- **B5 · Dividir polilínea legado en tramos** · L. Migra vanos/uniones/enlaces por `posicion_m`. Opcional, solo con [?8]. Después de B3.
- **B6 · Recintos y línea divisoria** · L · Mig (`espacio.geometria`, marca de divisoria). `ST_Polygonize`; coordinar con el grupo de Espacios. Después de B2 y A1.

### Eje Vanos
- **C1 · Vano solo sobre tramo de muro** · S/M · sin Mig. Endurecer `admite_vano` (altas nuevas), legado intacto; adapta E2E `zi/zy/zo` y `test_vanos_endtoend`. Después de B2 (o antes si «muro = línea con grosor»).
- **C2 · Concepto por pieza** · M · Mig (`vano.concepto_id` o `vano_concepto`). Toma por pieza y su partida; requiere [?4]. Paralelo con C1.

### Eje Castillos y cadenas
- **D0 · Corregir el aviso «no se restan»** · S · sin Mig. Una línea + prueba. Ya.
- **D1 · Cadena con concepto en la cadena** · M · Mig menor (migrar `enlace_ranura` de cadena, según [?6]). Retira `RANURAS_DE_CADENA` y el grupo `cadena` del Paramétrico; actualiza `zz-drivers-conectados`, `zz-parametrico-de-muro`, `test_semilla_de_confinado`. Paralelo con A1/B0.
- **D2 · Tabla `castillo` y materialización sin cambiar números** · L · Mig. Backfill de `vano castillo` y de estimados con el conteo actual; `muro_castillos_m2` calculado de filas; **golden con la mampostería neta idéntica**. Después de D0; independiente de nodos.
- **D3 · Reglas por nodo (esquina/cruce) y jambas opcionales** · M · sin Mig o flag. Cambia números a propósito; detrás de un indicador por plantilla. Después de D2, B1, C1.
- **D4 · Contract de castillos** · S. Retirar `vano.tipo='castillo'`, `elemento_uid`, `sembrados_por_tipo`, modo `estimado`. Última del eje.

### Eje Cimentación
- **E1 · Zona de cimentación → nivel de cimentación** · S/M · sin Mig si ya existe A4. Liga la zona al nivel; cota de desplante/pisoPB desde el nivel. Después de A4.
- **E2 · Cimentación sobre la red de nodos + copiar red de PB** · L. Después de B1 y verificar `plano_enlace`.

### Orden recomendado y paralelismo
`D0 → (A1 ∥ B0 ∥ D1) → A2 → (A3, B1) → (A4, B2 ∥ D2) → (B3, C1, C2, E1) → (B4, D3, B6, E2) → (B5, A5, D4)`.
Las únicas fases que cambian números a propósito: **A3 (altura del nivel), B4 (recorte por nodo), D3 (conteo de castillos por reglas), D1 (si el usuario cambia el concepto de una cadena)**; el resto debe ser neutro y probarse con la misma cifra antes/después.
