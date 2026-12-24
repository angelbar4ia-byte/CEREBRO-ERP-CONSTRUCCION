# Plan: artefactos del Cuantificador (A1 a A5)

```
órgano:     plan para que los artefactos sean el centro del Cuantificador
capa:       III — Historia
pregunta:   ¿qué le falta al artefacto para que lo trazado llegue completo y bien medido al presupuesto, y en qué orden se construye?
tiempo:     se planeó así
corte:      2026-12-23
verificado: contra CONTROL-AVANCE main PR 285; las cantidades de «Lo que se midió» salen de pruebas por HTTP contra Postgres con muros de ejemplo, no de una obra; las de «Capas», de un prototipo de la regla y de la geometría de la casa de prueba, sin código en la aplicación
```

**Pedido del usuario (2026-12-21):** «Me interesa los artefactos analizalo, esto tiene que ser el exito del modulo de cuantificación, de ser necesario tambien elementos pues son complementarios».

**Estado:** A1 (PR 284 y 285), A1d (PR 286, migración 0214) y A1c (PR 287, 0219 y 0220) están **construidas y mezcladas**. El usuario confirmó los niveles 3, 4 y 5, las lanzó el 2026-12-22 («Lanza ambas partes») y aprobó su tabla de cantidades el 2026-12-23 («si apruebo»). **A1e se está construyendo** desde el 2026-12-23. Todo lo marcado [Δ] cambia cantidades y necesita su tabla de antes y después aprobada por el usuario antes de mezclar.

## Fases
| Fase | Qué | Estado |
|---|---|---|
| **A1** | Muro completo: costo por m² del artefacto (PR 285); rastro por artefacto y «lo que no está sumando», con motivo y qué hacer (PR 284) | ✅ mezclada |
| **A1c** [Δ] | Solo se traza lo autorizado; los castillos del artefacto se ponen en la red y se editan en planta, incluido el tipo; `m` y `ml` son la misma unidad, y `m²` y `m2` también | ✅ mezclada (PR 287) |
| **A1d** [Δ] | Niveles por altura de piso a techo (D-662): cada nivel es una losa con su número, plano, altura y partida; el muro toma la altura de su nivel y el acero del castillo llega a la losa donde arranca; el número de planta es de cada obra | ✅ mezclada (PR 286) |
| **A1e** [Δ] | Acabados del muro por capas ordenadas e intercambiables | en construcción: primero datos y reglas, luego pantallas; se mezcla con su tabla aprobada |
| **A2** | Artefacto general: cualquier familia a partir de elementos y reglas | después |
| **A3** | Familias nuevas, una por una: losa con trabes, cimentación, instalaciones editables | después |
| **A4** | Elementos que faltan: bastón, contención, block hueco | después |
| **A5** | Artefacto en obra: el residente reporta avance por artefacto | después |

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

## Capas: el diseño (A1e, en construcción)
Lista ordenada por cara (interior y fachada). El artefacto las trae puestas y un muro puede cambiar las suyas, hasta «Volver al artefacto». Cada capa lleva uno o varios conceptos por banda de altura (pintura Titan es uno; Comex son sellado, 1ª y 2ª mano).

**Lo que dice el presupuesto real** (las 7 casas de `1-mundo/fuentes/programa/PROGRAMA_ZAFIRO/Hoja1.csv`):
- **El concepto de +3.00 cobra solo lo que pasa de 3.00 m**, como F1 en fachada (D-656): en planta baja, Zafiro Plus trae 270 m² de repellado a 3.00 y 21 m² a +3.00.
- **Fina y pintura cubren la misma cara; el repello cubre más.** Bajo mármol o azulejo va repello, sin fina ni pintura. En Jade cuadra exacto: 593.34 − 523.59 = 69.75 m² = 35.29 + 34.46 de mármol.
- **La fachada se mide desde la calle:** la de planta alta es toda +3.00.
- **La partida sale de la rama:** la planta va en el capítulo o en el sufijo (PB, PA, AZ), y la fachada en una rama que la nombra o en la única partida del concepto. La única duda en las 7 casas es `ALB-01010` en Diamante con chimenea, que está dos veces en planta baja.

**Reglas:**
1. Cada cara mide su largo **a paño**: más por fuera de una esquina, menos por dentro, y se corta donde llega otro muro.
2. Cada pedazo de cara es del nivel al que da. Por encima de su techo es del nivel que arranca ahí y, si no hay, es fachada. Donde la losa topa con un muro que sigue subiendo, el grueso de la losa no lleva acabado. El cubo de una escalera es interior.
3. La banda se mide por dentro desde el piso del nivel, y por fuera desde la calle.
4. Puertas y ventanas restan en las dos caras. Castillos y cadenas no: también se aplanan.
5. Donde el cuarto lleva azulejo o mármol, hasta esa altura solo queda el repello. El espacio conserva piso, plafón y zoclo. **Ningún m² se paga dos veces.**
6. Si un concepto tiene dos partidas posibles, no suma hasta elegir una, una sola vez por obra.
7. Un artefacto sin capas no cuenta acabados: lo ya trazado no cambia. Un muro ya trazado conserva la versión de su artefacto; para que tome las capas se actualizan todos los de la hoja de una vez.
8. Un revestimiento dibujado sobre el muro (0125) sigue contando por su línea; en su tramo y hasta su altura solo queda el repello.
9. Bajo una losa inclinada cada banda se mide a lo largo de la cara, no con la altura media.

**Lo que debe dar** la misma casa de prueba, con niveles 1 a 4 y repello, fina y pintura Titan en las dos caras. El prototipo y la geometría medida aparte coinciden; en la fachada alta difieren 0.4 % porque el largo de cada cara es uno solo en toda la altura.

| Dónde | m² de cada capa |
|---|---|
| Interior planta baja: hasta 3.00 y +3.00 | 246.60 y 32.88 |
| Interior planta alta: hasta 3.00 | 246.60 |
| Fachada: hasta 3.00 y +3.00 | 139.80 y 173.40 |

| Si además… | Cambia a |
|---|---|
| Puerta de 0.90 × 2.10 entre los niveles 1 y 2 | Planta baja 242.82 |
| Ventana de 1.50 × 1.20 a 2.40 del piso, en la fachada del nivel 2 | Planta baja 245.70 y 31.98; fachada 138.90 y 172.50 |
| Ventana de 1.50 × 1.20 a 0.90 del piso, en la fachada del nivel 3 | Planta alta 244.80; fachada +3.00 171.60 |
| Baño con azulejo a 2.10 en el cuarto sur del nivel 1 | Azulejo 57.54; fina de planta baja 189.06; el repello no cambia |
| Losas de 0.20 | Planta alta 244.66; fachada +3.00 190.10 (18.64 son del canto) |
| Cubo de escalera de 2 × 4 m en una esquina del nivel 3 | Planta alta 229.05 y, a +3.00, 17.55 |
| Pretil suelto de 9 m por 1.20 | 10.80 por cara: por dentro en azotea, por fuera en fachada +3.00 |

**El usuario lo confirma en la tabla de antes y después:** la fachada de planta alta se cobra completa como +3.00; el cubo de la escalera se cobra como +3.00 en planta alta; y el canto de la losa se aplana con la fachada.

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
- **Pintura de planta alta en Zafiro Plus, por revisar:** trae los mismos m² que Oro 4.01 (muro 414.16 y plafón 108.54), y su fina es de 247 y 73. En las otras plantas fina y pintura van iguales o cerca, así que parece copiada: 167.16 y 35.54 m² de más, $8,741 por casa. Son las filas 1284 y 1285 de `Hoja1.csv`; no se corrigió nada.
- Un muro que termina a la mitad de otro no forma la T solo: hay que usar antes «Partir tramo». Sin eso, el muro que llega mide medio grosor de más (0.075 m por su alto). Hacerlo automático cambia cantidades: va en su propia fase.
- «Sin sumar» no ofrece «poner el concepto en la obra» (el flujo actual crea la partida sin nivel).
