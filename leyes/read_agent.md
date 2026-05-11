# read_agent.md · TFM/leyes

## Contexto general

Esta carpeta forma parte del proyecto TFM, cuya carpeta raíz es:

`TFM/`

Ruta de esta carpeta:

`TFM/leyes/`

Su función es almacenar la normativa legal aplicable a la programación didáctica que se va a desarrollar en el Trabajo Final de Máster.

La normativa incluida en esta carpeta está relacionada con:

- La ordenación vigente de la Formación Profesional.
- El título de Técnico Superior en Sistemas de Telecomunicaciones e Informáticos.
- El currículo aplicable en la Comunidad Foral de Navarra.
- La unidad formativa sobre la que se centrará el TFM.
- El marco estatal y autonómico que debe justificar la propuesta didáctica.

Esta carpeta contiene fuentes legales originales, principalmente en PDF. Por eficiencia, los documentos originales no deben usarse como fuente habitual de trabajo en cada iteración.

## Ubicación correcta de la skill legal

La skill legal no debe estar dentro de esta carpeta.

Ubicación incorrecta:

`TFM/leyes/.agents/skills/tfm-legal-framework/SKILL.md`

Ubicación correcta:

`TFM/.agents/skills/tfm-legal-framework/SKILL.md`

La carpeta `TFM/leyes/` debe contener las fuentes normativas originales y este archivo `read_agent.md`.

La carpeta raíz `TFM/.agents/skills/` debe contener las skills reutilizables de todo el proyecto.

## Estructura de la carpeta

Dentro de `TFM/leyes/` existen dos subcarpetas principales:

- `BOE/`
- `BON/`

La carpeta `BOE/` contiene normativa estatal publicada en el Boletín Oficial del Estado.

La carpeta `BON/` contiene normativa autonómica publicada en el Boletín Oficial de Navarra.

## Objetivo de uso con Codex CLI

El objetivo es que Codex utilice esta carpeta para construir una base normativa clara, trazable y eficiente para el TFM.

Para tareas de procesamiento o redacción normativa debe usarse la skill:

`tfm-legal-framework`

Ubicación:

`TFM/.agents/skills/tfm-legal-framework/SKILL.md`

El flujo esperado es:

1. Leer los documentos legales originales solo cuando sea necesario.
2. Extraer la información normativa relevante.
3. Generar archivos Markdown equivalentes.
4. Guardar esos archivos Markdown en una carpeta paralela.
5. Usar después los archivos Markdown procesados para redactar el marco normativo del TFM.

La carpeta paralela de trabajo debe ser:

`TFM/leyes_md/`

Debe replicar, en la medida de lo posible, la estructura de `TFM/leyes/`.

Estructura esperada:

```text
TFM/leyes_md/
├─ BOE/
└─ BON/
```

## Regla principal de eficiencia

No leer los PDFs completos de `TFM/leyes/` en cada tarea posterior.

Los PDFs originales deben consultarse solo para:

- Procesarlos inicialmente a Markdown.
- Verificar una cita literal.
- Comprobar un artículo concreto.
- Confirmar una página concreta.
- Resolver una duda de vigencia, jerarquía o compatibilidad normativa.
- Extraer un fragmento legal, tabla, anexo o apartado específico.

Prioridad de lectura para trabajos posteriores:

1. Archivos `.md` procesados en `TFM/leyes_md/`.
2. Archivos `.resumen.md`, `.articulos.md` o `.citas.md`, si existen.
3. PDFs originales en `TFM/leyes/`, solo para comprobación puntual.

## Relación entre BOE y BON

El BOE recoge normativa estatal aplicable en todo el Reino de España.

El BON recoge normativa propia de la Comunidad Foral de Navarra.

Criterio general:

- El BOE fija el marco básico estatal.
- El BON desarrolla, concreta y adapta la aplicación normativa en Navarra.
- La normativa autonómica navarra no sustituye automáticamente a la estatal.
- La normativa estatal posterior no elimina automáticamente toda normativa autonómica anterior.
- Ambas deben interpretarse desde sus respectivos planos competenciales.
- Si existe duda o posible contradicción, debe verificarse la vigencia y compatibilidad antes de redactar.

## Carpeta BOE

Ruta:

`TFM/leyes/BOE/`

Esta carpeta contiene normativa estatal relevante para el TFM.

### Ley Orgánica 3/2022

Archivo:

`BOE-A-2022-5139-consolidado_ordenación e integración.pdf`

Norma:

Ley Orgánica 3/2022, de 31 de marzo, de ordenación e integración de la Formación Profesional.

Uso en el TFM:

- Marco estatal vigente de la Formación Profesional.
- Base legal principal de la ordenación e integración de la FP.
- Referencia clave para contextualizar el sistema actual de Formación Profesional.
- Debe priorizarse frente a normativa estatal anterior cuando se describa la ordenación vigente de la FP.

### Real Decreto 659/2023

Archivo:

`BOE-A-2023-16889_ desarrolla la ordenación del sistema de Formacion profesional.pdf`

Norma:

Real Decreto 659/2023, de 18 de julio, por el que se desarrolla la ordenación del Sistema de Formación Profesional.

Uso en el TFM:

- Desarrollo reglamentario de la Ley Orgánica 3/2022.
- Norma estatal clave para explicar la ordenación actual del Sistema de Formación Profesional.
- Debe citarse junto con la Ley Orgánica 3/2022 cuando se describa el marco estatal vigente.
- Útil para fundamentar la programación didáctica dentro del sistema actual de FP.

### Real Decreto 978/2023

Archivo:

`BOE-A-2023-9045_alendario de implantación del Sistema de Formación Profesional establecido por la Ley Orgánica 3-2022 de 31 de marzo`

Norma:

Real Decreto 978/2023, de 11 de abril, por el que se establece el calendario de implantación del Sistema de Formación Profesional establecido por la Ley Orgánica 3/2022, de 31 de marzo, de ordenación e integración de la Formación Profesional.

Uso en el TFM:

- Norma de implantación y transición del nuevo sistema de FP.
- Relevante porque el TFM se desarrolla en el curso académico 2025-2026.
- Debe tenerse en cuenta porque en el curso 2025-2026 se completa la implantación del segundo curso de todos los ciclos formativos.
- Útil para justificar el contexto temporal de aplicación del nuevo marco de Formación Profesional.

### Real Decreto 883/2011

Archivo:

`BOE_ensenanzas_minimas_titulo_tecnico_superior_sistemas_telecomunicacion_informatic.pdf`

Norma:

Real Decreto 883/2011, de 24 de junio, por el que se establece el título de Técnico Superior en Sistemas de Telecomunicaciones e Informáticos y se fijan sus enseñanzas mínimas.

Uso en el TFM:

- Referencia estatal específica del título.
- Define el título de Técnico Superior en Sistemas de Telecomunicaciones e Informáticos.
- Fija las enseñanzas mínimas en el ámbito nacional.
- Sirve para contextualizar el título dentro del sistema estatal.
- No debe confundirse con la normativa general vigente de ordenación de la FP, que debe apoyarse principalmente en la Ley Orgánica 3/2022 y en el Real Decreto 659/2023.

## Carpeta BON

Ruta:

`TFM/leyes/BON/`

Esta carpeta contiene normativa de la Comunidad Foral de Navarra relevante para el TFM.

### Decreto Foral 22/2012

Archivo:

`BON_curriculo_titulo_tecnico_superior_sistemas_telecomunicacion_informatic_NAVARRA.pdf`

Norma:

Decreto Foral 22/2012, de 1 de agosto, por el que se establece la estructura y el currículo del título de Técnico Superior en Sistemas de Telecomunicaciones e Informáticos en el ámbito de la Comunidad Foral de Navarra.

Uso en el TFM:

- Marco autonómico navarro del título.
- Conecta las enseñanzas mínimas estatales con el currículo aplicable en Navarra.
- Sirve para contextualizar la propuesta didáctica en la Comunidad Foral de Navarra.

### Decreto Foral 92/2012

Archivo:

`curriculo_titulo_tecnico_superior_sistemas_telecomunicacion_informatic_NAVARRA`

Norma:

Decreto Foral 92/2012, de 1 de agosto, por el que se establece la estructura y el currículo del título de Técnico Superior en Sistemas de Telecomunicaciones e Informáticos en el ámbito de la Comunidad Foral de Navarra.

Referencia indicada:

Anuncio del Boletín número 3 de 4.9.2013.

Importancia para el TFM:

Este documento es especialmente relevante porque recoge de forma extensa el currículo aplicable y contiene la unidad formativa sobre la que se va a desarrollar el TFM.

Unidad formativa objetivo:

- Módulo profesional: `NA15: Componentes y sistemas electrónicos`.
- Duración del módulo profesional: `160 h`.
- Unidad formativa: `NA15-UF04(NA): Circuitos electrónicos analógicos básicos`.
- Duración de la unidad formativa: `40 h`.
- Ubicación relevante en el documento: páginas 174/208 a 175/208.

El TFM se centrará en la unidad formativa:

`Circuitos electrónicos analógicos básicos`

Esta unidad formativa pertenece al módulo profesional:

`Componentes y sistemas electrónicos`

El agente debe tratar esta unidad formativa como núcleo curricular de referencia para la programación didáctica.

### Decreto Foral 58/2008

Archivo:

`ORDENACION_Y_DESARROLLO_FORMACIÓN_PROFESIONAL_EN_ SISTEMA_EDUCATIVO_DE_COMUNIDAD_FORAL_NAVARRA`

Norma:

Decreto Foral 58/2008, de 26 de mayo, por el que se regula la ordenación y el desarrollo de la Formación Profesional en el sistema educativo de la Comunidad Foral de Navarra.

Uso en el TFM:

- Marco autonómico general de la Formación Profesional en Navarra.
- Regula la ordenación y el desarrollo de la FP en el sistema educativo navarro.
- No es específico del título de Técnico Superior en Sistemas de Telecomunicaciones e Informáticos.
- Debe utilizarse solo en aquello que resulte compatible con el marco estatal vigente.

## Criterio normativo importante

En el ámbito estatal, la ordenación vigente de la Formación Profesional debe fundamentarse principalmente en:

- Ley Orgánica 3/2022, de 31 de marzo, de ordenación e integración de la Formación Profesional.
- Real Decreto 659/2023, de 18 de julio, por el que se desarrolla la ordenación del Sistema de Formación Profesional.
- Real Decreto 978/2023, de 11 de abril, sobre el calendario de implantación del nuevo sistema de Formación Profesional.

En el ámbito específico del título, debe tenerse en cuenta:

- Real Decreto 883/2011, de 24 de junio, por el que se establece el título de Técnico Superior en Sistemas de Telecomunicaciones e Informáticos y se fijan sus enseñanzas mínimas.

En el ámbito autonómico navarro, el marco estatal se complementa con:

- Decreto Foral 22/2012.
- Decreto Foral 92/2012.
- Decreto Foral 58/2008, en aquello que resulte compatible con el marco estatal vigente.

Matiz importante:

El decreto foral navarro no desaparece automáticamente por existir una norma estatal posterior, porque pertenecen a planos competenciales distintos.

El BOE fija el marco básico estatal.

Navarra desarrolla, concreta y organiza la aplicación en su ámbito autonómico.

Si se cita la norma estatal vigente de ordenación de la Formación Profesional, deben citarse la Ley Orgánica 3/2022 y el Real Decreto 659/2023, no el Real Decreto 1147/2011.

## Unidad formativa central del TFM

El TFM se centrará en la unidad formativa:

`Circuitos electrónicos analógicos básicos`

Datos curriculares principales:

- Título: Técnico Superior en Sistemas de Telecomunicaciones e Informáticos.
- Módulo profesional: `NA15: Componentes y sistemas electrónicos`.
- Duración del módulo profesional: `160 h`.
- Unidad formativa: `NA15-UF04(NA): Circuitos electrónicos analógicos básicos`.
- Duración de la unidad formativa: `40 h`.
- Documento normativo principal: currículo navarro del título.
- Ubicación relevante: páginas 174/208 a 175/208 del documento extenso del BON.

El agente debe considerar esta unidad formativa como el eje curricular de la programación didáctica del TFM.

No debe asumirse que el TFM trata todo el ciclo formativo.

No debe asumirse que el TFM trata todo el módulo profesional.

No debe asumirse que `Circuitos electrónicos analógicos básicos` es una asignatura independiente si la normativa la define como unidad formativa.

## Objetivo del procesamiento a Markdown

El agente debe generar archivos Markdown equivalentes en:

`TFM/leyes_md/`

manteniendo la misma arquitectura que:

`TFM/leyes/`

Para el procedimiento detallado de procesamiento, usar la skill:

`TFM/.agents/skills/tfm-legal-framework/SKILL.md`

Para cada PDF o documento normativo, extraer preferentemente:

- Identificación completa de la norma.
- Nombre completo.
- Tipo de norma.
- Fecha.
- Boletín.
- Ámbito de aplicación.
- Estado de vigencia, si puede verificarse con el propio documento.
- Relación con el TFM.
- Artículos, anexos o apartados relevantes.
- Elementos curriculares relevantes.
- Fragmentos útiles para fundamentación normativa.
- Referencia bibliográfica provisional.
- Relación jerárquica con otras normas.
- Páginas relevantes cuando estén identificadas.
- Advertencias sobre uso correcto de la norma.

No generar resúmenes largos si no son necesarios.

Priorizar información útil para redactar el marco normativo del TFM.

## Instrucciones para el agente

- Usar esta carpeta como repositorio de fuentes normativas originales.
- Usar la skill `tfm-legal-framework` para procesar normativa y redactar el marco normativo.
- Crear, si no existe, la carpeta `TFM/leyes_md/`.
- Replicar dentro de `TFM/leyes_md/` la estructura de subcarpetas de `TFM/leyes/`.
- Procesar los documentos de `TFM/leyes/BOE/` y `TFM/leyes/BON/` hacia archivos `.md`.
- Trabajar posteriormente con los `.md` generados, no con los PDFs originales.
- No leer todos los PDFs completos en tareas posteriores si ya existen versiones Markdown suficientes.
- Extraer únicamente información normativa útil para el TFM.
- Mantener trazabilidad entre cada afirmación normativa y su documento de origen.
- Señalar las páginas relevantes cuando estén identificadas.
- Para la unidad `Circuitos electrónicos analógicos básicos`, priorizar el documento navarro extenso donde aparece en las páginas 174/208 a 175/208.
- No inventar artículos, fechas, disposiciones, páginas ni referencias.
- No modificar nombres de normas sin comprobarlos.
- No mezclar normativa estatal y autonómica sin explicar su relación.
- No citar normativa antigua como vigente si existe una norma posterior aplicable.
- Si hay duda sobre vigencia, marcar como `[PENDIENTE_VERIFICAR_VIGENCIA]`.
- Si hay duda sobre jerarquía o compatibilidad normativa, marcar como `[PENDIENTE_VERIFICAR_COMPATIBILIDAD]`.

## Instrucciones específicas para redactar el marco normativo

Cuando se redacte el marco normativo del TFM, seguir este orden lógico:

1. Marco estatal vigente de la Formación Profesional.
2. Desarrollo reglamentario estatal del Sistema de Formación Profesional.
3. Calendario de implantación del nuevo sistema de FP.
4. Título de Técnico Superior en Sistemas de Telecomunicaciones e Informáticos.
5. Desarrollo curricular en la Comunidad Foral de Navarra.
6. Conexión directa con el módulo profesional `NA15: Componentes y sistemas electrónicos`.
7. Conexión directa con la unidad formativa `NA15-UF04(NA): Circuitos electrónicos analógicos básicos`.

La redacción debe:

- Ser breve y funcional.
- Explicar la jerarquía normativa.
- Conectar cada norma con la programación didáctica.
- Evitar una lista extensa de leyes sin explicación.
- Evitar repetir normas si no aportan algo distinto.
- Usar lenguaje académico, formal e impersonal.
- Evitar afirmaciones legales no verificadas.
- Priorizar la conexión con la unidad formativa objetivo.

## Restricciones de escritura

- Evitar el uso del carácter `—`.
- Usar guiones normales `-` si hace falta separar ideas.
- No inventar normativa.
- No inventar artículos.
- No inventar páginas.
- No inventar referencias bibliográficas.
- No afirmar vigencia si no se ha comprobado.
- No usar expresiones vagas como `según la ley` sin identificar la norma.
- No copiar grandes fragmentos legales si basta con resumirlos.
- No usar los PDFs originales como fuente habitual si ya existe versión Markdown procesada.
- No usar lenguaje grandilocuente.
- No rellenar con normativa que no aporte valor al TFM.

## Qué NO asumir

- No asumir que toda normativa antigua sigue plenamente vigente.
- No asumir que la normativa autonómica sustituye a la estatal.
- No asumir que la normativa estatal elimina automáticamente la autonómica.
- No asumir que el Real Decreto 1147/2011 es la referencia estatal vigente principal de ordenación de FP.
- No asumir que todos los documentos tienen la misma prioridad.
- No asumir que todos los artículos son relevantes para el TFM.
- No asumir que el TFM trata todo el ciclo formativo.
- No asumir que el TFM trata todo el módulo profesional.
- No asumir que el TFM trata una asignatura completa si normativamente aparece como unidad formativa.
- No asumir que `Circuitos electrónicos analógicos básicos` es una asignatura independiente si el documento normativo la define como unidad formativa.

## Resultado esperado

El resultado esperado es una base normativa procesada en Markdown, eficiente y trazable.

Estructura esperada:

```text
TFM/leyes_md/
├─ BOE/
│  ├─ BOE-A-2022-5139-consolidado_ordenación e integración.md
│  ├─ BOE-A-2023-16889_ desarrolla la ordenación del sistema de Formacion profesional.md
│  ├─ BOE-A-2023-9045_calendario de implantación del Sistema de Formación Profesional.md
│  └─ BOE_ensenanzas_minimas_titulo_tecnico_superior_sistemas_telecomunicacion_informatic.md
└─ BON/
   ├─ BON_curriculo_titulo_tecnico_superior_sistemas_telecomunicacion_informatic_NAVARRA.md
   ├─ curriculo_titulo_tecnico_superior_sistemas_telecomunicacion_informatic_NAVARRA.md
   └─ ORDENACION_Y_DESARROLLO_FORMACIÓN_PROFESIONAL_EN_ SISTEMA_EDUCATIVO_DE_COMUNIDAD_FORAL_NAVARRA.md
```

Estos archivos deben servir para redactar el marco normativo del TFM sin tener que abrir repetidamente los PDFs originales.

La redacción final debe quedar alineada con:

- El marco estatal vigente de Formación Profesional.
- El desarrollo autonómico navarro.
- El título de Técnico Superior en Sistemas de Telecomunicaciones e Informáticos.
- El módulo profesional `NA15: Componentes y sistemas electrónicos`.
- La unidad formativa `NA15-UF04(NA): Circuitos electrónicos analógicos básicos`.
- La programación didáctica que se desarrollará en el TFM.
