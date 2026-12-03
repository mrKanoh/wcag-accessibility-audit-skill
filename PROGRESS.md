# PROGRESS

## Trabajo actual: WCAG-LEGAL-1 verificar filas legales  (rama tarea/wcag-legal-1)
- Etapas: [x] 1 filas de Américas (commit f49a3a0) · [ ] 2 resto, EN 301 549 y referencia · [ ] 3 cierre
- Ciclo: etapas aprobadas 1, auditoría pendiente, rondas 0
- Línea base de pruebas: 166 pasan, 0 fallan (`python -m pytest tests/ -v`, main = 504a718)
- Pendiente / bloqueos: Israel sin verificar (gov.il bloquea lecturas automáticas); alcance ampliado por el orquestador a `tests/test_search.py` solo en `test_all_conserva_los_resultados_por_base` (anotar en la descripción del PR)
### Orden completa
```
Proyecto: wcag-accesibility-skill — D:\Proyectos\wcag-accesibility-skill
Id: WCAG-LEGAL-1
Tamaño: normal — data/legal-framework.csv, references/legal-framework.md (solo donde contradiga lo verificado), CHANGELOG.md (más PROGRESS.md y progress/archivo.md)
Etiqueta antes-de-*: no
Tipo de solicitud: implementación
Autorizado: buscar y leer fuentes oficiales en la web, editar esos archivos, verificar, commits locales por etapa en tarea/wcag-legal-1; al cerrar, push de tarea/wcag-legal-1 y PR en borrador (`gh pr create --draft --body-file <archivo>`).
No autorizado: tocar otros archivos (incluidos los otros CSV y las demás referencias), fusionar, `gh pr ready`, borrar ramas.

Objetivo
Que cada una de las 18 filas de data/legal-framework.csv marcadas «not re-verified» quede verificada contra una fuente oficial (texto legal, boletín o diario oficial, regulador o sitio de gobierno), con `source_url` (https) y `verified_on` = fecha de la verificación (AAAA-MM-DD), o que, si no se puede verificar, lo diga con precisión en `notes` y conserve «not re-verified».

Contexto
- Filas pendientes (columna jurisdiction): United States (California), United States (New York), Canada (Federal), Canada (Ontario), Australia, Japan, Israel, Chile, Argentina, Brasil, Colombia, Perú, España, India, South Korea, Ireland, Germany, France.
- Columnas: jurisdiction,law,standard_referenced,scope,enforcement,effective,notes,source_url,verified_on. Las filas ya verificadas en WCAG-NORM-1 (United States Federal, European Union, United Kingdom, Mexico) muestran el estilo esperado de `notes` y `source_url`; imítalo.
- `tests/test_search.py:76-99` exige: `verified_on` con formato AAAA-MM-DD y `source_url` https, o `verified_on` vacío con «not re-verified» en notes.
- También pendiente: la fila «European Union (EN 301 549) v4.1.1» y la de la Directiva 2016/2102 dicen que no consta si v4.1.1 está citada en el Diario Oficial de la UE. Compruébalo en EUR-Lex/OJ y actualiza esas notas con lo que encuentres (o con la fecha en que no constaba).
- references/legal-framework.md resume el marco legal; si contradice algo que verifiques, corrígelo ahí con el mínimo cambio.
- LESSONS.md: lee las lecciones antes de empezar; la de «comando cambiado sin comprobar que funcione» aplica a datos: no afirmes nada que la fuente no diga.

Alcance
- Incluye:
  R1. Por cada fila pendiente: confirmar o corregir law, standard_referenced (versión de WCAG o norma nacional), scope, enforcement y effective según la fuente; `source_url` a la fuente oficial principal; `verified_on`; `notes` sin «not re-verified» cuando quede verificada, y con la precisión que haga falta (p. ej. qué no se pudo confirmar). No inventes: si la fuente oficial no está disponible o no lo dice, déjalo escrito.
  R2. Notas de EN 301 549 v4.1.1 y Directiva 2016/2102 (cita en el Diario Oficial).
  R3. references/legal-framework.md solo donde contradiga lo verificado.
  R4. CHANGELOG.md bajo `[Unreleased]` («Fixed» o «Changed»), una o dos líneas.
  R5. PROGRESS.md: «Trabajo actual» durante la tarea según `D:\Proyectos\Creador\skills\trabajador\formato-progress.md`; al cerrar, quitar la viñeta de «Filas de `data/legal-framework.csv` con «not re-verified»» de «## Para la próxima orden» (o dejar en ella solo las filas que sigan sin verificar), fila de WCAG-LEGAL-1 primera en «## Terminados» (≤ 300 caracteres, auditor «pendiente» hasta que el orquestador dé el valor) y la más antigua a progress/archivo.md como primera viñeta tras su título #, para mantener 10 filas.
- No incluye: añadir jurisdicciones nuevas, traducir el CSV, cambiar search.py.

Antes de empezar (preflight)
1. Lee AGENTS.md, LESSONS.md y `formato-progress.md`.
2. `git status --short --branch` (debe estar limpio en main), `git pull --ff-only` y luego crea `tarea/wcag-legal-1`.
3. Línea base: `python -m pytest tests/ -v` y anota los nombres que pasan.
4. Resume objetivo, estado, restricciones y siguiente paso.

Etapas (cada una: verificación, commit, informe y esperar aprobación del orquestador)
1. Américas: California, New York, Canada (Federal), Canada (Ontario), Chile, Argentina, Brasil, Colombia, Perú. Commit `data: verify Americas legal rows (etapa 1)`.
2. Resto: Australia, Japan, Israel, España, India, South Korea, Ireland, Germany, France, más R2 y R3. Commit `data: verify remaining legal rows (etapa 2)`.
3. Cierre: R4, R5, push y PR en borrador cuyo cuerpo empiece con la línea exacta «**Fusionar publica en producción: sí**», diga qué incluye, qué filas quedaron sin verificar y por qué, y cómo se verificó. Commit `docs: close WCAG-LEGAL-1 (etapa 3)`. Informa el enlace del PR y DETENTE.
En el informe de cada etapa, da por fila: qué cambió (antes → después), la URL usada y cualquier duda.

Restricciones
- Rutas explícitas en `git add`; nada de `git add -A` ni `git add .`. Fusionar: nunca.
- El CSV debe seguir siendo válido (comillas en campos con comas).

Verificación (rápidas, en cada etapa)
`python -m pytest tests/ -v` comparado por nombre con la línea base; `python scripts/search.py wcag --level AA --output json`; `python scripts/search.py all --keyword contrast --output json`; `python scripts/search.py legal --output json` (todas las filas cargan); `git diff --check`. Lenta: la CI del PR.

Cierre
Informa: resultado, archivos modificados, verificaciones con su resultado real, problemas y siguiente paso.
```

## Pendiente de Ariel
- Crear el tag `v2.3.0` y la release en GitHub cuando decidas publicar (no existe ningún tag `v2.*`).
- Rama `codex/readme-docs` y su worktree (`C:\Users\Ariel\.codex\worktrees\wcag-readme-docs\wcag-accesibility-skill`): resuelta la decisión «revisarlos primero» (WCAG-STRUCT-1). El worktree parte de `ba66639`, 54 commits detrás de `main`, y `main` ya contiene y amplía sus cambios en `README.md`, `README-es.md` y `CONTRIBUTING.md`; no se aprovechó nada. Descartar la rama y el worktree queda a tu decisión (ninguna orden los tocó).

## Pendientes
- Los de «Para la próxima orden», abajo.

## Para la próxima orden
- Re-medir la activación de la description de `SKILL.md` antes de tocarla: la medición de WCAG-EVALS-1 no es concluyente (ver «Medición de activación»). La detección de `run_eval.py` devuelve False en el primer evento `assistant`, que en este `claude` (2.1.304) trae solo el bloque `thinking`; la llamada a `Skill` llega en el siguiente. Reparar la detección y medir con consultas de varios pasos sobre archivos reales, o en uso real. Si la medición sale mala, la mejora de la description es otra orden.
- `run_eval.py` y `utils.py` de `.claude/skills/skill-creator` no funcionan en Windows: `select.select` sobre tubería (`WinError 10038`) y `read_text()` con cp1252 (`UnicodeDecodeError`); la copia parcheada usada vive en `$LOCALAPPDATA/Temp/wcag-evals-1/scripts` y no está en el repo.
- Probar con lector de pantalla, Firefox y Safari los dos fragmentos probados solo con teclado en Chromium en WCAG-CONTENT-1 (resumen de errores de `references/forms.md`, ejemplo de chat de `references/ai-and-chat-interfaces.md`) y el `announce()` sin probar de `references/dynamic-content.md`.
- `CONTRIBUTING.md:248` pide «avoid adding arbitrary line limits», en tensión con el objetivo de `SKILL.md` de menos de 500 líneas (WCAG-STRUCT-1 solo tocó las líneas 255-257 por orden).
- Filas de `data/legal-framework.csv` con «not re-verified» (18: California, Nueva York, Canadá, Ontario, Australia, Japón, Israel, Chile, Argentina, Brasil, Colombia, Perú, España, India, Corea del Sur, Irlanda, Alemania y Francia): verificar con fuente oficial. Pendiente también la cita de EN 301 549 v4.1.1 en el Diario Oficial de la UE y el texto de la Directiva 2016/2102.
- `examples/components/tree-view.html`: el hook de diseño marca «jerarquía tipográfica plana» (excluido de WCAG-MIN-1 por orden; es decisión de diseño, no de accesibilidad).
- Verificar con lector de pantalla, Firefox y Safari los ejemplos corregidos en WCAG-MIN-1 (región viva única del carrusel con `aria-hidden`, anuncio de los cues de AD, foco del contenedor con scroll de `data-grid.html`, nombres de los `treeitem`). Solo se probó con teclado en el navegador integrado.

## Terminados
- 2026-12-02 WCAG-ALIAS-1 — `legal --jurisdiction` sin tildes y con nombres en español (Estados Unidos, Reino Unido, Unión Europea, Alemania…) · `tarea/wcag-alias-1` · rondas 1 · auditor Opus 0/0/5, 1 pasada · pendiente: nada
- 2026-12-02 WCAG-ALERT-1 — `role="alert"` quitado del error ya presente al cargar en el fragmento de `components.md` (forms.md y APG Alert) · `tarea/wcag-alert-1` · rondas 0 · auditor no hubo · pendiente: nada
- 2026-12-02 WCAG-PROG-1 — filas de «Terminados» acortadas a 300 caracteres como máximo; WCAG-README-1 pasa a `progress/archivo.md` · `tarea/wcag-prog-1` · rondas 0 · auditor no hubo · pendiente: nada
- 2026-12-02 WCAG-CCT-1 — SkillSpector 100→7 (solo LP3) para el catálogo, sin cambiar contenido WCAG · `tarea/wcag-cct-1` · rondas 1 · auditor Fable 0/1/4, 2 pasadas · pendiente: B2 wait-on sin versión, B3, B4, axe-cli sin ejecutar, LP3 (Ariel)
- 2026-11-16 WCAG-EVALS-1 — 20 evals por significado, eval 4 rehecha; activación no concluyente (control 0/3) · commits 05cd286…c26455d · rondas 1 · auditor Opus 0/2/6, 2 pasadas · pendiente: re-medir activación
- 2026-11-15 WCAG-CONTENT-1 — seis referencias nuevas con criterios por ID, nivel y versión; enlaces desde `SKILL.md` y README · `tarea/wcag-content-1` · rondas 1 · auditor Fable 0/1/8, 2 pasadas · pendiente: `role="alert"` en `components.md`; lector de pantalla, Firefox y Safari
- 2026-11-15 WCAG-STRUCT-1 — `SKILL.md` de 1801 a 244 líneas como mapa por tarea, contenido movido a `references/` · `tarea/wcag-struct-1` · rondas 0 · auditor Fable 0/0/5, 1 pasada · pendiente: tensión con `CONTRIBUTING.md:248`; activación sin medir
- 2026-11-15 WCAG-MISC-1 — `search.py legal --jurisdiction` resuelve alias y coincide por palabra completa; nodo seleccionado de `tree-view.html` con contraste · `tarea/wcag-misc-1` · rondas 1 · auditor Opus 0/1/5, 2 pasadas · pendiente: `forced-colors` sin emular; 18 filas legales sin verificar
- 2026-11-15 WCAG-NORM-1 — WCAG 2.2 AA por defecto (2.1 solo si una ley lo exige), marco legal verificado a 2026-11-15 · `tarea/wcag-norm-1` · rondas 2 · auditor Opus 0/2/6, 2 pasadas · pendiente: 18 filas legales «not re-verified»; cita EN 301 549 v4.1.1 en el DOUE
- 2026-11-14 WCAG-FIX-1 — fragmentos de código corregidos o rotulados «No compilado» · `tarea/wcag-fix-1` · rondas 1 · auditor Opus 1/4/9, 2 pasadas · pendiente: workflow de CI sin ejecutar en GitHub; fragmentos móviles y de frameworks sin compilar
