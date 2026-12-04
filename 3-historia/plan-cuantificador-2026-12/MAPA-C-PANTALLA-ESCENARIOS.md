```
órgano:     mapa de impacto C: pestañas, herramientas, escenario 5, versiones y aceptación por parte
capa:       III — Historia
pregunta:   ¿qué hay en el código y qué hay que cambiar para el grupo de pantalla y flujo del modelo D-659?
tiempo:     se analizó así
corte:      2026-12-04
verificado: lectura de solo lectura de CONTROL-AVANCE contra origin/main b69d2cb3 (PR 226) por un agente; marca lo verificado y lo supuesto
```

# Mapa C — Pantalla y flujo (pestañas, barra, escenario 5, versiones de prototipo, aceptación por parte)

Base: `origin/main` de /home/user/control-avance, HEAD b69d2cb3 (PR 226); el checkout local coincide con origin/main (sin diff). Modelo: MODELO-DEL-CUANTIFICADOR.md §3, MODELO §4, MODELO §5, MODELO §13, MODELO §14, MODELO §15.
Marcas: [V] verificado en código; [S] supuesto o lectura mía.

---------------------------------------------------------------------------------------------------
## 0. Hallazgos que cambian el plan (leer primero)

1. **Cuantificador.tsx es un archivo de 4 416 líneas** y concentra las 9 pestañas, el estado de herramientas y los paneles [V]. Cualquier fase de pestañas o barra pasa por él: conviene una fase 0 de «extraer» sin cambio de conducta para que las demás fases sean pequeñas.
2. **No existen «pestañas de nivel» ni «engrane de cotas».** Hoy el plano no tiene nivel (`plano`: id, obra_id, nombre, archivo_url, version, capas; 0057) y las cotas viven en la zona de losa (`losa_zona.cota_piso_m`, `altura_libre_m`, texto `nivel`; 0137) [V]. MODELO §14 «cotas del nivel con engrane» depende de otro grupo (niveles, MODELO §10): sin `nivel.cota_piso/altura_entrepiso/espesor_losa` y `plano.nivel_id` no hay qué mostrar. La pestaña Planos solo puede dar acceso a las cotas cuando eso exista.
3. **Las barras no son «movibles» hoy.** `BarraDeTrazo` es un `div.barra-iconos` con `position:absolute; left:10px; top:10px` (obractrl-design.css ~2647) [V]. `BarraDeFunciones` va en la cabecera. No hay arrastre ni memoria de posición. Mover paletas = componente nuevo.
4. **«Comprobar» hoy NO cambia el presupuesto; «medir» sí lo sustituye, pero solo en obras de árbol propio y sin aceptación.** `ActividadesSQL.fijar_cantidad_medida` (adapters/repos/actividades_sql.py ~118) devuelve `None` si `prototipo.de_una_obra` es falso (solo se compara; el estado de cuantificación dice «Informa, no corrige», api/v1/cuantificacion.py ~1094) y, si es verdadero y la parte no está `asignada`, **escribe `cant_base` en el acto** (guarda `cant_estimada`, pone `modo_cantidad='medida'`) y **devuelve la parte a `cuantificando`** si estaba por validar/autorizada/enviada/programada (con `programa_por_revisar`). No hay aceptación ni resumen de diferencias [V].
5. **El envío por partes es una transición de estado sin números.** `CambiarEstadoDePartes` (application/casos_uso/gestionar_partes.py ~510) solo mueve `parte_estado` y escribe `parte_transicion` (nota); no calcula ni guarda diferencias [V]. Su pantalla está **fuera** del Cuantificador (`/partes`, frontend/src/partes/Partes.tsx); el Cuantificador no tiene botón «Enviar a presupuesto» ni usa esas APIs [V: grep de `partes` en frontend/src/cuantificador solo da `AltaDeConcepto` y `partesDe` de geometría].
6. **No existe «versión de prototipo».** Existen tres cosas parecidas pero distintas (detalle en §4): `presupuesto.version` por prototipo (mezcla cantidad y precio), `espacio_prototipo.version` (solo espacios) y la copia de `cant_base` en la actividad de cada obra [V].
7. **Escenario 5 no tiene dónde vivir:** todo el Cuantificador cuelga de una **obra** (planos, mediciones, trazos, partes, actividades). Un prototipo nuevo sin obra no puede medir; la salida natural es una obra de diseño (árbol propio, `de_una_obra`) que se «publica» como prototipo [S, apoyado en V de §3].

---------------------------------------------------------------------------------------------------
## 1. PESTAÑAS (MODELO §14)

### 1.1 Estado actual [V]
`Cuantificador.tsx`:
- Tipo `Pestana` (línea ~572): `presupuesto | planos | mediciones | trazos | elementos | trabajos | arbol | artefacto | parametrico`. Se recuerda por obra en `memoria.ts` (`pestanaPorObra`, `recordarPestana`), como texto libre.
- Cabeceras de pestaña: `panelDelArbol` (líneas ~2901-3005); «Trabajos» solo con `puedeVerTrabajos`, «Árbol» solo con `puedePonerPeso`. Cuerpo: cadena de ternarios (3008-3260).
- Pantallas grandes a la derecha (`pantallaPropia`, ~3490): Elementos → `PantallaDeElementos`; Artefacto → `PantallaDeArtefacto`; Paramétrico → `PantallaParametrica` (elementos/PantallaParametrica.tsx: `TablaDeDrivers`, `SemillaDeConfinado`, `EnlacesDeRanuras`). El panel lateral de Paramétrico es solo una frase.

Qué contiene cada pestaña hoy:

| Pestaña | Contenido real | MODELO §14 | Distancia |
|---|---|---|---|
| Presupuesto | `ArbolPresupuesto` (árbol con medido vs base), foco de concepto | + cantidades por parte, resumen de diferencias, enviar por parte | grande (MODELO §5 de este mapa) |
| Planos | `NavegadorDePlanos` (129 líneas: lista, elegir, subir) | + asignar hoja a nivel, cotas del nivel | depende de niveles |
| Mediciones | `PanelDeMediciones` (604 líneas; tabla `medicion` 0088: tipo area/lineal/conteo, `medicion_asignacion`) | medidas reutilizables; «no perder detalle» | ya cumple en lo esencial |
| Trazos | `TrazosDelPlano` (76 líneas) + `PanelDeElementos` + `PanelDeZonasDeLosa` (`ZonasDeLosa.tsx`, 964 líneas; dentro: `PanelDeEspacios`, `HerenciaDeEspacios`, `RellenosDeLaZona`, `CimientosDeLaZona`, `EscalerasDeLaZona`, matriz, muros de concreto, zapatas, instalaciones por zona) + `PanelDeFachadaPorBandas` + `PanelDeParametricos` (elementos paramétricos con «Colocar») + `VanosDelPlano` | navegador puro, selección en los dos sentidos | grande: es un cajón |
| Elementos | `PanelDeBiblioteca` + `PantallaDeElementos` | igual | pequeña |
| Trabajos | `PanelDeTrabajos` (destajos por concepto, cuadrillas; hooks `trabajos.ts`) | árbol del presupuesto visto desde la mano de obra | media |
| Árbol | `PanelDelArbol` (648 líneas: crea niveles/etapas/partidas, cambia unidad del concepto) + `AltaDeConcepto` | solo estructura del catálogo + niveles del árbol | media (hoy edita de más) |
| Artefacto | `PanelDePlantillas` + `PantallaDeArtefacto` (plantillas de muro) | ensambles: tipos de muro, salidas, reglas de castillos | media |
| Paramétrico | `PantallaParametrica` (drivers + enlaces de ranuras + semilla de confinado) | 3 papeles: drivers, tasas/ensambles aprendidos, crecimiento por espacios | grande en backend |

Lo que ya hay en Trazos como lista: `listaDeTrazos.ts` agrupa **solo por concepto** (con «Sin enlace»); `TrazosDelPlano` recibe `elegidoId` y `onElegir`: clic en lista → selecciona en el plano; la selección del plano se refleja como fila elegida [V]. Falta agrupar por **tipo** y por **espacio**, y confirmar que el desplazamiento de la lista sigue a la selección del dibujo [S: no lo verifiqué].

Espacios: la tabla `espacio` (0143) tiene `tipo` como **CHECK de 13 valores fijos** (recámara, baño, cocina, sala, comedor, estancia, cochera, pasillo, escalera, patio, azotea, bodega, otro), `area_m2` tecleada, **sin geometría ni vínculo a `medicion`**; ligan por `espacio_nodo` (ramas del árbol), asignación de trazos y herencia de prototipo (`espacio_prototipo`, 0149). Frontend: `EspaciosDeLaObra.tsx` (267 líneas), `espacios.ts` (`TIPOS_DE_ESPACIO`), `HerenciaDeEspacios.tsx` [V]. No hay catálogo de tipos con acabados/piso/plafón/altura libre.

Paramétrico: backend de «tasas» existe en ensambles (`gestionar_ensamble.py`, `publicar_tasa(tasa, dispersion)`, migraciones 0061/0062; pantalla en frontend/src/ensambles, **fuera** del Cuantificador) y `parametrico.py`/drivers (0134) [V]. «Crecimiento por espacios» no existe [V: grep sin resultados].

### 1.2 Cambio necesario
**UI (frontend, casi todo):**
1. Fase 0: sacar de `Cuantificador.tsx` el `panelDelArbol` y su ternario a un componente `PanelLateral` con una tabla `PESTANAS = [{clave, etiqueta, visible(rol), cuerpo}]`; sin cambiar ni un `id` ni `role`. Hoy los E2E dependen de `getByRole('tab', {name})` y de los ids `pestana-*`/`panel-*`.
2. Trazos → navegador: agregar agrupación por tipo y por espacio a `listaDeTrazos.ts` (puro, con prueba en src/pruebas/cuantificador-lista-de-trazos.test.ts); **mover** fuera de Trazos (en este orden, de menor a mayor riesgo): `VanosDelPlano` (pasa al panel del objeto), `PanelDeFachadaPorBandas`, `PanelDeParametricos` (elementos paramétricos: pasa a Elementos/Construir), `PanelDeEspacios`+`HerenciaDeEspacios` (a la pestaña Espacios), zonas de losa/relleno/escalera/cimientos/instalaciones (a Construir y al panel del objeto, **depende del grupo niveles**; mientras no existan niveles reales siguen colgadas de la zona).
3. Pestaña Espacios nueva: de entrada solo reubica `PanelDeEspacios` y `HerenciaDeEspacios` (sin tocar contratos). El catálogo de tipos con acabados es una fase posterior y toca BD.
4. Árbol: retirar de la pestaña `AltaDeConcepto` y el cambio de unidad **o** dejarlos tras un interruptor «Editar»; decidir con el usuario (pregunta P1).
5. Paramétrico: reorganizar `PantallaParametrica` en tres secciones. Sección 1 (drivers) ya existe. Sección 2 (tasas/ensambles aprendidos): reutiliza `ensambles` (lectura); sección 3 (crecimiento): nueva.
6. Trabajos: hoy es lista plana por concepto (`agruparTrabajos`); pasar a la vista del árbol del presupuesto es solo UI si usa `arbol` ya cargado [S].
7. `memoria.ts`: tratar `pestanaPorObra` desconocida como `presupuesto` (hoy se castea sin validar a `Pestana`; si se retira un valor guardado, la pantalla queda sin cuerpo definido pero cae en el `else` = Presupuesto, aun así conviene validar).

**Backend / BD / contrato:**
- Solo para: catálogo de tipos de espacio (tabla `tipo_de_espacio` por organización con acabado de muro por cara y altura de azulejo, piso, plafón, altura libre; `obra_tipo_de_espacio` para ajustes por obra; `espacio.tipo` pasa de CHECK a FK o a texto validado contra el catálogo) y para «espacio = medición especial» (`espacio.medicion_id` nullable → `medicion` tipo area). Ambas son aditivas.
- Tasas/crecimiento del Paramétrico: casos de uso nuevos que lean `espacio` + cantidades por partida de espacio (0143 ya escribe la cantidad en la partida de su espacio) — **depende del grupo Paramétrico/espacios**.
- Cotas del nivel: ver hallazgo 2; es del grupo niveles.

### 1.3 Datos existentes
- Las pestañas son estado de UI: no hay migración. `pestanaPorObra` en localStorage se tolera con validación.
- Espacios: `espacio.tipo` existente (13 valores) se **siembra** como el catálogo inicial (un registro por valor); así nada se pierde. Convivencia expand→contract: columna nueva `tipo_id` nullable, llenada por script desde `tipo`; `tipo` se retira en una fase final.
- `espacio.medicion_id` nullable: los espacios existentes siguen con `area_m2` tecleada.

### 1.4 Dependencias
- Fase de «Trazos navegador» no depende de nada salvo la extracción (fase 0).
- Mover zonas/escaleras/rellenos/instalaciones a Construir depende de **barra Construir** (MODELO §2) y de **niveles** (otro grupo).
- Pestaña Espacios con catálogo depende de **red de muros/espacios** (otro grupo) solo para «sale de los recintos»; el catálogo de tipos no depende de ellos.
- Cotas en Planos/engrane depende de **niveles**.

### 1.5 Riesgos
- **E2E:** `getByRole('tab', {name: /Trazos/})` aparece **63 veces** (+30 con `^Trazos`), `^Elementos` 41, `^Artefacto` 14, `^Paramétrico` 8, `Presupuesto` 7, `Árbol` ~10, `Mediciones` ~7, `Trabajos` 4; 56 archivos de e2e usan `role=tab` [V, grep]. Cualquier contenido que se mude de Trazos rompe específicamente: zz-zonas-de-losa, zz-matriz-de-losa, zz-relleno, zz-relleno-dinamico, zz-escalera, zz-escalera-descansos-abanico, zz-altura-del-plano, zz-fachada-por-bandas, zz-flujo-completo (usan `getByTestId('zonas-de-losa')` o el panel dentro de la pestaña Trazos; 16 specs aluden a `zonas-de-losa`), zz-espacios, zz-espacios-prototipo, zz-hidrosanitaria/electrica/gas, zz-muro-concreto, zz-zapata-corrida, x-pestanas-del-cuantificador. Mitigación: **mantener los `data-testid` y mover el componente**; solo cambiar en cada spec la línea que abre la pestaña (helper común en e2e/infraestructura.ts). Recomiendo crear ese helper primero (`abrirPestana(page, 'zonas')`) para que los cambios de ubicación toquen un solo archivo.
- **Pruebas de unidad** (src/pruebas): `espacios-del-trazo`, `herencia-de-espacios`, `escaleras-de-la-zona`, `cimientos-de-la-zona`, `rellenos-de-la-zona`, `matriz-de-la-zona`, `instalaciones-*`, `tarjeta-de-escalera`: prueban componentes sueltos, resisten si no se renombran.
- Cambiar el nombre accesible de una pestaña (p. ej. «Artefacto» → «Ensambles») rompe 14 aserciones; **no renombrar** sin pedirlo.
- Permisos: `Trabajos` (`puedeVerTrabajos`) y `Árbol` (`puedePonerPeso`) condicionan la visibilidad por rol; la tabla de pestañas debe conservarlo.
- Números: ninguno cambia; solo es ubicación.

---------------------------------------------------------------------------------------------------
## 2. BARRA DE HERRAMIENTAS (MODELO §13)

### 2.1 Estado actual [V]
- `BarraDeHerramientas.tsx` (437 líneas) exporta `BarraDeTrazo` (herramientas) y `BarraDeFunciones` (historial, escala, interruptores, vista, eliminar). Bloques `BLOQUES`: `vista` (seleccionar, mano, zoom), `area` (poligono, rectangulo, circulo, elipse, contorno, hueco), `lineal` (linea, polilinea, arco, rectangulo_l, circulo_l, elipse_l), `conteo` (punto, copiar, conteo_auto), `otros` (mover, vano, nota, enlace, borrar). `bloqueActivo` resalta el bloque del tipo del concepto elegido.
- Interruptores (`ClaveDeInterruptor`): medidas, cotas, soloElegidos, volumen, datos, empalme, escalaAuto, takeoff.
- `Cuantificador.tsx`: `barra('trazo' | 'funciones')` (~3286) y el tipo `Herramienta` está en `geometria.ts`; lista base `HERRAMIENTAS` (~249). **No hay herramientas de construcción como herramientas**: todo lo que es elemento nace de dibujar una línea/área/punto y luego «usar como».
- Los «Usar como…» y similares viven en: `ElementoDelTrazo.tsx` (marca el trazo con un elemento paramétrico, `usePonerElementoEnTrazo…`), `VanosDelTrazo.tsx`, `InstalacionesElectricas/Hidrosanitarias/DeGas DelTrazo.tsx` (salida = punto, recorrido = línea), y en `ZonasDeLosa.tsx` los bloques «Usar como descanso/recorrido de escalera», «muro de cimentación», «muro de concreto», «zapata corrida» (líneas ~666-921), más `ZonaDeLosaDelTrazo` y `EspacioDelTrazo`.
- «Colocar este elemento»: `colocarElemento` / `elementoPorColocar` (Cuantificador.tsx ~1010; `PanelDeParametricos` botón; Esc termina ~2080) y «colocar plantilla» (`ColocacionDeLaPlantilla.tsx`, muro con plantilla). `zonaPorColocar` hace lo mismo para losa/pendiente/bajada/punto de nivel.
- Opciones al dibujar: `OpcionesDeHerramienta` (grosor de muro, pendiente, alineación, forma de punto, `muroNuevo` clasificación tipo+acabado+plantilla+nivel+etapa), `OpcionesDeVano`, `OpcionesDeContorno`. Es la semilla del «tipo activo».
- Panel de detalle de la derecha (`detalle`, ~2600-2830): compone `ElementoDelTrazo`, `ZonaDeLosaDelTrazo`, `VanosDelTrazo`, `ConceptosDelTrazo…`: es la semilla del «panel del objeto seleccionado».
- E2E: **34 specs** usan `getByRole('button', {name: 'Seleccionar'|'Línea'|'Polígono'|'Rectángulo'|'Polilínea'|'Punto'…, exact:true})` (Seleccionar 33 veces, Línea 17, Polígono 10, Rectángulo 7, Polilínea 6) y 9 aluden a `toolbar`/«Herramientas de trazo» [V]. Los botones son iconos con `aria-label` = nombre.

### 2.2 Cambio necesario
**UI únicamente en la primera etapa** (sin backend):
1. **Paleta flotante movible** reutilizable (`PaletaFlotante`: arrastre por el asa, posición recordada en `useAjuste`/memoria, tope al lienzo, versión táctil). `BarraDeTrazo` pasa a ser la paleta **Medir** (izquierda) sin renombrar botones: se conserva `role="toolbar"` y los `aria-label`. Esto es refactor puro de presentación.
2. **Paleta Construir** (derecha), vacía al inicio y alimentada herramienta por herramienta. Cada herramienta nueva = envoltura de lo existente: (a) elige una geometría, (b) llama al mismo endpoint que hoy usa el «Usar como…» al soltar el trazo, (c) el «tipo activo» es el estado ya existente (`muroNuevo`, `opcionesVano`, `elementoPorColocar`, `zonaPorColocar`). **No se reescribe la lógica de dominio**: «Trabe» = herramienta línea + `elementoPorColocar` ya fijado.
3. Filtro por nivel de la hoja: **depende de `plano.nivel_id`** (grupo niveles). Mientras no exista, mostrar todas o filtrar por una clave provisional (`uso_de_losa` no sirve para eso); recomendación: la fase de filtro va después de niveles.
4. Panel del objeto seleccionado: unificar el `detalle` en una sola tarjeta por tipo de objeto y retirar los menús «Usar como…» **solo cuando** la herramienta Construir equivalente exista (expand → contract por herramienta).
5. Vano «solo sobre tramo de muro»: hoy la herramienta `vano` se habilita si hay una `LineString` elegida (`seleccionado?.geometry.type !== 'LineString'` → deshabilitada, ~3300) y el endpoint de vanos (`vanos.py`/`accionesDeVano.ts`) acepta cualquier línea o área [V]. Restringir a muros exige que «muro» sea un objeto identificable (`trazo.muro_*` ya marca muros: `muro_nivel_id`, `muro_etapa_id`, grosor/clasificación) [V] — se puede validar en el servidor con «el trazo tiene `muro_tipo` o plantilla». Cambio de contrato (422 en vano sobre no-muro) → **primero UI, luego servidor**.
6. Funciones aparte (mostrar medidas, cuadro de datos, empalmar, escala auto, takeoff): ya son `BarraDeFunciones`; se quedan.

**BD:** ninguna para paletas ni «tipo activo». Posible: preferencias de posición por usuario (hoy `useAjuste` guarda en el navegador; suficiente).

### 2.3 Datos existentes
Nada guardado cambia. Trazos hechos con «línea + Usar como» siguen siendo válidos: la herramienta Construir escribe el mismo registro (misma tabla/endpoint). Expand: ambas rutas conviven; contract: el menú «Usar como…» desaparece cuando todas sus herramientas existan **y** el panel del objeto permita **recategorizar** un trazo ya dibujado (si no, se pierde la capacidad de corregir trazos viejos: mantener «Cambiar a…» en el panel del objeto).

### 2.4 Dependencias
- Antes: extracción (MODELO §1 fase 0) para no crecer más `Cuantificador.tsx`.
- Con otros grupos: red de muros (herramienta «Trazar muro», castillos por reglas, nodos), niveles (filtro y alturas), espacios (divisoria, piso), instalaciones (salida con aparato activo) y cimentación (red). Cada herramienta Construir **nueva en el modelo** (trazar muro por nodos, castillo por reglas, divisoria, escalera por línea de recorrido) es del grupo dueño de ese elemento; este grupo entrega solo el **marco** y las envolturas de lo existente.

### 2.5 Riesgos
- **Los 34 specs con botones de herramientas**: si la paleta Medir conserva `aria-label`s, `aria-pressed` y `exact` nombres, **no se rompe ninguno**. Riesgo real: poner dos botones con el mismo nombre (p. ej. «Línea» en Medir y «Línea de recorrido» en Construir) hace que `getByRole(..., {name:'Línea'})` sin `exact` (2 usos) falle por ambigüedad; usar nombres distintos.
- Posición flotante sobre el lienzo y `pointer events`: en pantalla táctil (`t-ui-cuantificador`: «pantalla táctil y ancho de los paneles») el arrastre de la paleta puede chocar con el trazo; usar asa propia y `touch-action:none` solo en el asa.
- `zz-gate-escala` (único spec con «Usar como» textual: «Usar como descanso de una escalera», 3 aserciones) y zz-escalera*: cambian si se retira ese texto.
- Dos fuentes de verdad del «tipo activo» (`muroNuevo`, `opcionesVano`, `elementoPorColocar`, `zonaPorColocar`) hoy sueltas: unificarlas en un solo reductor antes de ligar paletas, o habrá estados inconsistentes (ya hay Esc distintos en ~2071 y ~2080).
- Números: ninguno cambia si Construir llama a los mismos endpoints.

---------------------------------------------------------------------------------------------------
## 3. ESCENARIOS (MODELO §3 y WORKFLOWS §8.9; migraciones 0074-0082)

### 3.1 Estado actual [V]
Los escenarios 1 a 4 ya están en código y con E2E:

| Escenario | Código | E2E |
|---|---|---|
| 1 Nuevo (catálogo base 1/2 plantas) | `CrearObraDesdeCatalogoBase` (application/casos_uso/crear_obra_desde_catalogo_base.py): crea `prototipo` con `de_una_obra=true`, `plantas`, y `clonar_estructura(origen, destino, sin_cantidades=True)`; endpoint `POST /obras/desde-catalogo-base`; UI `NuevaObra.tsx` | q-escenario-nuevo |
| 2 Ingeniería | `aplicar_carga.py` (`CaminoIngenieria` modificar/actualizar/sustituir, D-628; crea prototipo `de_una_obra`, ~5931) | o-escenario-ingenieria |
| 3 Prototipo modificado | `actividad.modificacion`, `cant_prototipo`, bitácora `actividad_modificacion` (0080); `gestionar_partes` `modificar`; `Modificaciones.tsx`; `POST /obras/{id}/modificaciones/nueva` | p-escenario-prototipo-modificado |
| 4 Desde cero | `CrearObraDesdeCero`, `generacion_ensamble_sql`, `actividad.modo_cantidad='estimada'`, `cant_estimada` (0082); `Rediseno.tsx`, `NuevaObra.tsx` | r-escenario-desde-cero |
| Estado por parte | `parte_estado`/`parte_transicion` (0075), reabrir (0078), candado (0079), valuación (0082) | n-estado-por-parte |

Tablas y columnas clave: `prototipo(plantas, de_una_obra)` 0074/0081; `obra(plantas, candado_asignar, prototipo_origen_id 0108, forma_de_arranque 0109)`; `actividad(parte_independiente 0074, modificacion, cant_prototipo 0080, modo_cantidad, cant_estimada 0082)`; enum `modo_cantidad` = capturada, cargada, **heredada**, medida, **estimada** (0055 y 0060); trigger de plantas heredadas; `app.congelar_lo_asignado` (0078).

«Heredada»: el enum ya existe y `clonar_estructura` ya escribe `modo_cantidad='heredada'` en los nodos clonados (prototipo_nodo_sql.py ~297) [V]; `ArbolDeObra.crear_propio`/`clonar` (arbol_de_obra_sql.py ~38) copia la cantidad **con el modo del nodo origen** (no lo marca heredada) [V].

Cómo se crea un árbol propio partiendo de un prototipo: `POST /obras/{id}/arbol/propio` → `ArbolDeObra.crear_propio` (clona nodos con cantidades y presupuesto vigente como versión 1 «confirmada», origen `clon`), `reiniciar`, `cambiar_prototipo`, versiones: `confirmar`, `activar` (api/v1/arbol_de_obra.py) [V]. Es lo más cercano al escenario 5.

### 3.2 Qué falta para el escenario 5
1. **Dónde se mide:** una obra de diseño (obra con árbol propio). Ya existe el camino «catálogo base» (sin cantidades) y «árbol propio» (con cantidades); falta el camino **«partir de un prototipo con cantidades heredadas»**: como `crear_propio` pero **marcando cada nodo clonado `modo_cantidad='heredada'`** y guardando en el nodo la cantidad heredada (hoy `prototipo_nodo` no guarda «cantidad heredada» aparte; la actividad tiene `cant_prototipo` pero eso es de modificación, 0080). Para «lo medido sustituye y se ve la diferencia» el dato ya es `actividad.cant_prototipo` (lo que decía el prototipo) vs `cant_base` (lo medido) [V: `fijar_cantidad_medida` ya guarda `cant_estimada` solo si era estimada; hay que decidir si para heredada se guarda en `cant_prototipo`]. Cambio concreto: en `fijar_cantidad_medida`, si `modo='heredada'`, `cant_prototipo = coalesce(cant_prototipo, cant_base)` antes de sustituir; así queda la diferencia visible y la bitácora.
2. **El original no cambia:** garantizado porque trabaja sobre la copia (`clonar`), no sobre el prototipo base [V]. Falta que el clon **no sea de un solo uso** al terminar: `prototipo.de_una_obra` impide ofrecerlo como base de otra obra (0081 comentario) [V]. Hace falta la acción **«publicar como prototipo»**: `de_una_obra=false`, nombre/clave propios, (nueva versión de uno existente → ver §4), y qué hacer con la obra de diseño (que ya cumplió: archivarla o conservarla como obra de origen).
3. **«Prototipo nuevo o versión nueva»**: ver §4; sin modelo de versión de prototipo la segunda opción no existe.
4. **Entrada en UI:** `NuevaObra.tsx` tiene dos arranques (`catalogo` | `cero`); agregar un tercero «Partir de un prototipo (para crear uno nuevo o una versión)» con selector de prototipo base y de destino (nuevo / versión). Backend: nuevo caso de uso `CrearPrototipoDesdeBase` que compone `Prototipo.crear` + `clonar` + `crear obra de diseño` + `forma_de_arranque='prototipo_nuevo'` (la CHECK de `obra.forma_de_arranque` hoy admite solo prototipo, catalogo_base, ingenieria, desde_cero: **ampliar el CHECK** — migración aditiva, reversible).
5. **Partes y presupuesto en el escenario 5:** las partes (etapa/concepto) siguen el mismo camino de `parte_estado` pero «autorizar» ya no significa presupuestar una casa sino fijar las cantidades del prototipo (D-571 aplica a obras). **No hay candado ni contratación (asignar)**; hay que definir qué estados aplican (pregunta P2).
6. `espacio_prototipo` (0149) ya propaga espacios del prototipo a las obras; el escenario 5 debería **copiar las plantillas de espacios** del prototipo base al nuevo (`espacio_prototipo` tiene `prototipo_id`, `version`).

### 3.3 Datos existentes
- Aditivo: nuevo valor en el CHECK de `forma_de_arranque`; columna opcional `prototipo.origen_prototipo_id` (de qué prototipo viene) y `prototipo.version_de` (ver §4). Las obras actuales no se tocan.
- Las obras con árbol propio existentes (`de_una_obra`) siguen igual; sus nodos clonados con modo no-heredada no se reescriben.

### 3.4 Dependencias
- Antes: nada de otros grupos para el camino básico (clon con heredadas + publicar). Sí necesita acordar con el grupo de **versiones/catálogo** el vocabulario de versión (MODELO §4) y con el de **espacios** la copia de plantillas.
- Es independiente de las fases de pestañas/barra.

### 3.5 Riesgos
- `crear_propio` y el catálogo base marcan modos distintos; mezclar «heredada» con «estimada» al sustituir rompe `valuacion_de_partes` (`domain/partes/valuacion.py` usa `modo_cantidad` y `cant_estimada` para el porcentaje mixto). Probar con r-escenario-desde-cero (el spec `…rediseña a paramétrico y queda mixta en porcentaje`).
- Los E2E de escenarios (o, p, q, r, n) usan datos sembrados y rutas; añadir un camino no los cambia si el CHECK solo se amplía.
- `app.congelar_lo_asignado` (trigger 0078) bloquea cantidad de partes asignadas: en el escenario 5 nada se asigna, pero **si se publica y las casas toman la versión**, las obras existentes no deben recibir cambios (MODELO §4).

---------------------------------------------------------------------------------------------------
## 4. VERSIONES DE PROTOTIPO POR CANTIDADES (MODELO §5)

### 4.1 Qué existe hoy [V]
| Cosa | Dónde | Qué versiona | Límite |
|---|---|---|---|
| `presupuesto.version` (0006), único `(org, prototipo, version)`, `vigente` único por prototipo, `origen` ('excel','clon'…), `estado` borrador/confirmada (0107), `nota` | `presupuestos_sql.crear_version`, `arbol_de_obra_sql` (confirmar, activar), `GET /obras/{id}/arbol` devuelve `versiones` | partidas con **cantidad Y precio juntos** (`partida_presupuesto.cantidad`, `precio_unitario`, `importe`) | no separa ejes: mezcla cantidades y precios |
| `espacio_prototipo.version` (0149) | sube con cada cambio de la plantilla; `espacio.version_origen` guarda con cuál quedó la casa; `herencia` = propio/hereda/desvinculado | solo espacios | no es versión del prototipo |
| `plano.version` (0057) | versión del archivo del plano | trazos | no relacionada |
| `plantilla de muro`: versión vigente (spec zz-version-vigente-de-plantilla) | `plantillas_de_muro.py` | una plantilla | no relacionada |
| Casas vs versión: la obra al nacer **copia** `cant_base`, `precio_unitario` a `actividad` (`generar_obra_desde_prototipo.py`, `actividad.prototipo_nodo_id`) y luego vive sola | repos `obras_sql`/`partes_sql` | — | **la obra no guarda qué versión del presupuesto la generó**: ni `obra.presupuesto_id` ni `actividad.presupuesto_version` existen [V: grep sin resultados] |
| `prototipo_nodo.cantidad`/`modo_cantidad` | el árbol del prototipo | cantidad de la rama (sin versión) | se **sustituye** al recargar: «recargar ya sustituye el árbol del prototipo por una versión nueva» (`aplicar_carga.py` ~3936) |
| Catálogo de precios | `cpu` publica versión (`publicar_version_cpu`, ESPECIFICACION-TECNICA §10.8 de CONTROL-AVANCE), `cuadrilla_version_id` (0032) | receta/precio | sí es un eje de precio versionado, aparte [V] |

Conclusión: el eje **precio** ya tiene versión propia (CPU/catálogo, ESPECIFICACION-TECNICA §10.8 de CONTROL-AVANCE); el eje **cantidad** del prototipo solo existe mezclado dentro de `presupuesto.version`. «Importe = cantidad (versión del prototipo) × precio (versión del catálogo)» y «cada presupuesto/obra guarda las dos referencias» **no existen**: las obras guardan copias, no referencias.

### 4.2 Cambio necesario
1. **BD (expand):**
   - `prototipo_version(id, org_id, prototipo_id, numero, vigente, nota, origen_version_id nullable, creada_por, creada_en)` con único `(prototipo_id, numero)` y un solo `vigente` por prototipo. Alternativa más barata y compatible: **reinterpretar `presupuesto`** como la versión (ya tiene `version`, `vigente`, `estado`, `nota`) y agregarle `eje` implícito = cantidad; pero hoy mezcla precio, así que recomiendo **tabla nueva** y que `presupuesto.version` quede como histórico y para precios.
   - `prototipo_version_nodo(prototipo_version_id, prototipo_nodo_id, cantidad, modo_cantidad)` — o más simple: columna `prototipo_nodo.version_id` si cada versión es una copia del árbol (el clon ya sabe copiar). Decisión de diseño pendiente (P3): copia completa por versión (simple, mucho dato) o solo deltas (compacto, más complejo).
   - `obra.prototipo_version_id` y `obra.catalogo_version_ref` (la referencia de precios: p. ej. la fecha/versión del catálogo con que se generó). Nullable al inicio.
2. **Backend:** `GenerarObraDesdePrototipo` toma la versión **vigente** y la guarda en `obra.prototipo_version_id`; `PublicarPrototipoDesdeObra` (de §3) crea la versión nueva cuando «al autorizarse una parte con cantidades distintas nace la versión nueva» (esto último, en el escenario 5, es el punto de nacimiento); `espacio_prototipo.version` se alinea (o se deriva) para que una versión de prototipo agrupe sus versiones de espacio.
3. **Contrato/API:** `GET /prototipos/{id}/versiones`, `POST /prototipos/{id}/versiones` (publicar desde obra de diseño), `GET /obras/{id}` incluye `prototipo_version`. Reutilizar rutas de `proyectos.py`/`arbol_de_obra.py`.
4. **UI:** selector de versión en la creación de obra y en la configuración del prototipo (hoy `/config/prototipos` es de programación base, `ProgramasBase.tsx`: no es el catálogo de prototipos; **no hay pantalla de versiones de prototipo**); indicador «Zafiro 1.1» en la obra.

### 4.3 Datos existentes (expand → contract)
- Backfill: para cada `prototipo` crear la versión 1 vigente a partir de su árbol actual; para cada `obra`, `prototipo_version_id` = esa versión 1 (todas las obras vigentes hoy se generaron del único estado que había). Las obras con árbol propio (`de_una_obra`) tendrían su versión 1 propia.
- Las obras no se reescriben: siguen con sus copias en `actividad` (por eso «cada casa sigue la versión con que se asignó» **ya es verdad en cantidades por construcción**; lo que falta es el **registro** de cuál, y que las obras nuevas tomen la vigente).
- `presupuesto.version` no se retira; se documenta como la versión de precio+cantidad histórica.

### 4.4 Dependencias
- Depende de §3 (publicar prototipo). Depende del grupo **catálogo/precios** para definir «versión del catálogo» como referencia estable (hoy son versiones por CPU, no una versión global de catálogo): si no hay una sola versión del catálogo, `catalogo_version_ref` es una fecha de corte.
- Con el grupo **espacios**: `espacio_prototipo.version` ya propaga a las casas que «heredan»; la regla «las casas siguen la versión con que se asignaron» choca con `herencia='hereda'` (la propagación actualiza las casas ya existentes cuando cambia la plantilla, 0149 `app.espacio_*`). Hay que decidir si una casa **asignada** deja de heredar (pasa a «fija en versión N»). Pregunta P4.

### 4.5 Riesgos
- Propagación de espacios: hoy un cambio al prototipo llega a **todas** las obras del prototipo (security definer) [V]; con versiones debe llegar solo a las obras **no asignadas** y que sigan la vigente. Cambiarlo sin cuidado altera a obras existentes (zz-espacios-prototipo, serial).
- Doble versión (precio y cantidad) puede confundir al usuario en pantalla: mostrar siempre las dos.
- Números: al introducir el backfill no cambian importes.

---------------------------------------------------------------------------------------------------
## 5. ACEPTACIÓN POR PARTE CON RESUMEN DE DIFERENCIAS (MODELO §4)

### 5.1 Estado actual [V]
- **Parte** = etapa o concepto independiente, derivada de las actividades (`domain/partes/parte.py`: `agrupar_en_partes`; claves `etapa:<id>`, `concepto:<id>`, `sin_etapa:-`). Estados (enum Postgres `estado_parte`, 0075): cuantificando → enviada_presupuesto → por_validar → autorizada → enviada_programa → programada → asignada. Permisos en `domain/partes/estado.py` (`PERMISOS`: enviar y autorizar = control_obra/costos; validar, programa y asignar = control_obra; programar también supervisor).
- Transiciones: `CambiarEstadoDePartes` (gestionar_partes.py), `POST /obras/{id}/partes/transicion`; bitácora solo-agregar `parte_transicion` con `nota`; candado de asignar (0079); notificaciones (`notificar_partes.py`); alertas de desfase; `ConsultarPartes` devuelve por parte: nombre, estado, `programa_por_revisar`, n_actividades, `importe`, `avance_pct`. UI: `frontend/src/partes/Partes.tsx` (botones por acción, selección de partes o «todas»), `Rediseno.tsx`, `Modificaciones.tsx`.
- **Qué pasa hoy al medir:** ver hallazgo 4 (en obra de árbol propio, `cant_base` se sustituye al instante por actividad y la parte se reabre; en obra de árbol compartido solo se compara y se propone una **desviación** si supera `UMBRAL_DESVIACION` — `cuantificar.py` ~537-560; nota: el modelo dice «sin umbral de tolerancia en el Cuantificador (decisión anterior del cerebro)» pero hoy **sí hay umbral en `desviacion_de`**, solo se usa para proponer desviaciones, no para cambiar el presupuesto).
- Datos con que se puede armar un resumen de diferencias **sin tablas nuevas**: por actividad `cant_base`, `precio_unitario`, `cant_prototipo` (0080), `cant_estimada` (0082), `modo_cantidad`; por nodo el estado de cuantificación `cantidad_medida` y `diferencia` (`GET /obras/{id}/cuantificacion`, `NodoCuantificadoRespuesta`); por parte la agrupación. `valuacion_de_partes.py` ya calcula importes por parte y porcentaje mixto (`domain/partes/valuacion.py`).
- No hay `control de cambio` para esto: `gestionar_control_cambio.py` (0079-ss) se usa para partes **asignadas**; el trigger `app.congelar_lo_asignado` ya impide tocar `cant_base`/`precio_unitario` de partes asignadas salvo con `app.cambio_autorizado=on` [V].

### 5.2 Qué falta
1. **Resumen de diferencias por parte (solo lectura):** caso de uso `ResumirDiferenciasDeParte(obra_id, clave)` que, para cada actividad de la parte, devuelve `cant_base`, `cantidad_medida`, `delta`, `delta_importe = delta × precio_unitario`, sube/baja, `modo_cantidad`, y totales (importe actual, importe tras aceptar, diferencia). Endpoint `GET /obras/{id}/partes/{clave}/diferencias`. Todo se puede calcular con datos existentes → **fase sin migración**.
2. **«Comprobar» cambia el presupuesto al aceptar:** hoy en obra de árbol compartido `fijar_cantidad_medida` no actúa. Cambio de conducta: separar **medir** de **aplicar**:
   - Medir sigue escribiendo enlaces/medidas (no toca `cant_base`).
   - **Aceptar la parte** (acción nueva, sobre `enviar_a_presupuesto`) aplica el lote de cambios `cant_base := cantidad_medida` de la parte, guardando el antes (`cant_prototipo` primera vez, bitácora). Necesita árbol propio de la obra para no tocar un prototipo compartido: la obra debe pasar a `de_una_obra` antes (ya existe `crear_propio`); o el servidor lo hace en la primera aceptación [S, decisión P5].
   - Escribir en lote con `set_config('app.cambio_autorizado','on', true)` solo si la parte está asignada (control de cambio, no aceptación). Parte asignada: no se envía; se abre control de cambio (MODELO §4 modelo) → reutilizar `gestionar_control_cambio`.
   - Hoy, en el árbol propio, el cambio es **inmediato y sin aceptación**: contradice el modelo («aceptar cada renglón sería caótico»). Hay que **pasarlo a «aplicar al enviar»** manteniendo el comportamiento anterior detrás de un interruptor por obra durante la transición (expand): columna `obra.aceptacion_por_parte boolean default false`; las obras nuevas nacen en true, las existentes quedan en false hasta migrarlas conscientemente.
3. **Tabla de aceptación (auditoría):** `parte_aceptacion(id, obra_id, clave, usuario_id, rol, aceptada_en, total_antes, total_despues, nota)` + `parte_aceptacion_linea(actividad_id, cant_antes, cant_despues, precio, delta_importe)`, solo-agregar (patrón de `parte_transicion`, RLS por org). Permite mostrar el resumen aunque luego cambie.
4. **Transición:** `enviar_a_presupuesto` adjunta `aceptacion_id`; `por_validar`→`autorizada` sin cambios (Costos/Control autorizan como siempre). Si la parte ya estaba enviada y el usuario mide más, **la parte vuelve a `cuantificando`** (ya lo hace `fijar_cantidad_medida` para el árbol propio) y el resumen se recalcula.
5. **UI en el Cuantificador:** pestaña Presupuesto: por parte, estado, importe, botón «Revisar diferencias y enviar» → modal con tabla sube/baja/importe (usar `Modal`, `fmtMXN`), «Enviar a presupuesto». La pantalla `/partes` queda para autorizar/programar; el Cuantificador debe **llamar las mismas APIs** (`useCambiarEstadoDePartes…`) sin duplicar reglas (usar `partes/reglas.ts`).
6. **Sin umbral** en el Cuantificador (MODELO §4): el umbral de `desviacion_de` se queda para ejecución (`comprobar_excedente.py`); retirar de `cuantificar.py` la propuesta de desviación al medir cuando la obra use aceptación por parte (evita dos mecanismos). [S: confirmar con el usuario, P6.]

### 5.3 Datos existentes
- Nada se pierde: las partes ya tienen estado; la aceptación nueva se registra desde que existe. Las obras con partes ya `autorizada`/`programada` quedan como están (su `cant_base` ya fue la base de esas decisiones).
- Obras de árbol compartido (hoy «comprobar» solo compara) no cambian mientras `aceptacion_por_parte=false`.
- `desviacion` ya guardadas siguen visibles (`ConsultarDesviaciones`).

### 5.4 Dependencias
- Resumen de solo lectura: ninguna (puede ir primero).
- Aplicar con aceptación: requiere decidir árbol propio vs compartido (MODELO §3) y el trigger de congelar. Con el grupo de **catálogo/precios**: `precio_unitario` de la actividad es el vigente de la obra; si «precio = versión de catálogo» cambia, el delta de importe debe usar el precio guardado en la actividad (no el vigente del catálogo) para no mezclar ejes.
- Con el grupo de **Paramétrico**: `modo_cantidad='estimada'` sustituida por medida debe seguir guardando `cant_estimada` (aprendizaje de tasas) — mantenerlo en el nuevo camino.

### 5.5 Riesgos
- **Doble conteo:** si medir sigue escribiendo `cant_base` y además aceptar vuelve a escribir, `cant_estimada`/`cant_prototipo` se pisan; la aceptación debe leer `cant_base` del momento y ser idempotente (misma clave de idempotencia que `/partes/transicion`).
- **E2E que cambian:** q-escenario-nuevo y r-escenario-desde-cero asumen que medir **sustituye al instante** (`«lo que se mide es el presupuesto»`, `«medir lo sustituye»`); n-estado-por-parte asume el recorrido de estados sin pantalla de diferencias; e-estimacion/zz-flujo-completo pueden depender de `cant_base` actualizado. Con el interruptor por obra (`aceptacion_por_parte` false por defecto en datos sembrados de los specs existentes) **no cambian**; los specs nuevos prueban el modo true.
- **Números que cambian para el usuario:** con aceptación, el presupuesto deja de moverse mientras se mide y salta por parte al aceptar; el avance (`avance_pct` ponderado por importe) y el programa pueden moverse de golpe. Mostrar el resumen antes evita sorpresas.
- `trigger congelar_lo_asignado`: la aceptación no debe intentar tocar partes asignadas (devolver error claro y sugerir control de cambio).

---------------------------------------------------------------------------------------------------
## 6. PROPUESTA DE FASES (cada una = un PR revisable)

Orden pensado para no romper E2E: primero cosas de lectura y de contenedor, luego movimientos de contenido, al final lo que cambia conducta.

| # | Fase | Objetivo y alcance | Migración | Pruebas clave | Tam. | Paralelo con |
|---|---|---|---|---|---|---|
| C0 | Extraer panel lateral | Sacar `panelDelArbol` y su ternario de `Cuantificador.tsx` a `PanelLateral.tsx` con tabla de pestañas; sin cambiar ids ni textos. Helper e2e `abrirPestana()` | No | Todos los e2e de pestañas pasan sin tocar; vitest de la tabla de visibilidad por rol | M | Sí (con C7) |
| C1 | Resumen de diferencias por parte (lectura) | `ResumirDiferenciasDeParte` + `GET /obras/{id}/partes/{clave}/diferencias`; sin cambiar ningún estado ni cantidad | No | Unidad del caso de uso; prueba de contrato; e2e nuevo que ve sube/baja/importe | M | Sí (con C0, C7, C8) |
| C2 | Presupuesto: partes y «Enviar» en el Cuantificador | Pestaña Presupuesto lista partes con estado/importe; modal con el resumen (C1); botón llama a `/partes/transicion` (enviar_a_presupuesto) | No | e2e nuevo; n-estado-por-parte sin cambios | M | Después de C0 y C1 |
| C3 | Trazos: navegador por concepto/tipo/espacio | Agrupación nueva en `listaDeTrazos.ts`; selección en los dos sentidos verificada; todavía **no** se mueve contenido | No | src/pruebas/cuantificador-lista-de-trazos; x-pestanas-del-cuantificador | S | Sí (con C1) |
| C4 | Pestaña Espacios (reubicación) | `PanelDeEspacios` + `HerenciaDeEspacios` pasan de Trazos a la pestaña Espacios; mismos `data-testid` | No | zz-espacios, zz-espacios-prototipo (solo cambia la línea que abre la pestaña) | S | Sí |
| C5 | Marco de paletas flotantes | `PaletaFlotante` movible con posición recordada; `BarraDeTrazo` pasa a «Medir» sin renombrar botones; Construir vacía | No | 34 specs de botones (deben pasar intactos); prueba táctil | M | Sí (con C4) |
| C6 | Construir con herramientas ya existentes | Envolturas: Trabe, Cadena, Castillo, Zapata, Losa (de `elementoPorColocar`), Escalera, Relleno, Salidas/recorridos por aparato; «tipo activo» unificado | No | zj-colocar-elemento, zz-colocar-plantilla, zz-zonas-de-losa y los zz-instalaciones (rutas nuevas, las antiguas siguen) | L | Tras C5; las herramientas nuevas del modelo (muro por nodos, etc.) son de otros grupos |
| C7 | Árbol y Trabajos al modelo | Árbol solo estructura/niveles del árbol (editar-lo detrás de interruptor, según P1); Trabajos como árbol del presupuesto | No | zg-arbol-editable, zq-arbol-lugar, x-pestanas (Trabajos), zp-destajo-y-cuadrilla | M | Sí (con C3, C4) |
| C8 | Catálogo de tipos de espacio | Tabla `tipo_de_espacio` (+ajuste por obra), siembra con los 13 tipos; `espacio.tipo_id`; UI en pestaña Espacios | Sí, aditiva | espacios.test.ts; zz-espacios; migración con prueba de backfill | L | Sí (tras C4) |
| C9 | Paramétrico en tres papeles | `PantallaParametrica` con secciones drivers / tasas (lectura de ensambles) / crecimiento (stub); sin lógica nueva de cálculo | No | zz-parametrico, zz-drivers-* | M | Sí |
| C10 | Aceptación por parte: aplicar | `parte_aceptacion`+líneas; `aceptacion_por_parte` por obra; acción aceptar aplica `cant_base := medido` por parte; deja de sustituir al instante en obras con el interruptor | Sí (tablas + 1 columna) | Nuevo e2e (comprobar → resumen → aceptar → presupuesto cambia); q, r, n sin cambios (interruptor en false) | L | Después de C1/C2 |
| C11 | Escenario 5: prototipo desde un prototipo | Camino «partir de prototipo» con heredadas (`heredada` en nodos clonados, `cant_prototipo` guardado al sustituir); ampliar CHECK de `forma_de_arranque`; UI en `NuevaObra` | Sí (CHECK + columnas de origen) | Nuevo e2e `escenario-prototipo-nuevo`; p/q/r intactos | L | Con C10 solo si no tocan `actividades_sql` a la vez (mismo archivo) |
| C12 | Versiones de prototipo | `prototipo_version` + `obra.prototipo_version_id` con backfill v1; publicar prototipo desde obra de diseño; selector al crear obra | Sí | Migración con prueba de datos; zz-espacios-prototipo (propagación respeta versión) | L | Después de C11; **bloqueada por P3/P4** |
| C13 | Cotas del nivel (engrane y Planos) | Mostrar/editar cotas del nivel con acceso desde Planos | Depende del grupo niveles | — | M | **Bloqueada por el grupo niveles** |
| C14 | Retirar menús «Usar como…» | Contract: quitar menús sustituidos por Construir + panel del objeto | No | zz-gate-escala, zz-escalera*, instalaciones | M | Último; tras C6 y C13 |

Notas: C6 es la fase más grande: partirla por familia (estructura, escaleras/rellenos, instalaciones) en tres PR si el diff supera lo revisable. C8, C10, C11 y C12 son las únicas con migración; todas son aditivas y reversibles.

---------------------------------------------------------------------------------------------------
## 7. PREGUNTAS PARA EL USUARIO (solo las que bloquean)

- **P1 (C7).** La pestaña Árbol hoy crea niveles, etapas y partidas y cambia la unidad del concepto; el modelo dice «solo ver y editar los niveles del árbol». ¿Dónde pasa a vivir «agregar una partida o un concepto a la obra» y «cambiar la unidad» (Presupuesto, Elementos, o se retiran)? Mientras no se defina, C7 deja esas acciones donde están.
- **P2 (C11).** En el escenario 5 (prototipo nuevo o versión nueva), ¿las partes recorren los mismos pasos (enviar, autorizar, validar) y qué significa «asignar»? Propongo que el prototipo se **publica** cuando todas sus partes estén `autorizada` y que no haya programa ni asignación.
- **P3 (C12).** ¿La versión nueva de un prototipo es una **copia completa** de sus cantidades (más simple) o solo guarda lo que cambió respecto a la anterior? Propongo copia completa.
- **P4 (C12).** Una casa ya asignada ¿deja de recibir cambios de espacios del prototipo (queda fija en su versión)? Hoy la herencia «hereda» actualiza a todas las casas del prototipo.
- **P5 (C10).** Cuando se comprueba contra un prototipo compartido, ¿al primera aceptación el sistema crea sola el árbol propio de la obra (hoy es un paso manual de Control de obra), o se exige hacerlo antes?
- **P6 (C10).** ¿Se retira de la medición la propuesta de «desviación» (hoy con umbral) en las obras con aceptación por parte? El modelo dice sin umbral en el Cuantificador.

---------------------------------------------------------------------------------------------------
## 8. RESUMEN DE VERIFICACIÓN
Verificado leyendo origen/main: pestañas y ternarios de `Cuantificador.tsx`, `BarraDeHerramientas.tsx`, composición de la pestaña Trazos, `ZonasDeLosa.tsx`/`EspaciosDeLaObra.tsx`, `PantallaParametrica.tsx`, migraciones 0004, 0006, 0055, 0057, 0060, 0074-0082, 0088, 0107-0109, 0137, 0143, 0149, 0154; `gestionar_partes.py`, `estado.py`, `actividades_sql.py::fijar_cantidad_medida`, `cuantificar.py` (recalculo), `arbol_de_obra.py` y su repo, `crear_obra_desde_catalogo_base.py`, `prototipo_nodo_sql.py::clonar_estructura`, conteos de aserciones en e2e por grep. Supuesto o sin verificar: que el desplazamiento de la lista de Trazos siga la selección del plano; que Trabajos pueda reconstruirse desde `arbol` ya cargado sin API nueva; el diseño de tablas de §4 y §5 (propuesta mía); la lectura de `generar_obra_desde_prototipo` (solo vi que no guarda referencia de versión: por grep, no por lectura completa).
