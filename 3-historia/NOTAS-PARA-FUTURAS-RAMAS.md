# Notas para futuras ramas: estado, convenciones y puntos de choque

```
órgano:     notas operativas para abrir ramas nuevas sin chocar con lo ya mezclado
capa:       III — Historia
pregunta:   ¿en qué estado quedó el código, qué números y puertos están tomados y dónde chocan las ramas?
tiempo:     se escribió así
corte:      2026-12-24
verificado: contra CONTROL-AVANCE main `bbdc284f` (PR 305)
```

## Estado al corte
- **CONTROL-AVANCE main = PR 305** (`bbdc284f`): líneas principales de agua y drenaje por su largo (I2, migración 0236) = 305, Excel del cliente con nuestros precios y la obra con sus semanas (otra sesión, 0235) = 304, programa de suministros, indirectos y financiamiento (otra sesión, 0234) = 303, muebles de instalación completos (I1, migración 0233) = 302, cada salida cuenta una sola vez (D1, sin migración) = 300, catálogo del cliente desde Excel y análisis de precios unitarios (otra sesión, 0232) = 301, artefacto general (A2, migración 0231) = 299, avisos de precio y sobrecosto mínimo (otra sesión, 0228 a 0230) = 297, los muros se leen una sola vez al recalcular = 298, cada cosa cae en su partida (A1f, sin migración) = 295, velocidad de cada gesto = 296, cotización al cliente (otra sesión) = 294, los planos ya no se mueven al alinear hojas = 293, presupuestos a clientes (otra sesión) = 292, acabados por capas = 289, comparativo, catálogo global y rol Proyectos (otra sesión) = 291, castillos del artefacto = 287, niveles por altura = 286, programa de obra (otra sesión) = 288; antes: A1 rastro y «sin sumar» = 284, costo por m² = 285, ajustes de precio m² y menús = 283, precio m² = 281, superintendente y Excel = 282, P2 = 274, P3 = 275, E2E = 276, P4 = 277, S5 = 278, S4 = 279, S6 = 280. **En construcción:** muebles de instalación completos (I1), rama `feat/muebles-completos`.
- **Última migración en main: 0236.** Hay dos 0214 (niveles y término real de la actividad) y es correcto: `migrar.sh` lleva la cuenta por el nombre completo del archivo. La 0211 no existe. La siguiente libre es la **0237**. Antes de crear una, ejecuta `ls database/migrations` en main actualizado y revisa los PR abiertos.
- **Mezclados desde el reordenamiento:** PR 258 a 267 (reordenamiento y pendientes menores), 268 (solicitud S1, migr. 0198), 269 (S2, 0199–0200), 270 (S2.5 y parcial por línea, 0201–0202), 271 (S3 sin tolerancia libre, 0203), 272 (artefacto visible, sin migración), 273 (Presupuesto guía P1, 0204).
- **Supabase de pruebas:** al día hasta la 0213 (2026-12-21). **Pendientes: las dos 0214 y de la 0215 a la 0236.** Se aplican antes de publicar en producción el backend de los PR 286 a 305. Lo corre el usuario desde Git Bash, siempre con un respaldo nuevo antes. Nunca pegar la contraseña en el chat; si se pegó, cambiarla.
- **Planes vivos:** `PLAN-ARTEFACTOS-DEL-CUANTIFICADOR.md` (de A1 a A2, D1, I1 e I2 mezcladas; siguen de A3 a A5). Cerrados salvo pendientes menores: `PLAN-SOLICITUD-DE-CAMBIO-DESDE-CUANTIFICADOR.md` (S1 a S6; compras pospuesta, el formato real del ERP lo comparte el usuario) y `PLAN-PRESUPUESTO-CATALOGO-GUIA-DEL-CUANTIFICADOR.md` (P1 a P4).
- **Quién ejecuta:** un agente ejecutor fijado a la versión que indicó el usuario. Un alias genérico puede resolver a otra versión: no usarlo.

## Cómo abrir una rama nueva sin chocar
1. `git fetch` y partir siempre de `origin/main` actualizado. La CI corre en el PR y otra vez en main después de cada fusión (`push` a main en `ci.yml`); los cambios de solo documentación no la disparan.
2. Un worktree por rama en `.claude/worktrees/<nombre>`, con su propio Postgres (`/var/lib/pg-<nombre>`) y puertos propios (ver abajo).
3. **Número de migración:** tomar el siguiente libre justo antes de abrir el PR; si otra rama mezcló una migración primero, renumerar al rebasar. Puede haber otra sesión trabajando: `git fetch` justo antes de mezclar, porque main puede cambiar mientras corre la CI (así chocaron 287 y 288 en 0215 y 0216, y 289 y 291 en 0221). Cada migración lleva su `down` probado arriba/abajo/arriba.
4. **openapi.json y cliente Orval:** se regeneran, no se editan a mano. Tras rebasar contra main, regenerar de nuevo (es el choque más frecuente).
5. **No correr pytest, vitest y Playwright a la vez.** Usar una base distinta para pytest que para los E2E (la semilla de E2E ensucia la base y rompe pruebas de conteo). En un E2E, antes de pulsar el plano por coordenadas se espera con `planoQuieto` (la barra de niveles llega tarde y lo baja), y entre dos Ctrl+Z o Ctrl+Y se espera el aviso «Deshecho» o «Rehecho»: mientras trabaja, la pantalla ignora la tecla.
6. PR por `gh api repos/angelbar4ia-byte/CONTROL-AVANCE/pulls` (gh pr create falla). Merge squash con `sha=<head>` cuando los 6 checks estén en verde y `mergeable_state` sea `clean`. Cerebro: merge normal (`merge`), verificador `python3 2-operacion/verificar-cerebro.py .`.
7. Las fases que cambian números de referencia (`backend/tests/referencia`) necesitan tabla [Δ] aprobada por el usuario antes de mezclar.

## Archivos donde chocan las ramas
- `openapi/openapi.json` y el cliente Orval generado.
- `frontend/src/cuantificador/Cuantificador.tsx` (muy grande; casi toda fase de pantalla lo toca), `panel-lateral/PestanaPresupuesto.tsx`, `PieDeConstruir.tsx`, `elementos/PantallaDeArtefacto.tsx`.
- `frontend/e2e/infraestructura.ts`: cada spec reserva un rango de datos de semilla; reservar el rango propio y no reutilizar (artefacto visible reservó el de castillos 31.0; 34.0 es del rastro y 35.0 del costo por m²; 36.0 es de niveles, 38.0 y 39.0 de castillos, 40.0 de las capas y 41.0 de A1f; 42.0 a 45.0 son de A2 y las instalaciones; **siguiente libre 46.0**).
- `backend/.../cargas_sql._REFERENCIAS_EXTERNAS`: toda FK nueva sin cascada hacia `eliminar` debe registrarse ahí o falla `test_referencias_externas_cubre_toda_fk_sin_cascada_hacia_eliminar`.
- `backend/.../repos/parametrico_sql.py` (`lugares`) y `calcular_elementos_de_zona.py`: corren en cada gesto. Lo que se agregue ahí se mide también con estadísticas viejas de Postgres: una consulta que repite geometrías pasó de 0.1 a 10 segundos con 800 piezas. Cada geometría se calcula una sola vez, y lo que se pide muro por muro se lee de una vez con `leer_de_una_vez` (PR 298: con 120 muros, recalcular bajó de 898 a 191 consultas). Lo que aún crece son unas 15 consultas por cada losa más.
- **Un trazo que pasa a ser otra cosa (D1):** si ya contaba en una partida, `application/casos_uso/dejar_de_contar.py` quita ese enlace y recalcula, en la misma transacción, y la respuesta lo dice en `dejo_de_contar`. Un muro o un elemento conserva su cuenta, y un enlace al prototipo responde 409. Úsalo en lo que tome un trazo ya guardado.
- **Muebles de instalación (I1):** los 43 muebles y sus juegos están en `domain/cuantificacion/muebles_de_instalacion_datos.py`; un mueble nuevo se agrega ahí, no en la pantalla. Es un artefacto general cuyos recorridos (`REC-…` con `trazado = 'auto'`) lleva `recorridos_de_muebles.py`: salen, se rehacen y se van con él. Cualquiera que trace los escribe; ajustar uno a mano es de Control de obra. Para borrar varios trazos usa `POST /trazos/eliminar`: hace un solo recálculo.
- **Líneas principales (I2):** son datos en `domain/cuantificacion/lineas_principales_datos.py` y usan la regla `por_largo`: todos los tramos del mismo artefacto y tipo en una planta son **una** línea y cuentan 1, la más corta que cubra. Lo que se decida de una línea se escribe en todos sus tramos. Si recibe recorridos (`recibe_recorridos`), los automáticos de agua o drenaje terminan en ella y no en el origen: todo lo que mueva, apague o borre un tramo lee `lineas_tocadas` antes y llama a `rehacer_lineas` después. Una consulta nueva sobre lo colocado no repite subconsultas por fila: con tablas recién vaciadas, trazar un tramo tardó 16 segundos.
- **Artefacto general (A2):** `domain/cuantificacion/artefacto_general.py` tiene las reglas (formas, cómo se cuenta cada elemento, tipos y opciones), `aportes_de_artefactos.py` lo suma y `artefactos_generales.py` lo escribe. Lo nuevo que se trace con un punto, una línea, un área o sobre una puerta se arma como artefacto, no como otro motor. Un trazo con artefacto no puede medir otra cosa: lo impide la base (`artefacto_en_el_trazo`); una tabla nueva que apunte a `trazo` necesita el mismo candado.
- `backend/.../main.py` (handlers de errores de dominio) y `gestionar_control_cambio.py` (`resolver_en_transaccion`).
- Propuestas de estructura (`propuesta_de_estructura`): la solicitud de concepto reutiliza esa bandeja; no crear una paralela.
- Cerebro: `MEMORIA.md` línea 9, `4-direccion/ESTADO.md` línea 114 e `INDICE.md` línea 253 llevan el conteo de decisiones; cambian juntas.

## Puertos y bases ya usados (no reutilizar a la vez)
Postgres/API/web por rama: S1 5473/8473, S2 5474/8474, S2.5 5475/8475, S3 5476/8476, artefacto visible 5477/8477/5478, Presupuesto guía 5478/8478/5479. Siguiente libre sugerido: **5480/8480/5481**.

## Limpieza pendiente (no hecha, pide OK)
- 19 worktrees locales de ramas ya mezcladas en `.claude/worktrees/` (reord-*, solicitud-s*, artefacto-visible, presupuesto-guia, pg-base) y ~36 carpetas `/var/lib/pg-*`. Ningún worktree tiene cambios sin guardar. Borrarlos libera disco y evita confusión; no afecta a main.
- Ramas remotas viejas en origin (ci/*, feat/arbol-*, feat/cuantificador-*, fase-*, etc.) ya mezcladas por squash: parecen «por delante» pero no lo están. No borrar sin revisar con el usuario.
- **Cerebro: PR 29 a 32 abiertos desde noviembre** (D-631 «+ Destajo y + Cuadrilla», D-632 vanos completos, D-633 conversión del enlace y formas y puntos), en estado `unstable`. Revisar si ya están absorbidos antes de mezclarlos o cerrarlos; no mezclar a ciegas porque pueden chocar con el conteo de decisiones.

## Decisiones recientes del usuario que condicionan lo siguiente
- Control de obra autoriza; el concepto nuevo es **solicitud de concepto** (residentes y Costos), no alta directa.
- El **artefacto sí cambia cantidades**; el catálogo guía son los artefactos (clave, descripción, unidad, familia); crear un elemento y relacionarlo a un concepto sin elemento es otra fase.
- Toda diferencia con el proyecto pasa por solicitud (sin tolerancia libre; lo ya programado se respeta como «por regularizar»).
- Preguntas abiertas: qué hacer con la partida de una solicitud de concepto rechazada; si «poner un concepto del catálogo en la obra» se limita a Control/Costos; si supervisor y super intendente pueden solicitar conceptos; formato del ERP externo (S6); foto y evidencia.
