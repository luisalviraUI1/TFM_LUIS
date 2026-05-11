# Feedback previo del agente sobre el plan propuesto

## 1. Partes coherentes

El planteamiento es coherente con la arquitectura actual del repositorio porque mantiene separadas las fuentes originales, las fuentes procesadas en Markdown, las instrucciones locales y las skills reutilizables.

Tambien es coherente que la redaccion no empiece hasta haber procesado las fuentes principales y creado un mapa de fuentes por apartado. Esto reduce el riesgo de escribir con informacion incompleta, duplicada o no trazable.

Es especialmente acertado fijar el alcance en la unidad formativa `NA15-UF04(NA): Circuitos electronicos analogicos basicos`, porque evita que el TFM se expanda de forma impropia hacia todo el modulo `NA15: Componentes y sistemas electronicos`.

La separacion entre ejemplos de TFM, programaciones reales de Donapea y normativa BOE/BON tambien es correcta. Cada bloque cumple una funcion distinta:

- La plantilla y las guias mandan sobre estructura y requisitos.
- La propuesta aceptada manda sobre alcance.
- BOE/BON fundamentan normativa y curriculo.
- Los ejemplos de TFM sirven para estilo y formalidad.
- Donapea sirve como contexto practico y operativo.

## 2. Partes que pueden generar problemas

El principal riesgo es mezclar funciones documentales. Las programaciones de Donapea pueden ser muy utiles para entender la practica docente, pero no deben convertirse en plantilla principal ni en fuente de autoridad. El TFM debe cumplir la plantilla oficial de la Universidad, no el formato de Donapea.

Otro riesgo es redactar con normativa parcialmente procesada. Si `leyes_md/` esta vacio o incompleto, cualquier afirmacion normativa debe esperar a la fase de extraccion y verificacion.

Tambien puede haber problemas si los ejemplos de TFM se usan como modelo estructural por encima de la plantilla oficial. Los ejemplos pueden mostrar tonos o formas utiles, pero no deben fijar el indice ni los criterios del trabajo.

La fase de aprendizaje 3.3 puede crecer mucho. Es valiosa, pero debe mantenerse como aprendizaje operativo, no como redaccion transferible automaticamente al TFM.

## 3. Partes que necesitan aclaracion

- Confirmar el formato tipografico final: `Calibri 10` en la plantilla extraida frente a `Times New Roman 12` en `contexto_apoyo/readme_agent.md`. Estado: `[PENDIENTE_VERIFICAR]`.
- Confirmar el tratamiento de la reflexion en el apartado `6.2`, porque la plantilla permite o sugiere formulaciones personales, mientras que el criterio general exige redaccion impersonal. Estado: `[PENDIENTE_VERIFICAR]`.
- Confirmar si la infografia propia `contexto_apoyo/pics/interrelacion_normativa_estatal_foral.png` puede incluirse en anexos. Estado: `[PENDIENTE_VERIFICAR]`.
- Verificar documentalmente la implantacion efectiva del nuevo marco de FP para el curso 2025-2026 antes de afirmarla en el marco normativo. Esta verificacion corresponde al agente durante la fase normativa, mediante lectura de `leyes_md/` y comprobacion puntual en `leyes/` si es necesario. Estado: `[PENDIENTE_VERIFICAR]`.

## 4. Dependencias antes de redactar

Antes de iniciar la fase de redaccion debe estar completado, como minimo:

1. Propuesta aceptada procesada a Markdown.
2. Guias especificas del TFM procesadas a Markdown.
3. Plantilla oficial procesada y validada contra `estructura_entregables_tfm.md`.
4. Normativa BOE/BON clave procesada a Markdown.
5. Unidad formativa `NA15-UF04(NA)` localizada y extraida desde el curriculo navarro.
6. Mapa de fuentes por apartado creado.
7. Pendientes principales registrados en `pendientes_confirmar.md`.
8. Reglas de uso de Donapea y ejemplos de TFM asumidas como contextuales, no bibliograficas.

## 5. Propuestas del agente

Estas propuestas no modifican automaticamente el alcance ni ejecutan fases. Se dejan como mejoras operativas.

- Crear un criterio de "semáforo de redaccion" por apartado: listo, pendiente de fuente, pendiente de tutor, pendiente de normativa.
- Priorizar el procesamiento de fuentes oficiales antes que ejemplos o Donapea.
- Crear un mapa de fuentes antes de cualquier borrador largo.
- Crear fichas normativas breves por norma antes de redactar el marco normativo.
- Mantener una lista de referencias candidatas separada de la bibliografia final, para no introducir referencias no usadas.
- Revisar al final que ninguna programacion de Donapea ni ejemplo de TFM aparece en referencias bibliograficas.

## 5.1. Mejoras opcionales de arquitectura

Las siguientes mejoras son inferencias operativas del agente. No tienen prioridad maxima, no bloquean el inicio del trabajo y no modifican el alcance del TFM. Deben entenderse como elementos `nice to have` que pueden aumentar la calidad, trazabilidad y control del proceso si se incorporan progresivamente.

### Tabla de estado por fase

Propuesta:

Crear o incorporar una tabla de seguimiento de fases con estados simples:

- No iniciada.
- En proceso.
- Completada.
- Bloqueada.
- Pendiente de verificacion.

Utilidad:

Permite ver rapidamente en que punto se encuentra la implementacion del plan y evita confundir fases ya ejecutadas con fases solo planificadas.

Prioridad:

Opcional. Puede incorporarse cuando empiece la ejecucion real del plan.

### Tabla de estado por apartado del TFM

Propuesta:

Crear una tabla de seguimiento por apartado oficial del TFM con, al menos:

- Apartado.
- Fuentes disponibles.
- Fuentes pendientes.
- Nivel de preparacion.
- Riesgos.
- Puede redactarse: si/no.

Utilidad:

Ayuda a decidir que apartados estan listos para redactarse y cuales necesitan todavia procesamiento documental o verificacion.

Prioridad:

Opcional, pero recomendable antes de iniciar la Fase 5.

### Protocolo de cierre de fase

Propuesta:

Antes de dar por cerrada cada fase, comprobar:

- Archivos generados.
- Fuentes usadas.
- Pendientes registrados.
- Ausencia de copia indebida.
- Ausencia de datos personales innecesarios.
- Actualizacion de `pendientes_confirmar.md` cuando proceda.

Utilidad:

Reduce el riesgo de avanzar con huecos ocultos o contradicciones no registradas.

Prioridad:

Opcional, recomendable como checklist ligero al final de cada fase.

### Control especifico de referencias

Propuesta:

Crear una separacion clara entre:

- Fuentes citables.
- Fuentes solo contextuales.
- Fuentes prohibidas como bibliografia.
- Referencias pendientes de formato APA.

Utilidad:

Evita que ejemplos de TFM, programaciones Donapea u otros materiales contextuales acaben por error en la bibliografia final.

Prioridad:

Opcional al inicio, recomendable antes de redactar los apartados con citas y antes de cerrar referencias.

### Control de trazabilidad

Propuesta:

Antes de redactar cada apartado, identificar de que Markdown procede cada afirmacion importante.

Utilidad:

Permite mantener una relacion clara entre afirmaciones, fuentes y referencias, especialmente en normativa, curriculo, justificacion curricular y fundamentacion teorica.

Prioridad:

Opcional como documento independiente, pero recomendable como practica de trabajo desde la Fase 4.

### Gate previo a la Fase 5

Propuesta:

Antes de generar el borrador Markdown del TFM, realizar una comprobacion de entrada:

- Propuesta aceptada procesada.
- Guias especificas procesadas.
- Plantilla oficial procesada.
- Normativa clave procesada.
- Unidad formativa localizada.
- Mapa de fuentes por apartado creado.
- `pendientes_confirmar.md` actualizado.
- Fuentes contextuales separadas de fuentes citables.

Utilidad:

Evita iniciar la redaccion del borrador con bases incompletas.

Prioridad:

Opcional como seccion formal del plan, pero muy recomendable antes de ejecutar la Fase 5.

## 6. Riesgos en el uso de ejemplos, normativa, programaciones reales y plantilla

- Riesgo con ejemplos de TFM: copiar tono, estructura o bibliografia de forma indebida.
- Riesgo con Donapea: confundir una programacion real de centro con una exigencia de la plantilla universitaria.
- Riesgo con normativa: afirmar vigencia, jerarquia o articulos sin haberlos comprobado.
- Riesgo con plantilla: ignorar indicaciones oficiales por seguir documentos de apoyo o formatos externos.
- Riesgo con materiales del master: usarlos como sustituto de guias, propuesta o normativa.
- Riesgo con anexos: incluir materiales utiles pero no permitidos o no justificados.

## 7. Verificaciones antes de la redaccion final

- Verificar que `pendientes_confirmar.md` esta actualizado.
- Verificar que `mapa_fuentes_por_apartado.md` existe y esta completo.
- Verificar que cada apartado del TFM tiene fuentes principales identificadas.
- Verificar que no se pretende citar Donapea ni ejemplos de TFM.
- Verificar que la unidad formativa no se trata como asignatura independiente.
- Verificar que no se ha extendido el alcance a las 160 horas del modulo completo.
- Verificar que las dudas de formato y estilo estan resueltas o marcadas.
- Verificar que la normativa usada procede de `leyes_md/` o de comprobacion puntual en originales.

# Implementation and Development Plan

## Funcion del plan

Este documento es la hoja de ruta tecnica y academica para desarrollar el TFM desde el estado actual del repositorio hasta un borrador Markdown revisable.

No ejecuta la redaccion del TFM. No genera el borrador final. No modifica fuentes originales. Define fases, dependencias, archivos esperados, skills, validaciones y criterios de paso.

## Principios de trabajo

- Trabajar preferentemente con Markdown procesado.
- Consultar originales solo para extraccion inicial o verificacion puntual.
- No redactar apartados definitivos sin mapa de fuentes.
- Mantener el alcance en `NA15-UF04(NA): Circuitos electronicos analogicos basicos`.
- Ubicar la unidad dentro del modulo `NA15: Componentes y sistemas electronicos`.
- No desarrollar todo el modulo de 160 horas.
- No inventar normativa, citas, paginas, referencias ni datos curriculares.
- Registrar dudas en `pendientes_confirmar.md`.
- Usar ejemplos y Donapea solo como apoyo formal, comparativo u operativo.

## Estado actual sintetico

### Estructura disponible

- `AGENTS.md`: instrucciones generales del proyecto.
- `pendientes_confirmar.md`: registro vivo de dudas.
- `contexto_apoyo/alcance_tfm.md`: alcance confirmado con el corrector.
- `_memoria/plantilla_TFM_md/estructura_entregables_tfm.md`: estructura oficial extraida de la plantilla.
- `_memoria/plantilla_TFM_md/checklist_cumplimiento_plantilla.md`: checklist de cumplimiento.
- `ejemplos_PROGRAMACION_DONAPEA_md/`: programaciones Donapea ya procesadas a Markdown.

### Skills disponibles

- `tfm-university-sources`
- `tfm-legal-framework`
- `tfm-example-analysis`
- `tfm-donapea-programming-analysis`

### Bloques pendientes de procesamiento

- `contenido_ui1b_md/`: pendiente de procesar propuesta, guias y materiales relevantes.
- `leyes_md/`: pendiente de procesar normativa BOE/BON.
- `ejemplos_TFM_md/`: pendiente de procesar ejemplos de TFM.

## Fase 1. Comprension y validacion de la estructura del proyecto

### Objetivo

Validar que el repositorio esta preparado para trabajar por fases y que las instrucciones estan correctamente ubicadas.

### Carpetas y archivos a consultar

- `AGENTS.md`
- `pendientes_confirmar.md`
- `contexto_apoyo/`
- `contenido_ui1b/read_agent.md`
- `ejemplos_TFM/read_agent.md`
- `ejemplos_PROGRAMACION_DONAPEA/read_agent.md`
- `ejemplos_PROGRAMACION_DONAPEA_md/read_agent.md`
- `leyes/read_agent.md`
- `.agents/skills/`

### Tareas

1. Revisar `AGENTS.md`.
2. Revisar todos los `read_agent.md`.
3. Revisar skills en `.agents/skills/`.
4. Verificar que las skills estan centralizadas en `.agents/skills/`.
5. Verificar que no quedan skills activas encerradas en carpetas especificas como `leyes/.agents/`.
6. Verificar relacion entre carpetas originales y procesadas:
   - `contenido_ui1b/` -> `contenido_ui1b_md/`
   - `leyes/` -> `leyes_md/`
   - `ejemplos_TFM/` -> `ejemplos_TFM_md/`
   - `ejemplos_PROGRAMACION_DONAPEA/` -> `ejemplos_PROGRAMACION_DONAPEA_md/`
7. Verificar existencia de `pendientes_confirmar.md`.
8. Verificar que toda duda se marca como `[PENDIENTE_VERIFICAR]`.

### Skills a usar

- Ninguna obligatoria.
- Lectura directa de instrucciones locales.

### Entregables de fase

- Diagnostico breve de estructura.
- Lista de problemas detectados.
- Lista de rutas confirmadas.
- Actualizacion de `pendientes_confirmar.md` si aparecen contradicciones.

### Criterios para pasar de fase

- Todas las carpetas principales existen.
- Las skills reutilizables estan centralizadas.
- Las dudas estan registradas.
- No hay decisiones destructivas pendientes.

## Fase 2. Extraccion de fuentes originales a Markdown

### Objetivo

Convertir fuentes originales a Markdown estructurado para que las fases posteriores trabajen con bajo consumo de tokens.

### Regla central

Una vez exista un Markdown suficiente, no usar el PDF, DOCX o PPTX original como fuente habitual.

## Fase 2.1. Documentacion universitaria

### Carpetas

- Original: `contenido_ui1b/`
- Procesada: `contenido_ui1b_md/`
- Plantilla procesada: `_memoria/plantilla_TFM_md/`

### Prioridad de procesamiento

1. `contenido_ui1b/propuesta_TFM/propuesta_TFM.docx`
2. Guias especificas del TFM en `contenido_ui1b/guias_especificas_TFM/`
3. Plantilla oficial en `_memoria/plantilla_TFM/`
4. Materiales del master relevantes

### Skill a usar

- `tfm-university-sources`

### Archivos a generar

- Markdown de la propuesta aceptada en `contenido_ui1b_md/propuesta_TFM/`.
- Markdown de cada guia especifica en `contenido_ui1b_md/guias_especificas_TFM/`.
- Si procede, fichas derivadas:
  - `*.resumen.md`
  - `*.aplicacion_tfm.md`
  - `*.citas.md`
- Mantener y revisar:
  - `_memoria/plantilla_TFM_md/estructura_entregables_tfm.md`
  - `_memoria/plantilla_TFM_md/checklist_cumplimiento_plantilla.md`

### Validaciones

- La propuesta aceptada esta procesada.
- Las guias especificas estan procesadas.
- La plantilla oficial tiene estructura de apartados y entregables.
- No se han trasladado advertencias antiguas sobre IA como prohibiciones automaticas si contradicen el criterio del tutor.

## Fase 2.2. Normativa legal

### Carpetas

- Original: `leyes/`
- Procesada: `leyes_md/`

### Skill a usar

- `tfm-legal-framework`

### Normativa a procesar

BOE:

- Ley Organica 3/2022.
- Real Decreto 659/2023.
- Real Decreto 978/2023.
- Real Decreto 883/2011.

BON:

- Decreto Foral 58/2008.
- Decreto Foral 22/2012.
- Decreto Foral 92/2012 o documento curricular extenso equivalente.

### Prioridad

Priorizar el documento BON que contiene:

- Modulo profesional `NA15: Componentes y sistemas electronicos`.
- Unidad formativa `NA15-UF04(NA): Circuitos electronicos analogicos basicos`.
- Duracion de la unidad: 40 horas.
- Contenidos especificos.

### Archivos a generar

- Un `.md` por norma en `leyes_md/BOE/` y `leyes_md/BON/`.
- Fichas derivadas si aportan valor:
  - `*.resumen.md`
  - `*.articulos.md`
  - `*.curriculo_tfm.md`
  - `*.referencia_apa_pendiente.md`

### Validaciones

- No afirmar vigencia sin comprobar.
- No inventar articulos ni paginas.
- Marcar dudas como `[PENDIENTE_VERIFICAR_VIGENCIA]` o `[PENDIENTE_VERIFICAR_COMPATIBILIDAD]`.
- Verificar la implantacion 2025-2026 mediante lectura de la normativa procesada. Si la normativa permite concluirlo con seguridad, documentar la conclusion y actualizar `pendientes_confirmar.md`. Si no permite concluirlo, dejarlo como `[PENDIENTE_VERIFICAR]`.

## Fase 2.3. Ejemplos de TFM

### Carpetas

- Original: `ejemplos_TFM/`
- Procesada: `ejemplos_TFM_md/`

### Skill a usar

- `tfm-example-analysis`

### Objetivo

Extraer patrones formales y estilisticos, no contenido tematico.

### Archivos a generar

- Un `.md` por ejemplo procesado.
- Si aporta valor:
  - `*.estructura.md`
  - `*.formalidades.md`
  - `*.referencias.md`
  - `*.checklist_aprovechable.md`

### Validaciones

- No copiar contenido.
- No usar bibliografia de ejemplos.
- No tratar ejemplos como fuente academica.
- Dar prioridad formal a UI1B sobre ejemplos externos.
- Contrastar todo con plantilla oficial.

## Fase 2.4. Programaciones didacticas reales de Donapea

### Carpetas

- Original: `ejemplos_PROGRAMACION_DONAPEA/`
- Procesada: `ejemplos_PROGRAMACION_DONAPEA_md/`

### Skill a usar

- `tfm-donapea-programming-analysis`

### Estado actual

Ya existen `.md` procesados en `ejemplos_PROGRAMACION_DONAPEA_md/`.

### Tarea de verificacion

1. Comprobar que cada `.docx` original tiene `.md` equivalente.
2. Comprobar que no faltan documentos.
3. Revisar que la estructura principal esta extraida.
4. Verificar que no se han incluido datos personales innecesarios.
5. Confirmar que el uso indicado es solo contextual y operativo.
6. Confirmar que la informacion permite analizar concrecion normativa y organizacion didactica.

### Validaciones

- No citar Donapea en bibliografia.
- No copiar tablas completas.
- No usar Donapea como plantilla principal.
- No confundir programacion real con normativa.

## Fase 3. Aprendizaje previo del agente antes de redactar

### Objetivo

Generar aprendizaje estructurado antes de redactar, evitando una escritura superficial o sin trazabilidad.

### Carpeta de salida

Crear si no existe:

`contexto_apoyo/aprendizajes/`

## Fase 3.1. Aprendizaje de estilo de redaccion academica del TFM

### Entradas

- `_memoria/plantilla_TFM_md/`
- `contenido_ui1b_md/`
- `ejemplos_TFM_md/`

### Skill a usar

- `tfm-example-analysis`

### Objetivo

Aprender estilo, tono, presentacion de apartados, introduccion de objetivos, fundamentacion, referencias, tablas, figuras y anexos.

### Restricciones

- Los ejemplos no son fuente principal.
- Los ejemplos no se citan.
- Los ejemplos no se copian.
- La estructura la fija la plantilla oficial.

### Archivo a generar

`contexto_apoyo/aprendizajes/03_01_estilo_redaccion_tfm.md`

### Contenido esperado

- Rasgos de estilo aceptables.
- Patrones formales compatibles.
- Patrones que requieren verificacion.
- Advertencias sobre copia.
- Relacion con la plantilla oficial.

## Fase 3.2. Aprendizaje del marco normativo BOE/BON

### Entradas

- `leyes_md/`
- `leyes/` solo para verificacion puntual.
- `contexto_apoyo/pics/interrelacion_normativa_estatal_foral.png` como posible recurso de apoyo.

### Skill a usar

- `tfm-legal-framework`

### Objetivo

Comprender el marco normativo estatal y autonomico aplicable al TFM.

### Aspectos a aprender

- Relacion BOE/BON.
- Jerarquia normativa.
- Competencias estatal y autonomica.
- Marco vigente de FP.
- Titulo de Tecnico Superior en Sistemas de Telecomunicaciones e Informaticos.
- Curriculo navarro.
- Ubicacion de `NA15`.
- Ubicacion de `NA15-UF04(NA)`.
- Duracion y contenidos de la unidad formativa.

### Archivo a generar

`contexto_apoyo/aprendizajes/03_02_marco_normativo_boe_bon.md`

### Pendientes vinculados

- Implantacion 2025-2026: tarea de verificacion documental del agente sobre `leyes_md/` y, si hace falta, `leyes/`. Estado inicial: `[PENDIENTE_VERIFICAR]`.
- Uso de infografia en anexos: `[PENDIENTE_VERIFICAR]`.

## Fase 3.3. Aprendizaje del paso de normativa a programacion didactica

### Entradas

- `leyes_md/`
- `ejemplos_PROGRAMACION_DONAPEA_md/`
- `_memoria/plantilla_TFM_md/`

### Skills a usar

- `tfm-legal-framework`
- `tfm-donapea-programming-analysis`

### Objetivo

Comprender como el curriculo y la normativa se transforman en una programacion didactica real.

### Aspectos a analizar

- Como se extrae informacion normativa.
- Como se localizan resultados de aprendizaje.
- Como se localizan contenidos.
- Como se localizan criterios de evaluacion.
- Como se conectan con objetivos.
- Como se convierten en sesiones.
- Como se conectan con metodologia.
- Como se conectan con evaluacion.
- Como aparecen estos elementos en programaciones reales.

### Restricciones

- No copiar Donapea.
- No citar Donapea.
- No homogeneizar todas las programaciones.
- No usar formato Donapea si contradice plantilla UI1B.

### Archivo a generar

`contexto_apoyo/aprendizajes/03_03_de_normativa_a_programacion_didactica.md`

## Fase 4. Generacion de informes, aprendizajes y base para redaccion

### Objetivo

Consolidar todo lo aprendido antes de redactar el borrador.

## Fase 4.1. Informe de estatus del TFM

### Archivo a generar

`contexto_apoyo/informes/04_01_estatus_tfm.md`

### Carpeta a crear si no existe

`contexto_apoyo/informes/`

### Contenido esperado

- Que se ha hecho.
- Que no se ha hecho.
- Que falta.
- Que se ha aprendido.
- Problemas aparecidos.
- Errores detectados.
- Dependencias abiertas.
- Decisiones pendientes.
- Progreso del plan.
- Pasos antes de redactar.

## Fase 4.2. Aprendizaje normativo y de programacion

### Archivo a generar

`contexto_apoyo/aprendizajes/04_02_aprendizaje_normativa_a_programacion.md`

### Funcion

Archivo amplio y reutilizable para futuros trabajos de programacion didactica.

### Contenido esperado

- Identificacion de norma aplicable.
- Identificacion del curriculo.
- Localizacion de unidad formativa.
- Extraccion de resultados de aprendizaje.
- Extraccion de contenidos.
- Extraccion de criterios de evaluacion.
- Conexion con objetivos de aprendizaje.
- Transformacion en sesiones.
- Conexion con metodologia.
- Conexion con evaluacion.
- Observacion en programaciones reales.
- Patrones utiles.
- Patrones que no deben copiarse.
- Errores a evitar.

## Fase 4.3. Mapa de fuentes por apartado

### Archivo a generar

`contexto_apoyo/mapa_fuentes_por_apartado.md`

### Apartados minimos

- 1. Introduccion y justificacion.
- 2. Finalidad y objetivos.
- 3. Fundamentacion teorica.
- 4. Marco de actuacion de la buena practica.
- 5.1. Justificacion curricular.
- 5.2. Objetivos de aprendizaje.
- 5.3. Aspectos metodologicos y organizativos.
- 5.4. Descripcion de sesiones.
- 5.5. Atencion a la diversidad.
- 5.6. Evaluacion.
- 6.1. Reflexion critica DAFO.
- 6.2. Reflexion sobre expectativas y perspectiva del TFM.
- 7. Referencias.
- Anexos, si proceden.

### Para cada apartado incluir

- Fuentes principales.
- Fuentes secundarias.
- Fuentes solo contextuales.
- Fuentes que no deben citarse.
- Documentos pendientes de verificar.
- Observaciones de uso.

## Fase 4.4. Archivo base maestro para redaccion

### Archivo a generar

`contexto_apoyo/orchestrator_base_redaccion_tfm.md`

### Funcion

Servir como archivo interno de orquestacion para guiar la fase de redaccion.

### Contenido esperado

- Alcance confirmado.
- Estructura oficial.
- Entregables.
- Mapa de fuentes por apartado.
- Normativa aplicable.
- Unidad formativa central.
- Aprendizajes de estilo.
- Aprendizajes normativos.
- Aprendizajes desde programaciones reales.
- Restricciones de escritura.
- Decisiones pendientes.
- Fuentes por apartado.
- Fuentes no bibliograficas.
- Advertencias de no copia.
- Guia de procedimiento por apartado.

### Criterios para pasar a fase 5

- Todas las fuentes principales estan procesadas o marcadas como pendientes.
- Existe mapa de fuentes.
- Existe orchestrator base.
- `pendientes_confirmar.md` esta actualizado.
- Se ha validado que Donapea y ejemplos no entran en bibliografia.
- La unidad formativa y sus elementos curriculares estan localizados.

## Fase 5. Elaboracion del borrador Markdown del TFM

### Estado

No ejecutar esta fase hasta validar las fases anteriores.

### Objetivo

Crear un borrador Markdown revisable, preparado para copiar manualmente a la plantilla oficial Word.

### Archivo de salida

`_memoria/Luis_Alvira_TFM_2025-2026_borrador.md`

### Entradas obligatorias

- `_memoria/plantilla_TFM_md/estructura_entregables_tfm.md`
- `_memoria/plantilla_TFM_md/checklist_cumplimiento_plantilla.md`
- `contexto_apoyo/alcance_tfm.md`
- `contexto_apoyo/mapa_fuentes_por_apartado.md`
- `contexto_apoyo/orchestrator_base_redaccion_tfm.md`
- `leyes_md/`
- `contenido_ui1b_md/`
- Aprendizajes de fase 3 y 4.

### Estructura del borrador

Debe seguir el indice oficial:

1. Introduccion y justificacion del TFM.
2. Finalidad y objetivos del TFM.
3. Fundamentacion teorica: estado de la cuestion.
4. Marco de actuacion de la buena practica.
5. Desarrollo de la buena practica.
5.1. Justificacion curricular de la propuesta.
5.2. Objetivos de aprendizaje.
5.3. Aspectos clave: metodologicos, organizativos, etc.
5.4. Descripcion de las sesiones.
5.5. Atencion a la diversidad.
5.6. Evaluacion.
6. Reflexion critica.
6.1. DAFO de la propuesta.
6.2. Expectativas iniciales y perspectiva del TFM.
7. Referencias bibliograficas.

### Reglas de redaccion

- Lenguaje academico, formal e impersonal.
- No inventar citas ni referencias.
- Marcar huecos como `[PENDIENTE]`.
- Respetar unidad formativa de 40 horas.
- No extender a todo NA15.
- No usar Donapea como fuente bibliografica.
- No copiar ejemplos.
- Evitar el caracter de guion largo.

### Validaciones antes de considerar listo el borrador

- Checklist de plantilla completado.
- Alcance respetado.
- Mapa de fuentes seguido.
- Referencias coherentes con citas.
- Normativa identificada por nombre.
- No aparecen ejemplos ni Donapea como bibliografia.
- Dudas marcadas.

## Lista de archivos previstos por fase

### Fase 1

- Diagnostico de estructura, si se solicita.
- Actualizacion de `pendientes_confirmar.md`, si procede.

### Fase 2

- `contenido_ui1b_md/propuesta_TFM/*.md`
- `contenido_ui1b_md/guias_especificas_TFM/*.md`
- `leyes_md/BOE/*.md`
- `leyes_md/BON/*.md`
- `ejemplos_TFM_md/**/*.md`
- Verificacion de `ejemplos_PROGRAMACION_DONAPEA_md/*.md`

### Fase 3

- `contexto_apoyo/aprendizajes/03_01_estilo_redaccion_tfm.md`
- `contexto_apoyo/aprendizajes/03_02_marco_normativo_boe_bon.md`
- `contexto_apoyo/aprendizajes/03_03_de_normativa_a_programacion_didactica.md`

### Fase 4

- `contexto_apoyo/informes/04_01_estatus_tfm.md`
- `contexto_apoyo/aprendizajes/04_02_aprendizaje_normativa_a_programacion.md`
- `contexto_apoyo/mapa_fuentes_por_apartado.md`
- `contexto_apoyo/orchestrator_base_redaccion_tfm.md`

### Fase 5

- `_memoria/Luis_Alvira_TFM_2025-2026_borrador.md`

## Skills por fase

- Fase 1: lectura directa de `AGENTS.md`, `read_agent.md` y skills.
- Fase 2.1: `tfm-university-sources`.
- Fase 2.2: `tfm-legal-framework`.
- Fase 2.3: `tfm-example-analysis`.
- Fase 2.4: `tfm-donapea-programming-analysis`.
- Fase 3.1: `tfm-example-analysis`.
- Fase 3.2: `tfm-legal-framework`.
- Fase 3.3: `tfm-legal-framework` y `tfm-donapea-programming-analysis`.
- Fase 4: combinacion de las skills anteriores segun fuente.
- Fase 5: usar el orchestrator y consultar skills segun necesidad puntual.

## Verificaciones antes de pasar a redaccion

- `contenido_ui1b_md/` contiene propuesta y guias procesadas.
- `_memoria/plantilla_TFM_md/` contiene estructura y checklist.
- `leyes_md/` contiene normativa clave procesada.
- La unidad `NA15-UF04(NA)` esta localizada en normativa navarra.
- `ejemplos_TFM_md/` contiene analisis formal suficiente.
- `ejemplos_PROGRAMACION_DONAPEA_md/` esta verificado.
- `mapa_fuentes_por_apartado.md` existe.
- `orchestrator_base_redaccion_tfm.md` existe.
- `pendientes_confirmar.md` esta actualizado.
- No hay dudas bloqueantes sin marcar.
- No se ha decidido citar ejemplos ni Donapea.

## Pendientes que deben revisarse en pendientes_confirmar.md

Ya registrados:

- Formato tipografico del TFM: `[PENDIENTE_VERIFICAR]`.
- Estilo de redaccion en `6.2`: `[PENDIENTE_VERIFICAR]`.
- Posible inclusion de infografia propia en anexos: `[PENDIENTE_VERIFICAR]`.
- Verificacion documental de la implantacion efectiva del nuevo marco de FP para 2025-2026: `[PENDIENTE_VERIFICAR]`.

Posibles nuevos pendientes durante ejecucion:

- Discrepancias entre propuesta aceptada y guias.
- Discrepancias entre plantilla y documentos de apoyo.
- Dudas de vigencia normativa.
- Dudas de compatibilidad BOE/BON.
- Dudas sobre inclusion de anexos.
- Dudas sobre primera persona en reflexion critica.

## Recomendacion de ejecucion inmediata

La primera fase a ejecutar despues de aprobar este plan deberia ser la Fase 2.1: procesar la propuesta aceptada y las guias especificas del TFM a Markdown.

Motivo:

- La propuesta aceptada fija el alcance academico.
- Las guias especificas fijan requisitos y criterios de elaboracion.
- Sin esos documentos procesados, el mapa de fuentes y la redaccion posterior quedarian demasiado expuestos a suposiciones.

Despues de esa fase, la siguiente prioridad deberia ser Fase 2.2: procesar normativa BOE/BON, con atencion especial al documento navarro que contiene `NA15-UF04(NA)`.
