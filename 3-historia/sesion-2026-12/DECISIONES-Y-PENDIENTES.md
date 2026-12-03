```
órgano:     decisiones del usuario y pendientes de la sesión de diciembre de 2026
capa:       III — Historia
pregunta:   ¿qué se decidió y qué sigue abierto después de las fases 4 a instalaciones?
tiempo:     se registró así
corte:      2026-12-03
verificado: registro tomado de la conversación; cada decisión es palabra del usuario, cada pendiente es una pregunta sin respuesta
```

# Decisiones del usuario (reconstruido tras reinicio; lo esencial)
## Bastones (PR 197 y siguientes)
- Corte = largo capturado, INCLUYE 2 ganchos de 12 diámetros (o `gancho_cm`); tramo recto = largo − ganchos; escalón de catálogo nombrado por el recto; largo por defecto sin dato = 120 cm.
- E2: SÍ, traslape de 40 diámetros cuando pasa de 6 m. E3: PROPONER escalones nuevos (conceptos propuestos, provisionales). E4: SÍ alambre de amarre «tras fórmula».
## Sillar / cantera rosa
- Muro de sillar amarillo 19 cm (BAP-01010, PET-00008, MEZ-07010, MOE-02016, driver `desperdicio_mamposteria`). Cantera rosa 20 cm = EJ-840 provisional (PET-00014, MEZ-07010), sin destajo. EST-02080 es «sillar de cantera gris», NO se asume cantera rosa. Block hueco sin concepto = bloquea.
- «El muro de sillar y cantera rosa primero como elemento (hecho) y después realizamos el artefacto; los paramétricos utilizan los artefactos para los drivers».
- Plantillas: material de mampostería paramétrico; validación bloquea partes/materiales sin concepto; otras advertencias con casilla.
## Otros ya mezclados (referencia): relleno dinámico (EJ-830 arenilla, ALB-03014 mortero 5 cm), escalera descansos/abanico (EJ-820), cimentación (EJ-802, corona = piso − 0.20), espacios por prototipo (0149), gate de escala (no trazar sin escala; punto sí).

## 2026-12-02
- Vanos y domos como elementos (Q70): NO. El usuario no está seguro de que sean elementos porque no son actividades → se QUITAN de pendientes; siguen como trazos/huecos que restan en fachada y muros.
- Gate de escala mezclado (PR 215): no se traza sin escala; el conteo de piezas (punto) sí. Pendiente: proponer la escala automáticamente al abrir un plano.

## 2026-12-02 · Muros de concreto y zapata corrida (preguntas nuevas; el texto original de Q104–Q109 no está en el cerebro)
- Muro de concreto: DOS conceptos, «acero + cimbra» y «concreto», como los castillos (mismo patrón que castillo: un concepto de concreto y otro de armado/cimbra). Espesor EDITABLE. Acero = parrillas de varillas editables (varilla y separación por muro).
- Zapata corrida (EST-03110): se mide con LÍNEA en el plano con ancho, peralte y desplante (concreto, acero y cimbra por geometría).
- Excavación y relleno de la zanja: INCLUIDOS en el elemento (sin concepto aparte). Contradice la idea previa de que el desplante/excavación iban aparte → ahora van dentro del elemento (zapata corrida y muro de concreto).
- Pendiente de confirmar al construir: claves de conceptos (existentes en catálogo o propuestos provisionales, siguiente libre tras EJ-840), valores por defecto de espesor/separación.

## 2026-12-03 · Plan de instalaciones (hidrosanitaria, gas, eléctrica) — decisiones de planeación
- Orden: HIDROSANITARIA PRIMERO (luego gas y eléctrica).
- Medición: LAS DOS: puntos/salidas por aparato Y recorridos (tubería/ducto como línea con diámetro, material, longitud).
- Hidráulica y sanitaria SEPARADAS por ahora (la fusión B-91 «Hidrosanitarias» se ejecuta cuando se cree la versión nueva de la plantilla); diseñar para soportar ambas.
- Recetas: de los conceptos y APU del catálogo vigente (conciliar; lo que falte = propuesto provisional sin precio, regla F7).
- Contexto: familias del catálogo Eléctrica 73, Sanitaria 61, Hidráulica 36, Gas 21, Muebles sanitarios 17; precedencia D-387/D-388: solo eléctrica en muro va antes de la cadena de cerramiento.

## 2026-12-03 · Hidrosanitaria: decisiones tras el reconocimiento (ver RECONOCIMIENTO-HIDROSANITARIO.md)
- Catálogo accesible en /home/user/cerebro-erp-construccion/1-mundo/opus/ (CATALOGO_DE_MATRICES.csv 472 conceptos, ANALISIS_DE_BASICOS_CONCEPTOS.csv APU, MATERIALES, TRABAJOS, PRESUPUESTO). Todas las salidas del catálogo son «sal» (por salida); ninguna por ml.
- Cada salida YA incluye 1–6 m de tubo → el recorrido medido SOLO CUENTA EL EXCESO (largo medido − tubo que ya trae cada salida; si es menor, no suma). Evitar doble conteo.
- Conceptos nuevos por ml (tubería CPVC 1/2", 3/4", 1" y PVC sanitario 2", 3", 4", 6"): SÍ proponerlos PROVISIONALES sin precio (claves EJ libres: verificar contra main actual; el agente sugirió EJ-860…879; EJ-840 ya está en main, EJ-850/851 son de la rama muro-concreto).
- Líneas hidráulicas sin mano de obra en el catálogo: dejarlas SIN mano de obra (sin destajo).
- Anomalías del catálogo (IHD-02050 a $1,000.64; ISN-02061 sin APU en $0; pares duplicados ISN-02002/02004, ISN-02001/02005, IHD-02202/02203): «las reviso yo antes» → el usuario las revisa; NO proponer correcciones aún; el elemento no debe depender de ellas.
- Nota: el agente leyó un main local viejo; migraciones libres y claves EJ hay que verificarlas contra origin/main antes de numerar.
- Por prototipo (salidas): Zafiro 35, Rubí 35, Zafiro Plus 41, Jade 36, Diamante− 49, Diamante+ 49, Oro 41.

## 2026-12-03 · Primer artefacto muro (tabique confinado: castillos + cadenas) — ver RECONOCIMIENTO-ARTEFACTO-MURO.md
- Alcance: el primero armado completo = muro de tabique confinado; resultado: muro dibujado que suma sus conceptos correctos al presupuesto; se planea desde la app construida (no el mockup).
- Conceptos de las cadenas (desplante vs cerramiento; candidatos EST-02310, EST-02320, BAP-01100): «LOS DRIVER DEL PARAMÉTRICO DEBE DECIR» → el concepto que paga cada cadena lo determinan los drivers del Paramétrico (no se fija a mano ni se deduce del catálogo); revisar las ranuras/drivers del Paramétrico para saber cuál es cuál.
- Los castillos del confinado SÍ restan de la mampostería (muro neto).
- La mampostería la decide el artefacto (por material y nivel) y el usuario puede cambiarla; crea el enlace en Eje y quita el defecto de 2 caras.
- Dalas sobre vano y desplante interrumpido en puertas: NO en la primera entrega (fase posterior F4).
- Plan propuesto: F0 cerebro; F1 semilla K-1..K-8 + cadenas con conceptos por escalón; F2 mampostería por material/nivel en Eje; F3 rehacer tomas al editar + nivel/etapa explícitos + reparto por partida; F4 cadenas con vanos/uniones/desplante y dalas; F5 castillos en jambas/esquinas; F6 acabados; F7 validación compuerta; F8 E2E muro del ejemplo (10 m × 3.00 m, puerta 0.90×2.10, ventana 1.20×1.20, K-1 cada 3 m → 26.67 m² EST-02010 en Eje; 5 pza K-1; 15 ml EST-02110; 10 ml cada cadena). Camino mínimo: F1, F2, rehacer tomas de F3, F8.
- Sin resolver Q17, Q19, Q20, Q27; hallazgos: dos catálogos de castillos (código vs elemento_parametrico sin cargador), tomas desactualizadas, doble conteo entre niveles sin test, nivel/etapa inferidos del primer enlace.

## 2026-12-03 · Gas y eléctrica (siguen a la hidrosanitaria, PR 222 mezclado)
- El usuario pidió seguir con gas y eléctrica. Se aplican por analogía las decisiones de hidrosanitaria: puntos/salidas + recorridos; el recorrido cuenta solo el exceso sobre el tubo/cable que ya trae cada salida; conceptos nuevos por ml provisionales sin precio (reglas F7); sin destajo inventado; no depender de anomalías del catálogo; recetas del catálogo vigente (opus/).
- Reservas: gas migración 0155, rango E2E 26.0, claves EJ-880..889; eléctrica migración 0156, rango 27.0, claves EJ-890..899 (verificar contra origin/main).
- Eléctrica: precedencia de campo D-387/D-388: es la única instalación en muro que debe ir ANTES de la cadena de cerramiento (deficiencia real). Familia IEC- (habilitado eléctrico), ELE- (poliducto); 73 conceptos de Instalación Eléctrica, 21 de Instalación de Gas.
