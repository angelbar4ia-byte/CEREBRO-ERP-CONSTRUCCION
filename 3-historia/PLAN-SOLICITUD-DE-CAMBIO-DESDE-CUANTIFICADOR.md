# Plan: solicitud de cambio y ampliación de volúmenes desde el Cuantificador

```
órgano:     plan para que el residente pida cambios y ampliaciones de volúmenes desde el Cuantificador
capa:       III — Historia
pregunta:   ¿cómo pide el residente más volumen o una ampliación, quién la autoriza y qué genera para compras y para el ERP?
tiempo:     se planeó así
corte:      2026-12-14
verificado: S0 cerrada con las respuestas del usuario; contra CONTROL-AVANCE main 62b52e57 (control de cambio 0049, cotización al cliente, Cuantificador D-659); nada construido
```

**Estado:** S0 cerrada (2026-12-14, decisión D-660). **S1 a S6 construidas y mezcladas** (PR 268 a 271, 279, 278 y 280; migraciones 0198–0203, 0208, 0209 y 0210). Artefacto visible = PR 272.

## Qué se quiere
Que el residente pueda pedir, desde el Cuantificador, un cambio o una ampliación de volúmenes del proyecto, y que lo autorizado:
1. se construya con la cantidad correcta,
2. genere la **ingeniería de lo nuevo para compras**,
3. entre al ERP lo que hoy no tiene control (cambios y extraordinarios que se manejan fuera).

## Decisiones del usuario (2026-12-14, D-660)
- **Alcance: todo.** Más cantidad de lo existente, partidas nuevas del catálogo, trabajo fuera de catálogo, sustituciones y **ampliación de construcción**.
- **La solicitud es el SOV de obra.** Hoy un cambio se hace con un SOV (D-557 a D-559: lo llena el residente, `PRESUPUESTO.tipo = sov` con `causa_ajuste`; al llegar a Control de obra o Costos se hace el control de cambio). Ahora el SOV **lleva ingeniería** y es la solicitud; **al autorizarse se convierte en control de cambio.**
- **Causas:** las del control de cambio (nueve causas, `CausaRaiz`): mejora o necesidad de proyecto, cambio o petición del cliente, error de ejecución, omisión de proyecto o de presupuesto, etc. Quién paga sigue las reglas de D-559 (mejora: la empresa; error de ejecución: el contratista).
- **Captura: ambas.** Trazar o medir sobre el plano en modo «Solicitud», o teclear la cantidad adicional por concepto.
- **El proyecto no cambia hasta autorizar.** `cant_base` no se falsea; al autorizar se sube `cant_autorizada` o se da de alta lo nuevo.
- **Toda diferencia con el proyecto pasa por solicitud.** No hay tolerancia libre: el 20 % por obra (`tolerancia_extra_pct`) deja de ser un margen sin permiso. Cómo se retira (valor 0 por defecto, migración y CHECK) se resuelve en S3, no en S1.
- **Autoriza Control de obra, con causa e impacto.**
- **Ingeniería para compras: dos salidas.** Lista de insumos de lo adicional y requisición por proveedor.
- **Ampliación = extensión de la misma obra** (etapa o nivel nuevo en su árbol), con su causa; no es una obra aparte.
- **ERP externo.** El sistema que hoy no tiene control es **externo y el usuario no puede modificarlo.** ObraCtrl **entrega** datos (exportación o archivo); no escribe en él ni depende de él.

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
| S4 | **Ingeniería de la diferencia para compras:** lista de insumos del delta autorizado y requisición por proveedor | M |
| S5 | **Ampliación de construcción:** cuantificar los m² nuevos como extensión del árbol de la misma obra (etapa o nivel nuevo), su presupuesto y, si la causa es petición del cliente, su cotización al precio por m² pactado | L |
| S6 | **Entrega al ERP externo:** exportación de lo autorizado en un formato acordado con quien lo opera; solo salida | S |

S1 a S3 son el núcleo. S4 depende de cómo hoy se calculan insumos y compras. S5 y S6 se deciden después de S1.

## Reglas que no se rompen
- Las cantidades se escriben solo desde `domain/cuantificacion/aportes.py`.
- `cant_base` no se falsea; el techo autorizado es `cant_autorizada`.
- Control de obra autoriza; no se inventan claves ni conceptos.
- Si cambia un número de la prueba de referencia, se entrega tabla de diferencias y el usuario la aprueba antes de mezclar.
- Las pruebas no se saltan ni se ponen en cuarentena.

## S1 lista para lanzar: solicitud con líneas tecleadas
**Objetivo:** que el residente cree una solicitud (SOV de obra) con varias líneas tecleadas, la envíe, y que Control de obra la vea, la autorice o la rechace con el efecto que ya existe. Sin plano todavía (eso es S2).

**Alcance de S1**
- **Modelo:** encabezado de solicitud (obra, nivel y etapa opcionales, causa, motivo, quién pide, estatus) y **líneas** (tipo: `extra_catalogo`, `alta_catalogo`, `fuera_catalogo`, `sustitucion`; concepto o actividad; cantidad solicitada; unidad; justificación; adjunto opcional). Una solicitud agrupa varias líneas; hoy cada control de cambio es una sola. Decidir con el código si la solicitud **envuelve** los controles de cambio existentes o los **reemplaza** (el agente propone y justifica; no rompe `/control-cambio` ni las comprobaciones de excedente).
- **Flujo:** el residente solicita; Control de obra autoriza o rechaza y captura causa, impacto y orden de cambio; **al autorizar se aplica el efecto de siempre** (subir `cant_autorizada`, dar de alta, sustituir) con el mismo caso de uso `ResolverControlDeCambio`. El rechazo guarda el rastro.
- **Reglas:** `cant_base` no se toca; las cantidades de actividades solo se escriben por los caminos que ya existen (el Cuantificador por `aportes.py`); no se inventan conceptos ni claves: un trabajo fuera de catálogo se pide con descripción y Control lo da de alta por la bandeja.
- **Pantallas:** el residente crea y ve sus solicitudes; Control de obra ve la bandeja de solicitudes por atender, con el detalle por línea. Reusar los patrones de la pantalla de control de cambio actual.
- **Permisos:** solo el residente solicita; solo Control de obra autoriza (RLS como las demás tablas de obra).
- **Fuera de S1:** captura desde el plano (S2), cálculo de ingeniería y compras (S4), ampliación (S5), exportación al ERP (S6), retiro de la tolerancia libre (S3).
- **No cambian números de la prueba de referencia.** Si cambian, se entrega tabla de diferencias.
- **Verificación:** la de siempre (ruff, lint-imports, pytest completo con RLS, contrato y compatibilidad, tsc, eslint, vitest, E2E nuevo ×10, 6 checks de CI).

## Preguntas abiertas (no bloquean S1)
1. **Evidencia:** ¿qué debe adjuntar el residente (foto, plano marcado, nota)?
2. **Montos:** ¿sobre cierto impacto se pide un segundo aprobador (superintendente o dirección)?
3. **Partes ya autorizadas:** si el residente pide más cantidad de una parte ya aceptada, ¿la solicitud la reabre o convive con ella? (se decide en S2).
4. **Formato hacia el ERP externo:** ¿qué formato recibe (hoja de cálculo, CSV, API)? (se decide en S6).
5. **Retiro de la tolerancia libre:** ¿qué pasa con lo ya programado que hoy cabe dentro del 20 %? (se decide en S3).

## S1 construida (PR 268, migración 0198)

- **Envuelve, no reemplaza.** La solicitud (`solicitud_cambio` + `solicitud_cambio_linea`) queda encima del control de cambio. Al autorizar, el servidor abre un control de cambio por tipo de línea y los resuelve con `ResolverControlDeCambio` en una sola transacción: si uno falla, no queda nada aplicado. `control_cambio.solicitud_cambio_id` enlaza cada control con su solicitud. `cant_base` no se toca.
- **Reglas:** solo el residente solicita; Control de obra y el Super intendente autorizan o rechazan. Autorizar exige causa, impacto y orden de cambio; rechazar exige nota (CHECK en la base). Causa en dos niveles: el residente propone, Control confirma o corrige. «Más cantidad» es el total que se necesita (el techo nuevo), no la diferencia.
- **Fuera de catálogo:** se da de alta sin clave ni concepto, con precio 0 o el estimado del residente. Control arma su precio por el camino de siempre.
- **Pantalla** `/solicitudes-cambio` («Solicitud de cambio») para residente y Control. Sin pantalla móvil.
- **Referencia sin cambios.** Tolerancia libre sin tocar (S3).
- **Pendientes de decisión:** autorización parcial por línea (hoy es todo o nada); quién da precio a lo fuera de catálogo; evidencia (hoy referencia en texto); segundo aprobador por monto.
- **Latente, no de S1:** `ErrorDeControlDeCambio` no tiene handler, así que `POST /obras/{id}/controles-cambio` con datos inválidos responde 500 en vez de 422.

## Respuestas del usuario tras S1 (2026-12-14)

- **Autorización parcial: sí, por línea.** Control autoriza o rechaza cada línea; la solicitud queda parcial. Fase nueva (S3 o previa a ella).
- **Precio de lo fuera de catálogo:** lo pone Control de obra al autorizar; el estimado del residente es solo referencia.
- **Evidencia:** foto, plano marcado (el trazo de S2) y nota de texto. Foto exige subida de archivo (aún no existe; fase propia).
- **Segundo aprobador por monto:** no por ahora.
- **S2 lanzada** (captura desde el plano, modo «Solicitud»).

## S2 construida (PR 269, migraciones 0199 y 0200)

- **Modo «Solicitud»** en el Cuantificador, solo para el residente. Marca con polígono, rectángulo, línea o punto; las marcas caen en un **borrador** de la solicitud (uno por residente y obra) con su cantidad medida. Se envía a Control o se descarta.
- **Una marca no es un trazo.** Vive en `solicitud_marca`, sin enlace de cuantificación: no llega a `aportes.py`, ni a `actividad_matriz`, ni a «Medido contra la base». Mide con la misma fórmula que un enlace y la escala vigente del plano. Línea sobre unidad de área = longitud × altura (3 m por defecto, editable).
- **Total pedido** de «más cantidad» = (`cant_autorizada` o `cant_base`) + lo marcado, sin margen de tolerancia; se recalcula al enviar y al autorizar.
- **Partes ya aceptadas:** la solicitud convive, avisa y no reabre.
- **Referencia sin cambios.**
- **Pendientes:** Control no ve aún el aviso de parte ni «Ver en el plano» en la bandeja (S2.5); la escala no se congela en la marca hasta enviar; aviso de parte sin E2E; altura de muro por defecto por confirmar.

## S2.5 y autorización parcial por línea (PR 270, migraciones 0201 y 0202)

- **Parcial por línea:** Control autoriza o rechaza cada línea (rechazo con nota). El estatus de la solicitud se deriva: autorizada, rechazada o `parcial`. Solo las líneas autorizadas abren control de cambio, en una sola transacción. `cant_base` no se toca.
- **Causa, impacto y orden de cambio van por solicitud**, no por línea; se exigen solo si se autoriza algo. Una sola OC documenta la autorización.
- **Precio de lo fuera de catálogo:** lo fija Control al autorizar la línea (debe ser mayor que 0) y pasa a ser el `precio_destajo` de la actividad. La estimación del residente es solo referencia.
- **Bandeja de Control:** pestaña «Parciales», diálogo de decisión por línea, aviso de parte ya aceptada (en toda línea que toque una parte aceptada) y «Ver en el plano» (marcas en solo lectura).
- **`/controles-cambio`** con datos inválidos responde 422 (antes 500).
- **Referencia sin cambios.**
- **Riesgos:** el down de 0202 pierde el detalle por línea; `/resolver` sin precio en una línea fuera de catálogo responde 422 (revisar clientes externos); una solicitud resuelta no se vuelve a dividir.
- **Preguntas abiertas:** causa u orden de cambio por línea; si el aviso de parte debe limitarse a líneas con origen en el plano.

## S3 construida: retiro de la tolerancia libre (PR 271, migración 0203)

- **Techo de lo programable** = `cant_autorizada ?? cant_base`. Ya no hay margen del 20 %. Programar más exige una solicitud autorizada; el error remite a «Solicitud de cambio».
- **Lo ya programado dentro del 20 %** no se borra: queda en `actividad.cant_programada_respetada` (techo congelado). Un trigger impide que crezca, la encoge si se programa menos y la apaga cuando cabe en el proyecto o en lo autorizado. La pantalla lo marca «Por regularizar». No se inventa `cant_autorizada`. (Resuelve la pregunta abierta 5.)
- **Columnas de tolerancia** (`obra.tolerancia_extra_pct`, `actividad.tolerancia_pct`) quedan en 0 y sin efecto; se quitan en una migración posterior cuando se mueva `publicado.json`.
- `CapturarAvance` ahora respeta `cant_autorizada`. Cancelar una actividad ya no congela lo programado sobre el techo: el sobrante queda como excedente que Control decide.
- Auditoría de solo lectura: `database/scripts/auditar_sobre_el_proyecto.sql`. **Correrla en la base real antes de aplicar la 0203.**
- Móvil offline no valida contra el techo (no sincroniza `cant_autorizada`); la frontera es el servidor y el CHECK.
- **Referencia sin cambios.**

## S4, S5 y S6 construidas
- **S4 (PR 279, migración 0208): ingeniería para compras.** Al autorizar (por línea) se congela el delta y se calcula la lista de insumos del adicional y una requisición por proveedor en borrador (folio REQ-NNNN por obra, grupo «sin proveedor»). Idempotente; si una línea se revierte o rechaza, la requisición queda `anulada`. CSV de descarga. Lo fuera de catálogo no inventa insumos. `insumo.proveedor_sugerido` es texto libre (no hay catálogo de proveedores). Ven Control de obra, Super intendente y Costos (solo lectura para Costos). Pendiente: la sustitución no resta lo sustituido; las solicitudes anteriores a 0208 salen «sin delta».
- **S5 (PR 278, migración 0209): ampliación.** Línea tipo `ampliacion`: nivel nuevo o etapa nueva dentro de un nivel de la misma obra; al autorizar (solo Control de obra) se crea en el árbol sin tocar `cant_base`. Con causa petición del cliente, cotización de referencia m² × precio por m² (`obra_precio_m2`; prioridad pactado > configuración de la organización > 17,000; falta pantalla para editarlo). La ingeniería para compras excluye las ampliaciones.
- **S6 (PR 280, migración 0210): entrega al ERP externo.** Paquete versionado (esquema 1.0) de lo autorizado: hojas `lineas` (31 campos, `id_linea` idempotente), `insumos_compras` y `requisiciones`; CSV (UTF-8 con BOM), JSON y Excel con diccionario. Cada entrega queda registrada (quién, cuándo, filtros, hash SHA-256, filas); por defecto solo lo no exportado; re-exportar exige confirmación. Solo Control de obra y Costos. Solo lectura: no escribe en el ERP. El esquema es una propuesta: no se conocen los campos reales del ERP.
- **Referencia sin cambios** en las tres. Supabase de pruebas: pendientes **0175 a 0210**.
- **Preguntas abiertas:** formato real del ERP; superintendente exporta o no; zona horaria de los filtros; pantalla del precio por m²; plano/hoja del nivel nuevo; rol de compras y catálogo de proveedores.

## Ajustes después de S6 (decisiones del usuario, 2026-12-21)
- **Pantalla del precio por m² (PR 281, sin migración):** ruta `/precio-m2` para Control de obra y Costos; muestra el precio vigente y su origen (pactado de la obra / configuración de la organización / valor por defecto), fija, cambia o quita el pactado y cotiza N m² de ejemplo; la línea de ampliación enlaza a ella cuando no hay pactado.
- **Superintendente exporta al ERP (PR 282, migración 0212):** solo exportar la entrega; no autoriza ampliaciones. Ve y entrega las obras de sus residentes.
- **Compras pospuesto:** no hay catálogo de proveedores ni rol de compras todavía; la lista de insumos y la requisición se descargan en **Excel** (libro con hojas «Insumos» y «Requisiciones») además del CSV.
- **Nivel nuevo de una ampliación:** el residente sube o elige el plano al cuantificar.
- **Formato real del ERP:** el usuario lo compartirá más adelante; mientras tanto rige el esquema 1.0.
- **Supabase de pruebas:** pendientes **0175 a 0210 y 0212** (la 0211 no existe).
- **Abiertas:** entrada de menú de solo lectura para superintendente y supervisor en el precio por m²; mostrar el nombre de quien fijó el precio (la API da solo el UUID); pantalla del precio por m² de la organización; zona horaria de los filtros; proveedores y rol de compras.

## Ajustes finales del precio por m² y los menús (PR 283, migración 0213)
- Supervisor y Super intendente tienen entrada de **solo lectura** a `/precio-m2` (el servidor sigue negando fijar y quitar). El residente no tiene entrada.
- `GET /obras/{id}/precio-m2` devuelve además `fijado_por_nombre` (aditivo); si no se resuelve, la pantalla dice «otra persona de Control o Costos».
- Sección «Valor de la organización» en `/precio-m2` (solo Control de obra y Costos): `GET` y `PUT /configuracion/precio-m2-de-la-organizacion` (> 0, 2 decimales). La 0213 deja a Costos dar de alta y cambiar solo la clave global `cotizacion_precio_m2`. El valor de la organización se fija o cambia, no se quita (quitarlo exigiría una política de borrado).
- El Super intendente tiene entrada propia en el menú a `/entrega-al-erp`.
- **Supabase de pruebas:** pendientes **0175 a 0210, 0212 y 0213**. Siguiente migración libre: **0214**.

## Supabase de pruebas al día (2026-12-21)
El usuario aplicó desde Git Bash las migraciones 0201 a 0213 (sin la 0211, que no existe) con `migrar.sh`, con respaldo previo (`antes-0201-0213-20261221-1604.dump`, 5.7 MB) y con la auditoría `auditar_sobre_el_proyecto.sql` en cero (0 actividades por encima de lo autorizado, 0 obras). `migrar.sh --estado`: 0 pendientes.
