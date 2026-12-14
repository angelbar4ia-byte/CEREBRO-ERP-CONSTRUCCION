# Plan: solicitud de cambio y ampliación de volúmenes desde el Cuantificador

```
órgano:     plan para que el residente pida cambios y ampliaciones de volúmenes desde el Cuantificador
capa:       III — Historia
pregunta:   ¿cómo pide el residente más volumen o una ampliación, quién la autoriza y qué genera para compras y para el ERP?
tiempo:     se planeó así
corte:      2026-12-14
verificado: borrador contra CONTROL-AVANCE main 62b52e57 (control de cambio 0049, cotización al cliente, Cuantificador D-659); nada construido
```

**Estado:** BORRADOR (2026-12-14). Nada de esto se ha construido. Se aprueba por fases.

## Qué se quiere
Que el residente pueda pedir, desde el Cuantificador, un cambio o una ampliación de volúmenes del proyecto, y que lo autorizado:
1. se construya con la cantidad correcta,
2. genere la **ingeniería de lo nuevo para compras**,
3. entre al ERP lo que hoy no tiene control (cambios y extraordinarios que se manejan fuera).

## Decisiones del usuario (2026-12-14)
- **Alcance: todo.** Más cantidad de lo existente, partidas nuevas del catálogo, trabajo fuera de catálogo, sustituciones y **ampliación de construcción** (m² nuevos).
- **Captura: ambas.** Trazar o medir sobre el plano en modo «Solicitud», o teclear la cantidad adicional por concepto.
- **El proyecto no cambia hasta autorizar.** `cant_base` sigue siendo la cantidad del proyecto y no se falsea; al autorizar se sube el techo (`cant_autorizada`) o se da de alta lo nuevo.
- **Autoriza Control de obra, con causa e impacto.** Mismo par que hoy: el residente pide, Control autoriza y captura la orden de cambio.

## Lo que ya existe y se reutiliza
- **Control de cambio** (migración 0049, `domain/obras/control_cambio.py`, `gestionar_control_cambio.py`, `/control-cambio`): cuatro tipos (`extra_catalogo`, `fuera_catalogo`, `sustitucion`, `alta_catalogo`), solicitar (residente) y resolver (Control), con efecto al autorizar y orden de cambio obligatoria. Tolerancia por obra (`tolerancia_extra_pct`, hoy 20 %).
- **Comprobación del excedente** (`comprobar_excedente.py`): lo ejecutado de más se valida como control de cambio o se declara pérdida.
- **Cotización al cliente** de lo que la obra modificó (`cotizacion_al_cliente.py`; D-531 a D-533): factor 0.7, precio por m² 17,000 editable, IVA aparte.
- **Cuantificador D-659**: concepto → elemento → artefacto; cantidades solo por `aportes.py`; aceptación por parte; versiones de prototipo; Control de obra autoriza conceptos y claves por bandeja, no se inventan.
- **Ingeniería** (`domain/ingenieria`, matriz completa) y la explosión de insumos del presupuesto.

## Lo que falta (huecos)
1. El control de cambio hoy se pide **con números tecleados**; no hay vínculo con el plano ni con los elementos del Cuantificador.
2. No existe una **solicitud con varias líneas con ubicación** (qué muro, qué losa, en qué nivel) ni su vista de diferencia contra el proyecto.
3. Al autorizar no se **calcula la ingeniería de la diferencia** (insumos, materiales, mano de obra) ni se manda a compras.
4. La **ampliación de construcción** no está ligada al Cuantificador: hoy se cotiza por m² sin cuantificar sus volúmenes.
5. Los extraordinarios y cambios que se manejan en otro lado (app de extraordinarios, B-107/B-111) **no entran al ERP** con la misma trazabilidad.

## Diseño propuesto
**Principio:** la solicitud es una capa sobre el Cuantificador, no una edición. Nada toca `cant_base`, el árbol de la obra ni el presupuesto hasta que Control autoriza.

- **Solicitud** = encabezado (obra, nivel, motivo, causa propuesta, quién pide) + **líneas**. Cada línea: tipo (los cuatro actuales + `ampliacion`), concepto, cantidad solicitada, unidad, ubicación (trazo/elemento/nivel/zona cuando se traza), justificación, evidencia (foto/plano).
- **Captura por plano (modo «Solicitud»):** el residente traza o mide como siempre, pero lo que traza cae en una capa de solicitud. Las cantidades salen **solo por `aportes.py`** con las mismas reglas del proyecto; la solicitud guarda la diferencia por concepto.
- **Captura tecleada:** concepto + cantidad adicional + justificación, sin plano.
- **Vista de diferencia:** por concepto, proyecto vs. proyecto + solicitud, con costo estimado. Reusa la vista de diferencias de la aceptación por parte (4.1).
- **Conceptos nuevos:** si el trabajo no tiene concepto, Control de obra lo autoriza por la bandeja; el residente no inventa claves ni conceptos.
- **Autorizar:** Control captura causa (las nueve), impacto y orden de cambio. El efecto es el de hoy (subir `cant_autorizada`, dar de alta la actividad, sustituir) más lo nuevo: **generar ingeniería** y **registrar en el ERP**.
- **Rechazar o devolver:** queda el rastro; no se pierde la captura del residente.

## Fases propuestas
| Fase | Qué | Tamaño |
|---|---|---|
| S0 | Cerrar el modelo en el cerebro: decisiones D-6xx, glosario (solicitud de cambio, línea, ampliación), mapa de impacto del código | S |
| S1 | Solicitud con líneas tecleadas: tablas de encabezado y líneas, endpoints, pantalla del residente y de Control; reusa `ResolverControlDeCambio` | M |
| S2 | Captura desde el plano (modo «Solicitud»): capa de trazos de solicitud, cantidades por `aportes.py`, vista de diferencia | L |
| S3 | Autorización con efecto completo, causa e impacto, rastro; reglas de tolerancia y de partes ya autorizadas | M |
| S4 | **Ingeniería de la diferencia para compras:** insumos y materiales del delta autorizado, lista de compras / requisición | M |
| S5 | **Ampliación de construcción:** cuantificar los m² nuevos (árbol propio o versión), presupuesto de la ampliación y cotización al cliente (precio por m² pactado) | L |
| S6 | **Entrada al ERP de lo que hoy no tiene control:** puente con la app de extraordinarios (B-107, B-111) | por definir |

S1 a S3 son el núcleo. S4 depende de cómo hoy se calculan insumos y compras. S5 y S6 se deciden después de S1.

## Reglas que no se rompen
- Las cantidades se escriben solo desde `domain/cuantificacion/aportes.py`.
- `cant_base` no se falsea; el techo autorizado es `cant_autorizada`.
- Control de obra autoriza; no se inventan claves ni conceptos.
- Si cambia un número de la prueba de referencia, se entrega tabla de diferencias y el usuario la aprueba antes de mezclar.
- Las pruebas no se saltan ni se ponen en cuarentena.

## Preguntas abiertas
1. **Ingeniería para compras:** ¿qué producto debe salir? ¿Lista de insumos del delta, requisición por proveedor, o la matriz completa de ingeniería? ¿Hoy cómo se hace la compra de un extraordinario?
2. **El ERP sin control:** ¿se refiere a la app de extraordinarios (OT, subcontratos) o a otro sistema? ¿Se reemplaza o se conecta?
3. **Ampliación:** ¿una ampliación es una obra aparte (árbol propio) o una extensión de la obra existente? ¿Siempre cotiza al cliente por m² pactado?
4. **Tolerancia:** ¿el residente puede subir cantidad dentro de la tolerancia (20 %) sin solicitud, como hoy, o toda diferencia con el proyecto pasa por solicitud?
5. **Montos:** ¿sobre cierto impacto se pide un segundo aprobador (superintendente o dirección)?
6. **Evidencia:** ¿qué debe adjuntar el residente (foto, plano marcado, nota)?
7. **Partes ya autorizadas:** si el residente pide más cantidad de una parte ya aceptada, ¿la solicitud la reabre o convive con ella?
