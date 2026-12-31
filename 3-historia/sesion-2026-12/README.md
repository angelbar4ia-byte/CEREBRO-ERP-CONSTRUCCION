```
órgano:     sesión de diciembre de 2026: lo construido, lo decidido y lo que sigue
capa:       III — Historia
pregunta:   ¿qué quedó hecho en esta sesión, en qué PR y qué queda abierto?
tiempo:     se cerró así
corte:      2026-12-03
verificado: PR 192 a 226 de CONTROL-AVANCE mezclados con los 6 checks en verde; el CI de main pasó tras cada mezcla
```

# Sesión de diciembre de 2026

## Lo construido (PR mezclados en CONTROL-AVANCE)

| PR | Qué | Migración |
|---|---|---|
| 208, 209 | Fase 4: escaleras con cotas y cimentación con cotas de desplante | 0145, 0146 |
| 210 | Escalera: descansos propios y escalones de abanico | 0148 |
| 211 | Relleno dinámico de azotea (bajadas, pendiente, hilos de nivel) | 0147 |
| 212, 213 | Corona del muro de cimentación en el arranque de la cadena; cantera rosa como elemento | sin migración |
| 214 | Espacios por prototipo: herencia, desvinculación y avisos | 0149 |
| 215 | No se traza sin escalar; polígono de descanso desde el visor | sin migración |
| 216 | Artefacto del muro de sillar y cantera rosa (mampostería de la plantilla) | sin migración |
| 217 | Bastones: traslape (E2), escalones nuevos propuestos (E3), alambre de amarre (E4) | sin migración |
| 218 | Corrección de raíz de un E2E intermitente (`Nueva medición` esperaba la unidad del concepto) | sin migración |
| 219 | Propuesta automática de escala al abrir un PDF sin escala | sin migración |
| 220, 221 | Muro de concreto y zapata corrida | 0151, 0152 |
| 222 | Instalación hidrosanitaria: salida por aparato y recorrido de tubería con exceso | 0153 |
| 223 | Primer artefacto de muro: tabique confinado, castillos y cadenas | 0154 |
| 224 | Instalación de gas | 0155 |
| 225 | Instalación eléctrica | 0156 |
| 226 | `migrar.sh`: la huella de una migración ignora los CR (checkout de Windows) | sin migración |

Migraciones que nunca existieron: 0139, 0140 y 0150.

## Migración de la base de pruebas (Supabase)

Se aplicó desde Git Bash con `database/scripts/migrar.sh`: respaldo previo de 4.7 MB (`respaldar.sh`) y 27 migraciones pendientes, de la 0127 a la 0156. El PR 226 se hizo porque 106 migraciones estaban registradas con huella CRLF y 20 (0029 a 0050) con huella LF, y el runner las daba por «cambiadas después de aplicarse». El usuario escribió «LISTO» tras aplicar; la salida final de `./migrar.sh --estado` (`0 pendientes`) no se llegó a ver.

## Archivos de esta carpeta

- `DECISIONES-Y-PENDIENTES.md`: las decisiones del usuario, en orden, y lo que sigue sin responder.
- `CLAVES-PROVISIONALES-EJ.csv`: las 66 claves provisionales EJ sin autorizar (64 de esta sesión y dos del desagüe del mini split, PR 315), con una columna para la decisión de Control de obra.
- `RECONOCIMIENTO-HIDROSANITARIO.md` y `RECONOCIMIENTO-ARTEFACTO-MURO.md`: los dos reconocimientos de solo lectura.

## Lo que sigue abierto

- Autorizar o rechazar las 66 claves provisionales (`EJ-701` a `EJ-898`, ver el CSV). Dos claves se repiten entre familias del mockup (`EJ-761` y `EJ-771`).
- Fases F4 a F7 del primer artefacto de muro: dalas sobre vano, desplante interrumpido en puertas, castillos en jambas y esquinas, acabados desde el muro, validación como compuerta.
- Cadenas del muro confinado: qué concepto paga el desplante y cuál el cerramiento, que deben decir los drivers del Paramétrico (`EST-02310`, `EST-02320`, `BAP-01100`). Hoy van propuestos «por confirmar».
- Anomalías de catálogo que el usuario revisa antes de proponer correcciones (hidrosanitaria, gas y eléctrica): ver los reconocimientos y las preguntas de cada elemento.
- Preguntas abiertas de cada elemento (en su tarjeta: E1 a E11 escalera y abanico, H1 a H11 hidrosanitaria, G1 a G10 gas, E1 a E11 eléctrica, M1 a M7 muro de concreto, Z1 a Z6 zapata corrida, CR1 a CR4 cantera, R8 a R12 relleno).
- Vanos y domos: se decidió que NO son elementos, porque no son actividades.
- Propuesta de escala automática: solo PDF; imágenes escaneadas necesitarían OCR.
