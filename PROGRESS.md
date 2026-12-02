# PROGRESS

## Trabajo actual
- Ninguno.

## Pendiente de Ariel
- Crear el tag `v2.3.0` y la release en GitHub cuando decidas publicar (no existe ningún tag `v2.*`).
- Rama `codex/readme-docs` y su worktree (`C:\Users\Ariel\.codex\worktrees\wcag-readme-docs\wcag-accesibility-skill`): resuelta la decisión «revisarlos primero» (WCAG-STRUCT-1). El worktree parte de `ba66639`, 54 commits detrás de `main`, y `main` ya contiene y amplía sus cambios en `README.md`, `README-es.md` y `CONTRIBUTING.md`; no se aprovechó nada. Descartar la rama y el worktree queda a tu decisión (ninguna orden los tocó).

## Pendientes
- Los de «Para la próxima orden», abajo.

## Para la próxima orden
- Re-medir la activación de la description de `SKILL.md` antes de tocarla: la medición de WCAG-EVALS-1 no es concluyente (ver «Medición de activación»). La detección de `run_eval.py` devuelve False en el primer evento `assistant`, que en este `claude` (2.1.304) trae solo el bloque `thinking`; la llamada a `Skill` llega en el siguiente. Reparar la detección y medir con consultas de varios pasos sobre archivos reales, o en uso real. Si la medición sale mala, la mejora de la description es otra orden.
- `run_eval.py` y `utils.py` de `.claude/skills/skill-creator` no funcionan en Windows: `select.select` sobre tubería (`WinError 10038`) y `read_text()` con cp1252 (`UnicodeDecodeError`); la copia parcheada usada vive en `$LOCALAPPDATA/Temp/wcag-evals-1/scripts` y no está en el repo.
- `references/components.md#accessible-form-validation`: el fragmento pone `role="alert"` en un mensaje de error presente en el marcado al cargar (el APG Alert dice que esas alertas pueden no anunciarse, y `forms.md` explica cuándo usar `alert`); no se tocó en WCAG-CONTENT-1 por alcance.
- Probar con lector de pantalla, Firefox y Safari los dos fragmentos probados solo con teclado en Chromium en WCAG-CONTENT-1 (resumen de errores de `references/forms.md`, ejemplo de chat de `references/ai-and-chat-interfaces.md`) y el `announce()` sin probar de `references/dynamic-content.md`.
- `CONTRIBUTING.md:248` pide «avoid adding arbitrary line limits», en tensión con el objetivo de `SKILL.md` de menos de 500 líneas (WCAG-STRUCT-1 solo tocó las líneas 255-257 por orden).
- Filas de `data/legal-framework.csv` con «not re-verified» (18: California, Nueva York, Canadá, Ontario, Australia, Japón, Israel, Chile, Argentina, Brasil, Colombia, Perú, España, India, Corea del Sur, Irlanda, Alemania y Francia): verificar con fuente oficial. Pendiente también la cita de EN 301 549 v4.1.1 en el Diario Oficial de la UE y el texto de la Directiva 2016/2102.
- `scripts/search.py legal --jurisdiction`: alias en español (Estados Unidos, Reino Unido, Unión Europea, México con tilde, «Espana» sin tilde, Alemania, Francia, Japón, Corea del Sur) devuelven 0 filas porque el CSV está en inglés; ya pasaba en `main`.
- `examples/components/tree-view.html`: el hook de diseño marca «jerarquía tipográfica plana» (excluido de WCAG-MIN-1 por orden; es decisión de diseño, no de accesibilidad).
- Verificar con lector de pantalla, Firefox y Safari los ejemplos corregidos en WCAG-MIN-1 (región viva única del carrusel con `aria-hidden`, anuncio de los cues de AD, foco del contenedor con scroll de `data-grid.html`, nombres de los `treeitem`). Solo se probó con teclado en el navegador integrado.

## Terminados
- 2026-12-02 WCAG-CCT-1 — SkillSpector 100→7 (solo LP3) para el catálogo, sin cambiar contenido WCAG · `tarea/wcag-cct-1` · rondas 1 · auditor Fable 0/1/4, 2 pasadas · pendiente: B2 wait-on sin versión, B3, B4, axe-cli sin ejecutar, LP3 (Ariel)
- 2026-11-16 WCAG-EVALS-1 — 20 evals por significado, eval 4 rehecha; activación no concluyente (control 0/3) · commits 05cd286…c26455d · rondas 1 · auditor Opus 0/2/6, 2 pasadas · pendiente: re-medir activación
- 2026-11-15 WCAG-CONTENT-1 — seis referencias nuevas con criterios por ID, nivel y versión; enlaces desde `SKILL.md` y README · `tarea/wcag-content-1` · rondas 1 · auditor Fable 0/1/8, 2 pasadas · pendiente: `role="alert"` en `components.md`; lector de pantalla, Firefox y Safari
- 2026-11-15 WCAG-STRUCT-1 — `SKILL.md` de 1801 a 244 líneas como mapa por tarea, contenido movido a `references/` · `tarea/wcag-struct-1` · rondas 0 · auditor Fable 0/0/5, 1 pasada · pendiente: tensión con `CONTRIBUTING.md:248`; activación sin medir
- 2026-11-15 WCAG-MISC-1 — `search.py legal --jurisdiction` resuelve alias y coincide por palabra completa; nodo seleccionado de `tree-view.html` con contraste · `tarea/wcag-misc-1` · rondas 1 · auditor Opus 0/1/5, 2 pasadas · pendiente: `forced-colors` sin emular; 18 filas legales sin verificar
- 2026-11-15 WCAG-NORM-1 — WCAG 2.2 AA por defecto (2.1 solo si una ley lo exige), marco legal verificado a 2026-11-15 · `tarea/wcag-norm-1` · rondas 2 · auditor Opus 0/2/6, 2 pasadas · pendiente: 18 filas legales «not re-verified»; cita EN 301 549 v4.1.1 en el DOUE
- 2026-11-14 WCAG-FIX-1 — fragmentos de código corregidos o rotulados «No compilado» · `tarea/wcag-fix-1` · rondas 1 · auditor Opus 1/4/9, 2 pasadas · pendiente: workflow de CI sin ejecutar en GitHub; fragmentos móviles y de frameworks sin compilar
- 2026-11-09 WCAG-MIN-1 — ejemplos conformes con el APG vigente (tree-view, data-grid, carrusel, toast, reproductor) · `tarea/wcag-min-1` · rondas 1 · auditor Opus 0/1/5, 1 pasada · pendiente: lectores de pantalla, Firefox y Safari
- 2026-11-06 WCAG-REL-1 — `.gitignore` ignora `.env.*` con excepción; `CHANGELOG.md` y `pyproject.toml` a 2.3.0 · `tarea/wcag-rel-1` · rondas 0 · auditor no hubo · pendiente: tag `v2.3.0` y release en GitHub (Ariel)
- 2026-12-02 WCAG-PROG-1 — filas de «Terminados» acortadas a 300 caracteres como máximo; WCAG-README-1 pasa a `progress/archivo.md` · `tarea/wcag-prog-1` · rondas 0 · auditor no hubo · pendiente: nada
