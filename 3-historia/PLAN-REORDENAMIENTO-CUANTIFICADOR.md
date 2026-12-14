# Plan de reordenamiento del Cuantificador hacia el modelo D-659

```
órgano:     plan por olas para llevar lo construido al modelo acordado del Cuantificador
capa:       III — Historia
pregunta:   ¿en qué orden se mueve la app al modelo D-659 sin romper lo que funciona, y quién lo ejecuta?
tiempo:     se planeó así
corte:      2026-12-04
verificado: tres mapas de impacto de solo lectura contra CONTROL-AVANCE origin/main b69d2cb3 (PR 226), en 3-historia/plan-cuantificador-2026-12/; rehecho el mismo día con la decisión del usuario de que los datos del Cuantificador son de ejemplo; nada construido todavía
```

> Lleva lo construido hasta el PR 226 al modelo de `3-historia/MODELO-DEL-CUANTIFICADOR.md` (D-659). Lo pidió el usuario: «elabora un plan con agentes que utilicen Sonnet». Los detalles por tema (archivos, tablas, E2E afectados) están en los tres mapas: `plan-cuantificador-2026-12/MAPA-A-NIVELES-MUROS.md`, `MAPA-B-ELEMENTOS-ESCRITURA.md` y `MAPA-C-PANTALLA-ESCENARIOS.md`.

> **Cambio importante (usuario, 2026-12-04):** «lo que está actualmente en el Cuantificador y la obra es solo un ejemplo, no importa realmente; se puede eliminar esa obra y lo realizado en el Cuantificador». Por eso el plan **reemplaza en lugar de convivir**: no hay periodo de transición para datos del Cuantificador.

## 0. Qué se puede borrar y qué no (usuario)

| Se puede borrar o rehacer | No se toca |
|---|---|
| Las obras de ejemplo y todo lo del Cuantificador: planos, trazos, mediciones, zonas, elementos colocados | El catálogo: conceptos, insumos, APU y precios |
| Los elementos y artefactos de la biblioteca (se vuelven a cargar con la semilla) | Los prototipos y sus presupuestos base |
| Las propuestas de conceptos EJ (las 64 claves; se vuelven a proponer con el flujo único) | Usuarios, roles y organización |
| Los presupuestos y programas de las obras de ejemplo | |

**Antes de aplicar las migraciones de reemplazo en la base de pruebas de Supabase se toma un respaldo** (`database/scripts/respaldar.sh`), aunque los datos sean de ejemplo.

## 1. Reglas del plan

1. **Se reemplaza directo:** las tablas de zona, los castillos guardados como vano, los niveles en texto libre y las ranuras de cadena se rehacen con su forma nueva, sin periodo de convivencia ni alias. Desaparece casi toda la ola de «retirar lo viejo».
2. **La calidad sí se protege:** pruebas automáticas y E2E en verde en cada PR; una **prueba de cantidades de referencia con obras de prueba** (no con datos reales) para los refactors que no deben cambiar números.
3. **Un PR por fase**, chico y revisable, con los 6 checks en verde; se conservan nombres y `data-testid` de pestañas y botones mientras se mueven (56 specs E2E los usan).
4. **Las migraciones que borran datos** lo dicen en su encabezado y nunca tocan catálogo, prototipos ni usuarios.

## 2. Quién lo ejecuta

- **Cada fase la ejecuta un agente con el modelo Sonnet**, en su propio worktree, con su propia base de datos y puertos, commit y push tras cada bloque verde, sin force-push, integrando `main` con merge.
- **Claude (la sesión principal) supervisa:** revisa el PR, espera los 6 checks, mezcla con guarda de sha, vigila el CI de `main` y corrige por causa raíz.
- **Dos agentes a la vez** como regla (chocan en el contrato OpenAPI, el cliente Orval y el comentario de rangos E2E, y por el límite de uso).
- Cada agente reserva su migración y su rango E2E al arrancar y los verifica contra `main`.

## 3. Olas

### Ola 0 · Preparar el terreno

| Fase | Qué | Tamaño |
|---|---|---|
| 0.1 | Prueba de cantidades de referencia con obras de prueba | S |
| 0.2 | Dividir `Cuantificador.tsx` (4,416 líneas): panel lateral y estado de herramientas a componentes, sin cambiar ids ni textos | M |
| 0.3 | Clasificación declarativa elemento / artefacto / caso especial, con prueba guardia | S |
| 0.4 | Una sola función de escritura de cantidades (`Aporte`), con comparación exacta viejo/nuevo; cierra el hueco de la toma general que se escribe en todas las actividades | M-L |

**Ola 0 cerrada el 2026-12-05** (CONTROL-AVANCE PRs 227–231). Decisiones de la 0.4 aprobadas por el usuario: una toma se escribe solo donde cae; el elemento manda sobre el enlace directo; sin escala no hay cantidad. Una toma **ambigua** (sin nivel, espacio ni partida, con su concepto en varias actividades) no cuenta y **avisa en el reporte de lo colocado** con las actividades candidatas.

### Ola 1 · Niveles y concepto en el elemento (modelo de datos nuevo)

| Fase | Qué | Tamaño |
|---|---|---|
| 1.1 | **Nivel de obra** con cotas (piso, entrepiso, espesor de losa), colgado del `nivel` del catálogo; cada hoja apunta a su nivel; **cimentación = 0 y azotea = último + 1** (se amplía el rango); regla de altura: muro bajo losa toma la del nivel o su zona y el artefacto la reparte; barda y pretil toman la del artefacto | M |
| 1.2 | **Zonas como subdivisión del nivel**, reemplazando `losa_zona`; escaleras, rellenos, cimientos, muros de concreto, zapatas e instalaciones cuelgan del nivel y del espacio, sin borrado en cascada; se cierra el respaldo de la toma que cae en una partida sin actividades (hoy se escribe en todas las actividades del concepto) | L |
| 1.2b | **Losa sin losa (vacío)** que descuenta del nivel; alturas en la losa, no en el espacio; «zona» se rotula «Losa» | M |
| 1.2c | **Losas inclinadas:** dos bordes, pendiente y dirección, dos aguas o varias caídas; muros en trapecio y área real | M |
| 1.2d | **Losa a cuatro aguas:** limatesas, testeros, pirámide; contornos convexos (L y T se capturan por alas hasta que aparezca una obra que lo pida) | M |
| 1.3 | **El concepto vive en el elemento:** se retira el cambio de concepto por obra desde el Paramétrico (`enlace_ranura`); cada cadena trae su concepto | M |
| 1.4 | **Flujo único de conceptos nuevos:** bandeja de autorización de Control de obra y alta al catálogo con clave definitiva; se vuelven a proponer los que hagan falta | M |

**Ola 1 cerrada el 2026-12-07** (PRs 232–238). La 1.4: un solo camino de conceptos nuevos; el sistema sugiere capítulo y Control de obra confirma; prefijos solo del catálogo; los botones «Autorizar» de las tarjetas se quedan.

Orden: 1.1 y 1.3 en paralelo; 1.2 después de 1.1 (las zonas subdividen el nivel); 1.2b y 1.4 en paralelo; 1.2c después de 1.2b. Mezcladas: 1.1 (PR 232), 1.2 (PR 234), 1.3 (PR 233). Decisiones del 2026-12-05/06: la azotea cuenta como nivel en las reglas por nivel y su número es siempre la última planta + 1, automático; las cotas solo por obra (prototipo en Ola 4); la altura de cimentación sale del nivel 0 en la fase 2.5; la CE2 se mide de cara exterior a cara exterior de los castillos; el número de nivel del catálogo se captura en el engrane del nivel (Ola 3).

### Ola 2 · Red de muros, castillos, vanos y espacios

| Fase | Qué | Tamaño |
|---|---|---|
| 2.1 | **Red de muros por nodos:** cada tramo es un trazo de 2 vértices y los nodos son compartidos; «Trazar muro» con muro activo; mover un nodo ajusta sus tramos; las uniones salen del nodo | L |
| 2.2 | **Castillos en tabla propia**, colocados por reglas (extremos, esquinas, cruces, separación máxima; jambas opcionales) y ajustables según el estructural | L |
| 2.3 | **Vanos solo sobre tramo de muro**; puerta o ventana como concepto por pieza | M |
| 2.4 | **Recintos detectados y línea divisoria:** los espacios salen de la red, con opción a paño; pisos por área con subzonas | L |
| 2.6 | **Ventanas, domos y canceles:** se cobran por pieza (un concepto por tipo y medida) y la matriz de subcontrato va por m²; ventana, cancel de fachada y cancel corredizo de piso a cadena son vanos sobre tramo; el cancel de baño es una pieza en el espacio baño; el domo es una pieza sobre la losa que deja su hueco; los conceptos se proponen por la bandeja aunque aún no tengan precio | M |
| 2.5 | **Cimentación como red por nodos** en su nivel, con copia de la red de planta baja | L |

### Ola 3 · Pantalla

| Fase | Qué | Tamaño |
|---|---|---|
| 3.1 | **Paletas flotantes movibles** Medir y Construir (filtrada por nivel), tipo activo, panel del objeto seleccionado; se retiran los «Usar como…» | L |
| 3.2 | **Pestañas al modelo:** Trazos como navegador, Mediciones reutilizables, Espacios con catálogo de tipos, Paramétrico en tres papeles, Trabajos como árbol de mano de obra, Árbol solo estructura, cotas en el engrane del nivel y en Planos | L |
| 3.3 | **Salidas de instalaciones como artefacto** de varios elementos (eléctrica, hidrosanitaria, gas) | M ×3 |

### Ola 4 · Presupuesto y prototipos

| Fase | Qué | Tamaño |
|---|---|---|
| 4.1 | **Aceptación por parte con resumen de diferencias** al enviar a presupuesto, para todas las obras | L |
| 4.2 | **Versiones de prototipo por cantidades;** la obra guarda de qué versión salió | L |
| 4.3 | **Escenario 5:** prototipo nuevo o versión nueva, con cantidades heredadas sustituidas por lo medido | L |

4.1 y 4.3 no van en paralelo (comparten `actividades_sql.py`).

## 4. Preguntas que siguen abiertas

**Ola 1**
Sin preguntas: resueltas el 2026-12-04 (cadenas en `3-historia/MODELO-DEL-CUANTIFICADOR.md` §15; claves y altas en `3-historia/MODELO-DEL-CUANTIFICADOR.md` §16).

**Ola 2 mezclada** (PRs 240–245, 2.6 incluida). Decisiones del 2026-12-07/08: la cimentación de las obras es una **losa de cimentación con contratrabes** bajo los muros (red por nodos copiada de PB). El muro de PB desplanta sobre la losa, sin cimiento ni cadena de desplante. Los otros tipos (cimiento, zapata corrida, cadena de desplante con BAP-01100 o BAP-03010 si es aparente, muro de concreto) se quedan para obras con cimiento corrido, y solo la contratrabe exige la losa. Al darle tipo a un tramo se crea su elemento y se escribe su cantidad. La esquina se cuenta una vez en todos los tipos. Un castillo intermedio no parte el muro salvo que se pida. Los muros viejos no se adoptan: se rehacen.

Resueltas el 2026-12-07: en un nodo los muros se miden a ejes, de nodo a nodo, y la esquina se cuenta una sola vez (el otro muro recorta medio grosor para no duplicar volumen); un castillo resta su ancho del largo del muro (la mampostería no lo incluye, el castillo se paga aparte); el concepto de puerta y ventana sale del tipo de vano (P-1, V-2…) y se puede cambiar en un vano.

**Ola 3** (resueltas el 2026-12-08)
7. Losa (EJ-800) y zapata corrida (EJ-860) **se quedan como un elemento de un concepto** con varias cosas adentro; no se parten.
8. Los recorridos de instalaciones **se autotrazan**: se indica dónde está la salida del mueble (artefacto de salida) y el recorrido sale con ella, ajustable a mano. Fase 3.3.
9. Un elemento sin espacio **cuenta en el nivel**: si tiene nivel y su concepto tiene una sola actividad, se escribe ahí; si no, avisa en el reporte de lo colocado.

**Ola 3 cerrada** (2026-12-13): 3.1 paletas (PR 247), 3.3 salidas de instalaciones (PR 249) y 3.2 pestañas (PR 248, 250, 251, 252, 253, 254) mezcladas. Pendientes menores: «Losas del nivel» plegable; dónde viven «agregar concepto» y «cambiar unidad» (hoy en Árbol); retirar los «Usar como…» cuando Construir trace escalera, cimiento, zapata corrida y muro de concreto; ruteo de recorridos por muros; acabados de tipo de espacio como partidas.

**Ola 4** (resueltas el 2026-12-13)
10. «Comprobar» contra un prototipo compartido: el árbol propio de la obra **se crea en la primera aceptación**.
11. La desviación con umbral al medir **se conserva**, además del resumen de diferencias al aceptar.
12. La versión de prototipo es **una copia completa** de las cantidades, inmutable; la obra guarda de qué versión salió.
13. En el escenario 5 el prototipo **se publica solo cuando todas sus partes estén autorizadas**.
14. Una casa ya asignada **queda en la versión que tomó**: no hereda cambios posteriores de espacios del prototipo salvo que se actualice a mano.

**Ola 4 cerrada** (2026-12-13): 4.2 versiones de prototipo (PR 255, migración 185), 4.1 aceptación por parte con resumen de diferencias (PR 256, migraciones 179 y 186) y 4.3 escenario 5 (PR 257, migración 187) mezcladas. Ningún número de referencia cambió. Pendientes menores: pantalla de cotas por nivel del prototipo (la API existe); limpiar la maquinaria de «reapertura» de partes, hoy no-op; revisar si al publicar un prototipo nuevo el presupuesto v1 se copia tal cual o solo lo aceptado; el E2E `g-cuantificador` y los tests de biblioteca de elementos no toleran una BD reusada con datos de E2E.

**Pendientes menores cerrados** (2026-12-14): textos «zona»→«losa» (PR 258), «Losas del nivel» plegable (PR 259), cotas por nivel del prototipo en pantalla (PR 260), limpieza de la «reapertura» (PR 261), E2E y tests de biblioteca independientes de la BD reusada (PR 262), presupuesto v1 al publicar un prototipo nuevo: solo lo aceptado (PR 263, migración 195), acabados de tipo de espacio como partidas (PR 264, migración 196; escenario 21 de referencia agregado y aprobado, los 20 anteriores sin cambio) y ruteo de recorridos de instalaciones por los muros (PR 265, sin migración ni cambio de referencia; cae al codo con aviso si no hay camino; solo lee muros de la misma hoja). «Agregar concepto» y «cambiar unidad» se quedan en Árbol (decisión). Los tipos de espacio nacen sin concepto de acabado: Control de obra debe elegir conceptos en m².

**Usar como… retirados y ruteo entre hojas** (2026-12-14): PR 266 retira los «Usar como…» de escalera, cimiento, zapata corrida y muro de concreto; Construir los traza con la sección «Línea con concepto» y las cantidades salen iguales (E2E que compara fila por fila); `ConectarCon` pasa a `AsignarTrazo` y conserva descansos, salidas y recorridos de instalación; cimiento y zapata corrida en cimentación y planta, escalera y muro de concreto en planta y azotea. PR 267 (migración 197): alineación de hojas del mismo nivel por dos puntos homólogos confirmada por Control de obra (`plano_alineacion`, `/planos/{id}/alineacion`, modal «Alinear hojas»). Orden del autotrazo: trazo a mano, muros de la hoja base alineada, muros de la propia hoja, codo con aviso y causa. Sin alineación todo se comporta como antes; ningún número de referencia cambió. Se invalida sola si cambia la versión o la escala de alguna hoja. Mejoras abiertas: tolerancias (2 % de escala, 0.15 m de residuo, 1 m mínimo entre puntos, 3 m al muro) por validar con casos reales; campo de disciplina en el plano para elegir la hoja base sin heurística por nombre; guardar el origen del ruteo en el recorrido; riesgo conocido: un par de puntos intercambiado (giro de 180°) pasa la validación de escala. **Pendiente de operación:** migrar Supabase de pruebas (0175 a 0197) con respaldo previo; lo corre el usuario con `migrar.sh --estado`, `respaldar.sh` y `migrar.sh`. No hay fases de código abiertas en el reordenamiento.

**Ya resueltas** (2026-12-04): la altura del muro (nivel o zona bajo losa, artefacto en barda y pretil); cimentación = nivel 0 y azotea = último + 1; se retira `enlace_ranura`.

## 5. Riesgos

- **Pruebas E2E que cambian:** cerca de 16 specs de muros y zonas y los de pestañas; cada mapa los lista. Al reemplazar tablas, los specs se reescriben en la misma fase.
- **La función SQL de cantidad de muro** (`app.cantidad_conversion`, redefinida cuatro veces) se reescribe una sola vez, con la prueba de referencia.
- **Respaldo antes de migrar** la base de pruebas, y migraciones que nunca tocan catálogo, prototipos ni usuarios.
