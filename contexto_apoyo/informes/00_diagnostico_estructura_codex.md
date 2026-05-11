# Diagnostico operativo inicial de estructura

Fecha de revision: 2026-05-11

## Alcance de la revision

Se ha revisado la estructura local del repositorio desde la raiz `TFM/`, siguiendo las instrucciones de `AGENTS.md`. La inspeccion se ha limitado a listados de archivos, instrucciones Markdown, `SKILL.md` y `read_agent.md`. No se han leido PDFs, DOCX ni PPTX completos, no se ha redactado contenido del TFM y no se ha convertido ningun documento.

## Estructura detectada

En la raiz del repositorio se han detectado estas carpetas principales:

- `_memoria/`
- `.agents/`
- `contenido_ui1b/`
- `contenido_ui1b_md/`
- `contexto_apoyo/`
- `ejemplos_PROGRAMACION_DONAPEA/`
- `ejemplos_PROGRAMACION_DONAPEA_md/`
- `ejemplos_TFM/`
- `ejemplos_TFM_md/`
- `leyes/`
- `leyes_md/`

Tambien se han detectado archivos de control y apoyo en la raiz:

- `AGENTS.md`
- `pendientes_confirmar.md`
- `guideline_prompts.docx`
- `~$ideline_prompts.docx`

Subestructuras relevantes observadas:

- `.agents/skills/` contiene cuatro skills locales.
- `contenido_ui1b/` contiene `asignaturas_master/`, `guias_especificas_TFM/` y `propuesta_TFM/`.
- `contenido_ui1b_md/` replica subcarpetas de `contenido_ui1b/`, aunque no contiene archivos Markdown procesados.
- `leyes/` contiene `BOE/` y `BON/`.
- `leyes_md/` contiene `BOE/` y `BON/`, aunque no contiene archivos Markdown procesados.
- `ejemplos_TFM/` contiene `ejemplos_UI1B_wuolah/` y `ejemplos_camilo_jose_cela/`.
- `ejemplos_TFM_md/` replica esas dos subcarpetas, aunque no contiene archivos Markdown procesados.
- `ejemplos_PROGRAMACION_DONAPEA_md/` contiene Markdown procesados de programaciones de Donapea.
- `contexto_apoyo/` contiene materiales de apoyo y ahora la carpeta `informes/`.

## Skills detectadas

Se han localizado las siguientes skills en `TFM/.agents/skills/`, todas con archivo `SKILL.md`:

- `tfm-donapea-programming-analysis`
- `tfm-example-analysis`
- `tfm-legal-framework`
- `tfm-university-sources`

Funcion operativa observada:

- `tfm-university-sources`: procesar documentacion universitaria original hacia `contenido_ui1b_md/`.
- `tfm-example-analysis`: analizar ejemplos de TFM sin copiar contenido y generar Markdown en `ejemplos_TFM_md/`.
- `tfm-legal-framework`: procesar normativa BOE/BON hacia `leyes_md/` y apoyar el marco normativo.
- `tfm-donapea-programming-analysis`: analizar programaciones reales de Donapea como referencia operativa, sin usarlas como fuente academica, bibliografica ni normativa.

## read_agent.md detectados

Se han detectado estos archivos `read_agent.md`:

- `contenido_ui1b/read_agent.md`
- `ejemplos_PROGRAMACION_DONAPEA/read_agent.md`
- `ejemplos_PROGRAMACION_DONAPEA_md/read_agent.md`
- `ejemplos_TFM/read_agent.md`
- `leyes/read_agent.md`

Ademas, se ha detectado un archivo relacionado pero con nombre distinto:

- `contexto_apoyo/readme_agent.md`

No se ha localizado `read_agent.md` en:

- `contenido_ui1b_md/`
- `ejemplos_TFM_md/`
- `leyes_md/`
- `_memoria/`

## Carpetas originales y equivalentes _md

| Carpeta original | Existe | Equivalente Markdown | Existe | Estado operativo |
|---|---:|---|---:|---|
| `contenido_ui1b/` | Si | `contenido_ui1b_md/` | Si | Estructura creada, sin archivos Markdown procesados |
| `leyes/` | Si | `leyes_md/` | Si | Estructura creada, sin archivos Markdown procesados |
| `ejemplos_TFM/` | Si | `ejemplos_TFM_md/` | Si | Estructura creada, sin archivos Markdown procesados |
| `ejemplos_PROGRAMACION_DONAPEA/` | Si | `ejemplos_PROGRAMACION_DONAPEA_md/` | Si | Contiene Markdown procesados y `read_agent.md` |

Recuento general observado por carpeta:

| Carpeta | Archivos | Markdown | PDF | DOCX | PPTX |
|---|---:|---:|---:|---:|---:|
| `_memoria/` | 4 | 2 | 0 | 2 | 0 |
| `.agents/` | 4 | 4 | 0 | 0 | 0 |
| `contenido_ui1b/` | 95 | 1 | 84 | 5 | 0 |
| `contenido_ui1b_md/` | 0 | 0 | 0 | 0 | 0 |
| `contexto_apoyo/` | 4 | 3 | 0 | 0 | 0 |
| `ejemplos_PROGRAMACION_DONAPEA/` | 4 | 1 | 0 | 3 | 0 |
| `ejemplos_PROGRAMACION_DONAPEA_md/` | 4 | 4 | 0 | 0 | 0 |
| `ejemplos_TFM/` | 10 | 1 | 8 | 0 | 1 |
| `ejemplos_TFM_md/` | 0 | 0 | 0 | 0 | 0 |
| `leyes/` | 8 | 1 | 7 | 0 | 0 |
| `leyes_md/` | 0 | 0 | 0 | 0 | 0 |

## Comprobacion de pendientes_confirmar.md

Se ha comprobado que existe:

- `pendientes_confirmar.md`

No se ha modificado.

## Posibles problemas

- `contenido_ui1b_md/` existe y replica subcarpetas, pero esta vacia. Esto impide aplicar plenamente la regla de bajo consumo de tokens para guias, propuesta, plantilla y materiales universitarios.
- `leyes_md/` existe con `BOE/` y `BON/`, pero esta vacia. Antes de redactar el marco normativo sera necesario procesar o completar la base legal en Markdown.
- `ejemplos_TFM_md/` existe y replica subcarpetas, pero esta vacia. Los ejemplos no pueden consultarse de forma eficiente sin abrir fuentes originales.
- `contexto_apoyo/` tiene `readme_agent.md`, no `read_agent.md`. Puede ser intencional, pero rompe la convencion nominal indicada para contextos locales.
- No se ha observado carpeta `guides_and_context/`, aunque aparece en la estructura esperada de `AGENTS.md`.
- Existe un archivo temporal de Word en raiz: `~$ideline_prompts.docx`. Conviene confirmar si procede ignorarlo o eliminarlo en una tarea posterior.
- El documento `guideline_prompts.docx` esta en raiz y no dentro de una carpeta tematica. Conviene confirmar si debe mantenerse ahi o clasificarse dentro de `contexto_apoyo/` u otra carpeta.

## Siguientes pasos recomendados

1. Procesar primero las fuentes universitarias prioritarias con `tfm-university-sources`, empezando por propuesta aceptada, guias especificas y plantilla, hacia `contenido_ui1b_md/`.
2. Procesar la normativa principal con `tfm-legal-framework`, generando archivos Markdown en `leyes_md/BOE/` y `leyes_md/BON/`.
3. Procesar ejemplos de TFM solo despues de tener claras las guias y plantilla vigentes, usando `tfm-example-analysis` y evitando copiarlos.
4. Usar los Markdown ya existentes en `ejemplos_PROGRAMACION_DONAPEA_md/` como contexto operativo, subordinado siempre a guias, plantilla, propuesta y normativa.
5. Registrar dudas y decisiones en `pendientes_confirmar.md` solo cuando el usuario lo autorice o cuando una tarea posterior lo requiera expresamente.

## Dudas para registrar como [PENDIENTE_VERIFICAR]

- `[PENDIENTE_VERIFICAR]` Confirmar si `contexto_apoyo/readme_agent.md` debe renombrarse o duplicarse como `contexto_apoyo/read_agent.md` para seguir la convencion del repositorio.
- `[PENDIENTE_VERIFICAR]` Confirmar si la ausencia de `guides_and_context/` es intencional o si la estructura esperada de `AGENTS.md` debe actualizarse.
- `[PENDIENTE_VERIFICAR]` Confirmar si `guideline_prompts.docx` debe permanecer en la raiz o moverse a una carpeta de apoyo.
- `[PENDIENTE_VERIFICAR]` Confirmar si el archivo temporal `~$ideline_prompts.docx` puede eliminarse cuando no haya una sesion de Word activa.
- `[PENDIENTE_VERIFICAR]` Confirmar el orden exacto de procesamiento de fuentes universitarias: propuesta aceptada, guias especificas, plantilla y requisitos formales.
