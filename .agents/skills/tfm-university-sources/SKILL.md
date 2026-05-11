---
name: tfm-university-sources
description: Procesar documentación universitaria original del TFM desde PDF, DOCX o PPTX hacia Markdown estructurado, minimizando uso de tokens. Usar cuando la tarea mencione contenido_ui1b, guías del TFM, propuesta aceptada, plantilla, asignaturas del máster, PDFs universitarios, DOCX universitarios o fuentes académicas del máster.
---

# TFM University Sources

## Objetivo

Procesar y consultar documentación universitaria del TFM con bajo consumo de tokens.

Esta skill se usa para trabajar con:

- `TFM/contenido_ui1b/`
- `TFM/contenido_ui1b_md/`

La carpeta `contenido_ui1b/` contiene fuentes originales.

La carpeta `contenido_ui1b_md/` contiene fuentes procesadas en Markdown.

## Regla principal

No leer PDFs, DOCX ni PPTX completos de forma recurrente.

Trabajar preferentemente con Markdown procesado.

Leer fuentes originales solo para:

- Procesamiento inicial.
- Verificación puntual.
- Extracción de una página, tabla, cita o apartado concreto.
- Resolución de discrepancias.

## Estructura de entrada y salida

Entrada:

```text
TFM/contenido_ui1b/
├─ asignaturas_master/
├─ guias_especificas_TFM/
└─ propuesta_TFM/
```

Salida:

```text
TFM/contenido_ui1b_md/
├─ asignaturas_master/
├─ guias_especificas_TFM/
└─ propuesta_TFM/
```

Mantener la misma arquitectura de carpetas siempre que sea posible.

## Prioridad documental

Al procesar o consultar fuentes universitarias, aplicar esta prioridad:

1. `propuesta_TFM/`
2. `guias_especificas_TFM/`
3. `plantilla_TFM/`, si existe
4. `contexto_apoyo/`, si aplica
5. `asignaturas_master/`
6. Material auxiliar y enlaces

## Procedimiento para procesar una fuente

Para cada archivo original:

1. Identificar archivo, carpeta de origen y tipo de fuente.
2. Extraer texto limpio.
3. Eliminar ruido de formato.
4. Conservar títulos, apartados, tablas relevantes y referencias.
5. Generar un Markdown equivalente en `contenido_ui1b_md/`.
6. Generar archivos derivados solo si aportan valor.
7. No redactar el TFM durante esta fase.

Archivos derivados recomendados:

- `NOMBRE.md`: contenido limpio estructurado.
- `NOMBRE.resumen.md`: resumen útil para redacción.
- `NOMBRE.citas.md`: citas, ideas citables o referencias.
- `NOMBRE.aplicacion_tfm.md`: cómo puede utilizarse en el TFM.

No generar derivados innecesarios si un único `.md` es suficiente.

## Formato recomendado para fuente procesada

```md
# Fuente procesada: NOMBRE_DEL_ARCHIVO_ORIGINAL

## Identificación

- Archivo original:
- Carpeta de origen:
- Tipo de documento:
- Asignatura o bloque:
- Procedencia:
- Utilidad para el TFM:
- Nivel de prioridad:

## Resumen útil

- ...

## Conceptos aplicables al TFM

- ...

## Apartados del TFM donde puede utilizarse

- ...

## Citas, referencias o ideas que requieren trazabilidad

- ...

## Advertencias

- ...
```

## Criterio sobre IA y contenido no inédito

Al procesar documentación universitaria, pueden aparecer advertencias antiguas o restrictivas sobre inteligencia artificial, contenido no inédito o herramientas digitales.

El criterio acordado con el tutor es que la IA puede utilizarse de forma responsable como apoyo para estudio, síntesis, organización, revisión, planificación y redacción.

Por tanto:

- No convertir advertencias genéricas antiguas en bloqueos automáticos.
- Mantener advertencias sobre plagio, copia literal, invención de fuentes, falta de verificación o uso fraudulento.
- Marcar dudas como `[PENDIENTE_VERIFICAR_CON_TUTOR]`.
- No ocultar información relevante.
- No presentar la IA como irregular cuando se use como apoyo responsable.

## Flujo antes de redactar

Antes de redactar una sección del TFM:

1. Revisar `contenido_ui1b_md/`.
2. Localizar solo los `.md` necesarios.
3. Leer primero propuesta y guías si afectan al apartado.
4. Leer materiales de asignaturas solo cuando aporten contenido teórico o metodológico.
5. Proponer una mini-estructura.
6. Redactar en Markdown.
7. Marcar huecos como `[PENDIENTE]`.

## Restricciones

- No inventar citas, autores, referencias, normativa ni requisitos.
- No afirmar que un documento dice algo si no se ha verificado.
- No modificar la propuesta aceptada sin justificarlo.
- No usar material auxiliar como fuente principal si existe guía oficial aplicable.
- No sobrescribir fuentes originales.
- Evitar el carácter `—`.
- Usar español académico, formal e impersonal.
