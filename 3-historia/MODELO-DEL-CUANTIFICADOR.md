# Modelo del Cuantificador: objetivo, piezas y relaciones

```
órgano:     modelo acordado del Cuantificador
capa:       III — Historia
pregunta:   ¿para qué sirve el Cuantificador, con qué piezas trabaja y cómo se relacionan?
tiempo:     se acordó así
corte:      2026-12-04
verificado: conversación con el usuario del 2026-12-03 y 2026-12-04; cada regla marcada «usuario» es palabra suya; «propuesta» es lectura mía aceptada por él; no hay nada construido de lo nuevo
```

> La decisión está en **D-659**. Nace de una observación del usuario: «siento que el cuantificador ya está un poco mezclado y tenemos que establecer bien su objetivo y sus relaciones». Lo construido hasta el PR 226 de CONTROL-AVANCE no cambia por este documento; este documento dice hacia dónde se ordena.

## 1. Objetivo

**Generar o comprobar los volúmenes de obra a partir de un plano, con herramientas de medición** (usuario).

- **Generar:** no hay cantidad previa, o la que hay es estimada o heredada; lo medido la crea o la sustituye.
- **Comprobar:** ya hay una cantidad (la de un prototipo o la de una ingeniería); lo medido la confirma o encuentra la diferencia.

## 2. Jerarquía: concepto, elemento, artefacto

| Pieza | Qué es | Regla |
|---|---|---|
| **Concepto** | El renglón del catálogo con su receta y su precio | Lo cuida el catálogo, no el Cuantificador |
| **Elemento** | Un **subensamble**: castillo, cadena, trabe, salida, ranura… | Enlaza con **uno o dos conceptos**; **el elemento ES su concepto**, es el enlace directo (usuario) |
| **Artefacto** | Un **ensamble** de varios elementos: muro confinado, salida eléctrica completa… | Más rápido, puede ser menos veraz, y no impide comprobar con elementos (usuario) |
| **Trazo simple** | Un trazo enlazado a un concepto, sin elemento | Afecta directamente a la cantidad, sin discriminar por unidad ni por tipo de concepto (usuario) |

Consecuencias ya acordadas:

- **Las salidas de instalaciones son artefactos**, no elementos con más de dos conceptos: la salida eléctrica es el ensamble de salida, ranura, cableado y placa; igual la hidrosanitaria y la de gas (usuario).
- **El concepto de cada cadena del muro confinado va definido en la cadena**, no en los drivers del Paramétrico (usuario). Corrige lo construido en el PR 223.
- **Primero se trata como elemento y después como artefacto**; los artefactos se crean **uno a uno** (usuario).
- **Los límites son los niveles** (usuario): un trazo vive en un nivel; un muro que sube dos niveles son dos trazos.

## 3. Escenarios

Los escenarios 1 a 4 (`2-operacion/WORKFLOWS.md` §8.9, D-571 a D-580) son **de obra**. Se agrega uno **de prototipo** (usuario).

| Escenario | Para | Qué hace el Cuantificador |
|---|---|---|
| 1 · Nuevo | Obra | Genera sobre el catálogo base |
| 2 · Ingeniería | Obra | Comprueba la ingeniería de Costos |
| 3 · Prototipo modificado | Obra | Recuantifica lo que cambia |
| 4 · Desde cero | Obra | Sustituye lo estimado por el Paramétrico |
| **5 · Prototipo nuevo o versión nueva** | **Prototipo** | Parte de un prototipo o de cero; el resultado es un prototipo con nombre propio o una versión nueva; **el original no cambia** |

- **Partir de un prototipo no es comprobar:** el resultado se entiende como **nuevo** (usuario).
- **Las cantidades del prototipo base se copian como «heredadas»** y lo medido las sustituye, con la diferencia visible (usuario). Así ningún proceso se detiene: hay cantidades para presupuestar y programar sin haber cuantificado.

## 4. Aceptación de lo medido: por parte, con resumen de diferencias

- **Comprobar sí cambia el presupuesto** (usuario), pero no concepto por concepto: aceptar cada renglón sería caótico.
- La aceptación es **por parte** (una etapa o un concepto independiente) al **enviar a presupuesto**, con un **resumen de diferencias** de toda la parte: qué sube, qué baja y cuánto cambia el importe (usuario).
- Después sigue el flujo de siempre: Costos o Control de obra autoriza la parte. Si la parte ya está asignada, no se envía: se abre un control de cambio.
- Sin umbral de tolerancia en el Cuantificador (decisión anterior del cerebro; el excedente se mide en ejecución).

## 5. Versiones: cantidades y precios son ejes separados

- **La versión del prototipo cambia por cantidades** (usuario): al autorizarse una parte con cantidades distintas nace la versión nueva (Zafiro 1.0 → 1.1).
- **Los precios tienen su propia versión**, la del catálogo (usuario). Un cambio de **receta** también va del lado del catálogo.
- **Importe = cantidad (versión del prototipo) × precio (versión del catálogo).** Cada presupuesto u obra guarda las dos referencias.
- **Cada casa sigue la versión con que se asignó; las nuevas toman la vigente** (usuario).

## 6. Red de muros por nodos

- La herramienta **«Trazar muro»** traza una línea continua con un **nodo en cada cambio de ángulo**; entre dos nodos queda un **tramo**, que es un muro (usuario).
- **Cada tramo se cambia por separado** (tipo, altura, acabados) sin volver a trazar; los **nodos se comparten**: mover uno ajusta los tramos que llegan a él (usuario).
- **Los nodos son las esquinas y los cruces**: ahí caen solos los castillos de esquina y de cruce, y ahí se unen los muros sin descontar dos veces (propuesta aceptada).
- La herramienta tiene un **muro activo**; se trazan todos los muros seguidos y el tipo solo se cambia cuando cambia (usuario: cambiar de muro tipo por cada muro sería tedioso).
- **Castillos colocados solos por reglas** (extremos, esquinas, cruces, jambas de vanos, separación máxima) y se pueden **agregar, quitar o mover de acuerdo al estructural** (usuario). Es una sola cantidad: la de los castillos que se ven. «Confinado» y «con cadena» dejan de ser dos tipos y pasan a ser reglas activas o apagadas (propuesta aceptada).
- **2D primero; 3D después**, como vista para revisar y seleccionar caras (usuario).

## 7. Espacios y acabados

- **Los espacios salen de la red de muros**: cada recinto cerrado es un espacio (propuesta aceptada). Como opción, el área del espacio se puede **dibujar a paño** del muro (usuario).
- Medidas: **a ejes** para estructura y mampostería; **a paño** para lo que se ve: piso, plafón y acabado de cada cara (propuesta aceptada).
- **Espacios abiertos** (sala, comedor, cocina): **línea divisoria**, un tramo sin espesor que no genera muro, costo ni acabado (usuario).
- **Nombre del espacio:** del texto del plano (se propone y se confirma), del prototipo, o a mano eligiendo el tipo; el **tipo** decide sus acabados por defecto y su comportamiento en el Paramétrico (propuesta aceptada).
- **Acabados por espacio:** cada cara del muro sabe a qué espacio da y toma el acabado de ese tipo de espacio; las excepciones se cambian **seleccionando la cara** (usuario).
- **Piso por área, editable y cambiable**, por ejemplo la charola de un baño como subzona con otro acabado (usuario).
- **Catálogo de tipos de espacio** (acabado de muro por cara y altura del azulejo, piso, plafón, altura libre), que **quien cuantifica puede ajustar en cada obra** (usuario). Vive en una **pestaña propia «Espacios»**, no en el Paramétrico (propuesta, a confirmar al diseñar la pantalla).
- **Alturas:** la base sale del nivel; el espacio solo la cambia cuando es distinta (doble altura, plafón bajo), con la cadena de alturas que ya existe.

## 8. Paramétrico

- **Es un método por espacios para calcular el crecimiento** (usuario): «la recámara creció 10 m² y, con base en lo que hay dentro de ese espacio, calcula los conceptos que crecen».
- Aprende de espacios **medidos y autorizados** (la capa de espacios ya escribe cada cantidad en la partida de su espacio).
- Se usa en ampliaciones (escenario 3), obras desde cero (escenario 4) y prototipos nuevos (escenario 5).
- **No mide ni decide conceptos.** Cuadra con D-564 y D-565 (los espacios crecen solos; el paramétrico calcula la diferencia real) y con D-579 (ensamble por tipo de espacio).

## 9. Conceptos nuevos

- **Un solo flujo para todos:** elegir un concepto existente o proponer uno nuevo, con la misma bandeja de autorización de Control de obra (usuario).
- **Antes:** partir de los conceptos que ya tenemos y **completarlos** (las 64 claves provisionales EJ de `3-historia/sesion-2026-12/CLAVES-PROVISIONALES-EJ.csv` y las anomalías de catálogo); cómo se crean los nuevos se platica después (usuario).

## 10. Lo que choca con lo construido

| Construido | Choca con | Qué hay que mover |
|---|---|---|
| Cadenas del muro confinado con concepto desde drivers (PR 223) | §2: el elemento ES su concepto | El concepto se define en la cadena |
| Salidas de instalaciones como un elemento con 3 o 4 conceptos (PR 222, 224, 225) | §2: artefacto de varios elementos | Separar salida, ranura, cableado/tubo y placa/mueble como elementos |
| Escaleras, rellenos e instalaciones colgados de una «zona de losa» | §2 y §7: los límites son los niveles; los espacios son la unidad | Que cuelguen del espacio y del nivel |
| Castillos «estimados» del confinado contra castillos «sembrados» | §6: castillos colocados solos y ajustables | Una sola cantidad, la de los castillos visibles |
| Varios caminos para que un trazo sume a una partida | §2 | Elemento, artefacto o trazo simple, con una sola puerta de escritura |
| Cada elemento propone sus conceptos a su manera | §9 | Un solo flujo |

## 11. Lo que sigue abierto

- **El módulo del residente:** traza el muro y pone la altura realizada, o marca el avance de su artefacto en el programa, y de ahí se desglosa la estimación a detalle; en obra, los artefactos deben ayudar a reducir los conceptos de estimación (usuario: «más adelante trabajamos a profundidad esto»).
- **Cómo se crean los conceptos nuevos** (después de completar los que hay).
- **El catálogo de prototipos tiene muchos vacíos por llenar** (usuario).
- **Muros compartidos** entre espacios (D-565: duplican cantidades, no área).
- **El orden de construcción** de lo nuevo: falta el mapa de qué mover en la app, por fases, sin romper lo que funciona.
