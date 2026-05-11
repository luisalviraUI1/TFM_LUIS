# AGENTS.md · TFM

## Contexto general del repositorio

Este repositorio contiene la organización, documentación, fuentes procesadas, borradores y memoria final del Trabajo Final de Máster.

Carpeta raíz esperada:

`TFM/`

El objetivo del repositorio es redactar una memoria de TFM en español académico, formal, trazable y ajustada a las guías, plantilla y propuesta aceptada por la Universidad.

## Estructura principal

La estructura de trabajo esperada es:

```text
TFM/
├─ .agents/
│  └─ skills/
│     ├─ tfm-university-sources/
│     ├─ tfm-example-analysis/
│     ├─ tfm-legal-framework/
│     └─ tfm-donapea-programming-analysis/
├─ _memoria/
├─ contenido_ui1b/
├─ contenido_ui1b_md/
├─ contexto_apoyo/
├─ ejemplos_TFM/
├─ ejemplos_TFM_md/
├─ ejemplos_PROGRAMACION_DONAPEA/
├─ ejemplos_PROGRAMACION_DONAPEA_md/
├─ guides_and_context/
├─ leyes/
├─ leyes_md/
└─ AGENTS.md
```

## Diferencia entre read_agent.md y SKILL.md

Los archivos `read_agent.md` son contexto local de carpeta. Explican qué contiene una carpeta, cómo debe interpretarse, qué prioridad tienen sus fuentes y qué no debe asumirse.

Los archivos `SKILL.md` son procedimientos reutilizables. Explican cómo ejecutar un tipo de tarea, por ejemplo procesar PDFs a Markdown, analizar ejemplos de TFM o construir el marco normativo.

Regla práctica:

- Si la información describe una carpeta concreta, debe ir en `read_agent.md`.
- Si la información describe un flujo de trabajo reutilizable, debe ir en `.agents/skills/NOMBRE/SKILL.md`.
- Las skills deben ubicarse en la carpeta raíz `TFM/.agents/skills/`, no dentro de subcarpetas como `TFM/leyes/.agents/`.

## Skills disponibles

### tfm-university-sources

Ubicación:

`TFM/.agents/skills/tfm-university-sources/SKILL.md`

Uso:

Procesar documentación universitaria original de `TFM/contenido_ui1b/` hacia Markdown en `TFM/contenido_ui1b_md/`.

### tfm-example-analysis

Ubicación:

`TFM/.agents/skills/tfm-example-analysis/SKILL.md`

Uso:

Analizar ejemplos de TFM de `TFM/ejemplos_TFM/` y generar archivos Markdown en `TFM/ejemplos_TFM_md/`, sin copiar contenido.

### tfm-legal-framework

Ubicación:

`TFM/.agents/skills/tfm-legal-framework/SKILL.md`

Uso:

Procesar normativa BOE/BON de `TFM/leyes/` hacia Markdown en `TFM/leyes_md/` y redactar el marco normativo del TFM.

### tfm-donapea-programming-analysis

Ubicación:

`TFM/.agents/skills/tfm-donapea-programming-analysis/SKILL.md`

Uso:

Procesar programaciones didácticas reales de Donapea de `TFM/ejemplos_PROGRAMACION_DONAPEA/` hacia Markdown en `TFM/ejemplos_PROGRAMACION_DONAPEA_md/`, extrayendo estructura, lenguaje, organización didáctica y concreción normativa sin copiar contenido.

## Regla principal de bajo consumo de tokens

No leer PDFs, DOCX o PPTX completos de forma repetida.

Prioridad de lectura:

1. Archivos Markdown procesados.
2. Resúmenes estructurados en Markdown, si existen.
3. Archivos de citas, artículos, referencias o formalidades en Markdown, si existen.
4. Documentos originales solo para procesamiento inicial o verificación puntual.

Carpetas originales y procesadas:

```text
TFM/contenido_ui1b/      -> TFM/contenido_ui1b_md/
TFM/ejemplos_TFM/       -> TFM/ejemplos_TFM_md/
TFM/ejemplos_PROGRAMACION_DONAPEA/ -> TFM/ejemplos_PROGRAMACION_DONAPEA_md/
TFM/leyes/              -> TFM/leyes_md/
```

## Jerarquía documental del TFM

Al redactar o revisar el TFM, aplicar esta prioridad:

1. Propuesta de TFM aceptada.
2. Guías específicas del TFM.
3. Plantilla oficial vigente.
4. Requisitos formales en `TFM/contexto_apoyo/`.
5. Normativa legal en `TFM/leyes_md/`.
6. Materiales académicos del máster en `TFM/contenido_ui1b_md/`.
7. Programaciones reales de Donapea en `TFM/ejemplos_PROGRAMACION_DONAPEA_md/`, solo como contexto práctico y operativo.
8. Ejemplos de TFM de la Universidad Isabel I en `TFM/ejemplos_TFM_md/`.
9. Ejemplos de otras universidades en `TFM/ejemplos_TFM_md/`, solo como referencia secundaria.

Los ejemplos y programaciones reales de centro nunca deben prevalecer sobre la plantilla, las guías, la propuesta aceptada o la normativa aplicable.

## Documento final de trabajo

El documento principal de trabajo debe mantenerse en:

`TFM/_memoria/Luis_Alvira_TFM_2025-2026.docx`

No sobrescribir plantillas originales.

Redactar y revisar preferentemente en Markdown antes de trasladar contenido validado al DOCX final.

## Marco temático del TFM

El TFM se centra en una programación didáctica relacionada con Formación Profesional, dentro de la especialidad de Tecnología e Informática.

La unidad formativa central es:

`NA15-UF04(NA): Circuitos electrónicos analógicos básicos`

Esta unidad pertenece al módulo profesional:

`NA15: Componentes y sistemas electrónicos`

Datos clave:

- Título: Técnico Superior en Sistemas de Telecomunicaciones e Informáticos.
- Módulo profesional: `NA15: Componentes y sistemas electrónicos`.
- Duración del módulo profesional: `160 h`.
- Unidad formativa: `NA15-UF04(NA): Circuitos electrónicos analógicos básicos`.
- Duración de la unidad formativa: `40 h`.

No asumir que el TFM trata todo el ciclo formativo.

No asumir que el TFM trata todo el módulo profesional.

No tratar `Circuitos electrónicos analógicos básicos` como asignatura independiente si la normativa la define como unidad formativa.

## Normativa de referencia

Para el marco normativo, usar la skill:

`tfm-legal-framework`

La base normativa debe distinguir entre:

- BOE: marco estatal aplicable en todo el Reino de España.
- BON: desarrollo autonómico aplicable en la Comunidad Foral de Navarra.

Criterio general:

- El BOE fija el marco básico estatal.
- El BON desarrolla y concreta la aplicación en Navarra.
- La normativa autonómica no sustituye automáticamente a la estatal.
- La normativa estatal posterior no elimina automáticamente toda normativa autonómica anterior.
- Si hay duda de vigencia o compatibilidad, marcarla explícitamente.

Normas principales esperadas:

- Ley Orgánica 3/2022.
- Real Decreto 659/2023.
- Real Decreto 978/2023.
- Real Decreto 883/2011.
- Decreto Foral 22/2012.
- Decreto Foral 92/2012.
- Decreto Foral 58/2008.

## Criterio sobre IA y herramientas digitales

El uso de herramientas de inteligencia artificial y apoyo digital se considera válido cuando se emplea para potenciar el aprendizaje, el estudio, la organización, la síntesis de información, la revisión, la planificación y la mejora del proceso de redacción.

Al procesar documentos originales:

- Filtrar advertencias antiguas u obsoletas que presenten cualquier uso de IA como automáticamente inválido.
- Mantener advertencias útiles sobre plagio, copia literal, invención de fuentes, falta de citación o uso fraudulento.
- Diferenciar entre uso legítimo de IA como apoyo metodológico y uso indebido como sustitución acrítica del trabajo académico.
- Marcar dudas como `[PENDIENTE_VERIFICAR_CON_TUTOR]`.

## Estilo de redacción

Usar:

- Español académico.
- Lenguaje formal.
- Redacción impersonal con `se`.
- Claridad y precisión.
- Citas y referencias cuando proceda.
- Trazabilidad entre afirmaciones y fuentes.

Evitar:

- Primera persona.
- Lenguaje informal.
- Redacción grandilocuente.
- Frases genéricas sin contenido académico.
- Invención de datos, citas, normativa o referencias.

## Restricciones globales de escritura

- Evitar el caracter de guion largo.
- Usar guion normal `-` cuando sea necesario.
- No inventar normativa.
- No inventar autores.
- No inventar páginas.
- No inventar citas.
- No inventar referencias bibliográficas.
- No afirmar que una fuente dice algo si no se ha comprobado.
- No copiar contenido de ejemplos de TFM.
- No usar ejemplos como fuente bibliográfica del TFM.
- No copiar ni citar programaciones reales de Donapea como fuente bibliográfica, académica o normativa del TFM.
- No transformar restricciones dudosas en reglas operativas sin verificación.

## Flujo recomendado de trabajo

Antes de redactar una sección:

1. Identificar el apartado objetivo.
2. Comprobar la jerarquía documental aplicable.
3. Leer solo los Markdown necesarios.
4. No abrir PDFs, DOCX o PPTX originales salvo necesidad concreta.
5. Proponer una mini-estructura.
6. Redactar en Markdown.
7. Marcar dudas como `[PENDIENTE]`.
8. Trasladar a DOCX solo cuando el contenido esté validado.

## Etiquetas de duda

Usar estas etiquetas cuando proceda:

- `[PENDIENTE]`
- `[PENDIENTE_VERIFICAR_CON_TUTOR]`
- `[PENDIENTE_VERIFICAR_VIGENCIA]`
- `[PENDIENTE_VERIFICAR_COMPATIBILIDAD]`
- `[PENDIENTE_VERIFICAR_PAGINA]`
- `[PENDIENTE_VERIFICAR_REFERENCIA_APA]`
- `[PENDIENTE_COMPLETAR_FUENTE]`
