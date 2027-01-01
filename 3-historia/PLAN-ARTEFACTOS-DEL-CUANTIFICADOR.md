# Plan: artefactos del Cuantificador (A1 a A5)

```
órgano:     plan para que los artefactos sean el centro del Cuantificador
capa:       III — Historia
pregunta:   ¿qué le falta al artefacto para que lo trazado llegue completo y bien medido al presupuesto, y en qué orden se construye?
tiempo:     se planeó así
corte:      2026-12-24
verificado: contra CONTROL-AVANCE main `b2984588` (PR 320); las cantidades salen de pruebas por HTTP contra Postgres con una casa de prueba, no de una obra; «Cuánto del costo toca cada fase» y la regla de A1f, de los presupuestos de `Hoja1.csv`
```

**Pedido del usuario (2026-12-21):** «Me interesa los artefactos analizalo, esto tiene que ser el exito del modulo de cuantificación, de ser necesario tambien elementos pues son complementarios».

**Estado:** A1 (PR 284 y 285), A1d (PR 286, migración 0214) y A1c (PR 287, 0219 y 0220) están **construidas y mezcladas**. El usuario confirmó los niveles 3, 4 y 5, las lanzó el 2026-12-22 («Lanza ambas partes») y aprobó su tabla de cantidades el 2026-12-23 («si apruebo»). A1e (PR 289, migración 0224) está **mezclada** desde el 2026-12-24, con su tabla aprobada por el usuario ese día. En la misma respuesta lanzó **A1f** (PR 295, sin migración), **mezclada** el mismo día con su tabla aprobada. También ese día pidió ver los artefactos de instalaciones y aprobó su diseño y el de A2 («Aprobar tabla y diseños»): **A2** (PR 299, migración 0231) y **D1** (PR 300, sin migración, con su tabla aprobada el 2026-12-29) quedaron **mezcladas**, y también **I1** (PR 302, migración 0233), con su tabla aprobada el mismo día. **I2** (PR 305, migración 0236), lanzada el 2026-12-30, está **mezclada** con su tabla aprobada el 2026-12-30. Ese día el usuario lanzó también **A3** por el **vano completo** (PR 308, migración 0238), **mezclado** con su tabla aprobada el 2026-12-30. El 2026-12-31 aprobó la tabla de **F1** (PR 310, migración 0239), **mezclado** ese día, y el diseño del **dibujo del plano** (G1, PR 311 y 313, migración 0240), **mezclado** también ese día. Entonces lanzó la **hoja nítida al acercar** (N1, PR 316) y las seis **láminas constructivas** (L1): la primera parte (PR 314, migración 0241) y la hoja nítida están **mezcladas**, y la segunda parte (PR 320, sin migración) se **mezcló** el 2027-01-01. También el 2026-12-31 aprobó el **desagüe del mini split** en PVC HD de 1/2" (MS1, PR 315, migración 0242), **mezclado** ese día, y el **azulejo de todo el cuarto** (AZ1, PR 317, sin migración), **mezclado** el 2027-01-01. Ese día pidió las **instalaciones por su camino real** (I3 e I4): el mismo día aprobó la propuesta y se empezó por la luz. Todo lo marcado [Δ] cambia cantidades y necesita su tabla de antes y después aprobada por el usuario antes de mezclar.

## Fases
| Fase | Qué | Estado |
|---|---|---|
| **A1** | Muro completo: costo por m² del artefacto (PR 285); rastro por artefacto y «lo que no está sumando», con motivo y qué hacer (PR 284) | ✅ mezclada |
| **A1c** [Δ] | Solo se traza lo autorizado; los castillos del artefacto se ponen en la red y se editan en planta, incluido el tipo; `m` y `ml` son la misma unidad, y `m²` y `m2` también | ✅ mezclada (PR 287) |
| **A1d** [Δ] | Niveles por altura de piso a techo (D-662): cada nivel es una losa con su número, plano, altura y partida; el muro toma la altura de su nivel y el acero del castillo llega a la losa donde arranca; el número de planta es de cada obra | ✅ mezclada (PR 286) |
| **A1e** [Δ] | Acabados del muro por capas ordenadas e intercambiables | mezclada (PR 289, migración 0224) |
| **A1f** [Δ] | Cada cosa cae en su partida: puertas, ventanas, pisos, plafones, azulejo, piezas e instalaciones usan la misma regla que las capas | ✅ mezclada (PR 295) |
| **A2** | Artefacto general: cualquier conjunto (asador, cisterna, un WC) a partir de elementos y reglas, trazado con punto, línea, área o vano | ✅ mezclada (PR 299, migración 0231) |
| **D1** [Δ] | Cada salida cuenta una sola vez: al volver salida un punto deja de contar en la partida donde se guardó | ✅ mezclada (PR 300) |
| **I1** [Δ] | Muebles de instalación completos: un punto pone agua, drenaje, gas, eléctrica y el aparato; baño completo con un clic | ✅ mezclada (PR 302, migración 0233) |
| **I2** [Δ] | Líneas principales de agua y drenaje: se traza el recorrido y cuenta la línea que lo cubre; el tubo de cada mueble termina en ella | ✅ mezclada (PR 305, migración 0236) |
| **A3** [Δ] | Vano completo: la puerta o ventana cuenta al colocarse su boquilla, su marco de cantera y su sellado | ✅ mezclada (PR 308, migración 0238) |
| **F1** [Δ] | Lo medido sigue al momento a lo que cambia: escala, cuartos, nivel exterior, partidas y separación de castillos | ✅ mezclada (PR 310, migración 0239) |
| **G1** | Dibujo del plano: cada cosa se reconoce a la vista y el vano se ve de frente. No cambia cantidades | ✅ mezclada (PR 311 y 313, migración 0240) |
| **MS1** [Δ] | Desagüe del mini split en PVC HD de 1/2" y no en PVC sanitario de 4" | ✅ mezclada (PR 315, migración 0242) |
| **AZ1** [Δ] | El azulejo, y el acabado de muro del tipo de espacio, cuentan todas las paredes del cuarto aunque un muro se trace de una pieza | ✅ mezclada (PR 317) |
| **N1** | Hoja nítida al acercar: lo que se ve se vuelve a dibujar desde el PDF. No cambia cantidades | ✅ mezclada (PR 316) |
| **L1** | Láminas constructivas: seis planos de obra en PDF a escala, hechos con lo trazado. No cambia cantidades | ✅ albañilería, puertas y ventanas (PR 314, migración 0241); acabados, hidráulica y sanitaria (PR 320); la eléctrica va con I3 |
| **I3** [Δ] | Eléctrica por circuitos: cada salida va a la caja más cercana de su circuito, en arco por la losa; trae el cuadro de cargas y la lámina eléctrica | aprobada el 2027-01-01; en construcción (`feat/circuitos-electricos`, migración 0243) |
| **I4** [Δ] | Agua y gas por contratrabes y trabes, con su línea principal propuesta; drenaje directo a su línea | aprobada el 2027-01-01; empieza al terminar I3 |
| **A3** | Familias que siguen, una por una: losa con trabes, cimentación | después |
| **A4** | Elementos que faltan: bastón, contención, block hueco | después |
| **A5** | Artefacto en obra: el residente reporta avance por artefacto | después |

## Cuánto del costo toca cada fase
Promedio de las 7 casas de `Hoja1.csv` (de $1.87 a $2.83 millones cada una), clasificando sus 2,452 partidas por lo que produce su cantidad:

| Qué | % del costo | Con qué se mide |
|---|---|---|
| Muro: mampostería, castillos y cadenas | 15.2 | Artefacto (A1, A1c, A1d) |
| Muro: repello, fina y pintura | 10.6 | Artefacto por capas (A1e) |
| Espacios: piso, azulejo, zoclo y plafón | 10.3 | Tipo de espacio; llega a su planta con A1f |
| Vanos: puertas, ventanas, boquillas y marcos de cantera | 9.2 | Vano; cuenta con A1f, salvo la cancelería, que se presupuesta como un acto por planta (3.5) |
| Salidas de instalación, muebles y equipo | 9.3 | Punto en el plano; cuenta con A1f |
| Losas y cimentación | 18.5 | Se presupuestan **por acto**: una por losa. El plano comprueba sus m², no cambia su importe |
| Exteriores, cantera, asador y pérgolas | 12.1 | A mano |
| Carpintería y herrería por pieza | 8.7 | Conteo |
| Azotea: relleno, chaflán, impermeable y teja | 3.9 | Zona de azotea |
| Escaleras y otros | 2.1 | Conteo |

- El artefacto pasa de explicar 15 % del costo a 26 % con las capas. Con A1f, lo trazado explica cerca de la mitad.
- El **vano completo** (A3) suma boquillas, marco de cantera y su sellado con el perímetro que el vano ya tiene (2 % del costo en Zafiro Plus).

## Decisiones del usuario (2026-12-22, D-661)
- **Castillos, dos escenarios:** el artefacto está correcto, pero en planta se puede **mover, eliminar, crear y cambiar de tipo** cada castillo.
- **Acabados:** salen principalmente del **artefacto, por capas** (capa 1 repello, capa 2 fina, capa 3 pintura…), **intercambiables**; se pueden agregar otros acabados con elementos.
- **Un artefacto no autorizado no se puede trazar.** Autorizado = **diseñado y codificado**. Los artefactos son dinámicos y ajustarlos no les quita la autorización.
- **Niveles:** planta alta tiene dos desniveles (losa de entrepiso de 3.00 y de 4.20) y la azotea igual. El usuario piensa en un indicador y creador de niveles en Trazo, donde en cada nivel se elige en qué plano se trabaja. **Nivel es la altura de piso a techo**, no la planta (D-662).
- **Quién planea y quién ejecuta:** la sesión principal planea, analiza y revisa; el código lo escribe un agente ejecutor fijado a la versión que indicó el usuario. No usar un alias genérico: puede resolver a otra versión, como pasó en A1.

## Lo que se midió (hoy contra lo que quedaría)
| Caso | Hoy | Quedaría | Causa |
|---|---|---|---|
| Acero de 5 castillos, con las partidas como en Zafiro Plus | 0 pza (falta partida), en planta baja y en planta alta | 5 pza | El concepto se busca en el nivel del muro; el presupuesto lo tiene en la losa donde **arranca** el castillo: `LOSA CIMENTACIÓN`, `LOSA ENTREPISO 3.00` o `4.20` |
| Muro de 9 m en la red con artefacto «K-2 cada 3.00» | 2 K-1, 6 m | 4 K-2, 12 m | La red usa la regla de la hoja (`muro_castillo_reglas`) y no el artefacto; suelto sí da 4 K-2 |
| Muro de 10 m del nivel 4 (sobre la losa de 4.20), con azotea pareja | 42.0 m² | 30.0 m² | Una planta tiene un solo piso (`cota_piso_m`) |
| Muro de 10 m entre los niveles 3 y 4, con los dos pisos capturados a mano | 42.0 m² | 30.0 m² | Arranca en el piso bajo; planta baja ya lo midió hasta la losa alta |
| 5 castillos del muro de 10 m entre los niveles 1 y 2 | 15 m | 21 m | La mampostería sube a 4.20 (cuerpo y enrase) y los castillos se quedan en 3.00; el rastro también muestra 30 m² y no 42 |
| Losa de 4.20 dibujada **después** del muro de 10 m | 30.0 m² | 42.0 m² | La altura solo se toma al trazar o al pulsar «Aplicar al muro» |
| La misma cadena en barda (6 `ml`) y cimentación (10 `m`) | 10 m | 16 m | La unidad se compara como texto |

**Medido ya construido** (PR 286 y 287), en una casa de prueba de 13 × 10 m con planta baja y planta alta; es la tabla que el usuario aprobó el 2026-12-23:

| | Hoy | Después |
|---|---|---|
| Castillos | 16, todos K-1 | 42 (36 K-2 y 6 K-1) |
| Metros de castillo | 51.6 | 140.4 |
| Acero de castillos | 0 pza (16 en «Sin sumar») | 42 pza, cada una en su losa |
| Mampostería | 425.70 m² | 400.74 m² |
| Cadena | 130.0 m | 130.0 m |
| Los cuatro renglones, a precios de Zafiro Plus | $204,668 | $220,928 (+8 %) |

Metros cuadrados de la primera tabla antes de descontar vanos y castillos. Correcto hoy y no se toca: muro trazado con la losa ya dibujada toma 3.00 o 4.20; castillos puestos o movidos a mano sobreviven al recalcular.

## Niveles: altura de piso a techo (D-662)
**Dato del usuario:** «Niveles: Cimentacion +0.00 Losa de cimentación Nivel 0, PB +3.00 es el primer nivel, PB + 4.20 es el segundo nivel. aqui nivel me refiero a las alturas de piso a techo». Reemplaza la propuesta anterior («planta alta es un solo nivel con dos pisos»).

| Nivel | Plano | Arranca en | Piso a techo | Losa y partida | Quién lo dijo |
|---|---|---|---|---|---|
| 0 | Cimentación | — | +0.00 | `LOSA CIMENTACIÓN` | usuario |
| 1 | Planta baja | 0 | +3.00 | `LOSA ENTREPISO - 3.00` | usuario |
| 2 | Planta baja | 0 | +4.20 | `LOSA ENTREPISO - 4.20` | usuario |
| 3 | Planta alta | 1 | +3.00 | `LOSA AZOTEA` | usuario (confirmado) |
| 4 | Planta alta | 2 | +3.00 | `LOSA AZOTEA` | usuario (confirmado) |
| 5 | Azotea | 3 y 4 | sin techo | — | usuario (confirmado) |

Las partidas son las del Zafiro Plus real (`1-mundo/fuentes/programa/PROGRAMA_ZAFIRO/Hoja1.csv`): planta baja tiene una losa por nivel; planta alta tiene una sola, `LOSA AZOTEA`, para los niveles 3 y 4.

**Lo que se construye** (autorizado por el usuario el 2026-12-22):
- **La barra de Trazo lista los niveles, no las plantas**, y ahí se crean: «+ Nivel» pide sobre qué losa arranca, la altura de piso a techo y el plano. Varios niveles comparten plano. El número sale solo: primero cuenta el nivel donde arranca y después su altura. Planos muestra y edita los mismos datos.
- **El nivel pone la altura.** Lo que se traza toma la del nivel elegido aunque su losa todavía no esté dibujada; si ya está dibujada, manda la losa que tiene encima; un alto puesto a mano gana siempre.
- **El muro que separa dos niveles es del más alto** y se mide una sola vez: entre el 1 y el 2 mide 4.20; entre el 3 y el 4 mide 3.00, porque el de abajo ya subió hasta la losa de 4.20.
- **El acero del castillo va a la losa donde arranca su nivel:** niveles 1 y 2 a `LOSA CIMENTACIÓN`, 3 a `LOSA ENTREPISO - 3.00`, 4 a `LOSA ENTREPISO - 4.20`. Ya no hace falta alinear las hojas con dos puntos.
- **El concepto que depende de la planta no cambia.** `EST-02011` (muro del 3.er nivel) se elige por planta: en Zafiro Plus solo está en azotea y planta alta usa `EST-02010`. Si se usara el número nuevo, planta alta (3 y 4) lo cobraría por error.
- **El número de planta es de cada obra.** Hoy sale del catálogo de niveles, que comparten todas: dar de alta una casa de un piso cambia el número de la azotea de las demás, y con el catálogo recién cargado de un presupuesto planta alta sale como 3 y cobra `EST-02011`. Queda: cimentación 0, plantas 1, 2, 3… en el orden de la obra, y azotea la última + 1.

| Hoy en el código | Queda |
|---|---|
| `nivel_de_obra` (0157): el nivel del presupuesto en la obra, con una sola altura | Es la **planta**: conserva sus hojas (`plano.nivel_de_obra_id`), su capítulo del presupuesto y `nivel.numero_de_nivel`, que elige el concepto |
| `losa_zona` (0137, 0159): la losa dibujada en una hoja, con altura libre y espesor opcionales | Es el **nivel**: gana número, «arranca en», partida del presupuesto y altura obligatoria, y existe antes de dibujar su polígono |
| La altura del muro sale de la losa dibujada y, sin ella, del nivel, del artefacto o de la herramienta (`resolver_muro`, `_altura_base_con_origen`) | Sale del nivel elegido al trazar, con la losa dibujada y el alto a mano por encima |
| El acero busca su partida en el nivel del presupuesto donde está el muro | La busca en la losa donde arranca su nivel |

## Castillos
- El artefacto pone los suyos (tipo y separación) como castillos reales de la red, no como estimación; en un nodo compartido queda **uno solo** (el de mayor sección si los artefactos difieren; a igual sección, el de más varilla).
- En planta: mover, quitar, agregar y **cambiar de tipo** (hoy la API no lo permite: `PATCH /castillos/{id}` solo mueve). Si la separación pasa de la del artefacto, avisa y no bloquea. «Volver al artefacto» deshace los ajustes de un muro.
- **Reglas fijadas en la revisión** (se aprueban con la tabla [Δ]):
  - La separación se reparte sobre el **muro recto completo**, aunque se haya trazado en varios tramos. El mismo muro da lo mismo en 1, 2 o 3 trazos, y partirlo no cambia nada.
  - Una puerta o ventana **corre** el castillo al borde libre más cercano; no lo quita.
  - **Un castillo por lugar**, también cuando un muro interior llega a la mitad de otro sin partirlo.
  - Cada castillo se mide y se paga **por el punto donde está parado**: su alto, su concepto y la losa donde arranca. Un muro que cruza de 3.00 a 4.20 reparte su acero entre los dos.

## Capas: el diseño (A1e)
Lista ordenada por cara (interior y fachada). El artefacto las trae puestas y un muro puede cambiar las suyas, hasta «Volver al artefacto». Cada capa lleva uno o varios conceptos por banda de altura (pintura Titan es uno; Comex son sellado, 1ª y 2ª mano).

**Lo que dice el presupuesto real** (las 7 casas de `1-mundo/fuentes/programa/PROGRAMA_ZAFIRO/Hoja1.csv`):
- **El concepto de +3.00 cobra solo lo que pasa de 3.00 m**, como F1 en fachada (D-656): en planta baja, Zafiro Plus trae 270 m² de repellado a 3.00 y 21 m² a +3.00.
- **Fina y pintura cubren la misma cara; el repello cubre más.** Bajo mármol o azulejo va repello, sin fina ni pintura. En Jade cuadra exacto: 593.34 − 523.59 = 69.75 m² = 35.29 + 34.46 de mármol.
- **La fachada se mide desde la calle:** la de planta alta es toda +3.00.
- **La partida sale de la rama:** la planta va en el capítulo o en el sufijo (PB, PA, AZ), y la fachada en una rama que la nombra o en la única partida del concepto. La única duda en las 7 casas es `ALB-01010` en Diamante con chimenea, que está dos veces en planta baja.

**Reglas:**
1. Cada cara mide su largo **a paño**: más por fuera de una esquina, menos por dentro, y se corta donde llega otro muro.
2. Cada pedazo de cara es del nivel al que da. Por encima de su techo es del nivel que arranca ahí y, si no hay, es fachada. El cubo de una escalera es interior.
   - **El canto de la losa se aplana donde se ve:** en la fachada, donde un nivel alto asoma en otro más bajo y en el cubo de la escalera. Así un cuarto mide de piso a techo (D-662) y un muro de doble altura mide corrido, igual que a mano.
3. La banda se mide por dentro desde el piso del nivel, y por fuera desde la calle. En planta baja, un lado con punto de nivel exterior arranca en la banqueta, igual que «Fachada por bandas» (D-656).
4. Puertas y ventanas restan en las dos caras. Castillos y cadenas no: también se aplanan.
5. Donde el cuarto lleva azulejo o mármol, hasta esa altura solo queda el repello. El espacio conserva piso, plafón y zoclo. **Ningún m² se paga dos veces.**
6. Si un concepto tiene dos partidas posibles, no suma hasta elegir una, una sola vez por obra.
7. Un artefacto sin capas no cuenta acabados: lo ya trazado no cambia. Un muro ya trazado conserva la versión de su artefacto; para que tome las capas se actualizan todos los de la hoja de una vez.
8. Un revestimiento dibujado sobre el muro (0125) sigue contando por su línea; en su tramo y hasta su altura solo queda el repello.
9. Bajo una losa inclinada cada banda se mide a lo largo de la cara, no con la altura media.

**Lo que da** la misma casa de prueba (losas de 0.25 y 0.12), con repello, fina y pintura Titan en las dos caras. Medido por HTTP y comparado con un cálculo aparte:

| Dónde | m² de cada capa |
|---|---|
| Interior planta baja: hasta 3.00 y +3.00 | 246.60 y 32.88 |
| Interior planta alta: hasta 3.00 | 246.60 |
| Fachada: hasta 3.00 y +3.00 | 139.80 y 190.64 (18.41 son del canto) |

Mampostería, castillos, cadenas y acero no se mueven. Los 13 renglones suman $216,278 a precios de Zafiro Plus.

| Si además… | Cambia a |
|---|---|
| Puerta de 0.90 × 2.10 entre los niveles 1 y 2 | Planta baja 242.82 |
| Ventana de 1.50 × 1.20 a 2.40 del piso, en la fachada del nivel 2 | Planta baja 245.70 y 31.98; fachada 138.90 y 189.74 |
| Ventana de 1.50 × 1.20 a 0.90 del piso, en la fachada del nivel 3 | Planta alta 244.80; fachada +3.00 188.84 |
| Baño con azulejo a 2.10 en el cuarto sur del nivel 1 | Azulejo 57.54; fina de planta baja 189.06; el repello no cambia |
| Losas de 0.20 | Planta alta 246.60; fachada +3.00 192.04 |
| Cubo de escalera de 2 × 4 m en una esquina del nivel 3 | Planta alta 229.05 y, a +3.00, 19.01 |
| Pretil suelto de 9 m por 1.20 | 10.80 por cara: por dentro en azotea, por fuera en fachada +3.00 |
| Banqueta a −0.30 junto a un muro de 4.00 m | Ese lado: 12.00 y, a +3.00, 1.20 |

**El usuario lo aprobó con la tabla de antes y después (2026-12-24):** la fachada de planta alta se cobra completa como +3.00; el cubo de la escalera se cobra como +3.00 en planta alta; y el canto de la losa se aplana donde se ve.

## Cada cosa en su partida: la regla (A1f)
El código buscaba la partida en el capítulo de la planta del plano, y las puertas, ventanas, muebles y acabados viven en capítulos propios (`CARPINTERÍA`, `CANCELERÍA`, `MUEBLES / ILUMINACIÓN`, `ACABADOS`). Ahora una sola regla, en el dominio, decide para todo lo que se traza. Gana la primera que aplique:

1. La partida desde la que se empezó a trazar, si es del mismo concepto.
2. La elegida a mano en «Elige su partida», por concepto y planta.
3. La de la rama asignada al espacio y, si no hay, la de la rama de su losa.
4. La única partida del concepto, aunque su rama nombre otra planta: en Zafiro Plus, `CARPINTERÍA PB` trae las puertas de toda la casa. La excepción es cimentación: lo que no está justo encima no cae ahí callado, se pregunta.
5. La de fachada, solo para las caras de muro que dan a la calle.
6. Las de su planta y, entre varias, la que nombra la altura de su losa.
7. Si queda duda no suma: pregunta entre cuáles y dice por qué.

«pza», «sal» y «salida» son la misma unidad. Solo compiten las partidas que ya tienen actividad en la obra. Castillos, cadenas, acero y capas dan lo mismo que antes.

- **Salidas de instalación:** la tubería se mide en la losa donde **arranca** su nivel, igual que el acero del castillo. Van a la losa de arriba las de centro, arbotante, spot de plafón, minisplit, TV aérea y paneles solares; el centro de carga, el spot de escalera, la ranura, el cableado, la placa y el mueble se quedan en su nivel.
- **Variante de la salida:** entre las del catálogo gana la que tiene partida en su lugar; luego la que cuenta en otro lado como única partida; si ninguna, la primera. Lo que elige una persona no se cambia, y una salida guardada conserva la suya con un aviso si hay otra mejor.

| Lo que se traza (casa de dos plantas, por HTTP) | Antes | Con A1f |
|---|---|---|
| 5 puertas de una sola partida | 0 | 5 |
| Ventanas con una partida por planta | 0 y 0 | 1 y 2 |
| 3 muebles de una sola partida | 0 | 3 |
| Tubería de contactos: planta baja; planta alta sobre 3.00 y sobre 4.20 | 0; 0 y 0 | 3; 2 y 1 |
| Cableado y placas, planta baja y planta alta | 0 y 0 | 3 y 3 |
| Salidas de centro: bajo 3.00, bajo 4.20 y planta alta | 0, 0 y 1 | 2, 1 y 1 |
| Llave de nariz de planta baja; su ranura | 0; 1 | 1; 2 |
| Piso de un baño por planta | 85.84 m² en planta baja | 42.92 en cada planta |
| Azulejo de esos baños | 102.39 m² en una sola planta; cuál, cambiaba de una vez a otra | 52.68 y 49.71 |
| Contacto trazado desde la partida de la losa 4.20 | 0 | 1 |

**Comprobado en las cuatro casas de dos plantas** (Zafiro Plus, Diamante con y sin chimenea y Oro), trazando completo lo que su presupuesto trae: 985 de 985 partidas reciben lo suyo y ninguna recibe de más; en las 208 salidas de cada casa, ninguna cae en otro lado. El usuario aprobó la tabla el 2026-12-24.

## Instalaciones (D1, I1 e I2)
- **Una salida contaba dos veces** (corregido con D1). La pantalla no dejaba guardar un punto sin partida, y ese enlace se quedaba al volverlo salida: un punto guardado en la ventana `CAN-01` y vuelto llave de nariz dejaba `CAN-01` en 1. Con 14 salidas y recorridos al azar en Zafiro Plus quedaban mal 29 de 389 partidas ($25,412.84); ahora, ninguna. Lo guardado antes no cambia solo: sale en «N salidas también cuentan en otra partida» y alguien decide.
- **Un WC eran dos puntos y unos 22 clics;** con I1 es uno. Los 43 muebles salen de los conceptos del presupuesto y se cargan **por validar**; el recorrido de cada servicio sale con el mueble y solo cuenta lo que pasa de lo que su salida ya incluye.
- **La línea principal no se medía** (I2): eran 34 partidas en las siete casas, de $8,353.69 a $11,641.83 por casa. Se traza por planta y cuenta una vez la más corta que cubre su largo; si ninguna alcanza, cuenta la más larga y dice cuántos metros faltan, sin inventar otro concepto. Con ella, el tubo de cada mueble termina en la línea y no en la toma: con los muebles repartidos al azar, lo que se contaba de más baja de 565–702 m a 94–185 m por casa. Una obra sin líneas queda igual.
- Colocar el número correcto de muebles reproduce de 93.5 a 99.9 % del costo de instalaciones de las siete casas. Las diferencias vienen de los presupuestos.
- **El desagüe del mini split salía de 4"** (corregido con MS1): el catálogo lo pide de 1/2" (`ISN-01130` a `ISN-01133`) y su salida ya trae 6 m, que no se le restaban. En las casas de prueba, 6.54 m de 4" quedaron en 0.54 m de 1/2", y 15.85 en 9.85. Lo que pasa de 6 m va en `EJ-877` (PVC HD 1/2"). El usuario aprobó las cantidades el 2026-12-31. **Después será de 3/4":** falta que registre el tubo PVC HD de 3/4" y sus salidas; `EJ-878` ya lo espera, sin insumo.

## Vano completo (A3)
**Pedido del usuario (2026-12-30):** «Si, empieza el vano completo». A la pregunta de si donde hay marco de cantera se cuenta también la boquilla de fachada: «Si, y hay que dejar uno para el interior como en zafiro».

- **Antes no se medía nada de esto:** boquilla, marco y sellado son de $31,987 a $70,823 por casa (2.2 % en promedio) y colocar una puerta o ventana sumaba $0.
- **Tres tipos:** «Marco solo en fachada» (el que se propone), «Marco también por dentro» y «Sin marco». La boquilla cuenta en los tres, también debajo del marco. El sellado mide lo mismo que su marco. El durmiente y su sellado vienen apagados.
- **Cada cara a su partida:** lo interior va a la partida de su planta y lo de fachada a la única cuya rama nombra la fachada. Una puerta entre un cuarto y la calle cuenta las dos.
- **El marco por dentro solo tiene partida en Zafiro.** En las otras seis casas ese renglón sale en «Sin sumar» con «Falta la partida», y cuenta en cuanto se pone con «Elegir del catálogo».

| Casa | Cuatro vanos por planta | Con una puerta más, con marco por dentro |
|---|---|---|
| Zafiro | $6,639.17 | $9,389.20 |
| Rubí y Jade | $6,639.17 | $7,291.97 |
| Zafiro Plus, los dos Diamante y Oro (dos plantas) | $13,278.35 | $13,931.15 |

Los cuatro: puerta interior de 0.90 × 2.10, ventana de fachada de 1.20 × 1.20, puerta de fachada de 0.90 × 2.10 y otra ventana de fachada sin marco. Antes, $0 en las siete.

- **La losa llegaba tarde** (corregido con A3): al borrar o cambiar una losa, los acabados del muro se quedaban como estaban hasta el siguiente cambio en un muro; en Zafiro, 6 de 12 partidas. Las cantidades finales no cambian.
- **La boquilla de la corona del pretil no la mide nada todavía** (de 24 a 124 m por casa, y 98 m más en planta alta de los dos Diamante).
- **Por decidir: esos 98 m están en el libro de vanos y son del pretil.** `UNIDADES-ORO-Y-CONTRASTE.md` los pone en MARCOS EXTERIORES porque la boquilla fina lleva la clave de fachada. Pero `ACA-01051` y `ACA-01071` (filas 1930 y 1938 en Diamante −; 2433 y 2441 en Diamante +) miden lo mismo que el chaflán del pretil de esa planta (`ALB-03020`, 98 m), y la mano de obra de `ACA-01051` es `MOA-00213`, «MO BOQUILLA GRUESA PRETIL». No se cambió ningún libro.

## Lo medido al momento (F1)
**Aprobado por el usuario (2026-12-31):** «Aprobar dibujos y tabla». Varios gestos guardaban cantidades viejas hasta que alguien sincronizaba. Ahora la obra se rehace en el mismo gesto.

| Cuando… | Antes | Ahora |
|---|---|---|
| Se mide el muro de planta baja de Diamante con chimenea (216.09 m², $83,626.83) | En 4 de 10 obras cayó en FORJADO DE CHIMENEA | Siempre en ESTRUCTURA PB |
| Se corrige la escala y 10 m pasan a 12 m | Piso del cuarto 42.92 m² | 62.30 m² |
| Esa escala, castillos cada 3 m en un muro de 9 m | 4 | 5 |
| Esa escala, con una puerta puesta | Se corre sobre su muro | Se queda en su lugar |
| Separación de castillos de la obra de 3 a 1.5 m | 4 castillos | 7 |
| Se confirma un cuarto como baño | Piso 0 | 42.92 m² |
| Nivel exterior a −1.20 | Pintura de fachada 330.44; repello y fina 190.64 m² | 341.33 y 201.53 m² |

- Las siete casas con su presupuesto completo miden lo mismo. En dos casas, seis calibraciones al azar y el regreso a la escala de partida no dejan nada viejo ni distinto.
- **Los m² viejos no se corrigen solos:** un cuarto dibujado o una subzona de antes se corrige al volver a calibrar su hoja.
- **Costo:** calibrar tarda de 1.0 a 1.5 segundos en la casa completa (antes, de 0.02 a 1.3), y confirmar un cuarto, 0.4 (antes, 0.05).
- **No sigue a la escala:** un cuarto de la red que quedó abierto, una subzona cuyo espacio perdió el contorno, y un castillo por separación que se quitó, que se recuerda por su número en el muro y no por su punto.

## Dibujo del plano (G1)
**Pedido del usuario (2026-12-30):** «hay que mejorar las representaciones gráficas». **Sobre la maqueta (2026-12-31):** «Mejora la representación de la puerta y de la ventana»; con ese cambio aprobó el diseño el mismo día.

- **Cada cosa se reconoce a la vista:** muros con la trama de su material, castillos macizos, muebles a su tamaño y recargados en el muro, salidas con su símbolo y color de especialidad, tuberías por servicio, losa solo con su contorno, y rótulos que no se enciman.
- **La puerta** lleva marco, hoja con su grueso y su giro. **La ventana**, marco, vidrio y sus hojas encimadas con la flecha de hacia dónde corren.
- **El vano elegido se ve de frente y en planta**, a la misma escala y alineado, con los lados que cuentan de boquilla, marco de cantera y sellado.
- **«Mostrar»** apaga lo que no se necesita. Muros y vanos no se quitan: se atenúan. Lo apagado no se elige, no se acota ni engancha, y al apagar una clase se suelta lo que estaba elegido de ella. Lo que se coloca o se busca con su clase apagada la prende.
- **Con el dedo** no se mueve lo que no está elegido: un toque lo elige y después se arrastra. Antes, un dedo que empezaba sobre un mueble lo movía sin querer.
- **Dato nuevo: cómo abre cada tipo de vano** (una hoja, dos hojas, corrediza, fija o de proyección; migración 0240). Se elige una vez en el tipo. Mientras no se elija, la puerta sale de una hoja y la ventana solo con su vidrio: no se inventa. En el catálogo, la puerta principal de las siete casas es de dos hojas (`CAR-02030`).
- **No cambia ninguna cantidad.** El punto que cuenta un mueble se queda donde se puso; solo el dibujo se recarga en el muro. Los tamaños de los muebles son usuales y solo sirven para dibujar.
- **Costo**, en una hoja de 800 trazos: abrir gasta 3 % más de procesador, y el plano aparece 0.17 segundos después; mover el plano gasta 4 % menos, y elegir un muro pasó de 42 a 51 milésimas.

## Hoja nítida al acercar (N1)
**Pedido del usuario (2026-12-31):** «revisamos la calidad de los pixeles sin sacrificar el rendimiento». **Aprobada** ese día: «Si y en paralelo vamos proponer imprimir planos constructivos».

- **Por qué se ve borrosa:** el PDF se convierte una vez en imagen, al doble de su tamaño, y al acercar se estira esa imagen.
- **Qué cambia:** cuando la vista se detiene, solo la parte que se ve se vuelve a dibujar desde el PDF, encima de la imagen de siempre. Al mover el plano no se espera nada.
- **Qué no cambia:** escala, trazos y cantidades. La medida con que se convierte el PDF (`ESCALA_PDF`) define las coordenadas de todo lo trazado y no se toca.
- Solo mejora las hojas en PDF.
- **Velocidad:** abrir, mover y acercar tardan lo mismo que antes, dentro de lo que varía la medición. El detalle tarda 0.05 s en una hoja normal y 0.34 s en una muy cargada (0.15 y 0.58 s en pantallas de alta resolución), y mientras tanto se puede seguir trabajando.
- **Memoria:** recién acercado, de 102 a 385 MB más en una hoja normal y de 635 a 824 en una muy cargada; a los 15 segundos, de 94 a 410; cuando el equipo pide memoria, de 16 a 108. En celular y tableta el detalle es la mitad de grande. No se probó en un iPhone o iPad de verdad.

## Láminas constructivas (L1)
**Pedido del usuario (2026-12-31):** «vamos proponer imprimir planos constructivos». **Sobre la muestra:** «Si, aprobar las seis láminas».

- **Seis láminas:** albañilería, puertas y ventanas, acabados, eléctrica, hidráulica y sanitaria. PDF en doble carta o 90 × 60 cm, a escala exacta.
- **Dicen lo mismo que el Cuantificador:** las tablas salen de las mismas cuentas; la lámina no mide. Las cantidades salen solo si se piden al imprimir; grosores, alturas y anchos salen siempre. Precios, nunca.
- **Lo que no está capturado se dice:** norte, circuitos, calibre, pendientes. Los ejes los propone el sistema y se corrigen.
- **Por ahora toda lámina es «Borrador».** Después: revisiones numeradas que emite Control de obra, código QR para saber si sigue vigente, logotipo y el pie de plano propio del cliente.
- **Ya se imprimen albañilería (ALB) y puertas y ventanas (VAN)**, con ejes, cotas, corte del muro, secciones de castillos y cadenas, y cada vano de frente. Los ejes y el norte de la hoja son datos nuevos (migración 0241); no entran en ninguna cantidad.
- **Un vano de fachada se ve desde afuera** solo cuando se sabe dónde queda la calle; si no, la lámina lo avisa. Con la hoja en espejo, las bisagras también se voltean.
- **Falta:** la hoja original tenue de fondo, un muro en diagonal (va sin eje y sin cotas, con aviso), cuántas hojas lleva una corrediza y el gas.
- El PDF se arma en el navegador (jsPDF con svg2pdf), todo en vector. Se descartó hacerlo en el servidor porque obligaba a repetir los dibujos.

**Segunda parte (PR 320, sin migración):** acabados (ACA), hidráulica (HID) y sanitaria (SAN). El usuario recibió el PDF en los dos papeles antes de mezclar.

- **Acabados:** piso, muro y techo de cada cuarto con su figura y su número, las capas en orden y una línea gruesa donde va azulejo. Los m² de un muro largo se reparten entre los cuartos que da cada tramo.
- **Agua y drenaje:** líneas principales, ramales con su diámetro, muebles y metros. Fría continua y caliente cortada, para distinguirlas en blanco y negro.
- **Agua caliente de un mueble:** además de lo conectado, cuenta el ramal caliente que termina a 30 cm o menos de él, porque una salida solo alimenta un recorrido y suele ser el frío.
- **La eléctrica está apagada** en la ventana: llega con los circuitos (I3). Dibujar hoy sus tubos sería dibujar una ruta que no se va a construir.

## Instalaciones por su camino real (I3 e I4)
**Pedido del usuario (2027-01-01):** «lo hidraulico va por las contratabes de la losa de cimentación y trabes de la losa también de gas y eléctricas, las eléctricas por mangeras poliducto flexibles entonces eléctricas en losa pueden ser en arco. También eléctricas hay que calcular por circuitos».

- **Hoy:** cada salida lleva su propio tubo hasta el origen, siempre por el eje de los muros (decisión del 2026-12-13), y no hay circuitos. Donde un muro topa a otro a la mitad, la red no se une y el tubo da la vuelta.
- **I3, luz:** cada salida pertenece a un circuito y su poliducto va a la caja más cercana de ese circuito, en arco por la losa. El tubo y el cable de más se calculan por circuito.
- **I4, agua y gas:** por el eje de las contratrabes (planta baja) o de las trabes (entrepiso); la línea principal se propone sola y los ramales son cortos. Drenaje: directo a su línea. Donde no hay contratrabe ni trabe dibujada, el tubo sigue el muro y la hoja lo avisa.
- Cambia solo la ruta: los muros y sus cantidades no se tocan, y lo que alguien ajustó a mano se queda.

| Casa de muestra de 8 × 11 m, 25 salidas (m) | Hoy | Propuesta |
|---|---:|---:|
| Manguera de 1/2" medida | 229.9 | 61.1 |
| Manguera de 1/2" de más | 141.5 | 2.0 |
| Cable del 12 de más | 119.8 | 0 |
| Cable del 14 de más | 134.6 | 0 |
| Agua fría | 29.6 | 20.8 |
| Agua caliente | 11.0 | 14.5 |
| Ramales de drenaje de 2" | 23.4 | 9.2 |

**Reglas aprobadas por el usuario (2027-01-01):** alumbrado, hasta 25 focos por circuito y planta, 15 A con cable del 14; contactos, hasta 10 por circuito, 20 A con cable del 12; cocina aparte; contacto de fuerza solo, 30 A con cable del 10; mini split solo, 2 × 15 A; TV y datos sin circuito. Cada parte enseña su tabla de antes y después antes de mezclarse.

**Para el eléctrico del usuario:** el presupuesto trae 5 pastillas de 30 A y 1 de 20 A por casa y ninguna doble además de la principal, y el cable del mini split no está en el catálogo. Ningún repositorio tiene un plano eléctrico ni un cuadro de cargas.

## Azulejo de todo el cuarto (AZ1)
Salió al revisar la lámina de acabados. El usuario aprobó la tabla del azulejo el 2026-12-31 («Ok») y la del acabado de muro el 2027-01-01 («Si»).

- **Qué pasaba:** cada lado de un muro guarda un solo cuarto. Si el muro se traza de una pieza y otros llegan a su mitad, los demás cuartos perdían esa pared, y a cada cara se le restaban todos los vanos del muro.
- **Qué cambia:** las paredes salen del contorno del cuarto. El resultado es el mismo con el muro de una pieza o partido.
- **Dónde:** el azulejo siempre; el acabado de muro del tipo de espacio, solo en muros sin capas. Los muros con capas ya medían completo.
- Una obra ya trazada se corrige sola con el siguiente cambio en su plano.

| Casa de prueba de 8 × 11 m, 13 muros largos (m²) | Antes | Ahora |
|---|---:|---:|
| Azulejo del baño, hasta 2.10 m | 8.51 | 14.55 |
| Azulejo de la cocina, hasta 1.20 m | 7.86 | 11.64 |
| Acabado de muro sin capas, los seis cuartos | 152.68 | 192.73 |

## Propuesta de autorización
| Artefacto | ¿Se traza? |
|---|---|
| En diseño o con clave propuesta | No; aparece apagado y dice qué falta |
| Autorizado (validado y con clave definitiva de Control de obra) | Sí |
| Autorizado y ajustado en planta | Sí |
| Autorizado con versión nueva en revisión | Sí, con la última versión autorizada |
| Muros ya trazados con uno sin autorizar | Se conservan y avisan; no se trazan más |

Maqueta: `3-historia/mockups/niveles-castillos-y-capas.png` (ejemplo simplificado con las losas de Zafiro Plus).

## Abierto
- **Trazar muros seguidos** (corregido con A1e): la cadena avanzaba hasta que respondía el servidor y el siguiente muro salía del punto anterior si se daba el clic antes. Ahora avanza con el clic y los guardados van en fila. Venía de la red de muros (PR 240) y hacía fallar a ratos la prueba `zz-castillos-de-la-red`: una prueba que falla a ratos puede ser un error del producto.
- **Pintura de planta alta en Zafiro Plus, por revisar:** trae los mismos m² que Oro 4.01 (muro 414.16 y plafón 108.54), y su fina es de 247 y 73. En las otras plantas fina y pintura van iguales o cerca, así que parece copiada: 167.16 y 35.54 m² de más, $8,741 por casa. Son las filas 1284 y 1285 de `Hoja1.csv`; no se corrigió nada.
- Un muro que termina a la mitad de otro no forma la T solo: hay que usar antes «Partir tramo». Sin eso, el muro que llega mide medio grosor de más (0.075 m por su alto); el azulejo y el acabado de muro ya no dependen de la T (AZ1). Hacerlo automático cambia cantidades: va en su propia fase.
- **Las capas de un muro que pasa por varios cuartos** caen todas en la partida de uno solo. El total está bien; falta repartirlo.
- **Esquina saliente:** el azulejo y el acabado de muro del tipo de espacio se miden de nodo a nodo, así que a cada lado de la esquina le falta medio grosor (0.90 m² en la estancia de la casa de prueba). Las capas sí la miden completa.
- «Sin sumar» no trae el botón para poner el concepto en la obra. Al ponerlo con «Elegir del catálogo» nace sin rama ni nivel: las capas ya lo reconocen y, con A1f, todo lo demás.
- **Mini split de 3/4":** el usuario lo cambiará después (2026-12-31). Falta registrar el tubo PVC HD de 3/4" y sus salidas en el catálogo.
