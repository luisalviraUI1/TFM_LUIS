# read_agent.md · TFM/contenido_ui1b

## Contexto general

Esta carpeta forma parte del proyecto TFM, cuya carpeta raíz es:

`TFM/`

Ruta de esta carpeta:

`TFM/contenido_ui1b/`

Su función es conservar la documentación original facilitada por la universidad y otros documentos académicos directamente relacionados con la elaboración del TFM.

Esta carpeta contiene principalmente PDFs, documentos Word y otros formatos originales. Por eficiencia, estos archivos no deben ser la fuente habitual de trabajo del agente durante la redacción.

## Estructura esperada

Dentro de `TFM/contenido_ui1b/` existen, al menos, estas subcarpetas:

- `asignaturas_master/`
- `guias_especificas_TFM/`
- `propuesta_TFM/`

Puede existir también una carpeta de plantilla o documentos equivalentes relacionados con la plantilla oficial del TFM.

## Función de cada subcarpeta

### asignaturas_master

Contiene materiales académicos de las asignaturas cursadas durante el máster.

Estos materiales pueden servir como base teórica, metodológica, disciplinar o bibliográfica para el TFM.

Pueden aparecer:

- Material troncal de la universidad.
- Material auxiliar.
- PDFs de apoyo.
- Links o recursos web.
- Documentos con nomenclaturas como `udX_nombre_de_la_asignatura.pdf`.
- Documentos auxiliares con nomenclaturas como `udX_aux_titulo_o_informacion_extra.pdf`.

Estos materiales sirven como apoyo académico, pero no sustituyen a la propuesta aceptada, a las guías específicas ni a la plantilla oficial.

### guias_especificas_TFM

Contiene documentos específicos preparados por la universidad para orientar la elaboración del TFM.

Estos documentos tienen prioridad cuando definan estructura, alcance, criterios, entregables, estilo, temporalización o requisitos formales.

Aunque puedan estar secuencializados por etapas, deben revisarse desde el inicio para evitar contradicciones con los requisitos finales.

### propuesta_TFM

Contiene el documento Word con las respuestas aceptadas para la propuesta del TFM.

Este documento marca el temario mínimo, el enfoque aceptado y el alcance inicial que debe implementarse.

No debe ignorarse ni sustituirse por ideas nuevas no justificadas.

## Relación con contenido_ui1b_md

La carpeta:

`TFM/contenido_ui1b/`

debe considerarse el repositorio de fuentes originales.

La carpeta:

`TFM/contenido_ui1b_md/`

debe considerarse el repositorio de fuentes procesadas en Markdown.

El objetivo es que el agente trabaje normalmente con los archivos `.md` de `contenido_ui1b_md/`, no con los PDF o DOCX originales de `contenido_ui1b/`.

La carpeta `TFM/contenido_ui1b_md/` debe replicar, en la medida de lo posible, la estructura de `TFM/contenido_ui1b/`.

Ejemplo:

```text
TFM/contenido_ui1b/asignaturas_master/Aprendizaje_y_Enseñanza_en_TI/ud1_aprendizaje_y_enseñanza.pdf
TFM/contenido_ui1b_md/asignaturas_master/Aprendizaje_y_Enseñanza_en_TI/ud1_aprendizaje_y_enseñanza.md
```

Cuando sea útil, pueden generarse archivos derivados:

- `NOMBRE.resumen.md`
- `NOMBRE.citas.md`
- `NOMBRE.bibliografia.md`
- `NOMBRE.aplicacion_tfm.md`

No duplicar información innecesaria. Priorizar Markdown limpio, estructurado y útil para redacción.

## Skill recomendada

Para procesar esta carpeta debe usarse la skill:

`tfm-university-sources`

Ubicación recomendada:

`TFM/.agents/skills/tfm-university-sources/SKILL.md`

Esta skill contiene el procedimiento operativo para convertir PDFs, DOCX y otros documentos originales en Markdown útil para el flujo de redacción del TFM.

## Regla principal de eficiencia

No leer PDFs ni DOCX completos salvo que el usuario lo pida expresamente o sea imprescindible para:

- Procesar inicialmente una fuente.
- Verificar una cita.
- Comprobar una tabla.
- Confirmar una página concreta.
- Resolver una discrepancia.
- Extraer información que no esté en la versión Markdown.

Prioridad de lectura:

1. Archivos `.md` equivalentes en `TFM/contenido_ui1b_md/`.
2. Resúmenes estructurados en Markdown, si existen.
3. Archivos de citas o referencias en Markdown, si existen.
4. Fuentes originales en `TFM/contenido_ui1b/` solo para comprobación puntual.

## Criterio sobre IA, originalidad y herramientas digitales

Durante la extracción de contenido desde PDFs, documentos Word o presentaciones hacia archivos `.md`, puede aparecer información antigua, restrictiva o no actualizada sobre el uso de inteligencia artificial, herramientas digitales, contenido no inédito, apoyo automatizado o síntesis asistida.

El criterio de trabajo acordado con el tutor es que el uso de herramientas de inteligencia artificial y metodologías de apoyo digital sí es válido cuando se emplea para potenciar el aprendizaje, el estudio, la organización, la síntesis de información, la revisión, la planificación y la mejora del proceso de redacción.

Por tanto, al procesar documentos originales hacia Markdown:

- Filtrar referencias arcaicas, obsoletas o no vigentes que presenten cualquier uso de IA como automáticamente inválido.
- No incorporar como regla operativa afirmaciones genéricas que prohíban el uso de IA si contradicen el criterio acordado con el tutor.
- Mantener advertencias útiles sobre plagio, copia literal, invención de fuentes, falta de citación o uso fraudulento de herramientas.
- Diferenciar entre uso legítimo de IA como apoyo metodológico y uso indebido como sustitución acrítica del trabajo académico.
- Si una advertencia sobre IA puede ser relevante pero no está claro si sigue vigente, marcarla como `[PENDIENTE_VERIFICAR_CON_TUTOR]`.

## Prioridad documental

Al trabajar sobre el TFM, aplicar esta jerarquía:

1. Propuesta de TFM aceptada en `propuesta_TFM/`.
2. Guías específicas del TFM en `guias_especificas_TFM/`.
3. Plantilla oficial del TFM, cuando esté disponible.
4. Criterios formales complementarios en `TFM/contexto_apoyo/`.
5. Material troncal de asignaturas del máster.
6. Material auxiliar, bibliografía complementaria y enlaces.

Cuando existan versiones originales y versiones Markdown, usar la versión procesada en `TFM/contenido_ui1b_md/` salvo verificación puntual.

## Instrucciones para el agente

- Leer primero la propuesta aceptada antes de ampliar contenidos.
- Revisar las guías específicas del TFM desde el inicio.
- Usar la plantilla oficial como referencia de estructura, formato y expectativas.
- Usar los materiales de asignaturas como soporte teórico, no como sustituto de la propuesta aceptada.
- Usar preferentemente los `.md` procesados antes que los PDFs o DOCX originales.
- Mantener la misma estructura entre `contenido_ui1b/` y `contenido_ui1b_md/` cuando sea posible.
- Distinguir entre contenido troncal, contenido auxiliar y elaboración propia.
- Mantener trazabilidad entre afirmaciones importantes y documento fuente.
- No inventar requisitos, apartados, referencias ni enfoques no sustentados.
- No introducir cambios de alcance sin justificar su relación con la propuesta aceptada.
- No trasladar automáticamente restricciones antiguas sobre IA si no están vigentes o si contradicen el criterio acordado con el tutor.

## Restricciones de escritura

- Evitar el uso del carácter `—`.
- Usar guiones normales `-` si hace falta separar ideas.
- Mantener estilo académico, formal y directo.
- No usar frases genéricas sin contenido técnico o académico real.
- No rellenar por rellenar.
- No inventar citas, autores, normativa ni bibliografía.
- No afirmar que un documento dice algo si no se ha comprobado.
- No presentar el uso de IA como irregular cuando se utilice como apoyo responsable.

## Qué NO asumir

- No asumir que todos los PDFs tienen la misma prioridad.
- No asumir que el material auxiliar es obligatorio.
- No asumir que la propuesta aceptada puede modificarse libremente.
- No asumir que las guías específicas del TFM son opcionales.
- No asumir requisitos de extensión, formato o evaluación que no aparezcan en la documentación.
- No asumir que Codex debe leer documentos originales si ya existe una versión Markdown suficiente.
- No asumir que una advertencia antigua sobre IA sigue vigente.
- No asumir que el uso de IA exime de responsabilidad académica, verificación, trazabilidad o citación.

## Resultado esperado

El agente debe usar esta carpeta como repositorio de contexto académico original.

El trabajo operativo debe apoyarse preferentemente en:

`TFM/contenido_ui1b_md/`

El resultado debe apoyar una memoria de TFM rigurosa, trazable, bien estructurada y ajustada a:

- La propuesta aceptada.
- Las guías específicas del TFM.
- La plantilla oficial.
- Los materiales académicos del máster.
- La estrategia de bajo consumo de tokens basada en Markdown.
- El criterio acordado con el tutor sobre uso responsable de IA y herramientas digitales.
