---
name: tfm-legal-framework
description: Procesar normativa BOE/BON para el TFM, extraer PDFs legales a Markdown, construir una base normativa de bajo consumo de tokens y redactar el marco normativo de una programación didáctica de Formación Profesional en Navarra. Usar cuando la tarea mencione leyes, BOE, BON, normativa, Formación Profesional, currículo, Decreto Foral, Real Decreto, LO 3/2022, RD 659/2023, Técnico Superior en Sistemas de Telecomunicaciones e Informáticos, NA15 o Circuitos electrónicos analógicos básicos.
---

# TFM Legal Framework

## Objetivo

Ayudar a procesar, organizar, revisar y redactar el marco normativo del TFM usando normativa estatal y autonómica relacionada con Formación Profesional, el título de Técnico Superior en Sistemas de Telecomunicaciones e Informáticos y la unidad formativa `NA15-UF04(NA): Circuitos electrónicos analógicos básicos`.

La prioridad es minimizar el consumo de tokens: convertir una vez los documentos originales a Markdown y trabajar después con esos archivos procesados.

## Ubicación de esta skill

Ubicación correcta:

`TFM/.agents/skills/tfm-legal-framework/SKILL.md`

Esta skill debe estar en la carpeta `.agents` de la raíz del proyecto TFM, no dentro de `TFM/leyes/`.

Ubicación incorrecta:

`TFM/leyes/.agents/skills/tfm-legal-framework/SKILL.md`

## Carpetas principales

Carpeta de fuentes legales originales:

`TFM/leyes/`

Carpeta de fuentes legales procesadas:

`TFM/leyes_md/`

La carpeta `TFM/leyes_md/` debe replicar la estructura de `TFM/leyes/`:

```text
TFM/leyes_md/
├─ BOE/
└─ BON/
```

## Regla principal de lectura

No leer PDFs completos de forma repetida.

Orden de lectura:

1. Archivos `.md` ya procesados en `TFM/leyes_md/`.
2. Archivos `.resumen.md`, `.articulos.md` o `.citas.md`, si existen.
3. PDFs originales en `TFM/leyes/` solo para verificación puntual o procesamiento inicial.

Consultar PDFs originales solo para:

- Procesar una fuente que aún no tiene Markdown equivalente.
- Verificar una cita literal.
- Comprobar un artículo concreto.
- Confirmar una página concreta.
- Resolver dudas de vigencia, jerarquía o compatibilidad.
- Extraer un fragmento legal, tabla, anexo o apartado específico.

## Relación BOE y BON

El BOE contiene normativa estatal.

El BON contiene normativa autonómica de la Comunidad Foral de Navarra.

Criterios de interpretación:

- El BOE fija el marco básico estatal.
- El BON desarrolla, concreta y adapta la normativa en Navarra.
- La normativa autonómica no sustituye automáticamente a la estatal.
- La normativa estatal posterior no elimina automáticamente toda normativa autonómica anterior.
- Si existe duda o contradicción, marcarla como `[PENDIENTE_VERIFICAR_COMPATIBILIDAD]` o `[PENDIENTE_VERIFICAR_VIGENCIA]`.

## Normativa estatal principal

### Ley Orgánica 3/2022

Archivo esperado:

`TFM/leyes/BOE/BOE-A-2022-5139-consolidado_ordenación e integración.pdf`

Uso:

- Marco estatal vigente de Formación Profesional.
- Base legal principal de la ordenación e integración de la FP.
- Referencia prioritaria frente a normativa estatal anterior al hablar del sistema vigente.

### Real Decreto 659/2023

Archivo esperado:

`TFM/leyes/BOE/BOE-A-2023-16889_ desarrolla la ordenación del sistema de Formacion profesional.pdf`

Uso:

- Desarrollo reglamentario de la Ley Orgánica 3/2022.
- Norma estatal clave para explicar la ordenación actual del Sistema de Formación Profesional.
- Debe citarse junto con la Ley Orgánica 3/2022 cuando se describa el marco estatal vigente.

### Real Decreto 978/2023

Archivo esperado:

`TFM/leyes/BOE/BOE-A-2023-9045_alendario de implantación del Sistema de Formación Profesional establecido por la Ley Orgánica 3-2022 de 31 de marzo`

Uso:

- Calendario de implantación del nuevo sistema de FP.
- Relevante para el curso académico 2025-2026.
- Útil para justificar el contexto temporal de la propuesta.

### Real Decreto 883/2011

Archivo esperado:

`TFM/leyes/BOE/BOE_ensenanzas_minimas_titulo_tecnico_superior_sistemas_telecomunicacion_informatic.pdf`

Uso:

- Referencia estatal específica del título.
- Establece el título de Técnico Superior en Sistemas de Telecomunicaciones e Informáticos.
- Fija enseñanzas mínimas.
- No debe confundirse con la normativa general vigente de ordenación de FP.

## Normativa autonómica principal

### Decreto Foral 22/2012

Archivo esperado:

`TFM/leyes/BON/BON_curriculo_titulo_tecnico_superior_sistemas_telecomunicacion_informatic_NAVARRA.pdf`

Uso:

- Marco autonómico navarro del título.
- Conecta las enseñanzas mínimas estatales con el currículo aplicable en Navarra.
- Sirve para contextualizar la propuesta en la Comunidad Foral de Navarra.

### Decreto Foral 92/2012

Archivo esperado:

`TFM/leyes/BON/curriculo_titulo_tecnico_superior_sistemas_telecomunicacion_informatic_NAVARRA`

Uso:

- Documento principal para localizar la unidad formativa del TFM.
- Recoge de forma extensa el currículo aplicable.
- Contiene la unidad `NA15-UF04(NA): Circuitos electrónicos analógicos básicos`.

Datos clave:

- Módulo profesional: `NA15: Componentes y sistemas electrónicos`.
- Duración del módulo profesional: `160 h`.
- Unidad formativa: `NA15-UF04(NA): Circuitos electrónicos analógicos básicos`.
- Duración de la unidad formativa: `40 h`.
- Ubicación relevante: páginas 174/208 a 175/208.

### Decreto Foral 58/2008

Archivo esperado:

`TFM/leyes/BON/ORDENACION_Y_DESARROLLO_FORMACIÓN_PROFESIONAL_EN_ SISTEMA_EDUCATIVO_DE_COMUNIDAD_FORAL_NAVARRA`

Uso:

- Marco autonómico general de Formación Profesional en Navarra.
- Regula la ordenación y el desarrollo de la FP en el sistema educativo navarro.
- Usar solo en aquello que resulte compatible con el marco estatal vigente.

## Unidad formativa central

El TFM se centrará en:

`NA15-UF04(NA): Circuitos electrónicos analógicos básicos`

Datos curriculares:

- Título: Técnico Superior en Sistemas de Telecomunicaciones e Informáticos.
- Módulo profesional: `NA15: Componentes y sistemas electrónicos`.
- Duración del módulo profesional: `160 h`.
- Unidad formativa: `NA15-UF04(NA): Circuitos electrónicos analógicos básicos`.
- Duración: `40 h`.
- Documento principal: currículo navarro extenso del título.
- Páginas clave: 174/208 a 175/208.

No tratar esta unidad como asignatura independiente si el documento normativo la define como unidad formativa.

No asumir que el TFM cubre todo el ciclo o todo el módulo profesional.

## Flujo para procesar normativa

Cuando se pida procesar la carpeta de leyes:

1. Revisar la estructura de `TFM/leyes/`.
2. Crear `TFM/leyes_md/` si no existe.
3. Replicar las subcarpetas `BOE/` y `BON/`.
4. Identificar documentos sin `.md` equivalente.
5. Procesar solo esos documentos.
6. Extraer información normativa útil, no transcribir todo el documento.
7. Guardar un `.md` equivalente por fuente.
8. Marcar dudas de vigencia o compatibilidad con etiquetas explícitas.

## Formato de salida por norma

Cada archivo procesado debe seguir esta estructura:

```md
# Fuente normativa procesada: NOMBRE_DEL_ARCHIVO_ORIGINAL

## Identificación

- Archivo original:
- Carpeta de origen:
- Tipo de norma:
- Nombre completo de la norma:
- Fecha:
- Boletín:
- Ámbito:
- Estado de vigencia:
- Utilidad para el TFM:

## Uso recomendado en el TFM

- Apartado donde puede utilizarse:
- Función dentro del marco normativo:
- Relación con la programación didáctica:
- Relación con la unidad formativa:

## Contenido relevante

### Artículos o apartados clave

- ...

### Anexos relevantes

- ...

### Elementos curriculares relevantes

- ...

## Relación con otras normas

- Norma estatal relacionada:
- Norma autonómica relacionada:
- Complementa a:
- Desarrolla a:
- Debe interpretarse junto con:

## Fragmentos o ideas útiles para redacción

- ...

## Referencia bibliográfica provisional

- ...

## Advertencias

- No usar esta norma fuera de su ámbito.
- Verificar vigencia si se detecta contradicción.
- No sustituir normativa estatal vigente por normativa anterior.
```

## Flujo para redactar el marco normativo

Cuando se redacte el marco normativo:

1. Explicar el marco estatal vigente de la Formación Profesional.
2. Explicar el desarrollo reglamentario estatal.
3. Explicar el calendario de implantación si aporta valor al contexto 2025-2026.
4. Conectar con el título de Técnico Superior en Sistemas de Telecomunicaciones e Informáticos.
5. Explicar el desarrollo curricular en Navarra.
6. Conectar con `NA15: Componentes y sistemas electrónicos`.
7. Conectar con `NA15-UF04(NA): Circuitos electrónicos analógicos básicos`.

La redacción debe ser breve, jerárquica y funcional. No hacer una lista larga de leyes sin explicar su relación con la programación didáctica.

## Restricciones

- No inventar normativa.
- No inventar artículos.
- No inventar páginas.
- No inventar referencias bibliográficas.
- No afirmar vigencia si no se ha comprobado.
- No usar expresiones vagas como `según la ley` sin identificar la norma.
- No copiar grandes fragmentos legales si basta con resumirlos.
- No citar el Real Decreto 1147/2011 como referencia estatal vigente principal de ordenación de FP.
- No mezclar normativa estatal y autonómica sin explicar su relación.
- Evitar el carácter `—`.
- Usar guion normal `-` si hace falta separar ideas.
- Usar lenguaje académico, formal e impersonal.

## Etiquetas de duda

Usar estas etiquetas cuando proceda:

- `[PENDIENTE_VERIFICAR_VIGENCIA]`
- `[PENDIENTE_VERIFICAR_COMPATIBILIDAD]`
- `[PENDIENTE_VERIFICAR_PAGINA]`
- `[PENDIENTE_VERIFICAR_REFERENCIA_APA]`

## Resultado esperado

Resultado de procesamiento:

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

Resultado de redacción:

Un marco normativo claro, breve y trazable, alineado con:

- Ley Orgánica 3/2022.
- Real Decreto 659/2023.
- Real Decreto 978/2023.
- Real Decreto 883/2011.
- Decreto Foral 22/2012.
- Decreto Foral 92/2012.
- Decreto Foral 58/2008.
- La unidad formativa `NA15-UF04(NA): Circuitos electrónicos analógicos básicos`.
