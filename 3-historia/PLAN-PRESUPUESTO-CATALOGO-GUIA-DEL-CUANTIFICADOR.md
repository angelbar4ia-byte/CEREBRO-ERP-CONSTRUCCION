# Plan: la pestaña Presupuesto como catálogo de conceptos guía para cuantificar

```
órgano:     plan de la pestaña Presupuesto del Cuantificador como catálogo guía de conceptos
capa:       III — Historia
pregunta:   ¿cómo se ve y cómo se usa la pestaña Presupuesto para elegir qué medir y desde dónde se traza?
tiempo:     se planeó así
corte:      2026-12-14
verificado: pedido literal del usuario; pendiente informe de lectura de la pestaña actual y confirmar dos choques con D-659 (abajo); nada construido
```

**Estado:** P1 a P4 construidas y mezcladas (PR 273 migr. 0204; PR 274 migr. 0205; PR 275 migr. 0206; PR 277 migr. 0207). PR 276 = medidas únicas en E2E.

## Qué pide el usuario
La pestaña **Presupuesto es el catálogo de conceptos guía para cuantificar**, no una vista de artefactos.

**Tabla desplegable** con las columnas: clave, descripción corta, unidad y cantidad. **Doble clic** en un concepto muestra el siguiente nivel de su matriz.

## Cuatro maneras de medir
1. **Directa por concepto.** Se selecciona el concepto en la tabla y se traza con las herramientas de medir. Si no hay concepto seleccionado, se puede crear un concepto o elegir uno existente del catálogo. Al medir **se crea además un elemento**.
2. **Por matriz.** Igual que la 1, pero sobre una matriz: doble clic en un concepto para abrir su matriz, se elige la fila y se traza.
3. **Por elemento.** En la pestaña Elemento se elige el elemento a trazar, se cambia de pestaña, se selecciona el concepto (o con doble clic la matriz a medir) y se traza sobre el plano.
4. **Por artefacto.** Se elige el artefacto a trazar y se traza directo en el plano. El artefacto identifica el nivel del plano y los conceptos que cuantifica, así que **cambia las cantidades en el presupuesto** sin más pasos.

## Choques con lo ya decidido (por confirmar)
- **D-659: «trazo simple va directo a la cantidad».** La manera 1 dice que al medir se crea además un elemento. Confirmar si ese elemento es siempre, o solo cuando se crea un concepto nuevo.
- **Control de obra asigna claves y autoriza conceptos por bandeja; no se inventan.** La manera 1 permite «crear un concepto». Confirmar que lo creado queda como propuesta en la bandeja de Control de obra y no entra al catálogo hasta que lo autorice.
- **El artefacto sí cambia cantidades** (aclarado por el usuario): sus elementos y conceptos aportan cantidad real al presupuesto.

## Lo que se hace después
Informe de lectura de la pestaña actual (en curso), luego propuesta por fases con esfuerzo y si mueve números de referencia.

## Lo que ya existe (informe de lectura, 2026-12-14)
- La pestaña actual es `panel-lateral/PestanaPresupuesto.tsx`: árbol nivel → etapa → concepto de la obra, medido contra la base, con casillas para elegir conceptos, diseño de prototipo, partes del presupuesto y «Revisar y enviar».
- Los conceptos salen de las actividades de la obra (presupuesto del prototipo asignado), no del catálogo completo.
- Elegir un concepto fija el tipo de medición solo por unidad (área, lineal, conteo).
- **Falta:** un índice «concepto → elementos, artefactos, herramienta y unidad» y una vista que lo cruce con lo medido de la obra. Hoy esos vínculos están dispersos por módulo.

## Artefacto visible (PR 272, sin migración)
- Pestaña Artefacto en tres zonas: lista a la izquierda, elementos y conceptos con cantidad y fórmula al centro, parámetros a la derecha, con recálculo a la vista (endpoint de solo lectura `POST /muro-artefacto/composicion`, misma cuenta del dominio).
- Rótulo «Trazando con: <artefacto> · versión · estado · nivel · etapa» en la paleta Construir; «Sin plantilla» en ámbar. El detalle del trazo muestra el artefacto y un bloque «Esto no cuenta».
- Pendiente: a 1024 px el rótulo puede quedar tapado por el panel de opciones y la columna de parámetros se apila abajo.

## Respuestas del usuario (2026-12-14)
- **Elemento al medir:** solo si se crea un concepto nuevo. Medir un concepto existente va directo a la cantidad (D-659).
- **Qué es cada cosa:** el **concepto** es la descripción y utilización de un **elemento** en un presupuesto. El **elemento** es cómo está compuesto un concepto y puede tener variaciones o parámetros. **Cada cambio de parámetro genera una versión nueva del concepto.**
- **Concepto nuevo:** entra directo al catálogo, sin bandeja de Control de obra. Cambia lo anterior («no se inventan; Control autoriza»): queda como decisión del usuario. Las claves las captura quien crea (no se inventan automáticas); duplicados validados.
- **Rótulo «Trazando con»:** se reubica la paleta de construcción para que no la tape el panel de opciones; el rótulo va en esa paleta.
- **Catálogo:** clave, descripción, unidad, familia (conceptos y, después, artefactos).

## Fases
- **P1 (lanzada):** pestaña Presupuesto como tabla desplegable (clave, descripción corta, unidad, cantidad; doble clic abre la matriz), maneras 1 y 2, crear o elegir concepto, reubicar paleta.
- **P2:** manera 3 por elemento y versiones de concepto por cambio de parámetro.
- **P3:** manera 4 por artefacto (nivel y conceptos que cuantifica) y catálogo de artefactos con familia.

## Correcciones del usuario (2026-12-14, después de las respuestas)
- **Concepto nuevo = solicitud de concepto.** Reemplaza «entra directo al catálogo». Se crea (clave propuesta, descripción, unidad, familia) y se manda a revisión de Control de obra, que autoriza (clave definitiva) o rechaza. Aplica a **residentes y a Costos**. Se reutiliza el patrón de solicitud (como la solicitud de cambio).
- **Crear un elemento y relacionarlo a un concepto que no lo tiene:** es posible, pero es otra cosa; fuera de P1.
- **«El catálogo» son los artefactos.** El panel derecho del Presupuesto muestra el listado de artefactos (clave, descripción, unidad, familia), como el listado de elementos. Seleccionar uno lo fija como artefacto activo; la manera 4 completa es fase siguiente si no cabe en P1.

## P1 construida (PR 273, migración 0204)
- **Tabla desplegable** en Presupuesto: clave, descripción corta, unidad, cantidad; doble clic en la descripción abre la matriz. Insignias «Solicitud» y «Rechazado».
- **Medir sin concepto elegido:** «Crear concepto» o «Elegir uno existente» (busca en el catálogo completo; si la obra no lo tiene, se le pone su partida sin cantidad).
- **Crear concepto = solicitud de concepto.** Reusa la bandeja `propuesta_de_estructura` (clase concepto_nuevo): clave propuesta, descripción, unidad, familia; valida duplicados; solo Control de obra decide. La partida nace sin concepto, ligada a la solicitud (`actividad.propuesta_concepto_id`), se mide con clave provisional y al autorizar toma el concepto y conserva lo medido.
- **Panel derecho:** listado de artefactos (hoy plantillas de muro); elegir uno fija «Trazando con». La paleta Construir se reubica a 1024 px para no taparse.
- **Referencia sin cambios.**
- **Pendientes:** qué hacer con la partida de una solicitud rechazada (reasignar o borrar); las plantillas no tienen clave, unidad ni familia propias (catálogo de artefactos real = P3); a 1024 px el lienzo queda estrecho; supervisor y super intendente no pueden solicitar conceptos; «poner un concepto del catálogo en la obra» está abierto a todos los roles que trazan (decidir si se limita a Control/Costos).

## P2 y P3 construidas
- **P2 (PR 274, migración 0205).** Manera 3 por elemento: se elige el elemento en Elementos y se traza sobre un concepto del Presupuesto que ya toma de ese elemento; el trazo guarda `actividad_guia_id` y `concepto_guia_id`. Cada cambio de parámetros o materiales del elemento crea una versión nueva del concepto (`version_concepto` con `elemento_id`, `parametros`, `motivo`); misma huella no crea versión; la versión nueva hereda el precio de la anterior y Costos lo confirma con «Confirmar cálculo → actualizar APU». Endpoint `GET /conceptos/{id}/versiones-por-parametro`. Corrigió además una carrera que vaciaba el nombre de la plantilla en `PantallaDeArtefacto` (ya fallaba en main).
- **P3 (PR 275, migración 0206).** Manera 4 por artefacto y catálogo de artefactos: `muro_plantilla` gana `clave` (única por organización, sin distinguir mayúsculas, solo vigentes), `unidad` y `familia`. Las plantillas existentes quedan sin clave y con familia «Muros» y unidad «m²». Cambiar solo clave, unidad o familia no crea versión ni quita la validación. Endpoint `GET /muro-plantillas/{id}/alcance?plano_id=` (nivel del plano y conceptos que cuantifica: cuenta / falta partida / propuesto / unidad no admitida). El panel derecho lista los artefactos con clave, descripción, unidad y familia; el rótulo «Trazando con» lleva la clave.
- **Referencia sin cambios** en las dos.
- **Preguntas abiertas:** clave solo por Control de obra (hoy Costos y Control); unidad y familia libres (12 y 40 caracteres) o limitadas a catálogo; el plano no identifica la etapa; herramienta Línea con grosor 0.15 por defecto al elegir un artefacto; partida de solicitud rechazada; límite de «poner un concepto del catálogo en la obra»; supervisor y superintendente solicitando conceptos; medidas únicas por corrida en `zz-artefacto-de-muros` (409 al azar con base acumulada).

## P4 construida (PR 277, migración 0207) — decisiones del usuario
- **Clave de artefacto:** solo Control de obra la fija o cambia (trigger + 403); los demás proponen `clave_propuesta`.
- **Unidad y familia:** catálogos propios `artefacto_unidad` y `artefacto_familia` (alta por Control de obra y Costos; semillas m² y Muros); `muro_plantilla` los referencia. Unidades que difieren solo en mayúsculas quedan como una entrada.
- **Versiones de concepto:** sin cambios (parámetros y materiales).
- **Solicitud rechazada:** la partida queda «por reasignar»; el residente reasigna (`POST /obras/{obra_id}/cuantificador/actividades/{actividad_id}/reasignar-concepto`, conserva trazos y cantidades) o Control de obra pone `concepto_correcto_id` al rechazar.
- **Poner un concepto del catálogo en la obra:** solo Control de obra y Costos; los demás piden con solicitud de concepto. Consecuencia: un residente o supervisor ya no elige un concepto que la obra no tiene.
- **Supervisor y superintendente** solicitan conceptos como los residentes.
- **PR 276:** medidas únicas por corrida en las E2E (`medidasPropias()`), sin relajar aserciones.
- Referencia sin cambios. Supabase de pruebas: pendientes **0175 a 0207**.
