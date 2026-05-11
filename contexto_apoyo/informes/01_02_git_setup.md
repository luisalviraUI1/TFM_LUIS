# Informe 01.02 - Configuracion inicial de Git

Fecha de revision: 2026-05-11

## Estado inicial

Git no estaba inicializado en la raiz `TFM/`. La comprobacion inicial con `git rev-parse --is-inside-work-tree` devolvio que no existia repositorio Git.

Se ha ejecutado `git init` en la raiz del proyecto.

## Remoto configurado

Se ha configurado el remoto:

- Nombre: `origin`
- URL: `https://github.com/luisalviraUI1/TFM_LUIS.git`

Durante la configuracion se detecto un bloqueo de Git por `dubious ownership`, derivado de la diferencia entre el usuario del sandbox y el usuario local. Se resolvio registrando la ruta del proyecto como `safe.directory` mediante:

```powershell
git config --global --add safe.directory C:/Users/luis/Desktop/master_profesorado/segundo_trimestre/TFM
```

## Rama activa

La rama inicial detectada tras `git init` fue `master`.

Antes del push debe renombrarse a:

```powershell
git branch -M main
```

## Contenido añadido a .gitignore

Se ha creado `.gitignore` con exclusiones para:

- temporales de Word: `~$*` y `**/~$*`;
- temporales generales: `*.tmp`, `*.temp`, `tmp/`, `temp/`, `_tmp/`, `_temp/`;
- caches de Python: `__pycache__/`, `*.py[cod]`, `.pytest_cache/`, `.mypy_cache/`, `.ruff_cache/`;
- entornos virtuales: `.venv/`, `venv/`, `env/`;
- logs: `*.log`, `logs/`;
- metadatos de sistema: `.DS_Store`, `Thumbs.db`, `desktop.ini`;
- salidas de prueba o compilacion: `cache/`, `.cache/`, `dist/`, `build/`, `out/`, `coverage/`;
- dependencias: `node_modules/`;
- documentos originales binarios que requieren revision explicita antes de versionarse: `*.pdf`, `*.doc`, `*.docx`, `*.ppt`, `*.pptx`, `*.xls`, `*.xlsx`, `*.zip`, `*.7z`, `*.rar`.

## Propuesta de commit inicial

El commit inicial debe incluir solo archivos de arquitectura, control y Markdown operativo:

- `AGENTS.md`
- `.gitignore`
- `.agents/skills/**/SKILL.md`
- `contenido_ui1b/read_agent.md`
- `ejemplos_PROGRAMACION_DONAPEA/read_agent.md`
- `ejemplos_PROGRAMACION_DONAPEA_md/read_agent.md`
- `ejemplos_TFM/read_agent.md`
- `leyes/read_agent.md`
- `contexto_apoyo/**/*.md`
- `_memoria/plantilla_TFM_md/**/*.md`
- `pendientes_confirmar.md`
- `contexto_apoyo/informes/00_diagnostico_estructura_codex.md`
- `contexto_apoyo/informes/01_02_git_setup.md`

## Archivos excluidos y motivo

Se han dejado fuera del commit inicial:

- `*.pdf`: normativa, materiales universitarios y ejemplos de terceros. Requieren revision previa de derechos, pertinencia y peso.
- `*.docx`: propuesta, plantilla, memoria de trabajo, programaciones reales y documentos universitarios. Requieren revision previa por privacidad, autoria, licencia o sensibilidad.
- `*.pptx`: presentaciones de ejemplos o defensa. Requieren revision previa.
- `~$ideline_prompts.docx`: archivo temporal de Word. No debe versionarse.
- `guideline_prompts.docx`: documento Word ubicado en raiz. Requiere clasificacion previa.
- Markdown procesados de `ejemplos_PROGRAMACION_DONAPEA_md/` distintos de `read_agent.md`: derivan de programaciones reales de centro y conviene confirmar antes de subirlos a GitHub.

## Dudas de privacidad o conveniencia

- `[PENDIENTE_VERIFICAR]` Confirmar si los Markdown derivados de programaciones reales de Donapea pueden versionarse en un repositorio remoto.
- `[PENDIENTE_VERIFICAR]` Confirmar si los PDFs BOE/BON deben incorporarse al repositorio o basta con conservar Markdown procesados y referencias.
- `[PENDIENTE_VERIFICAR]` Confirmar si los documentos universitarios originales pueden versionarse o deben permanecer solo en local.
- `[PENDIENTE_VERIFICAR]` Confirmar si `guideline_prompts.docx` debe clasificarse en `contexto_apoyo/` o mantenerse fuera de Git.

## Estado de commit y push

Este informe se ha preparado antes del commit inicial. El estado final del commit y del push debe verificarse despues de ejecutar:

```powershell
git status
git add -- <rutas-explicitas>
git commit -m "Initial TFM project structure and agent workflow setup"
git branch -M main
git push -u origin main
```

## Recomendaciones antes de continuar con el prompt 2

1. Mantener fuera de Git los documentos originales hasta revisar privacidad, derechos de uso y peso.
2. Procesar primero a Markdown las fuentes universitarias prioritarias antes de redactar.
3. Versionar preferentemente Markdown trazables, instrucciones, informes y scripts propios.
4. Registrar en `pendientes_confirmar.md` las dudas sobre publicacion remota de documentos de terceros o de centro.
