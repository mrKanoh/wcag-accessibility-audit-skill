# PROGRESS

## Trabajo actual
- Ninguno.

## Pendiente de Ariel
- Crear el tag `v2.3.0` y la release en GitHub cuando decidas publicar (no existe ningún tag `v2.*`).
- Rama `codex/readme-docs` y su worktree (`C:\Users\Ariel\.codex\worktrees\wcag-readme-docs\wcag-accesibility-skill`): resuelta la decisión «revisarlos primero» (WCAG-STRUCT-1). El worktree parte de `ba66639`, 54 commits detrás de `main`, y `main` ya contiene y amplía sus cambios en `README.md`, `README-es.md` y `CONTRIBUTING.md`; no se aprovechó nada. Descartar la rama y el worktree queda a tu decisión (ninguna orden los tocó).

## Pendientes
- Los de «Para la próxima orden», abajo.

## Para la próxima orden
- Mejorar la description de `SKILL.md` (activación 2/30 en positivos con WCAG-ACT-1; ver «Medición de activación»). Consultas positivas que fallaron 0/3: checkout React, modal Vue, etiqueta gris #8a8f98, auditoría de sitio de 40 páginas, EAA Alemania/Francia, VPAT/ACR, carrusel, axe-core con Playwright en GitHub Actions y formulario con placeholders. El arnés cuenta False si la primera herramienta no es `Skill`: antes de reescribir, comprobar en uso real si `Skill` llega tras `Glob`/`Grep`.
- `run_eval.py` y `utils.py` de `.claude/skills/skill-creator` no funcionan en Windows: parche en `evals/harness/` (`run_eval-windows.patch`, con instrucciones en su README); el original queda intacto.
- Probar con lector de pantalla, Firefox y Safari los dos fragmentos probados solo con teclado en Chromium en WCAG-CONTENT-1 (resumen de errores de `references/forms.md`, ejemplo de chat de `references/ai-and-chat-interfaces.md`) y el `announce()` sin probar de `references/dynamic-content.md`.
- `CONTRIBUTING.md:248` pide «avoid adding arbitrary line limits», en tensión con el objetivo de `SKILL.md` de menos de 500 líneas (WCAG-STRUCT-1 solo tocó las líneas 255-257 por orden).
- Fila de Israel de `data/legal-framework.csv`, sin verificar: gov.il devolvió 403 a lecturas automáticas el 2026-12-02. Requiere lectura manual de las Equal Rights for Persons with Disabilities (Service Accessibility Adjustments) Regulations 5773-2013 y de IS 5568. Otras filas verificadas con partes sin confirmar (ver `notes` del CSV).
- `examples/components/tree-view.html`: el hook de diseño marca «jerarquía tipográfica plana» (excluido de WCAG-MIN-1 por orden; es decisión de diseño, no de accesibilidad).
- Verificar con lector de pantalla, Firefox y Safari los ejemplos corregidos en WCAG-MIN-1 (región viva única del carrusel con `aria-hidden`, anuncio de los cues de AD, foco del contenedor con scroll de `data-grid.html`, nombres de los `treeitem`). Solo se probó con teclado en el navegador integrado.

## Terminados
- 2026-12-03 WCAG-ACT-1 — arnés `run_eval.py` reparado para Windows (parche en `evals/harness/`); control 2/3 y 0/3; activación 2/30 en positivos, 0/30 en negativos · `tarea/wcag-act-1` · rondas 0 · auditor pendiente · pendiente: mejorar la description (otra orden)
- 2026-12-02 WCAG-LEGAL-1 — 17 de 18 filas legales verificadas con fuente oficial y corregidas; sin cita de EN 301 549 v4.1.1 en el DOUE a 2026-12-02 · `tarea/wcag-legal-1` · rondas 1 · auditor Opus 0/1/4, 2 pasadas · pendiente: Israel
- 2026-12-02 WCAG-ALIAS-1 — `legal --jurisdiction` sin tildes y con nombres en español (Estados Unidos, Reino Unido, Unión Europea, Alemania…) · `tarea/wcag-alias-1` · rondas 1 · auditor Opus 0/0/5, 1 pasada · pendiente: nada
- 2026-12-02 WCAG-ALERT-1 — `role="alert"` quitado del error ya presente al cargar en el fragmento de `components.md` (forms.md y APG Alert) · `tarea/wcag-alert-1` · rondas 0 · auditor no hubo · pendiente: nada
- 2026-12-02 WCAG-PROG-1 — filas de «Terminados» acortadas a 300 caracteres como máximo; WCAG-README-1 pasa a `progress/archivo.md` · `tarea/wcag-prog-1` · rondas 0 · auditor no hubo · pendiente: nada
- 2026-12-02 WCAG-CCT-1 — SkillSpector 100→7 (solo LP3) para el catálogo, sin cambiar contenido WCAG · `tarea/wcag-cct-1` · rondas 1 · auditor Fable 0/1/4, 2 pasadas · pendiente: B2 wait-on sin versión, B3, B4, axe-cli sin ejecutar, LP3 (Ariel)
- 2026-11-16 WCAG-EVALS-1 — 20 evals por significado, eval 4 rehecha; activación no concluyente (control 0/3) · commits 05cd286…c26455d · rondas 1 · auditor Opus 0/2/6, 2 pasadas · pendiente: re-medir activación
- 2026-11-15 WCAG-CONTENT-1 — seis referencias nuevas con criterios por ID, nivel y versión; enlaces desde `SKILL.md` y README · `tarea/wcag-content-1` · rondas 1 · auditor Fable 0/1/8, 2 pasadas · pendiente: `role="alert"` en `components.md`; lector de pantalla, Firefox y Safari
- 2026-11-15 WCAG-STRUCT-1 — `SKILL.md` de 1801 a 244 líneas como mapa por tarea, contenido movido a `references/` · `tarea/wcag-struct-1` · rondas 0 · auditor Fable 0/0/5, 1 pasada · pendiente: tensión con `CONTRIBUTING.md:248`; activación sin medir
- 2026-11-15 WCAG-MISC-1 — `search.py legal --jurisdiction` resuelve alias y coincide por palabra completa; nodo seleccionado de `tree-view.html` con contraste · `tarea/wcag-misc-1` · rondas 1 · auditor Opus 0/1/5, 2 pasadas · pendiente: `forced-colors` sin emular; 18 filas legales sin verificar

## Medición de activación (WCAG-ACT-1)
- Fecha 2026-12-03, `claude` 2.1.311, modelo `claude-sonnet-5-5`, 3 ejecuciones por consulta, `--timeout 60` (sin timeouts), `--num-workers 1`. Description de `SKILL.md` sin cambios. Salida cruda en `evals/results/act1-*` (ignorado por Git).
- Arnés: copia parcheada fuera del repo (hilo lector con `queue.Queue` en vez de `select.select`, UTF-8, y sin `return False` en `message_stop`; decide True al ver `Skill` con el nombre exacto de la ejecución, y False ante otra herramienta antes que `Skill`, como el original, o al terminar el turno sin llamada). Parche en `evals/harness/run_eval-windows.patch`.
- Un solo worker porque con varios cada ejecución ve las skills falsas `wcag-accessibility-skill-<id>` de las demás: un primer control con 10 workers dio 1/3 y no se usa.
- Controles (1 worker): positivo («Use the wcag-accessibility skill to check whether #6b7280 on #ffffff passes WCAG 2.2 AA») **2/3** (una ejecución llamó primero a `Bash`); negativo («Write a Python function that reverses a string») **0/3**. Criterio cumplido (≥ 2/3 y 0/3).
- Resultado: 11/20 consultas correctas. **Positivos: 2/30 ejecuciones**; solo la de tab y dropdown pasa (2/3); las otras 9 dieron 0/3 → 9 falsos negativos. **Negativos: 0/30**, 0 falsos positivos (CSS grid, SEO, Lighthouse, i18n Next.js, cookies/RGPD, edificio físico, función Python, Jest, botón de landing, OAuth).
- Positivos 0/3 y primera herramienta vista (registro parcial, solo cuando hubo una): checkout React, auditoría de sitio → `Glob`; EAA, VPAT/ACR → `Grep`; axe en CI → `Grep` (2 de 3 ejecuciones registradas); modal Vue, etiqueta gris, carrusel y formulario no registran herramienta (respuesta sin herramientas).
- Límite: el arnés da False si la primera herramienta no es `Skill`, así que una llamada a `Skill` posterior a `Glob`/`Grep` no cuenta; la medición es de «activa primero», no de «activa alguna vez».
- Conclusión: la description activa muy poco la skill en consultas reales de un solo mensaje (2/30), así que necesita otra orden.
