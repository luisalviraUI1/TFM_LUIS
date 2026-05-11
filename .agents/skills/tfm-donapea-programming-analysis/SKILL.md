---
name: tfm-donapea-programming-analysis
description: Procesar y analizar programaciones didacticas reales de Donapea para el TFM, extrayendo estructura, lenguaje, patrones de organizacion didactica y formas de concrecion normativa sin copiar contenido. Usar cuando la tarea mencione ejemplos_PROGRAMACION_DONAPEA, programaciones Donapea, programaciones reales de centro, concrecion normativa, relacion con leyes_md, estructura de programacion didactica de FP o comparacion entre BOE/BON y programaciones reales.
---

# TFM Donapea Programming Analysis

## Objetivo

Procesar y consultar programaciones didacticas reales de Donapea con bajo consumo de tokens.

Esta skill trabaja con:

- `TFM/ejemplos_PROGRAMACION_DONAPEA/`
- `TFM/ejemplos_PROGRAMACION_DONAPEA_md/`

La finalidad no es copiar modelos de Donapea, sino observar patrones practicos de programacion didactica en Formacion Profesional.

## Regla principal

No usar estas programaciones como fuente bibliografica, academica o normativa del TFM.

Usarlas solo como contexto operativo para analizar:

- estructura de programaciones reales;
- lenguaje tecnico-docente;
- organizacion curricular;
- concrecion de resultados de aprendizaje, criterios de evaluacion, contenidos, metodologia y evaluacion;
- forma en que una programacion de centro integra normativa;
- elementos comparables posteriormente con `TFM/leyes_md/`.

## Estructura de entrada y salida

Entrada:

```text
TFM/ejemplos_PROGRAMACION_DONAPEA/
```

Salida:

```text
TFM/ejemplos_PROGRAMACION_DONAPEA_md/
```

Mantener la misma arquitectura de subcarpetas cuando existan.

## Procedimiento para procesar un DOCX

1. Identificar archivo original, carpeta de origen y tipo de documento.
2. Extraer estructura y patrones, no transcribir el documento completo.
3. Omitir o anonimizar datos personales.
4. Identificar apartados principales y subapartados.
5. Identificar elementos de programacion didactica: objetivos, competencias, resultados de aprendizaje, contenidos, criterios, metodologia, temporalizacion, atencion a la diversidad, evaluacion, recursos, actividades y anexos.
6. Extraer menciones normativas solo como indicios para contraste posterior.
7. Marcar toda relacion normativa como pendiente de comparacion con `TFM/leyes_md/` si no se ha verificado.
8. Guardar un `.md` equivalente en `TFM/ejemplos_PROGRAMACION_DONAPEA_md/`.
9. No redactar contenido del TFM durante esta fase.

## Formato recomendado

```md
# Programacion didactica procesada: CODIGO_O_NOMBRE_ANONIMIZADO

## Identificacion

- Archivo original:
- Carpeta de origen:
- Tipo de documento:
- Procedencia:
- Uso permitido dentro del TFM:
- Uso no permitido dentro del TFM:

## Advertencia de uso

Este documento se usa unicamente como contexto practico y operativo. No debe citarse como fuente bibliografica del TFM, no debe copiarse y no debe sustituir a la plantilla oficial de la Universidad.

## Estructura observada

- Apartados principales:
- Subapartados:
- Organizacion general:
- Secuencia logica del documento:

## Elementos de programacion didactica observados

- Contextualizacion:
- Objetivos:
- Competencias:
- Resultados de aprendizaje:
- Contenidos:
- Criterios de evaluacion:
- Metodologia:
- Temporalizacion:
- Atencion a la diversidad:
- Evaluacion:
- Recursos:
- Actividades:
- Anexos:

## Conexion normativa observada

- Normativa mencionada:
- Forma en que se integra la normativa:
- Relacion entre normativa y curriculo:
- Relacion entre normativa y programacion:
- Elementos utiles para comparar posteriormente con BOE/BON:

## Rasgos de redaccion y estilo

- Tono:
- Nivel de detalle:
- Tipo de lenguaje:
- Uso de tablas:
- Uso de listados:
- Forma de justificar decisiones:
- Forma de conectar normativa y practica docente:

## Elementos utiles como referencia operativa

- ...

## Elementos que NO deben copiarse

- Contenido especifico.
- Tablas completas.
- Redaccion literal.
- Datos internos del centro.
- Programacion completa.
- Informacion no necesaria para el TFM.
- Cualquier dato personal si apareciera.

## Dudas o pendientes

- [PENDIENTE_VERIFICAR] ...
```

## Uso posterior junto con leyes_md

Cuando se compare Donapea con normativa:

1. Leer primero `TFM/leyes_md/`.
2. Usar Donapea solo para observar concrecion practica.
3. No convertir una practica de centro en requisito del TFM.
4. No afirmar que una norma exige algo solo porque aparezca en una programacion.
5. Marcar dudas de vigencia o compatibilidad normativa como `[PENDIENTE_VERIFICAR_VIGENCIA]` o `[PENDIENTE_VERIFICAR_COMPATIBILIDAD]`.

## Restricciones

- No copiar contenido literal.
- No reproducir tablas completas.
- No incluir datos personales.
- No incluir estas programaciones en referencias bibliograficas.
- No citarlas en la memoria.
- No sustituir la plantilla oficial de la Universidad.
- No sustituir las guias especificas del TFM.
- No confundir programaciones reales con normativa BOE/BON.
- No inventar apartados ni relaciones normativas.
- Evitar el caracter de guion largo.
- Usar guion normal `-`.
