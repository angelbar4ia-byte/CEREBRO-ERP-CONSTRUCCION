# Modelo del Cuantificador: objetivo, piezas y relaciones

```
órgano:     modelo acordado del Cuantificador
capa:       III — Historia
pregunta:   ¿para qué sirve el Cuantificador, con qué piezas trabaja y cómo se relacionan?
tiempo:     se acordó así
corte:      2026-12-04
verificado: conversación con el usuario del 2026-12-03 y 2026-12-04 (§10 a §14 agregados el 2026-12-04: niveles, trazo por elemento, vanos, herramientas y pestañas); cada regla marcada «usuario» es palabra suya; «propuesta» es lectura mía aceptada por él; no hay nada construido de lo nuevo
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
- **Alturas:** el espacio **no** lleva alturas (decisión del 2026-12-06, reemplaza la anterior); solo uso y acabados. Las alturas las marca la **losa** (§10).

## 8. Paramétrico

- **Es un método por espacios para calcular el crecimiento** (usuario): «la recámara creció 10 m² y, con base en lo que hay dentro de ese espacio, calcula los conceptos que crecen».
- Aprende de espacios **medidos y autorizados** (la capa de espacios ya escribe cada cantidad en la partida de su espacio).
- Se usa en ampliaciones (escenario 3), obras desde cero (escenario 4) y prototipos nuevos (escenario 5).
- **No mide ni decide conceptos.** Cuadra con D-564 y D-565 (los espacios crecen solos; el paramétrico calcula la diferencia real) y con D-579 (ensamble por tipo de espacio).

## 9. Conceptos nuevos

- **Un solo flujo para todos:** elegir un concepto existente o proponer uno nuevo, con la misma bandeja de autorización de Control de obra (usuario).
- **Antes:** partir de los conceptos que ya tenemos y **completarlos** (las 64 claves provisionales EJ de `3-historia/sesion-2026-12/CLAVES-PROVISIONALES-EJ.csv` y las anomalías de catálogo); cómo se crean los nuevos se platica después (usuario).

## 10. Niveles: el límite

Hoy «nivel» son cuatro datos sueltos: el nivel del árbol del presupuesto (tabla `nivel`, con número de nivel), un texto libre en la zona de losa con sus cotas, el nivel puesto a mano solo en los muros (`trazo.muro_nivel_id`, 0154) y el nivel informativo del espacio; además el concepto por contexto usa un número de nivel. **El plano no tiene nivel.**

> **Corregido por D-662 (2026-12-22):** **nivel es la altura de piso a techo**, no la planta. Cimentación +0.00 es el nivel 0; planta baja +3.00, el 1; planta baja +4.20, el 2. Una planta puede tener varios niveles y todos se trabajan en el mismo plano. Donde abajo dice «nivel» como planta o como dueño de una hoja, léase **planta**; donde dice «losa» o «zona», léase **nivel**. Planta alta es 3 y 4, y azotea es 5. El detalle está en `3-historia/PLAN-ARTEFACTOS-DEL-CUANTIFICADOR.md`.

Lo acordado:

- **Cada plano u hoja pertenece a un nivel**, y todo lo que se traza en él hereda ese nivel; no se pone a mano (usuario).
- **El nivel manda:** guarda su cota de piso, su altura de entrepiso y el espesor de su losa; de ahí salen las alturas de muros y castillos. **Las zonas resuelven los desniveles** dentro de un nivel (un entrepiso de 4.20 junto a uno de 3.00) como subdivisión del nivel, no como texto libre (usuario).
- **Cimentación y azotea son niveles propios** (usuario): cimentación bajo el cero; azotea sobre la última losa.
- **El trazo respeta el límite por diseño:** en planta solo se dibuja la forma vista desde arriba; la altura no se dibuja, sale del nivel o de su zona. Cada elemento tiene su regla vertical (propuesta aceptada):

| Elemento | Empieza | Termina |
|---|---|---|
| Muro, castillo | Piso del nivel (o de la zona) | Lecho bajo de la losa de arriba |
| Cadena de cerramiento, trabe | Lecho bajo de la losa, hacia abajo su peralte | Lecho bajo de la losa |
| Losa | Lecho bajo | Lecho bajo más el espesor |
| Vano | Piso más el antepecho | Antepecho más el alto del vano |
| Zapata, cadena de desplante, muro de cimentación | Nivel de cimentación, en su cota de desplante | Piso de planta baja |
| Pretil, relleno, impermeabilización | Nivel de azotea, sobre la última losa | Altura del pretil o espesor del relleno |

- **El 3D es una consecuencia, no una segunda captura:** cada trazo se levanta con su nivel y su regla vertical. Ejemplo ilustrativo (no generado por la app): `3-historia/mockups/cuantificador-ejemplo-3d-niveles.png`.
- **Losa (antes «zona»), decisión del 2026-12-06:** cada nivel se divide en losas; si es parejo, una sola. La losa es lo que se cuela: llega al borde exterior y pasa sobre los muros, así que no sale de sumar espacios. **La losa marca la cota de piso y la altura de piso a techo**, y los muros de abajo la toman. Cadena de alturas: trazo > losa > nivel > artefacto > herramienta. El nombre de la losa es único por nivel. Una **losa sin losa (vacío)** descuenta su área de las losas del nivel: cubo de escalera y doble altura.
- **Losas inclinadas:** se capturan de tres formas: altura en el borde bajo y en el borde alto; pendiente en % y dirección; dos aguas o varias caídas, con altura en los bordes y en la cumbrera. Los muros de abajo toman la altura variable (trapecio) y la losa se mide con su área real.
- **Doble altura:** una losa más alta sobre la sala en el nivel de abajo, más un vacío en el nivel de arriba.
- **Excepciones que cruzan niveles:** la escalera (se traza y se cuenta en el nivel de abajo, llega al piso del de arriba y ahí deja un cubo vacío), la doble altura (losa alta abajo, vacío arriba) y las instalaciones verticales (bajantes, columnas de agua, ductos: un punto por nivel, conectados).

## 11. Cómo se traza cada elemento

En planta solo se dibuja la forma vista desde arriba; el nivel pone la altura (propuesta aceptada).

| Elemento | Nivel | Cómo se traza | Qué se captura | Qué sale solo |
|---|---|---|---|---|
| Muro (red de muros) | Plantas | Línea continua por nodos, a ejes | El muro activo | Altura, espesor, castillos, cadenas, espacios, acabados por espacio |
| Castillo | El del muro | Lo coloca el sistema por reglas | Agregar, quitar o mover según el estructural | Altura |
| Vano | El del muro | Clic sobre un tramo de muro | Tipo, alto y antepecho | Hueco, boquillas, puerta o ventana por pieza |
| Cadena de cerramiento | El del muro | No se traza: sigue la red de muros | — | Largo y cota |
| Trabe | Donde carga | Línea entre apoyos | Sección y armado | Cota bajo la losa |
| Losa | Parte alta del nivel | Clic en un recinto o polígono | Tipo | Cota y espesor del nivel o de la zona |
| Espacio | Su nivel | Sale de los recintos; línea divisoria si es abierto; opción a paño | Nombre o tipo | Áreas a ejes y a paño, acabados |
| Piso | Su nivel | Sale del espacio; subzona si cambia (charola) | Acabado | m² a paño |
| Zapata corrida, cadena de desplante, muro de cimentación | Cimentación | Red por nodos, igual que los muros | Sección y desplante | Excavación, relleno, altura hasta el piso de PB |
| Zapata aislada | Cimentación | Punto o nodo | Tipo | Desplante |
| Salida de instalación (artefacto) | Su nivel | Punto con el aparato activo | Tipo de aparato | Ranura, cableado o tubo, placa o mueble |
| Recorrido de instalación | Su nivel | Línea por nodos | Diámetro o calibre | Exceso sobre lo que traen las salidas |
| Escalera | El de abajo | Línea del recorrido | Ancho | Peldaños hasta el nivel de arriba |
| Pretil, relleno, impermeabilización | Azotea | Perímetro o nodos; polígono con bajadas | Altura y pendiente | Espesores y volúmenes |

Dos consecuencias: **la cimentación usa la misma herramienta que los muros** (su red debería coincidir con la de planta baja o copiarse de ella), y **varias cosas no se trazan: salen de otras** (cadenas, castillos, espacios, pisos y pretiles salen de la red de muros).

## 12. Vanos

- **Hoy:** el vano se coloca por punto (rejilla de nueve anclas) o por línea, con tipo (puerta, ventana, cancel, arco, paso) y versión del catálogo, **sobre cualquier línea o área**.
- **Acordado:** el vano **solo se coloca sobre un tramo de muro**, se pega a él, se pone con un clic con el tipo activo y se mueve sin salirse del tramo; se puede teclear su distancia a un nodo (usuario).
- **Sale solo** el hueco en la mampostería y las boquillas por el acabado de cada espacio; la dala o cerramiento entra con la fase F4.
- **Castillos de jamba: no por defecto; opción editable** (usuario).
- **La puerta o la ventana es un concepto aparte, por pieza**, ligado al vano (carpintería o cancelería). El vano no es elemento ni actividad (usuario; D-659 ya decía que vanos y domos no son elementos).

## 13. Herramientas

- **Dos columnas:** **Medir** (trazo simple: área, lineal, conteo, hueco, cota, nota, enlace) y **Construir** (elementos y artefactos con su concepto) (usuario). Desaparece el paso «dibujo una línea y luego la uso como trabe»: se elige la herramienta Trabe y se traza una trabe.
- **La columna Construir se filtra por el nivel de la hoja** (usuario): cimentación (red de cimentación, zapata aislada), plantas (trazar muro, vano, castillo, divisoria, losa, trabe, escalera, salida, recorrido), azotea (pretil, relleno, bajadas, impermeabilización).
- **Las dos columnas son flotantes**, como la barra actual: Medir a la izquierda, Construir a la derecha, y **se pueden mover** (usuario).
- **Arriba, comunes:** seleccionar, mano, zoom, mover, borrar, deshacer y rehacer, ortogonal y referencia a objetos; los niveles como pestañas.
- **Comportamiento común de Construir** (propuesta aceptada): un **tipo activo** por herramienta; **se pega a lo existente** (vano al muro, castillo al nodo, trabe a los apoyos); se **teclean medidas** al trazar; se **edita después sin redibujar** seleccionando tramo, cara, vano o castillo; un **panel del objeto seleccionado** muestra sus cantidades y conceptos en lugar de los menús «Usar como…».
- **Funciones aparte:** mostrar medidas, cuadro de datos, empalmar versión, proponer escala, takeoff y, después, la vista 3D.
- Maqueta: `3-historia/mockups/cuantificador-barra-nueva.png` (claves y cantidades de ejemplo, no calculadas).

## 14. Pestañas: la función de cada una

Hoy el Cuantificador tiene nueve pestañas en el panel lateral (Presupuesto, Planos, Mediciones, Trazos, Elementos, Trabajos, Árbol, Artefacto, Paramétrico). Lo acordado:

| Pestaña | Función | Nota |
|---|---|---|
| **Planos** | Subir planos, versiones y escala; **asignar cada hoja a un nivel** | Muestra las cotas del nivel con acceso para editarlas |
| **Árbol** | **Solo** ver cómo está formado el catálogo y editar los niveles del árbol (nivel, etapa, partida) (usuario) | Las cotas **no** van aquí |
| **Presupuesto** | Cantidades por concepto y por parte, resumen de diferencias y enviar a presupuesto por parte | §4 |
| **Trazos** | **Navegador** de todo lo dibujado del nivel, agrupado por concepto, tipo o espacio; selección en los dos sentidos (de la lista al dibujo y del dibujo a la lista) | Deja de ser el cajón de zonas de losa, escaleras, rellenos e instalaciones |
| **Mediciones** | **Medidas reutilizables:** se dibuja una vez y alimenta uno o varios conceptos (el área de la recámara alimenta piso, plafón y pintura); medición activa | Es la herramienta de la columna Medir; no se pierde nada de lo que hace hoy (usuario: «menos es más, pero no quiero perder detalles») |
| **Espacios** (nueva) | Catálogo de tipos de espacio y espacios de la obra con nombre, áreas a ejes y a paño, y acabados | Un espacio es una **medición especial** de área con tipo, que sale de la red de muros |
| **Elementos** | Biblioteca de subensambles (1 o 2 conceptos), versiones y autorización | §2 |
| **Artefacto** | Biblioteca de ensambles: tipos de muro (los que usa el muro activo), salidas de instalaciones, reglas de castillos | §2 y §6 |
| **Paramétrico** | **La capa de reglas numéricas**, con tres papeles (usuario): **parámetros** o drivers (desperdicio, separación de castillos, traslapes; globales, por obra o mixtos, con autorización), **tasas o ensambles** aprendidos de obras medidas y autorizadas (estimar sin plano, valuar por ensamble) y **crecimiento** (aplicar las tasas a lo que cambia un espacio) | Los drivers se quedan aquí; el Paramétrico no decide conceptos (amplía §8) |
| **Trabajos** | **El mismo árbol del presupuesto visto desde la mano de obra:** cada hoja muestra los destajos, cuadrillas, cantidades y contratista que genera cada concepto (usuario) | Vista en el Cuantificador para comprobar que lo medido genera la mano de obra correcta; los destajos los edita Costos; base para que el residente estime con menos conceptos |

**Cotas de los niveles:** son del **nivel**, no de una hoja (un nivel tiene varias hojas: arquitectónica, estructural, instalaciones). Se editan con el **engrane de la pestaña del nivel** en la barra superior, y Planos da acceso a las mismas cotas al asignar una hoja. Un solo dato con dos accesos (usuario).

## 15. Cadenas del muro de tabique y de la barda

Decisiones del usuario del 2026-12-04, con las claves del catálogo vigente (`1-mundo/opus/CATALOGO_DE_MATRICES.csv`):

- **El muro de tabique no lleva cadena de desplante: se desplanta de la losa de cimentación.** (El firme `EST-01151` ya dice «armada con cadena de desplante con armex 10×15».) Corrige el PR 223, que le agregaba la CD-1 con `BAP-01100`.
- **El muro de tabique lleva una sola cadena: la intermedia `EST-02310`** (CE1 de 15×20 cm, armex 10×15-4), **a 2.30 m del piso**, y **no lleva cadena de cerramiento**. Arriba de la cadena sigue la mampostería hasta la losa.
- **La altura de la cadena es editable**, con **2.30 m por defecto** (parámetro del tipo de muro).
- **Sobre los vanos hasta 2.00 m** de largo, esa misma CE1 hace de dintel.
- **Si un vano mide más de 2.00 m**, en ese tramo la cadena cambia a **`EST-02320`** (CE2 de 15×25 cm, 4 varillas #4, estribos #2 a 20 cm) y **llega hasta los apoyos**: los **castillos** a cada lado del vano; si junto al vano no hay castillo, se extiende **hasta que encuentre los castillos**.
- **Barda** (prefijo BAP, barda perimetral): desplante `BAP-01100` (o `BAP-03010` si es aparente) y cerramiento `BAP-03030` (aparente CE1 de 20×25 cm).

| Muro | Desplante | Cadena | Vanos de más de 2.00 m |
|---|---|---|---|
| Tabique | No lleva (desplanta de la losa de cimentación) | `EST-02310` intermedia a 2.30 m (editable) | `EST-02320` hasta los castillos |
| Barda | `BAP-01100` o `BAP-03010` | Cerramiento `BAP-03030` | — |

## 16. Otras decisiones del 2026-12-04

- **Altura del muro:** bajo losa, la da el nivel o su zona y el artefacto la reparte (mampostería, cadena, mampostería hasta la losa); en barda y pretil, sin losa arriba, la da el artefacto; un trazo la cambia solo como excepción.
- **Numeración de niveles:** cimentación = 0; azotea = último nivel + 1. *(D-662: se cuentan alturas de piso a techo y no plantas, así que planta baja puede ser 1 y 2.)*
- **Se retira el cambio de concepto por obra desde el Paramétrico** (`enlace_ranura`): el concepto solo vive en el elemento.
- **Claves de conceptos nuevos:** la clave definitiva la asigna **Control de obra al autorizar**, con la siguiente libre **del prefijo del catálogo** (EST, BAP…), sin claves EJ.
- **Agregar partida o concepto y cambiar unidad** viven en el **Árbol**, como parte de editar la estructura.
- **Datos actuales del Cuantificador = ejemplo:** se pueden borrar las obras de ejemplo, lo del Cuantificador, la biblioteca de elementos y artefactos (se recarga con semilla), las propuestas EJ y los presupuestos y programas de esas obras; no se tocan catálogo, prototipos ni usuarios (`3-historia/PLAN-REORDENAMIENTO-CUANTIFICADOR.md`).

## 17. Lo que choca con lo construido

| Construido | Choca con | Qué hay que mover |
|---|---|---|
| Cadenas del muro confinado con concepto desde drivers (PR 223) | §2 y §15 | El concepto se define en la cadena |
| El muro confinado lleva cadena de desplante (`BAP-01100`) y de cerramiento (PR 223) | §15 | Sin desplante; una cadena intermedia `EST-02310` a 2.30 m; `EST-02320` sobre vanos de más de 2.00 m |
| Salidas de instalaciones como un elemento con 3 o 4 conceptos (PR 222, 224, 225) | §2: artefacto de varios elementos | Separar salida, ranura, cableado/tubo y placa/mueble como elementos |
| Escaleras, rellenos e instalaciones colgados de una «zona de losa» | §2 y §7: los límites son los niveles; los espacios son la unidad | Que cuelguen del espacio y del nivel |
| Castillos «estimados» del confinado contra castillos «sembrados» | §6: castillos colocados solos y ajustables | Una sola cantidad, la de los castillos visibles |
| Varios caminos para que un trazo sume a una partida | §2 | Elemento, artefacto o trazo simple, con una sola puerta de escritura |
| Cada elemento propone sus conceptos a su manera | §9 | Un solo flujo |
| El plano no tiene nivel; el nivel vive en cuatro sitios (árbol, texto de la zona de losa, muro, espacio) | §10 | Un solo nivel con sus cotas; cada hoja pertenece a un nivel |
| Elementos trazados con herramienta genérica y luego «Usar como…» | §13 | Herramientas de la columna Construir |
| El vano se coloca sobre cualquier línea o área | §12 | Solo sobre un tramo de muro |
| Una sola barra de herramientas | §13 | Dos columnas flotantes, Construir filtrada por nivel |
| La pestaña Trazos contiene zonas de losa, escaleras, rellenos e instalaciones | §14 | Trazos como navegador; ese contenido pasa a Construir, Espacios y al panel del objeto |
| No hay pestaña Espacios (es un panel dentro de Trazos) | §14 | Pestaña Espacios con catálogo de tipos |

## 18. Lo que sigue abierto

- **El módulo del residente:** traza el muro y pone la altura realizada, o marca el avance de su artefacto en el programa, y de ahí se desglosa la estimación a detalle; en obra, los artefactos deben ayudar a reducir los conceptos de estimación (usuario: «más adelante trabajamos a profundidad esto»).
- **Cómo se crean los conceptos nuevos** (después de completar los que hay).
- **El catálogo de prototipos tiene muchos vacíos por llenar** (usuario).
- **Muros compartidos** entre espacios (D-565: duplican cantidades, no área).
- **El orden de construcción** de lo nuevo: falta el mapa de qué mover en la app, por fases, sin romper lo que funciona.
