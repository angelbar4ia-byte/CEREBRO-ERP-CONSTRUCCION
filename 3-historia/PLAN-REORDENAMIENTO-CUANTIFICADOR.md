# Plan de reordenamiento del Cuantificador hacia el modelo D-659

```
órgano:     plan por olas para llevar lo construido al modelo acordado del Cuantificador
capa:       III — Historia
pregunta:   ¿en qué orden se mueve la app al modelo D-659 sin romper lo que funciona, y quién lo ejecuta?
tiempo:     se planeó así
corte:      2026-12-04
verificado: tres mapas de impacto de solo lectura contra CONTROL-AVANCE origin/main b69d2cb3 (PR 226), en 3-historia/plan-cuantificador-2026-12/; nada construido todavía
```

> Lleva lo construido hasta el PR 226 al modelo de `3-historia/MODELO-DEL-CUANTIFICADOR.md` (D-659). Lo pidió el usuario: «elabora un plan con agentes que utilicen Sonnet». Los detalles por tema (archivos, tablas, E2E afectados) están en los tres mapas: `plan-cuantificador-2026-12/MAPA-A-NIVELES-MUROS.md`, `MAPA-B-ELEMENTOS-ESCRITURA.md` y `MAPA-C-PANTALLA-ESCENARIOS.md`.

## 0. Reglas del plan

1. **Nada se rompe ni se pierde:** cada cambio de datos es *expand → contract* (se agrega lo nuevo, conviven los dos, se retira lo viejo al final).
2. **Los números no cambian salvo a propósito.** Antes de la primera fase se fija una **prueba de cantidades de referencia** (golden): un juego de obras de prueba con sus cantidades por concepto. Toda fase la corre antes y después; si algo cambia sin estar anunciado, la fase no se mezcla.
3. **Las fases que cambian números a propósito** se marcan **[Δ]**; su PR lleva la tabla de diferencias y no se mezclan sin el visto bueno del usuario.
4. **Un PR por fase**, chico y revisable, con los 6 checks de CI en verde.
5. **Se conservan nombres y `data-testid`** de pestañas, botones y paneles mientras se mueven (56 specs E2E usan las pestañas por nombre).
6. **Las obras existentes no cambian de comportamiento** con los flujos nuevos (aceptación por parte, escenario 5) hasta que se activen por obra.

## 1. Quién lo ejecuta

- **Cada fase la ejecuta un agente con el modelo Sonnet**, en su propio worktree, con su propia base de datos y puertos, commit y push tras cada bloque verde (hay reinicios del entorno), sin force-push, integrando `main` con merge.
- **Claude (la sesión principal) supervisa:** revisa el PR, espera los 6 checks, mezcla con guarda de sha, vigila el CI de `main` y corrige por causa raíz cualquier falla.
- **Paralelismo:** dos agentes a la vez como regla (tres solo si no comparten archivos), porque los PR en paralelo chocan en el contrato OpenAPI, el cliente Orval y el comentario de rangos E2E, y por el límite de uso.
- **Numeración:** cada agente reserva su migración y su rango E2E al arrancar y los verifica contra `main`.

## 2. Olas

Cada fase lleva su origen en los mapas (A = geometría, B = escritura, C = pantalla) y su tamaño (S, M, L).

### Ola 0 · Preparar el terreno (sin cambiar números)

| Fase | Qué | Origen | Tamaño |
|---|---|---|---|
| 0.1 | Prueba de cantidades de referencia (golden) de obras de prueba | nuevo | S |
| 0.2 | Corregir el aviso de colocación de plantilla («los castillos no se restan» ya es falso) | A·D0 | S |
| 0.3 | Dividir `Cuantificador.tsx` (4,416 líneas): panel lateral y estado de herramientas a componentes, sin cambiar ids ni textos | A·B0, C·C0 | M |
| 0.4 | Clasificación declarativa elemento / artefacto / caso especial, con prueba guardia | B·B1 | S |
| 0.5 | Una sola función de escritura de cantidades (`Aporte`): refactor con comparación exacta viejo/nuevo; cerrar el hueco de la toma general que se escribe en todas las actividades | B·B2 | M-L |

Paralelo: 0.1 primero; luego 0.2 ∥ 0.3 ∥ 0.4; 0.5 al final de la ola.

### Ola 1 · Niveles y lectura

| Fase | Qué | Origen | Tamaño |
|---|---|---|---|
| 1.1 | `nivel_de_obra` con cotas (piso, entrepiso, espesor de losa) colgado del `nivel` del catálogo; `plano.nivel_de_obra_id` | A·A1 | S-M |
| 1.2 | Pestañas de nivel con engrane para las cotas; Planos asigna cada hoja a un nivel | A·A2, C·C13 | M |
| 1.3 | Resumen de diferencias por parte, solo lectura (sin migración) | C·C1 | M |
| 1.4 | Trazos como navegador (por concepto, tipo y espacio; selección en los dos sentidos) | C·C3 | S |
| 1.5 | Bandeja única de propuestas de conceptos (el endpoint existe, ninguna pantalla lo usa) | B·B3 | M |
| 1.6 [Δ] | El concepto de cada cadena vive en la cadena (deja de salir de la ranura) | A·D1, B·B5a | M |

### Ola 2 · Nodos, partes y catálogo

| Fase | Qué | Origen | Tamaño |
|---|---|---|---|
| 2.1 [Δ] | La hoja da el nivel; la altura del nivel entra en la cadena de alturas | A·A3 | M |
| 2.2 | Nodos de la red de muros en solo lectura (`muro_nodo`, cada tramo sigue siendo un trazo de 2 vértices) | A·B1 | M |
| 2.3 | Presupuesto con partes, resumen y envío; **aceptación por parte con interruptor por obra** (apagado en las existentes) | C·C2, C·C10 | M + L |
| 2.4 | Alta al catálogo de los conceptos autorizados con clave definitiva y alias de la provisional | B·B4 | M |
| 2.5 | Marco de paletas flotantes movibles (Medir y Construir) | C·C5 | M |
| 2.6 | Pestaña Espacios, reubicando los paneles que hoy están en Trazos | C·C4 | S |

### Ola 3 · Construir

| Fase | Qué | Origen | Tamaño |
|---|---|---|---|
| 3.1 | Zonas colgadas del nivel; tablas `*_zona` con `nivel_id`, `zona_id` opcional y sin borrado en cascada | A·A4, B·B6 | L |
| 3.2 | «Trazar muro» con muro activo, y columna Construir con tipo activo unificado sobre las herramientas existentes | A·B2, C·C6 | L |
| 3.3 | Tabla `castillo` (origen regla o manual) sin cambiar números | A·D2 | L |
| 3.4 | Vano solo sobre tramo de muro | A·C1 | S-M |
| 3.5 | Puerta y ventana como concepto por pieza ligado al vano | A·C2 | M |
| 3.6 | Salidas de instalaciones como artefacto de varios elementos (eléctrica, hidrosanitaria, gas) | B·B5b | M ×3 |
| 3.7 | Catálogo de tipos de espacio | C·C8 | L |
| 3.8 | Paramétrico en tres papeles (parámetros, tasas, crecimiento) | C·C9 | M |
| 3.9 | Árbol solo estructura; Trabajos como árbol de mano de obra | C·C7 | M |

### Ola 4 · Red completa

| Fase | Qué | Origen | Tamaño |
|---|---|---|---|
| 4.1 | Mover un nodo ajusta los tramos | A·B3 | M |
| 4.2 [Δ] | Uniones derivadas del nodo (una sola fuente; retira la detección por cercanía) | A·B4 | M |
| 4.3 [Δ] | Castillos por reglas en nodos, cruces y separación; jambas opcionales | A·D3 | M |
| 4.4 | Recintos detectados y línea divisoria; espacios desde la red | A·B6 | L |
| 4.5 | Cimentación como red por nodos y copia de la red de planta baja | A·E1, A·E2 | M + L |
| 4.6 | Mover paneles y rutas de zona a sus lugares nuevos | B·B7 | L |
| 4.7 | Retirar los menús «Usar como…» | C·C14 | M |

### Ola 5 · Prototipos

| Fase | Qué | Origen | Tamaño |
|---|---|---|---|
| 5.1 | Versiones de prototipo por cantidades; la obra guarda de qué versión salió | C·C12 | L |
| 5.2 | Escenario 5: prototipo nuevo o versión nueva, cantidades heredadas sustituidas por lo medido | C·C11 | L |

No van en paralelo con la 2.3 (comparten `actividades_sql.py`).

### Ola 6 · Retirar lo viejo (contract)

Niveles en texto libre, ranuras de cadena, castillos como vano, rutas de zona y partir las polilíneas antiguas en tramos (opcional) (A·A5, A·D4, A·B5, B·B8).

## 3. Preguntas que bloquean, por ola

**Ola 1**
1. ¿En qué lugar de la cadena de alturas entra el nivel? (hoy: trazo > zona > plantilla > 3.00 m)
2. ¿Qué número de nivel llevan cimentación y azotea? (hoy el número va de 1 a 99)
3. El cambio de concepto por obra desde el Paramétrico (`enlace_ranura`): ¿se retira o queda como excepción?
4. ¿Qué concepto paga la cadena de cerramiento (EST-02310 o EST-02320) y cuál la de desplante (hoy BAP-01100, que está bajo pretil)?

**Ola 2**
5. «Comprobar» contra un prototipo compartido: ¿el árbol propio de la obra se crea en la primera aceptación o se exige antes?
6. Con aceptación por parte, ¿se retira la desviación con umbral que hoy se propone al medir?
7. Si el Árbol es solo estructura, ¿dónde viven «agregar partida o concepto» y «cambiar unidad»?
8. ¿Quién asigna la clave definitiva de los EJ y se renumeran? (EJ-761 y EJ-771 repetidas; EJ-830 sin verificar)

**Ola 3**
9. ¿Existen en el catálogo los conceptos de puerta y ventana por pieza, y salen del tipo del vano o se eligen por vano?
10. ¿Un castillo sigue restando metros lineales o solo m² de hueco?
11. Losa (EJ-800) y zapata corrida (EJ-860) son un concepto con varias cosas adentro: ¿se quedan como elemento de un concepto o se parten?
12. Los recorridos de instalaciones: ¿elementos independientes o parte del artefacto de la salida?
13. Un elemento sin espacio hoy no escribe cantidad: ¿debe contar?

**Ola 4**
14. En un nodo, ¿los muros se miden a ejes sin recorte o se conserva el recorte de medio grosor de la unión a tope? (decide si cambian los números de muros)
15. Las polilíneas ya medidas: ¿se parten en tramos o quedan como antes?

**Ola 5**
16. ¿La versión de prototipo es una copia completa o solo las diferencias?
17. ¿Qué pasos de parte aplican en el escenario 5, y el prototipo se publica cuando todas sus partes estén autorizadas?
18. ¿Una casa ya asignada deja de heredar los cambios de espacios del prototipo? (hoy la herencia llega a todas las obras)

## 4. Riesgos principales

- **Doble conteo** mientras conviven lo viejo y lo nuevo (nodos con uniones por cercanía, castillos en `vano` y en su tabla nueva): una sola fuente por cosa en cada momento.
- **La función SQL de cantidad de muro** (`app.cantidad_conversion`, redefinida cuatro veces) no se toca en las fases de nodos.
- **Dar de alta los EJ** hace aparecer cantidades que hoy no cuentan: se anuncia como [Δ] si mueve números.
- **E2E que cambian:** cerca de 16 specs de muros y zonas, y los de pestañas; cada mapa los lista por fase.
- **Las tablas `*_zona` se borran en cascada con la zona:** se corrige en la 3.1 antes de mover nada más.
