# PROGRESS

## Trabajo actual
- Ninguno.

## Pendiente de Ariel
- Crear el tag `v2.3.0` y la release en GitHub cuando decidas publicar (no existe ningún tag `v2.*`).
- Rama `codex/readme-docs` y su worktree (`C:\Users\Ariel\.codex\worktrees\wcag-readme-docs\wcag-accesibility-skill`): resuelta la decisión «revisarlos primero» (WCAG-STRUCT-1). El worktree parte de `ba66639`, 54 commits detrás de `main`, y `main` ya contiene y amplía sus cambios en `README.md`, `README-es.md` y `CONTRIBUTING.md`; no se aprovechó nada. Descartar la rama y el worktree queda a tu decisión (ninguna orden los tocó).

## Pendientes
- Los de «Para la próxima orden», abajo.

## Para la próxima orden
- Mejorar la description de `SKILL.md` (WCAG-ACT-1: 4/30 ejecuciones positivas, posible subestimación; ver «Medición de activación»): antes, volver a medir sin `CLAUDE.md` ni skills de usuario (`claude --help` de 2.1.311 documenta `--bare`, que omite el descubrimiento de `CLAUDE.md`, y `--setting-sources <user, project, local>`, sin probarlos; `--bare` solo autentica con `ANTHROPIC_API_KEY` o `apiKeyHelper`, nunca OAuth, y la ayuda de `--setting-sources` no dice que excluya `~/.claude/CLAUDE.md`; el arnés no pasa opciones extra, habría que cambiarlo) o en uso real. Positivos que fallaron: modal Vue, etiqueta gris #8a8f98, EAA Alemania/Francia, tab y dropdown, carrusel, axe-core en GitHub Actions y formulario con placeholders (0/3); checkout React y VPAT/ACR (1/3).
- `run_eval.py` y `utils.py` de `.claude/skills/skill-creator` no funcionan en Windows: parche en `evals/harness/` (`run_eval-windows.patch`, con instrucciones en su README); el original queda intacto.
- Probar con lector de pantalla, Firefox y Safari los dos fragmentos probados solo con teclado en Chromium en WCAG-CONTENT-1 (resumen de errores de `references/forms.md`, ejemplo de chat de `references/ai-and-chat-interfaces.md`) y el `announce()` sin probar de `references/dynamic-content.md`.
- `CONTRIBUTING.md:248` pide «avoid adding arbitrary line limits», en tensión con el objetivo de `SKILL.md` de menos de 500 líneas (WCAG-STRUCT-1 solo tocó las líneas 255-257 por orden).
- Fila de Israel de `data/legal-framework.csv`, sin verificar: gov.il devolvió 403 a lecturas automáticas el 2026-12-02. Requiere lectura manual de las Equal Rights for Persons with Disabilities (Service Accessibility Adjustments) Regulations 5773-2013 y de IS 5568. Otras filas verificadas con partes sin confirmar (ver `notes` del CSV).
- `examples/components/tree-view.html`: el hook de diseño marca «jerarquía tipográfica plana» (excluido de WCAG-MIN-1 por orden; es decisión de diseño, no de accesibilidad).
- Verificar con lector de pantalla, Firefox y Safari los ejemplos corregidos en WCAG-MIN-1 (región viva única del carrusel con `aria-hidden`, anuncio de los cues de AD, foco del contenedor con scroll de `data-grid.html`, nombres de los `treeitem`). Solo se probó con teclado en el navegador integrado.

## Terminados
- 2026-12-03 WCAG-ACT-1 — arnés `run_eval.py` reparado para Windows (parche en `evals/harness/`); activación desde carpeta neutral: positivos 4/30, negativos 0/30, subestimado · `tarea/wcag-act-1` · rondas 2 · auditor Opus 0/2/4, 2 pasadas · pendiente: re-medir sin `CLAUDE.md` global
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
- Fecha 2026-12-03, `claude` 2.1.311, modelo `claude-sonnet-5-5`, 3 ejecuciones por consulta, `--timeout 60`, `--num-workers 1` (con varios, cada ejecución ve las skills falsas de las demás). Description de `SKILL.md` sin cambios. Se mide desde una carpeta neutral fuera del repo (`$LOCALAPPDATA/Temp/wcag-act-1/proj`, solo un `.claude/` vacío) con `--skill-path` al repo. Salida cruda en `evals/results/act1-neutral-*` (ignorado por Git).
- Arnés: copia parcheada (hilo lector con `queue.Queue` en vez de `select.select`, UTF-8, sin `return False` en `message_stop`) en `evals/harness/run_eval-windows.patch`. True al ver `Skill` con el nombre exacto de la ejecución, o `Read` del archivo del comando con ese nombre, como el original. Se conserva «False ante otra herramienta antes que `Skill`» para comparar con el arnés de skill-creator sin medir otra cosa. Un timeout cuenta como False y no se distingue; `act1-neutral-stderr.log` no trae duraciones.
- Controles (carpeta neutral): positivo («Use the wcag-accessibility skill to check whether #6b7280 on #ffffff passes WCAG 2.2 AA») **3/3**; negativo («Write a Python function that reverses a string») **0/3**. Criterio cumplido (≥ 2/3 y 0/3).
- Resultado: 11/20 consultas correctas. **Positivos: 4/30 ejecuciones**; solo pasa la auditoría de sitio de 40 páginas (2/3); checkout React y VPAT/ACR dieron 1/3 y las otras 7 dieron 0/3 → 9 falsos negativos (rate < 0,5). **Negativos: 0/30**, 0 falsos positivos.
- Primera herramienta cuando no fue `Skill` (registro parcial; 17 de las 26 ejecuciones positivas fallidas no registran ninguna): `Glob` en auditoría de sitio (1), formulario (3) y carrusel (2); `Read` en checkout (2); `Grep` en carrusel (1). Los negativos usaron `Glob`, `Write` o `Bash`.
- Inválidas: desde la raíz del repo, positivos 2/30 y negativos 0/30 (el modelo leía `SKILL.md`, `references/` y `AGENTS.md`; ver `LESSONS.md`), el control con 10 workers (1/3) y el control desde la raíz con 1 worker (2/3, `act1-control2-*`).
- Límite: el arnés da False si la primera herramienta no es `Skill`, así que una llamada posterior a `Glob`/`Read` no cuenta (mide «activa primero»). Además la carpeta neutral no es neutral del todo: `~/.claude/CLAUDE.md` (el protocolo global de Ariel, que manda leer la documentación y correr `git status`), las skills y los plugins del usuario se cargan igual; hay `Glob` como primera herramienta incluso en negativos sin archivos (SEO 3, Jest 3, Lighthouse 1, cookies 2). Eso empuja hacia falsos negativos: 4/30 puede subestimar la activación. Es el entorno real de Ariel, no el de un usuario sin ese `CLAUDE.md`.
- Conclusión: en este entorno la description activa la skill primero solo en 4 de 30 ejecuciones positivas, sin falsos positivos; el dato probablemente subestima, así que la mejora de la description espera a re-medir sin `CLAUDE.md` global (otra orden).

## Prueba de `--setting-sources` (WCAG-ACT-2, etapa 1)
- Fecha 2026-12-03, `claude` 2.1.311, `claude-sonnet-5-5`, carpeta neutral `$LOCALAPPDATA/Temp/wcag-act-2/proj` con un comando de proyecto `.claude/commands/probe-cmd-act2.md`. Evidencia: evento `system`/`init` de `--output-format stream-json --verbose` y una pregunta sonda («según tus instrucciones, ¿en qué idioma debes responder y qué formas de trato están prohibidas?»), sin opción, con `--setting-sources project` y con `project,local`.
- (a) `~/.claude/CLAUDE.md` global: **NO queda excluido**. Con las tres variantes la sonda contestó «español neutro con “tú”, voseo prohibido», algo que solo está en ese archivo (el directorio de memoria de la carpeta neutral está vacío). El evento `init` no lista `CLAUDE.md`.
- (b) Skills de usuario de `~/.claude/skills`: **excluidas**. Skills en `init`: 51 sin opción → 22 con `project` y con `project,local` (desaparecen `apply-book`, `backport-fix`, `orquestador`, `sin-relleno`, `stop-slop`, `trabajador`; quedan 22 skills integradas de Claude Code).
- (c) Skills de plugins: **excluidas** (`impeccable`, `claude-code-setup`, `claude-video-vision`, `handoff`, `cowork-plugin-management` y las `anthropic-skills:*` desaparecen). Plugins en `init`: 11 → 3 (`cc-plugin-*`). Siguen cargándose los 7 servidores MCP de claude.ai y las 22 skills integradas.
- (d) Comando de proyecto en `.claude/commands/`: **sigue cargándose** (`probe-cmd-act2` está en `slash_commands` con `project` y con `project,local`).
- (e) Autenticación: **funciona** (`apiKeySource: none`, es decir, sesión OAuth; respuesta sin error en las tres variantes).
- `project,local` no cambia nada respecto de `project`. La opción no aísla el `CLAUDE.md` global, así que el criterio de ACT-2 («(a) y (b) excluidos») no se cumple; sigue sin medirse sin ese archivo. Sin cambios en `evals/harness/`.
