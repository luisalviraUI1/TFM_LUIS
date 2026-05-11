# read_agent.md · TFM/ejemplos_TFM

## Contexto general

Esta carpeta forma parte del proyecto TFM, cuya carpeta raíz es:

`TFM/`

Ruta de esta carpeta:

`TFM/ejemplos_TFM/`

Su función es almacenar ejemplos de Trabajos Finales de Máster de años anteriores o de otras universidades.

Estos documentos deben utilizarse únicamente como referencia formal, estilística y estructural.

No deben utilizarse como fuente de contenido para el TFM actual.

## Estructura de la carpeta

Dentro de esta carpeta existen, al menos, dos subcarpetas principales:

- `TFM/ejemplos_TFM/ejemplos_UI1B_wuolah/`
- `TFM/ejemplos_TFM/ejemplos_camilo_jose_cela/`

## Carpeta ejemplos_UI1B_wuolah

Ruta:

`TFM/ejemplos_TFM/ejemplos_UI1B_wuolah/`

Esta carpeta contiene ejemplos de TFM de años anteriores vinculados a la Universidad Isabel I de Burgos.

Son los ejemplos más relevantes de esta carpeta porque pertenecen a la misma universidad en la que se redactará el TFM actual.

Deben usarse con cautela porque:

- Pueden corresponder a convocatorias anteriores.
- Pueden seguir plantillas distintas a la plantilla vigente.
- No necesariamente comparten temática, alcance, enfoque ni contenidos con el TFM actual.
- No sustituyen a las guías específicas del TFM ni a la plantilla oficial actual.

Uso permitido:

- Analizar formalidades de escritura académica.
- Observar estilo de redacción aceptado en la universidad.
- Identificar estructuras habituales.
- Ver cómo se integran citas, referencias, tablas, figuras y anexos.
- Observar tono, nivel de detalle y lenguaje académico.
- Detectar patrones compatibles con las guías actuales.

Uso no permitido:

- Copiar contenido.
- Copiar explicaciones.
- Copiar temática.
- Copiar datos, tablas, figuras, resultados o argumentos.
- Usar estos ejemplos como fuente bibliográfica del TFM.
- Reproducir estructuras que contradigan la plantilla actual o las guías vigentes.

## Carpeta ejemplos_camilo_jose_cela

Ruta:

`TFM/ejemplos_TFM/ejemplos_camilo_jose_cela/`

Esta carpeta contiene ejemplos de TFM procedentes de otras universidades.

No deben tomarse como baseline principal.

Su utilidad es secundaria y se limita a observar aspectos generales de escritura académica, formalidad y presentación.

Uso permitido:

- Observar lenguaje académico.
- Observar formas de introducir objetivos, metodología o conclusiones.
- Observar patrones de citación y referencias.
- Analizar estilo técnico y formal.
- Detectar recursos expresivos útiles para una memoria académica.

Uso no permitido:

- Tomarlos como modelo principal.
- Priorizar su estructura sobre la de la Universidad Isabel I.
- Copiar contenido, ideas, datos, explicaciones, tablas o referencias.
- Aplicar criterios de formato que contradigan la plantilla o las guías actuales del TFM.

## Relación con ejemplos_TFM_md

La carpeta:

`TFM/ejemplos_TFM/`

debe considerarse el repositorio de ejemplos originales.

La carpeta:

`TFM/ejemplos_TFM_md/`

debe contener la versión Markdown procesada de esos ejemplos.

La carpeta `ejemplos_TFM_md/` debe replicar, en la medida de lo posible, la estructura de `ejemplos_TFM/`.

Ejemplo:

```text
TFM/ejemplos_TFM/ejemplos_UI1B_wuolah/ejemplo_01.pdf
TFM/ejemplos_TFM_md/ejemplos_UI1B_wuolah/ejemplo_01.md
```

Cuando sea útil, también pueden generarse archivos derivados:

- `NOMBRE.formalidades.md`
- `NOMBRE.estructura.md`
- `NOMBRE.referencias.md`
- `NOMBRE.checklist_aprovechable.md`

No generar archivos innecesarios si el contenido puede recogerse de forma clara en un único `.md`.

## Skill recomendada

Para procesar esta carpeta debe usarse la skill:

`tfm-example-analysis`

Ubicación recomendada:

`TFM/.agents/skills/tfm-example-analysis/SKILL.md`

Esta skill contiene el procedimiento operativo para analizar ejemplos de TFM sin copiar contenido y extrayendo únicamente patrones formales, estructurales y estilísticos.

## Relación con contenido_ui1b_md

La carpeta:

`TFM/contenido_ui1b_md/`

contiene la versión procesada en Markdown de los documentos oficiales y académicos relevantes para el TFM, incluyendo guías específicas, plantilla, propuesta aceptada y materiales de asignaturas.

Para cualquier decisión sobre estructura, requisitos, alcance, formato o criterios de evaluación, debe tener prioridad `contenido_ui1b_md/`.

Los ejemplos solo deben usarse como apoyo formal y comparativo.

## Jerarquía de prioridad

Al trabajar sobre el TFM, aplicar esta jerarquía:

1. Propuesta aceptada en `TFM/contenido_ui1b_md/propuesta_TFM/`.
2. Guías específicas en `TFM/contenido_ui1b_md/guias_especificas_TFM/`.
3. Plantilla oficial vigente en `TFM/contenido_ui1b_md/plantilla_TFM/`.
4. Requisitos complementarios en `TFM/contexto_apoyo/`.
5. Ejemplos de TFM de la Universidad Isabel I en `TFM/ejemplos_TFM_md/ejemplos_UI1B_wuolah/`.
6. Ejemplos de otras universidades en `TFM/ejemplos_TFM_md/ejemplos_camilo_jose_cela/`.

Los ejemplos nunca deben prevalecer sobre las guías, la plantilla o la propuesta aceptada.

## Objetivo del procesamiento a Markdown

El procesamiento de los ejemplos debe centrarse en extraer información útil para la redacción formal del TFM.

No debe centrarse en resumir el contenido temático de cada trabajo.

Para cada ejemplo, priorizar la extracción de:

- Estructura general del documento.
- Tipo de capítulos y apartados.
- Nivel de detalle habitual.
- Estilo de redacción académica.
- Formas de introducir objetivos.
- Formas de justificar la metodología.
- Formas de redactar conclusiones.
- Uso de citas en el cuerpo del texto.
- Presentación de referencias bibliográficas.
- Tratamiento de tablas, figuras y anexos.
- Formalidades recurrentes.
- Aspectos compatibles o incompatibles con la plantilla actual.

## Instrucciones para el agente

- Procesar los documentos originales solo una vez, salvo revisión concreta.
- Trabajar después con los `.md` generados.
- Separar claramente ejemplos de Universidad Isabel I y ejemplos de otras universidades.
- Dar mayor valor formal a los ejemplos de `ejemplos_UI1B_wuolah/`.
- Usar `ejemplos_camilo_jose_cela/` solo como referencia secundaria.
- No copiar ni parafrasear contenidos temáticos.
- No importar bibliografía de los ejemplos salvo petición expresa y verificación de pertinencia.
- Contrastar cualquier patrón observado con las guías actuales en `TFM/contenido_ui1b_md/`.
- Marcar como `[PENDIENTE_VERIFICAR]` cualquier formalidad útil que no esté confirmada por las guías actuales.

## Restricciones de escritura

- Evitar el uso del carácter `—`.
- Usar guiones normales `-` si hace falta separar ideas.
- Mantener estilo académico, formal y directo.
- No inventar criterios de evaluación.
- No inventar requisitos de formato.
- No afirmar que una práctica es válida si solo aparece en un ejemplo.
- No usar ejemplos como sustituto de guías oficiales.
- No generar redacciones largas si basta con una extracción estructurada.

## Qué NO asumir

- No asumir que los ejemplos antiguos siguen la plantilla actual.
- No asumir que los ejemplos de otras universidades son aplicables a la Universidad Isabel I.
- No asumir que la estructura de un ejemplo debe replicarse en el TFM actual.
- No asumir que las referencias de los ejemplos son útiles para el TFM actual.
- No asumir que el contenido de los ejemplos tiene relación con la temática del TFM actual.
- No asumir que un TFM anterior es perfecto por haber sido depositado.

## Resultado esperado

El agente debe usar esta carpeta como repositorio de ejemplos formales de TFM.

El resultado principal debe ser una carpeta paralela en Markdown:

`TFM/ejemplos_TFM_md/`

con la misma arquitectura que:

`TFM/ejemplos_TFM/`

Los archivos Markdown generados deben servir para que futuros trabajos de redacción consulten patrones formales, estructurales y estilísticos sin abrir repetidamente PDFs, Word o PowerPoint.

La finalidad no es aprender el contenido de los TFM de ejemplo, sino aprender cómo se redacta, estructura, cita y presenta una memoria académica.
