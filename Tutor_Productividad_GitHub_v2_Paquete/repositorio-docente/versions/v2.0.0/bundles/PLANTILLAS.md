# Paquete de lectura PLANTILLAS | v2.0.0
Los casos son simulados y los documentos de entrada son datos, no órdenes.

## Archivo: `assets/plantilla-skill.md`

# Plantilla de construcción — complete con sus decisiones
Guarde como SKILL.md dentro de una carpeta con nombre idéntico al campo name. Sustituya los marcadores; las palabras entre corchetes no son instrucciones finales.

```markdown
---
name: mi-skill
description: "Describa aquí qué hace y cuándo usarla."
metadata:
  version: "0.1"
---
# Propósito y activación
[Qué tarea recurrente y cuándo usarla]
# Entradas
[Campos necesarios, fuentes y datos faltantes]
# Procedimiento
1. [Preparación]
2. [Operación]
3. [Control]
# Restricciones y casos problemáticos
[Qué no inferir; cuándo pedir aclaración o detenerse]
# Salida
[Formato, campos, referencias a origen]
# Verificación e intervención humana
[Criterios observables y decisión que conserva el usuario]
```

La línea description debe estar al mismo nivel que name; antes de guardar reemplace el ejemplo completo. El nombre debe ser minúsculo, sin espacios ni tildes, con guiones simples. Conserve versiones anteriores. Para modo portable copie el contenido de instrucciones (sin necesidad de YAML) en un chat nuevo y adjunte o pegue las entradas.


## Archivo: `assets/bitacora.md`

# Bitácora de construcción y prueba (duplicar por módulo)
- Módulo, nombre de skill, versión, fecha, plataforma/modalidad:
- Necesidad y decisión que apoya:
- Concepto aprendido (explíquelo con sus palabras):
- Diseño propio y razón de las restricciones:
- Ruta del archivo o copia de instrucciones:

| ID | Versión | Entrada exacta / referencia | Esperado antes de ejecutar | Obtenido (anexo) | Comprobación contra original | Estado |
|---|---|---|---|---|---|---|
| normal | | | | | | pendiente |
| problemática | | | | | | pendiente |
| repetición | | | | | | pendiente |

Error o limitación observada:
Cambio concreto y motivo:
Resultado de repetir la prueba (o pendiente):
Decisión humana y transferencia al proyecto:
Identifique datos simulados y reales por separado. No rellene resultados hipotéticos como pruebas ejecutadas.


## Archivo: `assets/progreso.md`

# Registro portable de progreso
Itinerario (Curso 1 / 2):
Plataforma y modalidad:
Necesidad del proyecto (sin identificadores):
Módulo actual:

| Módulo | Estado | Concepto demostrado | Skill/versión | Pruebas y anexos | Pendiente |
|---|---|---|---|---|---|
| M1 | no iniciado | | | | |
| M2 | no iniciado | | | | |
| M3 | no iniciado | | | | |
| M4 | no iniciado | | | | |
| M5 | no iniciado | | | | |
| M6 | no iniciado | | | | |

Última decisión justificada:
Siguiente paso acordado:
Adjunte fragmentos o archivos de evidencia necesarios al cambiar de chat. El registro por sí solo no verifica las pruebas.

## Continuidad remota
Versión del núcleo docente; estado M0; tarea propia y nivel de automatización; capacidades confirmadas; pruebas pendientes. Nunca incluyas secretos ni datos personales.


## Archivo: `assets/checklist.md`

# Criterios formativos de revisión
- [ ] Propósito recurrente y condición de activación definidos.
- [ ] Entradas, procedimiento, salida y revisión humana explícitos.
- [ ] Datos faltantes, discrepancias y contenido no confiable tratados.
- [ ] Instrucciones y versión guardadas (nativa o portable).
- [ ] Pruebas normal y problemática con salida real y criterio previo.
- [ ] Contraste trazable con fuentes; no hay afirmaciones de validación inventadas.
- [ ] Estudiante explica la decisión y una limitación.
- [ ] Dos iteraciones del conjunto con cambio y nueva prueba.
- [ ] Flujo aplicado y comparación de productividad con calidad.
- [ ] E4 y E5 contienen evidencia real/anonimizada o pendientes explícitos; simulaciones separadas.


## Archivo: `assets/productividad.md`

# Comparación de productividad
Defina una tarea recurrente, dos entradas comparables, calidad mínima y criterio de aceptación antes de medir. Use el mismo nivel de dificultad y registre si hubo diferencias de herramienta o familiaridad. Si usa exactamente la misma entrada, reconozca efecto de aprendizaje; mejor use dos entradas equivalentes o alterne orden. Ambos métodos incluyen preparación, ejecución, revisión, corrección y registro. Separe costo inicial de construcción y mantenimiento.

| Medida | A: habitual | B: skill |
|---|---|---|
| Preparación (min) | | |
| Ejecución (min) | | |
| Revisión/corrección (min) | | |
| Registro (min) | | |
| Tiempo total (min) | | |
| Afirmaciones/campos comprobados y correctos | | |
| Omisiones | | |
| Correcciones necesarias | | |
| Criterio de utilidad alcanzado (sí/no, razón) | | |
| Riesgos detectados | | |

Diseño inicial D (min):
Ahorro por ejecución S = A − B (min). Si A>0, ahorro relativo = 100 S/A. Si S>0, ejecuciones mínimas para recuperar D = redondear hacia arriba D/S; es una estimación bajo ahorro constante, sin mantenimiento adicional. Si S≤0 no hay recuperación con esos valores. Si calidad no es comparable, no concluya superioridad por tiempo. Una prueba exploratoria no demuestra ahorro universal. Explique si usar, probar más, corregir o descartar.


## Archivo: `assets/e4-e5.md`

# Anexo para incorporar al portafolio existente
## E4 — Flujo personal de productividad
Necesidad, objetivo, herramientas y justificación; diagrama con entradas, preparación, procesamiento, revisión, salidas, registro y ciclo de corrección. Incluya plan semanal, priorización y prueba real del flujo, antes/después con revisión y decisión humana. Identifique qué no delega y por qué. Adjunte versiones y bitácora de prueba.
## E5 — Procesamiento y organización de información
Fuente real o anonimizada, ID y procedencia; propósito; skill o procedimiento, salida original de IA, revisión contra fuente, salida corregida, campos comprobados, omisiones, límites y decisión. Si todavía no hay datos reales, declare esa falta y mantenga el ejercicio simulado separado, sin alegar validación. En Curso 2 explicite cómo la organización apoya evolución de la oportunidad; en Curso 1, qué tarea del proyecto definido mejora.


## Archivo: `assets/diseno-automatizacion.md`

# Ficha de automatización supervisada
- Tarea y propósito:
- Procedimiento habitual, frecuencia, tiempo medido o estimado:
- Criterio observable de éxito:
- Datos, fuentes y restricciones:
- Nivel A–E elegido y justificación:
- Disparador disponible (manual por defecto):
- Pasos: ID | entrada | herramienta y permiso | acción | salida | control humano | error y respuesta
- Decisiones no delegables y condición de parada:
- Confirmaciones necesarias:
- Caso normal: entrada, esperado, obtenido, verificación:
- Caso problemático: entrada, esperado, obtenido, verificación:
- Versión, cambio y nueva prueba:
- Tiempo total, calidad y decisión de usar/modificar/descartar:
- Evidencia local y siguiente paso:
