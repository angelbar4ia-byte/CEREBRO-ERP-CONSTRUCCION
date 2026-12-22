# Plan: artefactos del Cuantificador (A1 a A5)

```
órgano:     plan para que los artefactos sean el centro del Cuantificador
capa:       III — Historia
pregunta:   ¿qué le falta al artefacto para que lo trazado llegue completo y bien medido al presupuesto, y en qué orden se construye?
tiempo:     se planeó así
corte:      2026-12-22
verificado: contra CONTROL-AVANCE main PR 285; las cantidades de «Lo que se midió» salen de pruebas por HTTP contra Postgres con muros de ejemplo, no de una obra
```

**Pedido del usuario (2026-12-21):** «Me interesa los artefactos analizalo, esto tiene que ser el exito del modulo de cuantificación, de ser necesario tambien elementos pues son complementarios».

**Estado:** A1 construida y mezclada (PR 284 y 285, sin migración y sin cambiar cantidades). Lo demás está **propuesto y espera al usuario**; todo lo marcado [Δ] cambia cantidades y necesita su tabla aprobada antes de mezclar.

## Fases
| Fase | Qué | Estado |
|---|---|---|
| **A1** | Muro completo: costo por m² del artefacto (PR 285); rastro por artefacto y «lo que no está sumando», con motivo y qué hacer (PR 284) | ✅ mezclada |
| **A1c** [Δ] | Solo se traza lo autorizado; los castillos del artefacto se ponen en la red y se editan en planta; el acero del castillo llega a la losa donde arranca; `m` y `ml` son la misma unidad | propuesta |
| **A1d** [Δ] | Niveles y losas: cada losa es techo del nivel de abajo, piso del de arriba y partida del presupuesto | propuesta |
| **A1e** [Δ] | Acabados del muro por capas ordenadas e intercambiables | propuesta |
| **A2** | Artefacto general: cualquier familia a partir de elementos y reglas | después |
| **A3** | Familias nuevas, una por una: losa con trabes, cimentación, instalaciones editables | después |
| **A4** | Elementos que faltan: bastón, contención, block hueco | después |
| **A5** | Artefacto en obra: el residente reporta avance por artefacto | después |

## Decisiones del usuario (2026-12-22, D-661)
- **Castillos, dos escenarios:** el artefacto está correcto, pero en planta se puede **mover, eliminar, crear y cambiar de tipo** cada castillo.
- **Acabados:** salen principalmente del **artefacto, por capas** (capa 1 repello, capa 2 fina, capa 3 pintura…), **intercambiables**; se pueden agregar otros acabados con elementos.
- **Un artefacto no autorizado no se puede trazar.** Autorizado = **diseñado y codificado**. Los artefactos son dinámicos y ajustarlos no les quita la autorización.
- **Niveles:** planta alta tiene dos desniveles (losa de entrepiso de 3.00 y de 4.20) y la azotea igual. El usuario piensa en un indicador y creador de niveles en Trazo, donde en cada nivel se elige en qué plano se trabaja, y pidió una propuesta.
- **Quién planea y quién ejecuta:** la sesión principal planea, analiza y revisa; el código lo escribe un agente ejecutor fijado a la versión que indicó el usuario. No usar un alias genérico: puede resolver a otra versión, como pasó en A1.

## Lo que se midió (hoy contra lo que quedaría)
| Caso | Hoy | Quedaría | Causa |
|---|---|---|---|
| Acero de 5 castillos, con las partidas como en Zafiro Plus | 0 pza (falta partida), en planta baja y en planta alta | 5 pza | El concepto se busca en el nivel del muro; el presupuesto lo tiene en la losa donde **arranca** el castillo: `LOSA CIMENTACIÓN`, `LOSA ENTREPISO 3.00` o `4.20` |
| Muro de 9 m en la red con artefacto «K-2 cada 3.00» | 2 K-1, 6 m | 4 K-2, 12 m | La red usa la regla de la hoja (`muro_castillo_reglas`) y no el artefacto; suelto sí da 4 K-2 |
| Muro de 10 m sobre la losa de 4.20, techo parejo a +7.45 | 42.0 m² | 30.0 m² | Un nivel tiene un solo piso (`cota_piso_m`) |
| Muro de 10 m en el desnivel, planta alta con los dos pisos capturados a mano | 42.0 m² | 30.0 m² | Arranca en el piso bajo; planta baja ya lo midió hasta la losa alta |
| 5 castillos de ese muro, en planta baja | 15 m | 21 m | La mampostería sube a 4.20 (cuerpo y enrase) y los castillos se quedan en 3.00; el rastro también muestra 30 m² y no 42 |
| Losa de 4.20 dibujada **después** del muro de 10 m | 30.0 m² | 42.0 m² | La altura solo se toma al trazar o al pulsar «Aplicar al muro» |
| La misma cadena en barda (6 `ml`) y cimentación (10 `m`) | 10 m | 16 m | La unidad se compara como texto |

Metros cuadrados antes de descontar vanos y castillos. Correcto hoy y no se toca: muro trazado con la losa ya dibujada toma 3.00 o 4.20; castillos puestos o movidos a mano sobreviven al recalcular.

## Propuesta de niveles: «cada losa es techo, piso y partida»
- **El nivel sigue siendo el del presupuesto.** Planta alta es uno solo; no se parte en dos. El presupuesto real ya lo tiene así: `LOSAS PB` trae dentro `LOSA ENTREPISO - 3.00` y `- 4.20`, y lo mismo las instalaciones (SAN, HID, ELÉCTRICA y GAS LOSA ENTREPISO 3.00 y 4.20).
- **Barra de niveles en Trazo como indicador y creador:** «+ Nivel» da de alta y ahí se elige la hoja; un nivel tiene varias hojas. Planos muestra y edita los mismos datos.
- **Los pisos no se capturan:** salen de las losas del nivel de abajo (3.00 + 25 cm = +3.25; 4.20 + 25 cm = +4.45). Se alinean las dos hojas una vez con dos puntos (`alineacion_de_hojas`, hoy solo entre hojas del mismo nivel). Sin losa dibujada, el piso se traza a mano.
- **Regla de altura:** un muro arranca en el piso más alto de sus dos lados y llega a la losa más alta de sus dos lados. Así el muro del desnivel se mide una sola vez entre las dos plantas.
- **Cada losa elige su partida** al dibujarse (se sugiere por nombre). A ella llegan el acero de los castillos que arrancan ahí y sus instalaciones.
- **Al dibujar o cambiar una losa, los muros de abajo y de arriba se actualizan solos**, salvo un alto puesto a mano, y se avisa cuántos cambiaron.

## Propuesta de castillos
- El artefacto pone los suyos (tipo y separación) como castillos reales de la red, no como estimación; en un nodo compartido queda **uno solo** (el de mayor sección si los artefactos difieren).
- En planta: mover, quitar, agregar y **cambiar de tipo** (hoy la API no lo permite: `PATCH /castillos/{id}` solo mueve). Si la separación pasa de la del artefacto, avisa y no bloquea. «Volver al artefacto» deshace los ajustes de un muro.

## Propuesta de capas
- Lista ordenada por cara (interior y fachada); cada capa lleva uno o varios conceptos (pintura Titan es uno; Comex son sellado, 1ª y 2ª mano). El artefacto las trae puestas y un muro puede cambiar las suyas.
- **Bandas de altura:** el concepto de +3.00 cobra solo lo que pasa de 3.00 m, como F1 en fachada (D-656). El presupuesto de Zafiro Plus lo confirma: 270 m² de repellado a 3.00 y 21 m² a +3.00 en planta baja.
- **Sin doble cobro:** el artefacto pone los acabados del muro; el espacio conserva piso, plafón y zoclo.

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
- «Sin sumar» no ofrece «poner el concepto en la obra» (el flujo actual crea la partida sin nivel).
- El mensaje de «falta partida» dice que se agregue el concepto; con el acero de castillos sería un error, porque ya está en otra losa. Se corrige en A1c.
