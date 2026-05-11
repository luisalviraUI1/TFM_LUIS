---
name: tfm-example-analysis
description: Analizar ejemplos de TFM en PDF, DOCX o PPTX para extraer patrones formales, estructurales, estilísticos y de citación sin copiar contenido. Usar cuando la tarea mencione ejemplos_TFM, ejemplos_UI1B_wuolah, ejemplos_camilo_jose_cela, formalidades, estilo de TFM, estructura de TFM o referencias en ejemplos.
---

# TFM Example Analysis

## Objetivo

Analizar ejemplos de Trabajos Finales de Máster para extraer patrones útiles de forma, estructura, estilo, citación y presentación.

Esta skill trabaja con:

- `TFM/ejemplos_TFM/`
- `TFM/ejemplos_TFM_md/`

La finalidad no es aprender contenido temático, sino observar cómo se redacta y presenta una memoria académica.

## Regla principal

No copiar contenido de los ejemplos.

No usar los ejemplos como fuente bibliográfica del TFM.

Los ejemplos sirven solo para:

- Formalidades.
- Estilo académico.
- Estructura.
- Nivel de detalle.
- Integración de citas.
- Presentación de tablas, figuras, anexos y referencias.

## Estructura de entrada y salida

Entrada:

```text
TFM/ejemplos_TFM/
├─ ejemplos_UI1B_wuolah/
└─ ejemplos_camilo_jose_cela/
```

Salida:

```text
TFM/ejemplos_TFM_md/
├─ ejemplos_UI1B_wuolah/
└─ ejemplos_camilo_jose_cela/
```

Mantener la misma arquitectura de carpetas siempre que sea posible.

## Prioridad de ejemplos

1. Ejemplos de `ejemplos_UI1B_wuolah/`.
2. Ejemplos de `ejemplos_camilo_jose_cela/`.

Los ejemplos de Universidad Isabel I tienen mayor valor formal porque pertenecen al mismo entorno universitario.

Los ejemplos de otras universidades solo tienen valor secundario.

## Límites

Los ejemplos antiguos pueden usar plantillas anteriores.

La plantilla actual y las guías actuales siempre tienen prioridad.

No aplicar ningún patrón de ejemplo si contradice:

- Propuesta aceptada.
- Guías específicas del TFM.
- Plantilla oficial vigente.
- Requisitos formales del curso actual.

## Procedimiento para procesar un ejemplo

Para cada documento original:

1. Identificar procedencia.
2. Determinar si es UI1B u otra universidad.
3. Extraer estructura general.
4. Extraer rasgos de estilo.
5. Extraer patrones de citación y referencias.
6. Extraer tratamiento de tablas, figuras y anexos.
7. Señalar elementos formalmente aprovechables.
8. Señalar elementos que no deben copiarse.
9. Guardar el resultado en Markdown.
10. No redactar contenido del TFM durante esta fase.

## Formato recomendado

```md
# Ejemplo de TFM procesado: NOMBRE_DEL_ARCHIVO_ORIGINAL

## Identificación

- Archivo original:
- Carpeta de origen:
- Universidad o procedencia:
- Tipo de documento:
- Nivel de prioridad:
- Utilidad para el TFM actual:

## Advertencia de uso

Este documento se usa únicamente como referencia formal, estilística y estructural. No debe copiarse contenido, temática, datos, resultados, tablas, figuras ni argumentos.

## Estructura observada

- Portada:
- Índice:
- Introducción:
- Objetivos:
- Marco teórico:
- Metodología:
- Desarrollo:
- Resultados:
- Conclusiones:
- Referencias:
- Anexos:

## Rasgos de estilo académico observados

- Tono:
- Tipo de frases:
- Nivel de tecnicismo:
- Uso de primera o tercera persona:
- Grado de formalidad:
- Conectores frecuentes:
- Forma de introducir apartados:

## Citación y referencias

- Sistema observado:
- Uso de citas en texto:
- Forma de presentar bibliografía:
- Aspectos aprovechables:
- Aspectos que requieren verificación con guías actuales:

## Tablas, figuras y anexos

- Cómo se nombran:
- Cómo se explican:
- Cómo se integran:
- Aspectos útiles para el TFM actual:

## Elementos aprovechables formalmente

- ...

## Elementos que NO deben copiarse

- Contenido temático.
- Datos.
- Explicaciones.
- Resultados.
- Tablas.
- Figuras.
- Argumentos.
- Bibliografía no relacionada.

## Compatibilidad con el TFM actual

- Compatible:
- Requiere verificación:
- No aplicable:
```

## Instrucciones para tareas posteriores

Cuando se use información de ejemplos para redactar o revisar el TFM:

1. Leer primero la plantilla, las guías y la propuesta en `contenido_ui1b_md/`.
2. Usar ejemplos solo para comparar estilo y formalidades.
3. No citar ejemplos como fuente académica.
4. No copiar fragmentos.
5. Si un patrón aparece en ejemplos pero no en guías, marcarlo como `[PENDIENTE_VERIFICAR]`.

## Restricciones

- No copiar contenido.
- No parafrasear contenido temático.
- No importar bibliografía de los ejemplos.
- No tratar ejemplos de otras universidades como baseline.
- No usar estructuras antiguas si contradicen la plantilla actual.
- Evitar el carácter `—`.
- Usar español académico, formal e impersonal.
