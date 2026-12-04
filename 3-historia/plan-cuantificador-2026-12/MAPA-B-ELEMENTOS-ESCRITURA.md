```
órgano:     mapa de impacto B: elementos, artefactos, zonas, escritura de cantidades y conceptos nuevos
capa:       III — Historia
pregunta:   ¿qué hay en el código y qué hay que cambiar para el grupo de cuantificación y escritura del modelo D-659?
tiempo:     se analizó así
corte:      2026-12-04
verificado: lectura de solo lectura de CONTROL-AVANCE contra origin/main b69d2cb3 (PR 226) por un agente; marca lo verificado y lo supuesto
```

# MAPA B — Qué se cuantifica y cómo se escribe (elementos, zonas, puerta de escritura, conceptos nuevos)

Base leída: `origin/main` de `/home/user/control-avance` (b69d2cb, migraciones hasta 0156) contra `3-historia/MODELO-DEL-CUANTIFICADOR.md` (D-659).
Convención: **[V]** = verificado en código/SQL citado; **[S]** = supuesto o inferencia mía; **[P]** = propuesta mía.
Rutas relativas a `backend/src/obractrl/` salvo que diga otra cosa.

---------------------------------------------------------------------------------------------------

## 0. Hallazgos que cambian el plan (leer primero)

1. **Hay dos "catálogos" de elementos que no se hablan** [V]. Los de la **biblioteca en código** (`domain/cuantificacion/biblioteca_de_elementos.py` → `BIBLIOTECA` une `estructura_de_catalogo`, `elementos_lineales`, `muro_tabique`, `muro_sillar`, `baston`, `matriz_de_losa`, `relleno`, `escalera`, `muro_de_concreto`, `zapata_corrida`, instalaciones) y los de la **base** (`elemento_parametrico` 0104, con `elemento_concepto` 0112/0128, solo tipos `castillo|lineal|zapata|losa`, `domain/.../elementos_parametricos.py:TIPOS_DE_ELEMENTO`). La semilla `semilla_de_confinado.py` es el único puente (copia K-1…K-8 y cadenas a la base). Las **instalaciones, escalera, relleno, muro de concreto, zapata corrida, cimiento, tabique, sillar y bastón NO viven en `elemento_parametrico`**: viven en código + una tabla `*_zona` por familia.
2. **La escritura de cantidad tiene en realidad DOS sumideros y una sola regla de precedencia** [V] (detalle en §3): (S1) `enlace_cuantificacion` → `_recalcular_nodo` (`application/casos_uso/cuantificar.py:438`) → `actividad.cantidad_medida` o `actividad_matriz` (origen `trazos`); (S2) `SincronizarTomas.de_la_obra` (`application/casos_uso/tomas_de_elemento.py`) → `RepositorioMatricesSQL.aplicar_tomas` (`adapters/repos/cuantificacion_sql.py:1820`) → `actividad_matriz` (origen `elemento`). S2 se **recalcula completo** cada vez (idempotente) y cede ante S1. Eso es lo más cercano a "una sola puerta" que ya existe y es el punto de apoyo del refactor.
3. **El concepto de un elemento se resuelve en 3 capas, y la 2.ª contradice §2 del modelo** [V]: (1) `elemento_concepto` por contexto (nivel, ubicación, escalón de alto) → (2) **`enlace_ranura` de la obra** (`elemento:{clave}:{acero|colado|completo}`, 0134) que *manda sobre* el del elemento (`domain/.../colocacion_de_plantilla.py:conceptos_de_instancia`, líneas 380-395) → (3) un concepto `propuesto` (sin `concepto_id`) no cuenta. "El elemento ES su concepto" exige decidir si la capa 2 se retira o queda como excepción (pregunta P1).
4. **Autorizar una propuesta NO crea el concepto en el catálogo** [V] (`application/casos_uso/propuestas_de_estructura.py:autorizar` solo hace `decidir(... estado='autorizada', version=n)`; `domain/cuantificacion/espacios.py:resolver_matriz_por_espacio` sigue sin contar mientras `concepto_por_clave(clave)` no exista). Por eso las 64 claves EJ están "autorizadas" o "pendientes" pero ninguna cuenta: falta el paso *cargar al catálogo con clave definitiva*, y el código tiene las claves EJ **literales** (p. ej. `EJ-850` en `muro_de_concreto.py`). Renumerar sin alias rompe la resolución.
5. **No existe bandeja de autorización en la UI** para `propuesta_de_estructura` [V]: el endpoint `GET /propuestas-de-estructura/pendientes` (`adapters/api/v1/elementos_de_estructura.py:425`) existe y hay hook generado, pero ningún componente fuera de `api/generado` lo consume (grep en `frontend/src`). Se autoriza solo desde la tarjeta de cada elemento (`elementos/PropuestaDeConceptoNuevo.tsx`). Para "completar los 64" falta esa bandeja.
6. **Las tablas `*_zona` tienen `zona_id NOT NULL ... on delete cascade` hacia `losa_zona`** [V] (0144, 0145, 0146, 0151, 0152, 0153, 0155, 0156; matriz 0142 `losa_elemento.zona_id`). Borrar una zona **borra** sus escaleras, rellenos, cimientos, muros, zapatas e instalaciones. Y `losa_zona` cuelga de `plano_id` (no de obra ni de nivel) y su "nivel" es texto libre (`losa_zona.nivel`, 0137).
7. **Bastón, tabique, sillar y muro de contención son solo calculadoras** [V]: no hay tabla de instancias (grep de migraciones: solo 0085/0118 mencionan "bastón" en comentarios), no están en las fuentes de `SincronizarTomas`. Tabique/sillar escriben solo a través de la plantilla de muro (mampostería, `domain/.../mamposteria_del_muro.py`).

---------------------------------------------------------------------------------------------------

## 1. Jerarquía concepto → elemento → artefacto → trazo simple: inventario y clasificación

### 1.1 Estado actual (qué es hoy cada cosa)

- **Concepto**: `concepto` (catálogo). Los *propuestos* viven solo como filas de `propuesta_de_estructura` (0131) y/o `elemento_concepto.estado='propuesto'` con `clave_propuesta` (0128). [V]
- **Elemento** (hoy): una entrada de biblioteca/`elemento_parametrico` con 1..N conceptos. Para el conteo uso la regla "un escalón por altura/contexto del mismo concepto cuenta como UN concepto" (K-1 tiene 4 claves de acero pero una sola ranura `acero`); si se cuenta distinto, cambia la tabla (pregunta P2).
- **Artefacto** (hoy): solo hay uno construido, **la plantilla de muro** (`muro_plantilla` 0133/0136; `domain/.../muro_plantilla.py`, `colocacion_de_plantilla.py`, `mamposteria_del_muro.py`, `semilla_de_confinado.py`): ensamble de castillos + cadenas + mampostería con concepto por material/nivel. [V]
- **Trazo simple**: `trazo` + `enlace_cuantificacion` a actividad/nodo/matriz (0085). [V]

### 1.2 Inventario de elementos construidos (verificado en dominio)

| # | Elemento (clave) | Dónde vive | Conceptos que toma | Clasificación contra el modelo |
|---|---|---|---|---|
| 1 | Castillos K-1…K-8 (`estructura_de_catalogo._ELEMENTOS`, p. ej. K-1: acero por pza con escalones EST-10013/10012/10010/10011 + colado EST-02110 por m) | código + base (semilla) | **2** (acero, colado) | Elemento válido |
| 2 | Castillos/cadenas aparentes (BAP-03010/03020/03030…) y cadenas CE/CD/CEA/CDA | código + base | **1** ("completo" por m) | Elemento válido. **Choque:** en cadenas del muro el concepto sale de la ranura/semilla (`RANURAS_DE_CADENA`, EST-02310, EST-02320, BAP-01100 "propuesto por confirmar"), no de la cadena (PR 223) |
| 3 | Columnas forjadas (`_forjada`) | código | **2** (acero con un escalón, colado por pza) | Elemento válido |
| 4 | Trabes, contratrabes, nervaduras (36, `elementos_lineales_catalogo`) | código (+ `losa_elemento` en zona) | **2**: acero AUX-xxxxx por ml (catálogo) + colado/cimbra EJ-701…771 por ml (propuesto; solo si `pago='propio'`, si no lo paga la losa) | Elemento válido; el 2.º es condicional (`colado_por_ml.py`) |
| 5 | Zapata aislada Z-1 (EST-03020), columna C-1 | código/base | **1** | Elemento válido |
| 6 | Bastón BA-1 (`baston.py`) | código, **sin instancia ni toma** | **1** (escalón de catálogo por tramo recto; si rebasa, concepto nuevo propuesto) | Elemento válido, pero sin camino de escritura |
| 7 | Muros de tabique (EST-02010/011, 02020, AUX-04010, 02005/02030/02040/02050, petatillo ACA-02090) | código, vía plantilla de muro | **1** cada uno (EST-02010 → 02011 desde nivel 3) | Elemento válido |
| 8 | Sillar amarillo BAP-01010 / cantera rosa EJ-840 | código, vía plantilla | **1** | Elemento válido |
| 9 | Muro de contención MCT-01010 | código, solo calculadora | **1** (MCT-01011) | Elemento válido sin escritura |
| 10 | Cimiento/muro de cimentación CIM-01010 (`cimiento_zona`, 0146) | `*_zona` | **1** (MCT-01011, el mismo del 9) | Elemento válido. Mismo concepto que otro elemento: ojo con doble conteo |
| 11 | Losa maciza/nervada/cimentación (EJ-800/801/802, `matriz_de_losa.py`, `losa_zona.tipo_de_losa`, 0142) | `losa_zona` + `losa_elemento` | **1** por m² pero el concepto *dice* "concreto, cimbra y parrilla de acero" | **Caso especial**: 1 concepto que encierra un ensamble; la zona (losa + trabes con pago en_la_losa/propio) ya se comporta como artefacto. P3 |
| 12 | Relleno REL-AZOTEA (ALB-03014), REL-COMPACTADO (EJ-810), dinámico de azotea (EJ-830) (`relleno_zona`, 0144/0147) | `*_zona` | **1** cada uno | Elemento válido; su cálculo **depende de la losa** (espesores de subzona, polígonos) |
| 13 | Escalera ESC-FORJADA + descansos/abanico (`escalera_zona`, 0145/0148) | `*_zona` | **2**: EST-01510 por pza-escalón + EJ-820 descanso m² | Elemento válido (2). Tiene lógica vertical (arranque→llegada) que el MODELO §10 llama "excepción que cruza niveles" |
| 14 | Muro de concreto MUR-CONCRETO (`muro_concreto_zona`, 0151) | `*_zona` | **2**: EJ-850 (m³) + EJ-851 (acero+cimbra m²) | Elemento válido (2) |
| 15 | Zapata corrida ZAP-CORRIDA (`zapata_corrida_zona`, 0152) | `*_zona` | **1** (EJ-860 por m) que incluye excavación, cimbra, acero, concreto y relleno de zanja | **Caso especial**: 1 concepto "todo incluido"; encaja el modelo solo como elemento de concepto único; si se quisiera por partes sería artefacto. P3 |
| 16 | Salida hidráulica SAL-HID / sanitaria SAL-SAN (`calcular_salida`, hidrosanitaria 0153) | `*_zona` | **hasta 3**: salida IHD-01xxx/ISN-01xxx, ranura IHD-02xxx/ISN-02xxx, mueble MSA-01xxx | **En realidad artefacto** (3 elementos) |
| 17 | Salida de gas SAL-GAS (0155) | `*_zona` | **hasta 3**: salida IGAS-01xxx, ranura IGAS-02xxx, equipo EQU-xxxxx | **En realidad artefacto** |
| 18 | Salida eléctrica SAL-ELE (0156) | `*_zona` | **hasta 4**: salida con ducto IEC-01xxx, ranura IEC-02xxx, cableado IEC-10xxx, mecanismo IEC-11xxx/20xxx | **En realidad artefacto** |
| 19 | Recorridos REC-HID(EJ-870…872), REC-SAN(873…876), REC-GAS(880), REC-DUC(890…894), REC-CAB(895…898) | `*_zona` + tablas `*_conexion` | **1** cada uno | Elemento válido, **pero su cantidad es el exceso sobre lo que traen las salidas conectadas** (dependencia entre elementos, máx. 1 recorrido por salida) |
| 20 | Muro confinado / con cadena / tabique (plantilla) | `muro_plantilla` | castillos + cadenas + mampostería | **Ya es artefacto** (el único) |
| — | Vanos, domos | `vano` (0103/0126) | pieza aparte | No son elemento (D-659 §12), sin cambio aquí |

Resumen: **de ~20 familias, 3 familias de salida (16-18) pasan a artefacto; 2 casos especiales (11 y 15); el resto son elementos válidos; un artefacto ya existe (20).** [V] sobre conteo de conceptos (docstrings y `calcular_salida` de cada módulo).

### 1.3 Cambio necesario

Backend (dominio):
- **B-dom-1 [P]** Módulo declarativo `domain/cuantificacion/modelo_de_elementos.py`: para cada clave, `clase ∈ {elemento, artefacto, especial}`, lista de *elementos hijo* (para artefactos) y `n_conceptos` derivado. Con un test que falla si un elemento declara >2 conceptos distintos sin ser artefacto (guarda el modelo hacia adelante).
- **B-dom-2 [P]** Artefactos de instalación: nuevos `ARTEFACTOS_DE_INSTALACION` en cada módulo `instalacion_*`: `salida_electrica = [salida, ranura, cableado, mecanismo]`, `salida_hidraulica = [salida, ranura, mueble]`, etc. Cada hijo es un **elemento de 1 concepto** (clave nueva `SAL-ELE.salida`, `.ranura`… o reusa la parte `parte` que ya devuelve `_concepto_de_parte`: `salida|ranura|cableado|mecanismo|mueble` — [V], `calcular_salida` ya separa las partes y hasta guarda `con_ranura/con_cableado/con_mecanismo/con_mueble`). **No hay que reescribir cálculo**: solo darle identidad de elemento a cada parte.
- **B-dom-3 [P]** Cadena: leer el concepto de `elemento_concepto` de la cadena, no de `RANURAS_DE_CADENA`/drivers (corrige PR 223). Retirar `semilla_de_confinado.ranura_de_cadena` como fuente de verdad.
- **B-dom-4 [P]** Decidir la capa 2 (`enlace_ranura`): retirarla para elementos o dejarla como "excepción de la obra" visible (P1).

Base de datos: ninguno obligatorio para clasificar. Para persistir el artefacto de forma explícita [S, opcional/segunda ola]: `artefacto_colocado(id, org_id, obra_id, tipo, nivel_id, espacio_id, trazo_id, parametros jsonb)` + los hijos derivados por cálculo (no se guardan, se recalculan, igual que hoy). Mientras tanto la fila `instalacion_*_zona` con sus flags es la instancia del artefacto.

API: `GET /biblioteca-de-elementos` gana `clase` y `hijos` (aditivo). Rutas de instalaciones sin cambio (`/zonas-de-losa/{id}/instalaciones-*`, ver §2).

UI: las tarjetas `TarjetaInstalacion{Electrica,Hidrosanitaria,DeGas}.tsx` pasan a mostrar "Artefacto: salida eléctrica = 4 elementos" con cada parte y su concepto; `BibliotecaDeElementos.tsx`/`PantallaDeArtefacto.tsx` agrupan salidas bajo Artefacto (pestaña Artefacto, MODELO §14).

### 1.4 Datos existentes
- Nada se guarda por concepto; lo guardado son flags y parámetros en `instalacion_*_zona` → **sin migración de datos**, solo reinterpretación [V]. Las cantidades en `actividad_matriz` (origen `elemento`) son derivadas: se rehacen con `SincronizarTomas.de_la_obra`.
- Para el artefacto de muro: ya persistido en `muro_plantilla.elementos jsonb`; sin cambio.

### 1.5 Riesgos
- Un cambio de identidad de clave (`SAL-ELE` → partes) rompería los `check` de `elemento_clave` (p. ej. `ck_instalacion_electrica_clave in ('SAL-ELE','REC-DUC','REC-CAB')`) → **no tocar las claves persistidas**; las claves de parte son solo de presentación en esta fase.
- Cadena: cambiar la fuente del concepto cambia **qué partida recibe la cantidad** en obras ya sincronizadas → números que cambian para el usuario (mover de EST-02310 a lo que diga la cadena). Mitigar con reporte "antes/después" antes de activar.

---------------------------------------------------------------------------------------------------

## 2. Contenedor «zona de losa»: desacoplar

### 2.1 Estado actual [V]
- `losa_zona` (0137): `plano_id`, `nombre`, `nivel text` libre, `cota_piso_m`, `altura_libre_m`, `espesor_m`; 0142 añade `tipo_de_losa`, `uso_de_losa`. Polígonos de losa = `trazo.losa_zona_id`.
- Hijas con `zona_id uuid not null references losa_zona(id) on delete cascade`: `losa_elemento` (0142), `relleno_zona` (0144) + `relleno_bajada` (0147), `escalera_zona` (0145) + `escalera_descanso`/`escalera_abanico` (0148), `cimiento_zona` (0146), `muro_concreto_zona` (0151), `zapata_corrida_zona` (0152), `instalacion_hidrosanitaria_zona` + `_conexion` (0153), `instalacion_gas_zona` + `_conexion` (0155), `instalacion_electrica_zona` + `_conexion` (0156). Todas con `espacio_id` **nullable** (0143) y casi todas con `trazo_id`.
- Casos de uso: `*_de_zona.py` (`cimiento_de_zona`, `escalera_de_zona`, `relleno_de_zona`, `muro_de_concreto_de_zona`, `zapata_corrida_de_zona`, `instalacion_*_de_zona`, `matriz_de_losa`) con `calculo(zona_id)`; puertos `application/puertos/*_de_zona.py`; repos `adapters/repos/*_de_zona_sql.py`. Cada uno lee de la zona solo: `cota_piso_m` (cimiento, zapata, muro concreto, instalaciones, escalera), `altura_libre_m`/`espesor_m` (escalera, relleno compensa espesores), `nivel` (texto, para rótulo) [V, grep de `zona["…"]`].
- Las fuentes de escritura iteran **por zona**: `TomasDeCimientos/TomasDeInstalaciones/TomasDeLosas…`: `for zona in await self._zonas.zonas_de_la_obra(obra_id)` → `calculo(zona_id)` → `por_espacio`. [V]
- API: 9 conjuntos de rutas `/zonas-de-losa/{zona_id}/{escaleras|rellenos|cimientos|muros-de-concreto|zapatas-corridas|instalaciones-*|matriz|elementos}` + `/calculo` + `proponer-conceptos`. UI: `ZonasDeLosa.tsx:208-216` monta 9 paneles (`MatrizDeLaZona`, `RellenosDeLaZona`, `CimientosDeLaZona`, `ZapatasCorridasDeLaZona`, `InstalacionesHidrosanitarias/Electricas/DeGas DeLaZona`, `MurosDeConcretoDeLaZona`, `EscalerasDeLaZona`) dentro de la pestaña Trazos.
- "Nivel" hoy: `nivel` (catálogo de organización: clave/descripcion/orden, sin cotas; 0005) — [V] no tiene cota de piso ni entrepiso; ese dato lo traerá el grupo de niveles.

### 2.2 Cambio necesario
Qué de lo que hoy cuelga de la zona es **realmente** de la zona (losa) y qué no:
| Elemento | ¿Necesita la zona? | Qué lee realmente |
|---|---|---|
| Losa (matriz) | **Sí**: es la zona (espesor, altura libre = desnivel dentro del nivel) | quedará como subdivisión del nivel (MODELO §10) |
| Relleno | Sí en parte (compensa espesores de las losas) | polígonos/espesores de losa de **su nivel** |
| Escalera | Arranque/llegada = zonas (cotas) | cotas del nivel de abajo y del piso de arriba (MODELO §10 "se traza en el de abajo") |
| Cimiento, zapata corrida, muro de concreto | No: nivel **cimentación** | `cota_piso_m` ← cota del nivel |
| Instalaciones (salida/recorrido) | No | cota (subida) ← nivel; **espacio** |

Cambios [P]:
- **Base (expand)**: en cada `*_zona` (excepto la matriz): `add column nivel_id uuid references nivel(id)` (nullable), `alter column zona_id drop not null`, cambiar `on delete cascade` → `on delete set null` (o `restrict`), y crear índices por `(obra/plano, nivel_id)`. `espacio_id` ya existe. Una vista/función `contexto_vertical(nivel_id, zona_id?)` devuelve `cota_piso/altura_libre/espesor` (viene de la zona si la hay; si no, del nivel — requiere que el grupo de niveles agregue cotas).
- **Backfill**: `nivel_id` ← `espacio.nivel_id` si el elemento tiene espacio; si no, ← `losa_zona.nivel` (texto) casado con `nivel.descripcion/clave`; lo que no case → **reporte de no resueltos** para confirmar a mano, nunca adivinar (coherente con `nivel_para_conceptos`, `application/casos_uso/conceptos_de_lo_colocado.py`, que evita adivinar).
- **Backend**: sustituir `calculo(zona_id)` por `calculo(obra_id, nivel_id | espacio_id)`, dejando `calculo_de_zona(zona_id)` como envoltura. Las fuentes `Tomas*` iteran **elementos de la obra** (no zonas); así un elemento sin zona deja de ser invisible.
- **API**: rutas nuevas por obra/nivel/espacio (p. ej. `/obras/{id}/escaleras`, `/espacios/{id}/instalaciones-electricas`, `?nivel_id=`); las `/zonas-de-losa/{zona_id}/…` quedan como alias de compatibilidad (mismo caso de uso) hasta el contract. OpenAPI/generado cambia: `frontend/src/api/generado/*` se regenera.
- **UI**: sacar los 8 paneles de `ZonasDeLosa.tsx` (queda solo losa + puntos de nivel); cada elemento se coloca desde Construir (grupo C de herramientas) y se edita en el **panel del objeto**; Trazos pasa a navegador (MODELO §14). Los componentes `*DeLaZona.tsx` se reusan casi enteros como paneles del objeto.

### 2.3 Datos existentes
Convivir: durante la transición `zona_id` y `nivel_id` coexisten; el cálculo usa `nivel_id` y cae a `zona_id` si es nulo (dual-read). No se borra nada; el contract final (quitar NOT NULL ya quitado, retirar alias) va después.

### 2.4 Dependencias
- **Antes**: el grupo de niveles (nivel con cotas, hoja→nivel, MODELO §10) o al menos `nivel_id` reutilizable; sin eso el desacople queda con nivel "informativo". **Con** el grupo de espacios (espacio como unidad, `espacio.nivel_id` hoy informativo [V, 0143]).
- Independiente de la unificación de la puerta de escritura, pero **conviene hacer antes la puerta (MODELO §3)**: reduce a una sola fuente el número de sitios que hay que tocar.

### 2.5 Riesgos
- **Cascade**: hoy borrar zona borra elementos; con `set null` un elemento queda huérfano sin `cota_piso`; definir regla (heredar del nivel). [V]
- Relleno y escalera **sí** dependen de datos de la losa: no es un corte limpio, es "dependen de la losa del *nivel*", no "cuelgan de la zona".
- E2E que cambian: `zz-zonas-de-losa`, `zz-matriz-de-losa`, `zz-relleno`, `zz-relleno-dinamico`, `zz-escalera`, `zz-escalera-descansos-abanico`, `zz-muro-concreto`, `zz-zapata-corrida`, `zz-hidrosanitaria`, `zz-instalacion-gas`, `zz-instalacion-electrica`, más los de `zz-espacios*` (por la ruta y el panel). Pruebas de API/integración: `tests/integracion/test_{cimiento,escalera,relleno,relleno_dinamico,zapata_corrida,muro_de_concreto,instalacion_*,matriz_de_losa,zonas_de_losa}_endtoend.py`, `tests/api/test_{escaleras,rellenos,losas}.py`, y `database/tests/test_rls_*_zona.sql` (todas las políticas RLS de `*_zona` solo escriben `control_obra`; hay que replicarlas para las columnas nuevas).
- Números: no deben cambiar (mismo cálculo); sí cambia **qué cuenta** si un elemento sin espacio hoy no escribe (R9 §3) y el modelo quiere que cuente.

---------------------------------------------------------------------------------------------------

## 3. Una sola puerta de escritura

### 3.1 Caminos actuales por los que algo escribe cantidad en una partida/actividad [V]

**Sumidero S1 — `enlace_cuantificacion` (suma medida × factor por enlace vigente)**
1. Trazo con enlace directo: `RegistrarTrazoConEnlaces` (`cuantificar.py:666`), `ReemplazarEnlace` (`:913`), `ConversionDelEnlace.aplicar` (`:2510`), `TransformarTrazos` (`:2450`), `EliminarTrazo`, `TraerTrazoAOtraVersion` (`:1034`, enlaces del trazo viejo dejan de ser vigentes), `AgregarHuecoATrazo/GestionarVanos` (vanos restan).
2. Mediciones (0088): `GestionarMediciones.crear_asignacion` crea un enlace por trazo con `asignacion_id`; `aplicar_asignaciones_a_trazo` (`cuantificar.py:602`); `ux_medicion_asignacion` y la guarda de `mediciones.py:381` impiden asignar dos veces la misma medida al mismo concepto en una rama. Con peso: `rehacer_factores_por_peso`.
3. Propuestas aceptadas (0092): `propuestas.py:200` crea el enlace al aceptar; un trigger impide que una propuesta cuente antes.
4. Cambio de unidad: `adapters/repos/cambio_de_unidad_sql.py:256` inserta enlaces.
5. Plantilla de muro: crea el enlace de mampostería en medida Eje (`plantillas_de_muro.py`, `mamposteria_del_muro.py`); `AplicarZonaAlMuro` reemplaza el enlace con la conversión por tramos.
6. Matriz interna (0085): enlace con `matriz_concepto_id` → `actividad_matriz` origen `trazos`; `MatrizQueCuenta` (0118) decide cuál matriz da la cantidad de la actividad.
*(Los `plano_enlace` 0091 son navegación y nunca producen cantidad [V].)*

**Sumidero S2 — `SincronizarTomas` → `aplicar_tomas` → `actividad_matriz` origen `elemento`**
7. Elementos de la base colocados en el plano (`trazo.elemento_parametrico_id`, 0105) vía `totales_de_trazos` + `filas_de_toma`.
8. Castillos colocados desde plantilla (`vano.elemento_uid`, 0135): `_tomas_de_castillos_colocados`.
9. Cadenas y castillos *estimados* de la plantilla sin colocarse: `_tomas_de_plantillas`.
10. Nueve fuentes por zona (misma interfaz `tomas_de_la_obra(obra_id) → [(partida, concepto, cantidad, unidad)]`): `TomasDeLosas`, `TomasDeRellenos`, `TomasDeEscaleras`, `TomasDeCimientos` (reusada para muros de concreto y zapatas corridas), `TomasDeInstalaciones` ×3 (`_sincronizador_de_tomas`, `adapters/api/casos_uso.py:1026-1049`).
11. Dimensión de ruteo: espacios `por_partida` (0143: `espacio_nodo`, `trazo.espacio_id`, `espacio_comparte_id`, `espacio_reparto_pct`); `enrutadas` (F3: muro con plantilla a la partida de su nivel y etapa).
Disparadores de S2 (todos llaman `de_la_obra`): 9 casos de uso de zona, `plantillas_de_muro`, `espacios`, `espacios_prototipo`, `elementos_parametricos`, `cuantificar` (vanos, reemplazo de enlace, eliminación) y `POST /obras/{id}/tomas/sincronizar`.

### 3.2 Reglas anti doble conteo que ya existen [V]
- **R1 Lo medido manda** (D-584 regla 2): una matriz con enlaces vigentes (`con_trazos`) no recibe toma de elemento; el concepto propio de la actividad con enlaces directos tampoco (`aplicar_tomas`, `cuantificacion_sql.py` ~1860-1900).
- **R2 Partida de espacio exclusiva**: lo que cae en una partida de espacio se escribe solo en esa actividad y lo general no le llega (`de_espacio`).
- **R3 Enrutadas (F3)**: un muro con plantilla escribe solo en la actividad de su nodo (nivel+etapa); si no hay actividad, pasa a general.
- **R4 Muro compartido**: reparto que suma exactamente 1 (`repartir`, `reparto_de_muro`).
- **R5 Castillos**: los sembrados descuentan de los estimados (`sembrados_por_tipo`); los estimados restan de la mampostería (`trazo.muro_castillos_m2`, 0154, `_actualizar_descuentos`).
- **R6 Un trazo, un elemento de zona**: índices únicos y chequeos de app ("Esa línea ya mide otro cimiento/escalera/muro/zapata/instalación").
- **R7 Recorrido = exceso** sobre el tubo/ducto/cable de las salidas conectadas; una salida a un solo recorrido.
- **R8 Relleno**: uno por elemento y polígono (`ux_relleno_zona_cobertura`); polígono de losa no puede ser descanso; el hueco de la escalera resta del área de la losa.
- **R9 No cuenta** si: sin espacio, concepto propuesto/no existe en catálogo, sin partida en el árbol, sin escala (`resolver_matriz_por_espacio`, `domain/cuantificacion/espacios.py:146`).
- **R10** Medición: misma medida→mismo concepto una vez por rama (`ux_medicion_asignacion`).
- **R11** Empalme de versión: enlaces del trazo viejo no vigentes.
- **R12** Una parte la toma un solo concepto por contexto (`conceptos_de_elemento.validar_alta`).
- **R13** Trabe: `pago` `en_la_losa` o `propio`, excluyentes.
- **R14** Propuestas de trazo no suman hasta aceptarse (trigger).

### 3.3 Huecos (riesgo de doble conteo) detectados
- **H1 [V]** En `SincronizarTomas.tomas_completas` (`tomas_de_elemento.py`, bucle `for fuente in (...)`): si el concepto resuelto cae en una **partida general** (no de espacio) la toma se suma a `suma` general y `aplicar_tomas` la escribe en **cada** actividad del proyecto con ese concepto. El comentario del propio código lo reconoce ("sigue la regla general"). Con el mismo concepto en dos niveles, se duplica.
- **H2 [V]** Dos elementos distintos pagan el mismo concepto (cimiento CIM-01010 y muro de contención MCT-01010 → MCT-01011): se suman en `suma[cid]` sin identificar origen; no hay doble conteo si son trazos distintos, pero el modelo no impide que el **mismo muro** se trace como ambos.
- **H3 [S]** Un trazo puede tener a la vez enlace directo (S1) y ser elemento (`elemento_parametrico_id`, S2): la regla R1 es por matriz/actividad, no por trazo. No encontré guarda por trazo; **probar con un caso**.
- **H4 [V]** `zonas_de_la_obra` + `calculo` se recalcula completo en cada `de_la_obra` (N zonas × 9 fuentes): es idempotente pero costoso; relevante al unificar.

### 3.4 Cambio necesario [P] — unificar sin romper

Principio: **no reescribir el motor de suma** (`_recalcular_nodo` y `cantidad_medida` son el contrato con presupuesto/avance); unificar **la entrada**.
1. **Tipo único `Aporte`** (dominio): `(origen_tipo: trazo_simple|elemento|artefacto|medicion, origen_id, concepto_id, matriz_concepto_id|None, partida_id|actividad_id, cantidad, unidad, espacio_id, nivel_id)`. Cada fuente deja de devolver tuplas ad hoc y devuelve `Aporte`.
2. **Una sola función de escritura** `EscribirAportes.reemplazar(obra_id, fuente, aportes)` (aplicación) que (a) aplica R1-R3, R9 en un único lugar, (b) escribe en S1/S2, (c) devuelve actividades a recalcular. `SincronizarTomas.de_la_obra` pasa a ser el orquestador que junta aportes de todas las fuentes y llama a esa función (hoy ya hace casi eso: `tomas_completas` + `aplicar_tomas`).
3. **Tabla derivada de aportes** `aporte_de_cantidad` (expand, sombra) [S, opcional en una segunda ola]: cada recalculo la llena; sirve de auditoría ("¿de dónde salen estos 12 m³?") y como base de la pestaña Presupuesto/diferencias (MODELO §4). Se compara contra `actividad_matriz` actual en pruebas antes de cambiar la lectura.
4. **Mismo contrato para trazos simples**: dejar S1 como está pero que `RegistrarTrazoConEnlaces/Mediciones` emitan `Aporte(origen_tipo='trazo_simple')`; el unificador solo *registra* (sombra) al principio.
5. Resolver H1: un `Aporte` general (sin partida de espacio) exige o `nodo` explícito (enrutada) o se rechaza con aviso; deja de "irse a todas las actividades".

### 3.5 Datos existentes
Sin migración de datos en las fases 1-2: las tablas actuales no cambian; los aportes se derivan. `actividad_matriz` ya es derivada ("se recalcula, no se captura", 0085) [V]. La tabla sombra, si se crea, nace vacía y se llena en el primer `de_la_obra`.

### 3.6 Riesgos
- **Alto**: un refactor del orquestador puede mover cantidades. Mitigación: modo "doble escritura/comparación" con una prueba que corre `de_la_obra` por el camino viejo y el nuevo y exige igualdad exacta (Decimal) sobre los E2E existentes antes de cambiar.
- E2E que ejercitan S2: `zs-toma-de-elementos`, `zj-colocar-elemento`, `zz-colocar-plantilla`, `zz-artefacto-de-muros`, `zz-muros-y-cadena`, `zz-muro-confinado`, `zm-matriz-que-cuenta`, `s-hojas-matriz`, `x-mediciones`, `y-elementos-con-peso`, `zr-uniones-de-muro`, `zz-espacios`, `zz-espacios-prototipo` y todos los `zz-*` de zona. No deberían cambiar de expectativa (refactor puro).
- Los números **solo cambian** donde hoy hay doble conteo oculto (H1/H3); avisar al usuario con un reporte comparativo.

---------------------------------------------------------------------------------------------------

## 4. Flujo único de conceptos nuevos (MODELO §9)

### 4.1 Estado actual: siete formas de "proponer/crear un concepto" [V]
| # | Mecanismo | Dónde | Quién | Efecto |
|---|---|---|---|---|
| a | `propuesta_de_estructura` (0131, clases `version_de_concepto`, `concepto_nuevo`) | `application/casos_uso/propuestas_de_estructura.py`, `_de_losa.py`, `_de_tabique.py`, `_de_sillar.py`, `_de_baston.py`; endpoints `/biblioteca-de-elementos/{familia}/{clave}/propuestas/{concepto, concepto-nuevo, concepto-por-altura, colado-por-ml, correcciones, actualizar-apu, escalones-nuevos}` (≈25 rutas, una familia por archivo en `adapters/api/v1/`), y `/zonas-de-losa/{id}/*/proponer-conceptos` | Costos/Control proponen; solo Control autoriza (`autorizacion_de_elementos.validar_que_autoriza`) | solo marca estado; **no crea concepto** |
| b | `elemento_concepto.estado='propuesto'` + `clave_propuesta` (0128) | `conceptos_de_elemento.py` | Costos propone, Control autoriza (`/elementos-parametricos/{id}/conceptos-por-contexto/{fila}/autorizar`) | concepto nuevo *dentro* del elemento de base |
| c | `elemento_version`/`revision_de_elemento` (0130) | `autorizacion_de_elementos.py`, `GET /autorizaciones-pendientes` | Costos/Control | versionado del elemento, no del concepto |
| d | `propuesta_de_driver` (0141) | `adapters/api/v1/parametrico.py:185-211` | Costos/Control | drivers, otro tema |
| e | `POST /obras/{obra_id}/conceptos-nuevos` (`conceptos_en_obra.py:CrearConceptoEnObra`) | partes.py:635 | Control/Costos | **sí crea** el concepto real + actividad adicional; bloqueado si la parte ya está asignada |
| f | Correcciones de catálogo (`correcciones_de_catalogo.py`, `/propuestas/correcciones`) | | | versión de receta |
| g | Cambio de unidad (`cambio_de_unidad.py`) | | | propuesta de unidad |
Claves EJ: **64** filas en `3-historia/sesion-2026-12/CLAVES-PROVISIONALES-EJ.csv` (65 líneas con cabecera) [V]: 36 trabes (EJ-701…771 impares), 1 castillo K-8 (780), 3 losas (800-802), relleno/escalera/azotea/cantera (810, 820, 830, 840), 2 muro concreto (850-851), 1 zapata (860), 7 hidrosanitarias (870-876), 1 gas (880), 9 eléctricas (890-898). Dos claves se repiten con otra familia en el mockup (EJ-761, EJ-771) y una (EJ-830) "no verificada contra catálogo real".
La clave EJ está **literal en el dominio** (`muro_de_concreto.py`, `zapata_corrida.py`, `matriz_de_losa.CONCEPTOS_DE_LOSA`, `relleno`, `escalera`, instalaciones `CONCEPTOS_NUEVOS`, `colado_por_ml.CLAVES_PROVISIONALES`).
UI: cada tarjeta repite el mismo bloque (`elementos/PropuestaDeConceptoNuevo.tsx` usada por 9 tarjetas); **no hay bandeja** (MODELO §0.5).

### 4.2 Cambio necesario (primero: completar los existentes) [P]
1. **Bandeja única de autorización** (UI): una pantalla que liste `GET /propuestas-de-estructura/pendientes` + `/autorizaciones-pendientes` agrupadas por familia, con acciones autorizar/rechazar/exportar CSV. No requiere migración. Es el vehículo para que Control de obra "complete" las 64 claves (la columna "Decisión de Control de obra (autorizar/renombrar/rechazar)" del CSV ya lo plantea).
2. **Paso "dar de alta en el catálogo"** (backend + migración chica): al autorizar una propuesta `concepto_nuevo`, crear (o enlazar) el `concepto` con `clave_definitiva` y guardar el alias EJ→definitiva (`propuesta_de_estructura.clave_definitiva`, expand). Cambia la resolución: `concepto_por_clave` debe resolver `EJ-850` por alias mientras el código lo siga citando; después se migran las constantes del dominio a la clave definitiva (contract). Hasta entonces, `resolver_matriz_por_espacio` sigue sin contar lo propuesto (no cambia números sin querer).
3. **Un solo endpoint de propuesta de concepto nuevo** por elemento (`POST /conceptos-nuevos/propuestas {elemento_clave, concepto_clave}`) que despacha al módulo de dominio correcto; los ≈25 endpoints por familia quedan como alias y se retiran después. Sin cambio de tabla.
4. **Unificar con e)**: `POST /obras/{id}/conceptos-nuevos` (crea de verdad) y a) (propone) deben ser dos pasos del mismo flujo (proponer → autorizar → catálogo), con la misma bandeja de Control de obra (MODELO §9). Cómo se crean los nuevos "se platica después" (usuario) → **solo dejar el enchufe**, sin decidirlo.
5. Anomalías del catálogo (las que el código evita, p. ej. IHD-02050, ISN-02050, ISN-02061, pares duplicados ISN-02002/02004, IGAS-02131/02132, IEC-02020, IEC-01070): hoy están solo anotadas como `ANOMALIAS`/docstring; entrar al mismo flujo `version_de_concepto` (a, f).

### 4.3 Datos existentes
`propuesta_de_estructura` ya guarda quién propuso/autorizó y versión: **conservar**; agregar alias sin tocar filas. `elemento_concepto.clave_propuesta` (b) se vuelve alias del mismo mecanismo. Nada se pierde.

### 4.4 Dependencias y riesgos
- Depende de que **Costos asigne claves definitivas** (decisión humana) y de que el árbol del presupuesto tenga la partida (si no, `falta_partida` y sigue sin contar).
- Riesgo: al dar de alta conceptos, **aparecen cantidades** donde hoy "no cuenta" (muros de concreto, zapatas, recorridos, losas, rellenos, escaleras con descanso): números del presupuesto cambian para el usuario. Activar por obra con vista previa de diferencias (MODELO §4 del modelo: resumen de diferencias).
- Doble conteo: EJ-860 (zapata "todo incluido") vs. EJ-850/851 + MCT-01011 si el mismo trazo se modela de dos maneras.
- E2E: `zd-propuestas-por-revisar` NO prueba esto (es de propuestas de trazo, 0092) [V]; los que tocan propuestas de concepto: `zz-autorizacion-de-elementos`, `zz-matriz-de-losa`, `zz-relleno`, `zz-escalera`, `zz-muro-concreto`, `zz-zapata-corrida`, `zz-hidrosanitaria`, `zz-instalacion-gas`, `zz-instalacion-electrica`, `zz-muros-de-tabique`, `zz-muro-de-sillar`, `zz-bastones*`. Pruebas unitarias frontend: `src/pruebas/{elementos-estructurales,tarjeta-de-baston,instalaciones-electricas}.test.tsx`.

---------------------------------------------------------------------------------------------------

## 5. Dependencias entre los cambios de este grupo y con otros

Orden: **B1 (clasificación) y B2 (aportes) primero y en paralelo** → B3 (bandeja) en paralelo → B4 (alias/catálogo) después de B3 → B5 (artefactos de instalación) tras B2 → B6/B7/B8 (zonas) tras B2 y tras tener `nivel` con cotas del grupo de niveles.
Con otros grupos [S]: **Niveles/hoja→nivel** (bloquea B6: `nivel_id` con cotas), **Espacios/red de muros** (comparte `espacio_id`, `espacio_nodo`; reparto de muros compartidos), **Herramientas/UI Construir y pestaña Trazos** (B7 es su consumidor: mover paneles), **Paramétrico** (la capa `enlace_ranura`/drivers, B-dom-3/4 y P1), **Aceptación por parte/versiones** (usará los aportes de B2 para el "resumen de diferencias").

---------------------------------------------------------------------------------------------------

## 6. Propuesta de fases (cada una = un PR revisable)

| Fase | Objetivo | Alcance | Migración | Pruebas clave | Tamaño | Paralelo con |
|---|---|---|---|---|---|---|
| **B1** | Clasificación declarativa del modelo | `modelo_de_elementos.py`; campo `clase`/`hijos` en `GET /biblioteca-de-elementos`; test-guardia (>2 conceptos ⇒ artefacto) | No | `tests/domain` nuevo; `test_biblioteca_de_elementos` | S | B2, B3 |
| **B2** | Una puerta de escritura (solo refactor) | tipo `Aporte`; las 12 fuentes devuelven `Aporte`; `EscribirAportes` único; modo comparación viejo/nuevo; fix H1 detrás de bandera | No | golden: mismas cantidades en `zs-toma-de-elementos`, `zz-*` de zona, `zz-muro-confinado`; `tests/integracion/test_*_endtoend` | M-L | B1, B3 |
| **B3** | Bandeja única de propuestas | pantalla que consume `/propuestas-de-estructura/pendientes` y `/autorizaciones-pendientes`; exportar CSV; autorizar/rechazar en lote | No | E2E nuevo; `zz-autorizacion-de-elementos` | M | B1, B2 |
| **B4** | Alta al catálogo con clave definitiva | `propuesta_de_estructura.clave_definitiva` + alias en `concepto_por_clave`; caso de uso "dar de alta"; vista previa de diferencias | Sí (columna nullable) | `test_propuestas_endtoend`, E2E de familias con EJ, que lo propuesto sin alta siga sin contar | M | tras B3 |
| **B5a** | Cadena con su propio concepto | quitar `RANURAS_DE_CADENA` como fuente; `elemento_concepto` manda; reporte antes/después | No (o dato) | `zz-muro-confinado`, `zz-artefacto-de-muros`, `test_primer_artefacto_muro_endtoend` | M | tras B2 |
| **B5b** | Instalaciones como artefacto (gas S, hidro M, eléctrica M) | `ARTEFACTOS_DE_INSTALACION`, partes como elementos de 1 concepto; tarjetas muestran partes; cálculo sin cambio | No (opcional `artefacto_colocado` después) | `test_instalacion_*` (dominio), `*_endtoend`, E2E `zz-hidrosanitaria/-gas/-electrica` | M c/u | B5a, B6 (si no tocan la misma tarjeta) |
| **B6** | Expand de zonas: `nivel_id` + `zona_id` nullable + sin cascade | 9 tablas; backfill con reporte de no resueltos; dual-read en los 9 `*_de_zona`; fuentes `Tomas*` iteran por elemento | Sí (varias, reversibles) | `database/tests/test_rls_*_zona.sql`; integración de cada familia; E2E `zz-*` de zona sin cambio visible | L | tras B2 y niveles |
| **B7** | Sacar los paneles de la zona | rutas por obra/nivel/espacio; `ZonasDeLosa.tsx` queda solo con losa; paneles pasan a Construir/panel del objeto | No | E2E `zz-*` reescritos (ruta/ubicación), regenerar OpenAPI y `api/generado` | L | con el grupo de herramientas |
| **B8** | Contract | retirar alias `/zonas-de-losa/{id}/…`, `zona_id` de las hijas (o dejar opcional), constantes EJ → claves definitivas | Sí (contract) | suite completa | M | al final |

Orden sugerido en PRs: B1 → B2 → (B3 ∥ B5a) → B4 → B5b → B6 → B7 → B8.

---------------------------------------------------------------------------------------------------

## 7. Preguntas para el usuario (solo las que bloquean)

- **P1 (bloquea B5a y la regla de §2).** El Paramétrico hoy puede **cambiar el concepto de un elemento por obra** (`enlace_ranura`, manda sobre `elemento_concepto`). Con "el elemento ES su concepto", ¿se retira ese cambio, o se queda como excepción visible de la obra?
- **P2 (bloquea B1).** Para decidir "1 o 2 conceptos": ¿un concepto con **escalones por altura o por nivel** (K-1 con 4 claves de acero; EST-02010→02011) cuenta como **uno**? Y la trabe, cuyo 2.º concepto (colado/cimbra por ml) solo aplica si se paga "propio", ¿es elemento de 2?
- **P3 (bloquea la clasificación final).** Dos conceptos "todo incluido": la **losa** (EJ-800: concreto+cimbra+parrilla) y la **zapata corrida** (EJ-860: excavación+cimbra+acero+concreto+relleno). ¿Se quedan como elementos de 1 concepto, o se parten en elementos y la zapata/losa pasa a artefacto?
- **P4 (bloquea B4).** Claves EJ: ¿quién asigna la clave definitiva (Costos) y se permite renumerar, o se conservan las EJ? Además, EJ-761/771 repetidas con otra familia en el mockup y EJ-830 sin verificar: ¿se resuelven antes de dar de alta?
- **P5 (bloquea B6/B7).** Un elemento **sin espacio** hoy no escribe cantidad (R9). En el modelo, ¿debe contar igual (a nivel, o como trazo simple), o seguimos exigiendo espacio para instalaciones/escaleras/rellenos?
- **P6 (puede bloquear B5b).** Los **recorridos** (ducto, cable, tubería) ¿son elementos independientes o parte de un artefacto de instalación? Hoy su cantidad es el *exceso sobre las salidas conectadas* (dependencia entre ellos).

---------------------------------------------------------------------------------------------------

## 8. Referencias rápidas (archivos clave)

- Orquestación de escritura: `application/casos_uso/tomas_de_elemento.py` (`SincronizarTomas`, `tomas_completas`, `de_la_obra`), `adapters/repos/cuantificacion_sql.py:1820` (`aplicar_tomas`), `application/casos_uso/cuantificar.py:438` (`_recalcular_nodo`), `:602` (`aplicar_asignaciones_a_trazo`), cableado en `adapters/api/casos_uso.py:1026`.
- Fuentes por zona: `application/casos_uso/tomas_de_{losas,rellenos,escaleras,cimientos}.py`, `TomasDeInstalaciones` en `instalacion_hidrosanitaria_de_zona.py:362`.
- Concepto por contexto/ranura: `domain/cuantificacion/conceptos_de_elemento.py`, `colocacion_de_plantilla.py:337`, `application/casos_uso/conceptos_de_lo_colocado.py`, `semilla_de_confinado.py`.
- Resolución a partida: `domain/cuantificacion/espacios.py:146` (`resolver_matriz_por_espacio`).
- Propuestas: `application/casos_uso/propuestas_de_{estructura,losa,tabique,sillar,baston}.py`, `adapters/api/v1/elementos_de_estructura.py:387-447`, `autorizacion_de_elementos.py`, `conceptos_en_obra.py`; UI `elementos/PropuestaDeConceptoNuevo.tsx`.
- Zonas: migraciones 0137, 0142-0148, 0151-0156; UI `frontend/src/cuantificador/ZonasDeLosa.tsx:208-216` y los 9 `*DeLaZona.tsx`.
