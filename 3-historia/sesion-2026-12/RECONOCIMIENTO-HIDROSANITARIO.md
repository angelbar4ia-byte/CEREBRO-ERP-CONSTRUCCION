```
órgano:     reconocimiento del catálogo hidrosanitario
capa:       III — Historia
pregunta:   ¿qué conceptos, recetas y brechas tiene hoy el catálogo para hidráulica y sanitaria?
tiempo:     se registró así
corte:      2026-12-03
verificado: lectura de solo lectura sobre los CSV de 1-mundo/opus y el código; lo no verificado está marcado como suposición
```

# Reconocimiento hidrosanitario (solo lectura) — 2026-12-02

Leyenda: [V] verificado en datos/código; [S] suposición mía.

## 0. Dónde está el catálogo vigente [V]
Ruta: /home/user/cerebro-erp-construccion/1-mundo/opus/ (los scripts backend/scripts/verificar_*_contra_csv.py reciben esa carpeta como argumento).
- CATALOGO_DE_MATRICES.csv (472 conceptos; cols: C, Clave, Descripción, Unidad, costo..., Familia, Subfamilia, Tipo)
- ANALISIS_DE_BASICOS_CONCEPTOS.csv (2,568 líneas APU: Clave Padre, Clave Hijo, Descripción, Unidad, Cantidad, Costo, Importe, Tipo[Material|Contrato], Origen)
- ANALISIS_DE_BASICOS_COMPUESTOS.csv (267 líneas de auxiliares AUX-)
- CATALOGO_DE_MATERIALES.csv (386 insumos), CATALOGO_DE_TRABAJOS.csv (265 destajos MO*), CATALOGO_DE_MANO_DE_OBRA.csv, CATALOGO_DE_FLETES.csv
- CATALOGO_DE_PRESUPUESTO.csv (3,231 filas, 7 prototipos como capítulos CAS-0000x; col. "Ruta paramétrica" vacía en lo hidrosanitario)
- Tabla de puntos por prototipo: 1-mundo/fuentes/parametricos/TABLA_APARATOS_SALIDAS.xlsx (hojas GRUPOS, ETAPAS, ANCLAS, SISTEMAS, ASIGNADAS)
- La semilla SQL (control-avance/database/seeds/) NO trae catálogo (solo disciplina 'HID' Hidrosanitaria en 01_semilla_canonica.sql:41).
- En el código de la app NO hay ninguna referencia a IHD-/ISN-/MSA- (grep en backend/src y frontend/src: 0). Todo es trabajo nuevo.

## 1. Mapa de conceptos [V]
Unidades: todos "sal" (salida) salvo MSA = "pza". NO existe ningún concepto por ml ni por m².

### Instalación Hidráulica (36)
- IHD-01010..01120 (13 conceptos, "Salida hidráulica para X de CPVC", sal): vertedero 01010, lavadero 01020, lavamanos 01030, WC 01040, regadera 01050, tarja 01060 (+asador 01062), llave nariz 01070, refrigerador 01080, boiler 01090 (3/4"), hidroneumático 01100 (1"), lavadora 01110, lavavajillas 01120. $152 a $825. En presupuesto van en etapa CIM (embebidas en losa).
- IHD-02010..02120 (13 "Ranura y conexión hidráulica para X en muro", sal; mismos aparatos): se miden en etapa PB/PA, "HIDRÁULICA MUROS". Solo MO + accesorios.
- Líneas (10, cada una con un "desarrollo" fijo en metros, unidad sal): fría 3/4" IHD-02001 (60 m), 02002 (27 m), 02003 (48 m); caliente 3/4" 02101 (60), 02102 (27), 02103 (48); cisterna-hidroneumático 1" 02201 (6 m), 02202 (12), 02203 (12); acometida/toma domiciliaria 1/2" IHD-02220 (12 m).
- Excepción en zona: IHD-00110 aparece en presupuesto (HIDRÁULICA MUROS PB) sin unidad y NO está en el catálogo de matrices (es una partida de ingeniería/agrupadora).

### Instalación Sanitaria (61: 41 ISN-01, 17 ISN-02, 2 ISN-10, 1 INS-02)
- ISN-01xxx "Salida sanitaria para X" con VARIANTES por desarrollo y conexiones (en la descripción): vertedero 01010; lavadero 01020; lavamanos 01030/31/32/34; WC 4" 01040 (sal lateral)/01041 (sal trasera)/01042 (entrepiso)/01043 (Yee); regadera 01050..01054; tarja 01060, 01063, 01065, 01067 y asador 01062, 01064, 01066; lavadora 01071/72; respiración 01080; lavavajillas 01090/91; BAN 3" 01110 y 01112; BAP 3" 01111/13/14/21 (+ 01115/01116 "conexión", $10.20); mini split PVC HD 1/2" 01130..01133; coladera 01140; coladera jardín 01141. 
- ISN-02001..02005 "Línea principal sanitaria PVC 6\"" con desarrollo 15/24/30 m (sal; 02002 y 02004 son duplicados de la misma descripción, ver DICCIONARIO-DATOS.md l.74-75).
- ISN-02010..02130 (12 + 02110/02111/02061): "Ranura/Corte y conexión sanitaria para X en muro". ISN-02061 existe SIN APU y a $0 (D-529: pendiente de analizar). INS-02010 "Corte y conexión ... vertedero".
- ISN-10010 / ISN-10011: salida de ventilación PVC 4" (1 m / 3 m).

### Muebles Sanitarios y Accesorios (17, pza; en el presupuesto bajo MUEBLES/ILUM > HIDRO-SANITARIOS)
MSA-01010 WC; 01021 regadera (accesorios); 01030 monomando lavamanos; 01040 llave+tapa coladera vertedero; 01050 lavadero y accesorios; 01061 mezcladora tarja premium; 01070 llave nariz; 01080 salida refri; 01090 calentador 80 l; 01101 bomba presurizadora 1 hp; 01110 llaves nariz lavadora; 01120 rejilla respiración; 01150 llave asador; 01160 válvulas lavavajillas; 01170 coladera piso; 01171 coladera jardín; 01180 accesorios minisplit.

### Piezas puntuales que NO están en estas tres familias pero existen [V]
- Registro sanitario 60x40 OBE-01020 (pza $1,525.71) y su tapa OBE-01021 (Albañilería); cisterna: obra OBE-01011/13/14/15 y prefabricada EQU-01011 (pza $8,214.18, trae tubo CPVC 1" 3 m); murete de instalaciones OBE-04010 (pza $8,715.87).
- Gas: familia Instalación de Gas (21), fuera de alcance por ahora.

## 2. Recetas (APU) [V]
Patrón: la tubería va DENTRO de cada salida con longitud fija; no hay concepto de tubería suelta.
- IHD-01040 (salida WC): HID-00024 tubo CPVC 1/2 (M) 1.0; HID-00012 tee 3/4 x1; HID-00009 reducción bushing x1; HID-00004 codo 1/2x90 x1; HID-00016 tapa x1; HID-00001 cemento 0.125; MOH-05040 "MO SALIDA HCA WC" PZ 1 x $312.50 (destajo, Tipo Contrato).
- IHD-01050 (regadera): tubo 1/2 x3 m, tee 3/4 x2, red. bushing x2, codo 1/2x90 x2, codo 3/4x45 x1, tapas x2, cemento 0.125, MOH-05050 $312.50.
- IHD-01090 (boiler 3/4"): HID-00023 tubo 3/4 x6 m, tee x2, codo 3/4x90 x3, tapón x2, cemento, MOH-01020 $625.
- Todas las salidas hidráulicas: MOH-05010..05120 a $312.50 (boiler $625, llave/refri $125); material = tubo CPVC 1/2 de 1 a 3 m + 4-6 conexiones + cemento + lija (HID-00026).
- Líneas principales fría (IHD-02001, 60 m): HID-00023 tubo 3/4 x60 m, tee x5, codo 3/4x90 x15, codo 1/2x90 x3, cople x4, tubo 1/2 x6 m, codo 3/4x45 x2, tapón, red. bushing, cemento, ACE-00001 alambre recocido 1 kg, lija. **SIN línea de mano de obra** (ni IHD-02001..03, 02101..03, 02201..03: sin MOH). Solo la acometida IHD-02220 trae MOH-01220 $600.
- Ranuras IHD-02xxx: casi solo MO (MOH-06010..06120 $50-$300) + 1 codo; IHD-02050 (regadera) $1,000.64 incluye tubo 1/2 x3 m + MOH-06050 $300 (precio anómalo para una "ranura"; [S] posible error del catálogo, hay que confirmarlo).
- Sanitaria: tubo en TMO (tramo; 2" SAN-00021 $122.01, 3" SAN-00020 $200, 4" SAN-00019 $307.51, 6" SAN-00018 $758.50; tramo = 6 m [S] por 0.3333 TMO = 2 m en ISN-01030). Ejemplo ISN-01040 (WC 4"): tubo 4" 0.5 TMO, codo 4x90 sal lat x1, codo 4x45 x1, pegamento SAN-00002 0.2, MOS-04040 $312.50 -> $544.26. ISN-01030 (lavamanos 2", 2 m): tubo 2" 0.3333 TMO, yee 4x2, codos 2x90 y 2x45, pegamento 0.1, MOS-02030 $312.50 -> $402.37. ISN-01110 (BAN 3"): tubo 4" 0.667 TMO + tubo 3" 1 TMO + yee 6x4 + codos + MOS-01030 "MO BAJADAS" $225.
- ISN-02001 (línea principal 6", 24 m): tubo 6" 4 TMO (=24 m), 10 codos 4x45, yee 6x4, yee 4x4, reducciones, lata de gas, MOS-06010 $2,000 (pza por línea completa). ISN-02002 y 02005 no traen MO.
- Material "MP-HD": mini split usa PVC HD 1/2 (HID-00061 tubo en TMO, HID-00055..59 conexiones HD).
- Muebles (MSA-01010 WC $3,011.64): EQU-00005 sanitario $2,475, adaptador, válvula angular HID-00041, manguera SAN-00050, teflón, silicón COM-00372, cuello de cera SAN-00208, MOS-08010 $300. MSA-01090 calentador: EQU-00011 $2,987 + válvulas/mangueras/gas + MOS-08090 $300.
- Insumos disponibles (por ml o tramo): CPVC 1/2 (HID-00024 $13.01/m), 3/4 (HID-00023 $27.51/m), 1" (HID-00022 $44/m); PVC sanitario 2/3/4/6" (SAN-00021/20/19/18 por TMO) y 1 1/2" (SAN-00180 $25/m); HD 1/2 (HID-00061). Conexiones CPVC 1/2, 3/4, 1" y sanitarias 2/3/4/6" (HID-000xx, SAN-000xx). Familias en CATALOGO_DE_MATERIALES: Hidráulico 46, Sanitario 55, Equipamiento 21.
- Destajos MOH (23) y MOS (45) en CATALOGO_DE_TRABAJOS.csv: todos por PZ (salida/conexión/colocación/línea completa); NINGUNO por ml.

## 3. Lo que NO existe en el catálogo [V]
Se confirma en CATALOGO_DE_MATRICES/MATERIALES/TRABAJOS:
1. Tubería por METRO LINEAL como concepto (hidráulica o sanitaria) y destajo MO por ml. Las líneas existen solo con desarrollos fijos (60/27/48 m, 6/12 m, 15/24/30 m) y precio por línea completa.
2. Mano de obra en las líneas principales hidráulicas (IHD-02001..03, 02101..03, 02201..03) y en ISN-02002/02005.
3. Cobre, PEX/Kitec (solo un conector HID-00213), PVC hidráulico, tubo galvanizado: no hay tubería. Solo CPVC (1/2, 3/4, 1), PVC sanitario y PVC HD 1/2.
4. Tinaco, hidroneumático como equipo (solo la salida IHD-01100 y bomba EQU-00070/MSA-01101), trampa de grasa, fosa séptica/biodigestor, pozo de absorción, registro pluvial.
5. Registros sanitarios por pieza existen (OBE-01020) pero no como concepto de la familia Sanitaria ni con tubería de acometida a registro por ml.
6. Salida sanitaria con longitud parametrizable: hoy son variantes por descripción (ISN-01030/31/32/34...).
7. Fusión hidrosanitaria (B-91/D-460): no hay claves nuevas aún.
### Claves provisionales [V]
- En main: la última usada es EJ-830 (relleno.py:160). EJ-840 NO está en main: la usa la rama feat/cantera-rosa-elemento (cantera rosa) y EJ-850/EJ-851 la rama feat/muro-concreto-zapata-corrida (muro de concreto), ambas sin integrar. Hay un worktree en control-avance/.claude/worktrees/muro-concreto. Por tanto la siguiente clave libre segura es EJ-860 (reservar bloque EJ-860..879 para hidrosanitaria; revisar de nuevo antes de empezar). La regla del repo es renumerar si hay choque (relleno.py:235).
- Candidatos propuestos: EJ-860 tubería CPVC por ml 1/2, EJ-861 3/4, EJ-862 1"; EJ-863 tubería PVC sanitaria por ml 2", EJ-864 3", EJ-865 4", EJ-866 6"; (si se confirman) tinaco, registro/pozo, trampa de grasa, y MO por ml de instalación (placeholder sin importe, como hace colado_por_ml.py con "<concepto>-MO").

## 4. Cómo cuenta hoy el Cuantificador y qué reutilizar [V salvo [S]]
- PLAN-CUANTIFICADOR.md:397: drivers HIDROSANITARIAS/GAS/ELÉCTRICAS = "salidas o puntos por aparato"; hoy se cubren con "conteo con punto con forma" y "conteo automático por plantilla (F2.4)"; la lectura con IA de simbología (F-32) está en espera. Lo mide el trazo tipo punto (ST_Point -> medida "conteo", propuestas.py:46; ConteoAutomatico.tsx: marcar símbolo con dos clics, correlación en imagen, las coincidencias entran como PROPUESTAS que no suman hasta aceptarlas, D-596). Hoy un punto cuenta contra una actividad/concepto del árbol, no hay noción de aparato.
- Elemento paramétrico (elementos_parametricos.py): TIPOS = castillo|lineal|zapata|losa con UNIDAD pza|ml|pza|m² y GEOMETRIA punto|linea|punto|area. La tabla elemento_parametrico limita el tipo con un CHECK (migración 0104: ck_elemento_parametrico_tipo) y hay tablas de zona con CHECK de elemento_clave (relleno_zona, escalera_zona), así que un tipo nuevo exige migración (la siguiente libre es 0149).
- Patrón recomendado:
  * "Salida de aparato" -> castillo/zapata (tipo punto, pza), con receta calculada en el servidor, y conceptos por contexto/etapa (conceptos_de_elemento.py: ranuras y estado autorizado/propuesto, contexto nivel/ubicación). Un aparato toma VARIOS conceptos a la vez (salida hid CIM + salida san CIM + ranura PB + mueble), igual que el castillo toma acero, colado y cimbra por separado: encaja con "una parte = un concepto por contexto".
  * "Recorrido de tubería" -> elemento lineal (trabe/cadena; elementos_lineales.py, ml sobre el eje) más el patrón propuesta+destajo placeholder de colado_por_ml.py (concepto nuevo EJ-, clave provisional, sin precio, "<concepto>-MO" sin importe).
  * Conjunto por espacio -> plantilla (muro_plantilla.py: versiones, "por validar -> validada") y espacios.py (baño, cocina; reparte cantidades por espacio): un "paquete de baño" colocaría las salidas de golpe.
  * Zona con conceptos nuevos propuestos y autorización por Control de obra: relleno_de_zona.py / escalera_de_zona.py con GestionarPropuestasDe* (autorizacion_de_elementos.py).
- [S] El enlace de ranuras (enlaces_de_ranura.py) es la vía natural para amarrar cada parte con la partida del árbol por nivel/etapa (CIM/PB/PA).

## 5. Reglas de campo y datos de prototipos
- D-387 (MEMORIA.md l.463): precedencia técnica: las instalaciones en muro van ANTES de la cadena de cerramiento (violada en ALAMO 18; hoy eléctrica). D-388 (l.464): hidráulica y sanitaria en muro NO cruzan la cadena salvo en la línea que sube a Planta Alta; sanitaria HID-00411 salió 21/abr (limpia); hidráulica HID-00023 (tubo troncal 3/4") salió 22/abr (cimentación) y 2/jun (muros PB, para losa de entrepiso EST-00090). Solo eléctrica queda como deficiencia. D-453/D-454 (l.529-530): las etapas de instalaciones se quedan separadas en todos los niveles; solo Hidráulicas y Sanitarias se fusionarán después como Hidrosanitarias con claves nuevas sin reescribir las actuales (B-91; D-460 diseña la fusión: "INSTALACIONES HIDROSANITARIAS" + CIM/PB/PA, claves ECO nuevas; ECO-00039 "HIDRO-SANITARIOS" ya existe en Muebles). 
- Estructura real del presupuesto [V, CATALOGO_DE_PRESUPUESTO.csv]: por etapa y nivel: "INSTALACIONES SANITARIAS CIM" (ISN-01xxx; LOSA CIMENTACIÓN), "INSTALACIONES HIDRÁULICAS CIM" (IHD-01xxx + líneas IHD-02001/02101/02202/02220), "INSTALACIONES SANITARIAS PB/PA" (SANITARIAS MUROS ISN-02xxx; PRETILES ISN-01114..16; EXTERIOR ISN-01141+ISN-02004), "INSTALACIONES HIDRÁULICAS PB/PA" (HIDRÁULICA MUROS IHD-02xxx), "MUEBLES/ILUM > HIDRO-SANITARIOS" (MSA), "ASADOR > INSTALACIONES" (IHD-02062/ISN-02062).
- Cada aparato genera entonces ~4-5 partidas: p. ej. WC en Zafiro = IHD-01040 x4 (CIM) + ISN-0104x x4 (CIM, 2/1/1 de variantes lat/tras/Yee) + IHD-02040 x4 (muros PB) + MSA-01010 x4 (mueble).
- PRUEBA-ALAMO-18.md: ALAMO 18 = prototipo DIAMANTE CON CHIMENEA (l.23); no trae conteo de salidas (solo salidas de almacén; l.389-420, P-38 abierta) y sanitaria no confirma avance con material (D-381/382). PRUEBA-ZAFIRO-1.md: sin conteo de salidas (solo razones sanitarias 1.03, hidráulicas 1.00, l.152-153). PRUEBA-SIETE-PROTOTIPOS.md l.138-145 declara "instalaciones escalan por salidas" y remite a la tabla.
- SALIDAS por prototipo [V, TABLA_APARATOS_SALIDAS.xlsx hoja SISTEMAS/GRUPOS]: HIDROSANITARIAS (puntos) = Zafiro 1.0 35, Rubí 35, Zafiro Plus 41, Jade 36, Diamante− 49, Diamante+ 49 (es ALAMO 18), Oro 4.01 41. $/salida ~ $1,744 a $2,092 (media $1,904, CV ~7.5%). Aparte "fuera de puntos": conceptos fijos ~$9.7-10.0k y redes por m² ~$8.4-11.6k.
- Desglose por aparato [V, GRUPOS] (Zafiro / Diamante+ / Oro): WC 4/5/5; lavamanos 4/6/7; regadera 3/5/4; tarja 1/1/1; lavadero 1/1/1; lavadora 1/2/1; lavavajillas 1/1/1; refrigerador 1/1/1; boiler 1/1/1; llave nariz 3/4/3; minisplit (condensado) 4/5/5; respiración 3/5/5; bajada pluvial 6/11/2; coladera de jardín 1/1/1; coladera 0/0/1; BAN 0/0/3 (Zafiro Plus 2). Anclas: IHD-01xxx para hidráulicas, ISN-01111/01113 BAP, ISN-02130 minisplit, ISN-01080 respiración, ISN-01140/01141 coladeras, ISN-01110 BAN, MSA-01171 coladera jardín en Oro.
- Hay sistema de "libros curados"/ajustes manuales en Oro (columna Validación; Zafiro coincide en todos).

## 6. Propuesta de elementos
(Todo en conceptos del catálogo; lo que falta, concepto provisional EJ- sin precio.)

A. HIDRÁULICA
1. Salida hidráulica de aparato (tipo punto, pza). Parámetros editables: aparato (lista: WC, lavamanos, regadera, tarja, tarja asador, lavadero, vertedero, llave nariz, refri, lavadora, lavavajillas, boiler, hidroneumático), diámetro (1/2" por defecto; 3/4" boiler; 1" hidroneumático), nivel/etapa. Conceptos: salida CIM IHD-01xxx del aparato; ranura y conexión en muro IHD-02xxx (si hay muro); mueble MSA-01xxx (opcional). Cuenta como conteo; las recetas ya vienen en el APU.
2. Recorrido de tubería hidráulica (tipo línea, ml). Parámetros: material (CPVC), diámetro (1/2, 3/4, 1"), fría/caliente, desarrollo medido, desperdicio, conexiones por m o por quiebre. Conceptos: EJ-860..862 tubería CPVC por ml PROPUESTOS (insumos HID-00022/23/24 por m, + conexiones proporcionales a las líneas IHD-02001/02101; MO sin destajo por ml). Alternativa: asignar la línea al concepto existente más cercano (IHD-02001/02002/02003) cuando el desarrollo coincida.
3. Equipo/pieza puntual (pza): calentador (MSA-01090), bomba presurizadora (MSA-01101), cisterna (EQU-01011 / OBE-01011..15), tinaco (propuesto), hidroneumático (IHD-01100 + 02100).

B. SANITARIA
1. Salida sanitaria de aparato (punto, pza): aparato, diámetro de descarga (2" lavamanos/regadera/tarja; 4" WC; 3" BAN/BAP), variante (lateral/trasera/Yee/entrepiso), desarrollo. Conceptos: ISN-01xxx de la variante; ranuras ISN-02xxx; MSA. La variante elige la clave exacta (hoy codificada en la descripción).
2. Bajadas/respiraciones (punto): BAP ISN-01111/13/14/21, BAN ISN-01110/12, respiración ISN-01080, ventilación ISN-10010/11, coladera ISN-01140/01141 + MSA-01170/01171.
3. Recorrido de tubería sanitaria (línea, ml): material PVC sanitario, diámetro 2/3/4/6", pendiente [S]; conceptos EJ-863..866 propuestos por ml; las líneas principales existentes ISN-02001..05 (6" 15/24/30 m) como referencia/ajuste.
4. Registro sanitario (punto): OBE-01020 + tapa OBE-01021 (existen).
5. Paquete "baño/cocina/lavandería" (plantilla por espacio): conjunto de aparatos que dispara las salidas hid + san + muebles de un solo clic, con versiones y validación como muro_plantilla; reusa el conteo por prototipo (GRUPOS) como valor por defecto estimado.

## 7. Preguntas abiertas (por impacto)
1. Dos formas de medir al mismo tiempo (puntos y ml): ¿el ml es la medición principal de la tubería (y la salida solo cuenta el aparato y sus accesorios) o es un complemento? Sin esta decisión se duplica el tubo, porque cada salida del catálogo YA trae 1-6 m de tubo (p. ej. IHD-01050 3 m, ISN-01030 2 m). ¿Se resta el tubo de las salidas del recorrido, o el recorrido solo cuenta lo que excede el desarrollo de la salida?
2. ¿Se aceptan conceptos nuevos EJ-86x por ml de tubería (CPVC 1/2, 3/4, 1" y PVC 2/3/4/6") con receta tubo + % de conexiones y sin precio, y la MO por ml queda como placeholder? ¿O prefieren pagar la tubería solo con los conceptos de "línea principal" de desarrollo fijo?
3. Mano de obra: las líneas hidráulicas (IHD-02001/02101/02201) no traen destajo; ¿cuál destajo MOH aplica o debe crearse? ¿Y la MO sanitaria de línea es solo MOS-06010 por pieza?
4. Variantes sanitarias: ¿el usuario elige la variante (lateral/trasera/Yee, desarrollo 2 m/3 m) o el sistema usa una por defecto por aparato? ¿Cómo se decide entre ISN-01030/31/32/34 cuando el plano no lo dice?
5. Etapas: ¿la salida va en CIM (losa) y la ranura en PB/PA? ¿Una salida de PA va en la etapa PA (los datos de Diamante/Oro muestran ISN-01 y IHD-02 en PA, y salidas IHD-01 en PB)? ¿El nivel decide la clave de ranura?
6. Alcance de lo puntual: ¿incluir cisterna (EQU-01011 u OBE-01011..15), registro sanitario (OBE-01020/21), tinaco, calentador y bomba como elementos propios? ¿Y qué es IHD-00110 (aparece en presupuesto sin matriz)?
7. Pluviales y exteriores: BAP (6 a 11 por prototipo, ISN-01111/13/14/21 y las "conexión" 01115/01116 a $10.20), coladera y coladera de jardín: ¿entran ahora en sanitaria o aparte (obra exterior, INS-)?
8. Materiales que el catálogo no tiene (cobre, PEX, tinaco, trampa de grasa, fosa): ¿se usan en algún prototipo o se ignoran?
9. Anomalías de catálogo a confirmar sin editar el CSV: IHD-02050 ranura de regadera $1,000.64; ISN-02050 $6.67 sin APU; ISN-02061 en cero y sin APU (D-529); duplicados ISN-02002/02004, ISN-02001/02005, IHD-02202/02203; claves con ranura IHD-02060/02062 con destajo MOH-02060/02062 de "conexión"; MOH vs MOS mezclados en INS-02010.
10. Reparto por espacio: un mismo aparato dentro de un baño que comparte muro; ¿cómo se asigna la salida a un espacio (D-566, reparto 100% / mitad y mitad no aplica a puntos)?
11. ¿Los conteos de TABLA_APARATOS_SALIDAS.xlsx (35/41/49 salidas) se usan como conteo estimado por defecto o solo como validación contra lo medido (regla del cerebro: el paramétrico aprende de lo medido, no al revés)?
12. Numeración EJ: ¿reservamos EJ-860..879 para hidrosanitaria (las ramas abiertas ya usan EJ-840, 850 y 851)?
