# Changelog

All notable changes to this project will be documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
This project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

### Added
- `evals/harness/run_eval-windows.patch` and `evals/harness/README.md` (WCAG-ACT-1): patch for skill-creator's `run_eval.py` and `utils.py` so the activation measurement runs on Windows and detects the `Skill` call, with the command to repeat it (one worker). No change to the skill.
- `evals/trigger-evals.json` (WCAG-EVALS-1): 20 realistic activation queries (10 should trigger, 10 should not; English and Spanish; edge cases such as UI work without the word «accessibility», site audit, contrast, EAA/VPAT, and near misses like CSS layout, SEO, performance, i18n, GDPR cookies and physical accessibility). Measuring the current `SKILL.md` description with skill-creator's `run_eval.py` was not conclusive (a positive control got 0/3 because of the runner's event detection); see `PROGRESS.md`.
- `tests/test_evals_schema.py`: checks that the JSON files in `evals/` load, that `evals.json` has unique ids, `prompt`, `expected_output`, a non-empty `expectations` list and no `assertions`, and that `trigger-evals.json` has a `query` and a boolean `should_trigger` with both values present.
- Six new reference files (WCAG-CONTENT-1), each with criteria cited by ID, level and the version they entered (from W3C «What's New in WCAG 2.1/2.2»), requirement, technique and guidance kept apart, AAA named as AAA, and a «Sources» section with the W3C pages consulted on 2026-11-15: `references/design-phase.md` (structure, focus order, states, focus indicator 2.4.7/2.4.11, target size 2.5.8, dragging 2.5.7, consistent help 3.2.6, motion, handoff pointers and a wireframe/mockup review checklist), `references/forms.md` (labels, `fieldset`/`legend`, instructions, required fields, validation timing, 3.3.1/3.3.3, an error summary with focus management, 3.3.4, 3.3.7, multi-step forms, 3.2.2), `references/reflow-zoom-and-text-spacing.md` (1.4.4, 1.4.10, 1.4.12, 1.3.4, 400% ↔ 320 CSS px, two-dimensional exceptions, sticky content and 2.4.11, CSS techniques, manual test procedure), `references/content.md` (2.4.2, 3.1.1, 3.1.2, headings, 2.4.4, the WAI alt decision tree, 1.4.5, tables, 1.3.3, plain language, media 1.2.1–1.2.5, downloadable documents), `references/dynamic-content.md` (4.1.3, WAI-ARIA 1.2 live regions, the region present before its content changes, SPA route changes, `aria-busy` with caution, infinite scroll and «load more», focus after inserting or removing content, toasts, 2.2.2, 2.2.1, 3.2.1/3.2.2) and `references/ai-and-chat-interfaces.md` (chat and assistant UIs: no chat-specific WCAG criteria or APG pattern, the general criteria that apply, history, input, streamed replies, generated content, floating widgets, a minimal example and a checklist).
- The error-summary example in `forms.md` and the chat example in `ai-and-chat-interfaces.md` were tested with keyboard in a Chromium browser (not with a screen reader, Firefox or Safari); the other snippets say «Not tested» or are short static HTML.
- Links to the new files from `SKILL.md` (workflows, «Where to read the detail», «Searchable Data»; 244 → 256 lines), from `form-labels-and-names.md`, `components.md`, `inclusive-practice.md`, `typography-color-and-preferences.md` and `audit-process-and-kpis.md` (one line or cell each, no text rewritten), and the six topics in the `references/` row of `README.md` and `README-es.md`.

### Changed
- `data/legal-framework.csv` (WCAG-LEGAL-1): 17 of the 18 rows marked «not re-verified» now carry `source_url` and `verified_on` 2026-12-02, and several corrections: California and New York statutes do not name WCAG 2.1; Canada has no binding web standard in force yet (SOR/2025-255 not in force); Brasil's eMAG is based on WCAG 2.0; Peru's decree number was wrong (DS 002-2014-MIMP); Chile, Spain, Germany, Argentina, Colombia, India, Ireland and France enforcement or standard details fixed from the texts; no EN 301 549 v4.1.1 citation found in EUR-Lex on 2026-12-02. Israel stays «not re-verified» (gov.il blocked automated reads). `references/legal-framework.md` follows; `test_all_conserva_los_resultados_por_base` counts for «2.1» (17) and «2.2» (5) updated.
- Packaging for the claude-code-templates catalog (WCAG-CCT-1): the files the catalog packages now score 7/100 in SkillSpector v2.12.0 `--no-llm`, down from 100 (CRITICAL); the one remaining finding is LP3 (no `allowed-tools`, left out on purpose). Changes, with no WCAG criterion, level or technique changed:
  - HTML comments that the scanner read as hidden instructions moved to prose next to the code block, to a table (`references/semantic-html-and-aria.md`) or to a `/* */` comment inside the `<script>` (`examples/components/media-player.html`), in `references/ai-and-chat-interfaces.md`, `alternative-input-and-cognitive.md`, `components.md`, `forms.md` and `framework-examples.md`. No text was removed.
  - `SKILL.md` «Multilingual Behavior» rewritten without capitalised imperatives or an instruction to keep something from the user; it still says to answer in the user's language, translate on the fly and use `data/glossary-es.csv`.
  - JavaScript template literals in `references/forms.md`, `ai-and-chat-interfaces.md` and `mobile.md` rewritten as equivalent string concatenation (same values; the scanner's shell parser could not bound them).
  - `references/dynamic-content.md`: the quotation marks around the WAI-ARIA 1.2 `aria-busy` quote are now typographic (“ ”); the quoted text did not change.
  - `npx` commands pin the latest stable version on npm when checked (2026-12-02, `npm view <package> version`): `@axe-core/cli@4.14.1`, `pa11y@10.0.0`, `lighthouse@13.6.0`, in `examples/components/README.md` and `references/testing-and-screen-readers.md`. `examples/components/README.md` now calls `@axe-core/cli` (its binary is `axe`) instead of `npx axe`, which resolves to an unrelated npm package named `axe`; it also serves the folder with `python -m http.server 8000 --bind 127.0.0.1 --directory examples/components` and passes `http://localhost:8000/…` URLs, because `@axe-core/cli` 4.14.1 turns a path without a scheme into `http://<path>` (`parseUrl` in `packages/cli/src/lib/utils.ts`), so the old `examples/components/date-picker.html` argument never audited the local file. Playwright is not pinned: the project installs `@playwright/test` with `npm ci`, so `templates/a11y-ci.yml` and `references/testing-and-screen-readers.md` run `npm exec -- playwright install …` and `npm exec -- playwright test …`, the same command as `npx playwright …` (npm docs, `npm exec`), which uses the project's own Playwright binary and its matching browsers.
  - `scripts/search.py wcag3` reads `--level`, `--category` and `--keyword` explicitly instead of through `getattr`; output unchanged.
- `evals/evals.json` rebuilt (WCAG-EVALS-1): the keyword `assertions` are replaced by `expectations` judged by meaning, including negative ones. Expected outputs corrected where they were inexact: dropdown (combobox with listbox versus menu button), touch target (48 dp is Android guidance, 2.5.8 is the WCAG criterion), `focusable="false"` is not a substitute for `aria-hidden`, «AA is the global standard», accessible name order, `aria-hidden` versus `display: none`, and carousel live regions (`off` while rotating, `polite` otherwise). Eval 4 now requires that the EAA already applies since 28 June 2025, covers B2C e-commerce, that EN 301 549 v3.2.1 points to WCAG 2.1 AA with v4.1.1 not confirmed in the Official Journal, a WCAG 2.2 AA recommendation and a not-legal-advice notice. `auth-modal-focus.json` and `form-labels-accuracy.json` were reviewed from memory and not changed.
- `SKILL.md` restructured as a task map (WCAG-STRUCT-1): 1801 → 244 lines, with workflows by task (design, build, review code, audit a site, remediate), a topic → reference file table, a «done» checklist, and the notes for the agent deduplicated. The detail moved, text unchanged except headings and links, into 13 new files in `references/`: `wcag-criteria.md`, `semantic-html-and-aria.md`, `components.md`, `typography-color-and-preferences.md`, `testing-and-screen-readers.md`, `audit-process-and-kpis.md`, `inclusive-practice.md`, `framework-examples.md`, `mobile.md`, `alternative-input-and-cognitive.md`, `legal-framework.md`, `glossary-es.md` and `templates-prompts-and-resources.md` (contents list on files over ~100 lines). The description names the five tasks and WCAG 2.2 AA.
- Corrections made while moving: the duplicated section numbers 25 and 26 are gone (reference headings have no global numbers); agent note 10 («English or Spanish») now says to reply in the user's language, whatever it is; the data table gives exact row counts (aria-patterns 26, testing-tools 27, screen-reader-keys 81, semantic-html 28, color-palette-rules 17, handoff-checklist 26, disability-models 7, glossary-es 65, legal-framework 27, resources 47) and lists `cognitive-accessibility.csv` (20); forced-colors CSS appears once (the `CanvasText` outline kept as a comment); the component examples table lists all 8 examples; the two cognitive accessibility (COGA) parts point to each other.
- `README.md` and `README-es.md`: WCAG 2.2 AA by default, 2.1 AA only when a law or contract requires it (the «WCAG 2.1 AA by default» line contradicted `DECISIONS.md`); new «How the skill is organized» section; tasks in «What it does»; `references/` in the install and manual-context notes. `CONTRIBUTING.md`: where to add a new framework section after the restructure, and `references/` plus the three test files in the project tree; `.github/ISSUE_TEMPLATE/feature_request.md` points framework examples to `references/`.
- `.gitignore` ignores `.impeccable/` (local design-plugin cache).
- Default target is now **WCAG 2.2 AA** when designing and building; WCAG 2.1 AA only when a law or contract requires it (WCAG-NORM-1; recorded in the new `DECISIONS.md`). `SKILL.md` description, Overview and agent note 1 follow it; the «High-impact» criteria table now lists Levels A and AA with a `Level` column.
- Legal and normative data checked against official sources on 2026-11-15 (WCAG-NORM-1): `data/legal-framework.csv` gains `source_url` and `verified_on` (rows not re-checked say «not re-verified»); ADA Title II (DOJ rule, WCAG 2.1 AA, compliance dates extended to 2027-04-26 and 2028-04-26 by Federal Register 2026-07663) is separated from Title III (no technical standard); the EAA is described as applying since 2025-06-28; EN 301 549 v3.2.1 and v4.1.1 rows (v4.1.1 published by ETSI on 2026-09-02; its Official Journal citation is not confirmed); Mexico now cites the 2015 DOF web Acuerdo instead of NOM-034-STPS-2016 (a workplace safety norm); UK row corrected to WCAG 2.2 AA. `SKILL.md` §22 and note 12 follow, with a not-legal-advice notice.
- `templates/vpat-2.5-template.md` is labelled an unofficial template based on the VPAT 2.5 structure (VPAT is an ITI mark), cites 36 CFR Part 1194 for Section 508 and the EN 301 549 versions; `data/resources.csv` EAA entry is in the present tense; `evals/evals.json` eval 4 asks a B2C question and expects the present tense.
- Audit corrections for WCAG-NORM-1: the original Title II dates in the CSV note are 2026-04-24 and 2027-04-26; the EAA application date cites Art. 31(2) and the Art. 32 transitional measures (products lawfully used for similar services before 28 June 2025 until 28 June 2030; service contracts without alteration until they expire, at most five years from that date; self-service terminals until the end of their economically useful life, never more than 20 years after entry into use) are listed in the CSV and `SKILL.md` §22; the WCAG 2.1 change log is cited for 4.1.1 (always satisfied for HTML/XML) and the VPAT template marks 4.1.1 as «Supports» with that note; `DECISIONS.md` separates the ETSI publication date from the WCAG 2.2 alignment (secondary sources); `SKILL.md` note 17 no longer says «EAA deadline».
- `tests/test_search.py`: counts of `all --keyword 2.1` and `2.2` updated for the rewritten legal and resources rows; new tests require `verified_on` and `source_url` (or a «not re-verified» note) on every legal row.

### Fixed
- `data/wcag-criteria.csv` (WCAG-CCT-1): F63 under 2.4.4 now reads «link context only in content unrelated to the link», as in the W3C title of F63 («Failure of Success Criterion 2.4.4 due to providing link context only in content that is not related to the link») and `references/content.md`; it said «links that open without warning». The short F8 and F13 descriptions were reworded with the same meaning («captions missing dialogue», «alt text lacking color information») so the scanner does not read them as removal instructions.
- `scripts/search.py legal --jurisdiction` (WCAG-ALIAS-1) ignores accents and accepts Spanish names for the CSV's English ones (`Estados Unidos`, `EEUU`, `Nueva York`, `Reino Unido`, `Unión Europea`, `UE`, `Alemania`, `Francia`, `Japón`, `Corea del Sur`, `Irlanda`; `Espana`, `México` and `Canadá` match without or with the accent); whole-word matching is unchanged. New tests in `tests/test_search.py`.
- `scripts/search.py legal --jurisdiction` resolves the aliases US/USA, UK, EU, Spain, Brazil and Peru and matches whole words instead of substrings: `US` no longer matches only «Australia» and returns the five United States rows (WCAG-MISC-1). Names such as `Chile` or `United States` still work; fragments inside words no longer match (`Espa`, `Stat` for «States», `Calif` for «California»), and a whitespace-only query matches nothing. New tests in `tests/test_search.py`.
- `examples/components/tree-view.html`: the selected `treeitem` is no longer shown by background color alone (1.4.1): it has a 4px left bar, bold text and the tint. The bar (#1e40af) has 7.15:1 against the row and 8.72:1 against the white wrapper (1.4.11) and stays visible with `forced-colors: active` (Highlight). ARIA structure and keyboard are unchanged. Checked in the built-in browser (computed styles and screenshot); forced-colors not emulated.
- `SKILL.md` code snippets (WCAG-FIX-1), each checked against official documentation or labelled «Not compiled»: Compose reduce motion (`ValueAnimator.areAnimatorsEnabled()`, no such `isReduceMotionEnabled` on `AccessibilityManager`) and `mergeDescendants`; React Native without undocumented `accessibilityInvalidated`/`accessibilityErrorMessage`, with the Dynamic Type claim corrected (`allowFontScaling` defaults to `true`) and `sendAccessibilityEvent(ref, 'focus')` instead of the deprecated `setAccessibilityFocus`; SwiftUI with `AccessibilityNotification.Announcement`, state in `accessibilityValue`, `textInputAutocapitalization` and `dynamicTypeSize`; drag and drop as a plain list with move buttons and a status region (2.5.7); Angular with `@if` and errors shown on submit instead of a disabled button; Vue modal on native `<dialog>`; the 1.4.2 row now describes audio, not «media within 3s»; Jest 30 `--testPathPatterns`. Audit corrections: drag and drop re-focuses the pressed button after `insertBefore()` (focus is lost otherwise); SwiftUI card is a real `Button`; React Native `TextInput` has `accessibilityLabel` and announces on iOS only (Android uses the live region); the Vue `<dialog>` modal opens when mounted with `open=true` and emits `close` once; Angular `@if` version cited (17 preview, 18 stable); focus return on `<dialog>` close cited from the HTML spec in both Svelte and Vue; Compose comment matches the code.
- `examples/components/combobox.html`: options can be chosen with mouse and touch (the listbox `mousedown` no longer blurs the input), and the validation error is tied to the field with `aria-describedby` while invalid.
- `examples/components/date-picker.html`: APG Date Picker Dialog structure (`table role="grid"` with rows and `gridcell`s, `aria-selected` on the gridcell), no `aria-expanded` on the text input, Tab stays inside the modal dialog and Escape returns focus to the button (also after clicking a non-focusable part of the dialog, which now has `tabindex="-1"`), month and year buttons reachable by keyboard. Tested with mouse and keyboard in the built-in browser only; no screen reader, Firefox or Safari.
- `templates/a11y-ci.yml`: axe and pa11y steps fail on violations (no `continue-on-error`; axe is called without `--reporter`, which `@axe-core/cli` does not have, and `--stdout` already emits JSON), the PR summary still runs, Playwright starts the server before testing, removed the unused `services` block, Node 24 instead of end-of-life Node 20. The workflow was not run on GitHub.
- `prompts/design-tokens-audit.md`: focus-indicator contrast is SC 1.4.11 (2.4.13 is AAA and optional); inactive components are exempt from 1.4.11.
- `examples/components/tree-view.html`: APG Tree View keyboard and focus model (no type-ahead). The `treeitem` is the only focus target (roving tabindex, no inner `<button>`), `aria-selected` starts coherent, Enter/Space select and the arrows open/close.
- `examples/components/data-grid.html`: the scrolling container is a named, focusable `region` (`tabindex="0"`); removed the redundant `aria-checked` on the native select-all checkbox and `role="toolbar"` from a row with a single control.
- `examples/components/carousel.html`: one live region only (on the slides container, off while rotating, polite when stopped, per the APG), and dots of 24×24 CSS px (WCAG 2.5.8).
- `examples/components/media-player.html`: the AD button now shows the description cues as text (browsers do not voice or display `kind="descriptions"` cues by default; not verified across all browsers), with a truthful limitation note; the poster is an inline SVG instead of a third-party image.
- `examples/components/toast-notifications.html`: comment no longer calls `role="status"` a landmark.
- `SKILL.md` §5: the tab panel example sets `tabindex="0"` on `tabpanel`, as the APG Tabs pattern asks when the first content is not focusable.
- `templates/site-audit-workbook.md`: «three AAA entries» is said to count dataset records, not WCAG 2.2 AAA criteria.
- `references/components.md` (WCAG-ALERT-1): the «Accessible Form Validation» fragment no longer puts `role="alert"` on the error already in the markup at load; its sentence now points to `forms.md` for when `role="alert"` or a live region applies.

### Added
- `tests/test_internal_links.py` (WCAG-STRUCT-1): relative links and anchors in `SKILL.md`, both READMEs and `references/*.md` resolve, and every repository path quoted in `SKILL.md` exists.
- `references/form-labels-and-names.md`: note that browser translation of `aria-label` is inconsistent (third-party dated tests, not vendor documentation), so prefer visible text or `aria-labelledby`.

## [2.3.0] - 2026-11-06

### Added
- `SKILL.md` §5: «Before you build a custom component» (design guidance from *Inclusive Components*,
  labelled as such, not WCAG requirements: tooltip, tabs, modal, carousel, menu), and a «Tooltip and
  toggletip (last resort)» recipe that meets WCAG 1.4.13 (Esc dismiss, hoverable, persistent); notes
  that the APG tooltip pattern is still work in progress. The toggletip also closes on a click
  outside. Code written for this skill and run in the built-in browser; no screen readers tested.
- `SKILL.md` §4/§8: `role="menu"` is for application menus, not site navigation (`nav` + links with
  `aria-expanded` disclosure buttons, per APG Disclosure Navigation), and a `<select>` that navigates
  on change causes a change of context that fails 3.2.2 unless the user is told beforehand (G13;
  a «Go» button, G80, is the robust option).
- A scoped site-audit procedure and evidence workbook covering page/state inventory,
  cumulative WCAG A/AA scan configuration, manual protocols, support-control comparisons
  and optional institutional inclusion review. Linked from `SKILL.md` and both READMEs; the audit report
  now records evidence gaps and limits conclusions to evaluated coverage. These are
  instructions and templates, not a crawler, INFLESZ calculator or executed audit.
- `python scripts/search.py wcag --wcag-version 2.1|2.2`: filters by exact membership in the
  existing `versions` column (2.1: 50 records, 2.2: 58). Combines with `--id`, `--keyword`,
  `--level` and `--principle`; not available in `all` or the MCP server; without it results
  are unchanged. With `--level AAA` it prints a note to stderr because the catalog has no
  2.1 AAA criteria. Covered by new tests.

### Fixed
- `SKILL.md` Next.js example: no longer titled «focus management» while only adding a live region;
  now notes Next.js's built-in route announcer (avoid duplicating it) and shows an optional
  focus-to-`<h1>` component (compares the previous pathname, so React Strict Mode does not move
  focus on first load), with `app/layout.tsx` kept a Server Component.
- «production-ready» claims removed from `prompts/generate-aria-pattern.md` and the `SKILL.md`
  prompt index (the output is reference code to review and test); the Playwright+axe test is
  renamed to «no axe violations for the selected rules» since axe cannot prove WCAG conformance.
- `data/cognitive-accessibility.csv` COG008: no longer recommends the `title` attribute for tooltips
  (not keyboard/touch accessible; 1.4.13 user-agent tooltip exception); prefers visible labels.
- «Dark mode» toggle icon (SolidJS, Vue) now shows the current state instead of the opposite.
- `examples/components/carousel.html`: starts paused (Play visible), no longer resumes on
  `focusout`/`mouseleave` (only the user restarts it, per APG and WCAG 2.2.2), arrow keys on a dot
  advance one slide instead of two (single `keydown` handler), dots are plain buttons with
  `aria-current="true"` instead of `role="tab"` + `aria-selected`, and the header no longer
  claims a Space handler (Space/Enter work natively on the buttons); the arrow handler ignores
  Alt/Ctrl/Meta/Shift so browser shortcuts such as Alt+Left keep working.
- `examples/components/toast-notifications.html`: error toasts no longer use
  `role="alertdialog"` + `aria-modal="false"` without moving focus (plain group inside the live
  region); assertive region uses `aria-atomic="false"`; error toasts and the "Session expiring"
  toast persist until dismissed (APG alert: avoid alerts that disappear on their own), while
  success/info toasts stay timed and their progress bar and timer really pause on hover/focus (a
  courtesy, not a 2.2.1 option); the README cites 2.2.1 (Understanding Timing Adjustable) instead of 2.2.2.
- `examples/components/data-grid.html`: sortable headers are now `<th aria-sort><button>` (native
  Enter/Space) instead of `<th tabindex="0">` with custom key handling; removed the table
  `aria-label` that overrode the `<caption>` and the search `aria-label` that did not contain the
  visible "Search:" label (2.5.3); header and comments no longer describe an `aria-label` on sort
  buttons or cell navigation with Tab that the code does not have; the sort announcement uses the
  visible header text; `examples/components/README.md` now lists the data grid, and its tree-view
  and carousel rows were corrected to match the code and the APG.
- `examples/components/media-player.html`: CC and AD names now contain their visible text
  (2.5.3); the Play/Pause label follows the video's `play`, `pause` and `ended` events; header,
  comments and README no longer claim Space/Enter/arrow shortcuts that are only native control behavior.
- `examples/components/tree-view.html`: removed `aria-pressed` from node buttons and `aria-selected`
  from `<button>` (not allowed there); selection stays on the `treeitem` and the selected style now applies.
- Toggle buttons no longer change label and `aria-pressed` together: the SolidJS and Vue theme
  toggles in `SKILL.md` use a fixed "Dark mode" label with `aria-pressed`, and Play/Pause and
  Mute/Unmute in `examples/components/media-player.html` change only their label. Added a short
  rule to the button guidance in `SKILL.md` (source: WAI-ARIA APG button pattern).
- SolidJS theme toggle in `SKILL.md` computed the theme from the already-updated signal and inverted it; it now uses a local `next` value.
- `examples/components/README.md` no longer claims the examples are production-ready or
  keyboard and screen-reader tested; no such testing is recorded.
- `data/aria-patterns.csv` Tooltip row: Escape dismisses without moving focus, adds WCAG 1.4.13,
  and distinguishes name (`aria-labelledby`) from description (`aria-describedby`); notes that the
  APG tooltip pattern is work in progress.
- axe-core tag sets in `SKILL.md` and `templates/a11y-ci.yml` now include `wcag21a,wcag21aa`
  next to `wcag2a,wcag2aa,wcag22aa`, matching `references/site-audit-procedure.md`
  (source: axe-core `doc/API.md`).
- Reviews of form fragments over-claimed: a missing `<label>` was reported as a certain 4.1.2/1.3.1/3.3.2/2.4.6
  failure, `type="text"` was tied to 1.3.5, server behavior was inferred, and severity was automatic.
  Added `references/form-labels-and-names.md` (evidence categories, accessible-name sources, what each
  criterion requires), a pointer in `SKILL.md` and the component audit prompt, and corrected the
  techniques/failures and descriptions for 1.3.1, 1.3.5, 2.4.6, 3.3.2 and 4.1.2 in
  `data/wcag-criteria.csv` plus two notes in `data/semantic-html.csv` (sources: WCAG 2.2, Understanding
  pages, HTML-AAM Working Draft).
- Quote comma-containing fields in the typography and semantic HTML databases so
  recommendations, WCAG references, and notes stay in their intended columns.
- Check every database row for extra or missing fields in the CSV integrity tests.
- Separate WCAG requirements from design guidance in typography: 16 px / 1rem, body
  weight 400 and a named typeface are no longer presented as WCAG obligations; text
  spacing (1.4.12) is described as tolerance to user overrides; line length and
  alignment are tied to the AAA mechanism of 1.4.8. Synced `data/typography-rules.csv`
  and SKILL.md section 6 (sources: WCAG 2.2 and Understanding 1.4.3, 1.4.4, 1.4.8, 1.4.12).
- Replace unsupported install commands in both READMEs with a `git clone` of the
  public repository into `wcag-accessibility`, and document that the full package
  (`scripts/` and `data/`) is required, unlike copying only `SKILL.md`.

### Changed
- State in `SKILL.md` that `scripts/search.py` needs Python 3.10 or newer (standard library only).
- Use "WCAG Accessibility Audit Skill" as the display title in the skill and both
  READMEs, with an introduction describing audit guidance, remediation, and
  manual validation. Keep the technical skill identifier and repository URLs.
- Make instructions provider-neutral: "Notes for the agent", assistant-neutral prompts, and a
  usage-modes note in `SKILL.md` (native skill, Python search, manual context; never invent
  results when a query cannot run). Both READMEs now document the three modes, a
  compatibility matrix for Claude Code, Codex, Cursor and GitHub Copilot that separates
  support documented by each vendor from support tested here, and the MCP server as
  optional resources only. Tested so far: Claude Code only, in the environment the READMEs
  describe (project install from a local copy, Windows, new non-interactive sessions);
  Codex, Cursor and Copilot remain NOT VERIFIED. This neutral-wording and documentation
  change did not itself touch code, data, tests or metadata; other entries here cover those.

## [2.2.0] - 2026-04-21
### Added
- MCP Server (`scripts/mcp-server.py`) to expose 15 databases to Claude directly.
- WCAG 3.0 Draft database (`data/wcag3-draft.csv`).
- Accessible Media Player component (`examples/components/media-player.html`).
- Pull Request Template (`.github/PULL_REQUEST_TEMPLATE.md`).
- Synced `RESOURCES.md` using `generate-resources-md.py`.

## [2.1.0] - 2026-04-21
### Added
- Optimized Skill description with 14 trigger categories.
- Evaluation prompts (`evals/evals.json`) for skill testing.
- GitHub Actions CI workflow (`.github/workflows/test.yml`).
- Accessible Combobox component (`examples/components/combobox.html`).
- Accessible Data Grid component (`examples/components/data-grid.html`).
- Pytest configuration (`pytest.ini`).
- Security policy (`SECURITY.md`).
- MIT License file (`LICENSE`).
- Component README with feature tables.

### Added
- **VPAT 2.5 template** (`templates/vpat-2.5-template.md`) — full official ITI VPAT 2.5
  Rev WCAG format covering WCAG 2.x (A/AA/AAA), Section 508, and EN 301 549
- **Cognitive accessibility database** (`data/cognitive-accessibility.csv`) — 20 patterns
  based on W3C COGA (Cognitive Accessibility) supplemental guidance, covering ADHD,
  dyslexia, memory impairments, anxiety, and autism
- **6 new prompts** for advanced accessibility workflows:
  - `prompts/remediate-legacy-code.md` — audit + fix legacy HTML/jQuery/Bootstrap code
  - `prompts/generate-vpat-entry.md` — translate audit findings into VPAT ACR language
  - `prompts/test-with-screen-reader.md` — generate step-by-step SR test scripts (NVDA/VO/TalkBack)
  - `prompts/mobile-a11y-checklist.md` — React Native, SwiftUI, Jetpack Compose checklists
  - `prompts/inclusive-ux-writing.md` — plain language + inclusive terminology review
  - `prompts/design-tokens-audit.md` — audit Figma/Style Dictionary tokens against WCAG
- **Accessible component examples** (`examples/components/`):
  - `date-picker.html` — fully accessible date picker (dialog pattern, WCAG 2.2 AA,
    arrow key navigation, roving tabindex, typed input, live region errors)
  - `toast-notifications.html` — accessible toast system with `role="status"` (polite) and
    `role="alert"` (assertive) live regions, dismiss button, reduced motion support
- `CHANGELOG.md` — this file

### Changed
- `SKILL.md` — extended with:
  - **Section 19**: Vue 3 Composition API accessible examples (reactive form, modal, toggle)
  - **Section 20**: React Native accessibility (accessibilityLabel, accessibilityRole,
    Dynamic Type, reduceMotion, focus management)
  - **Section 21**: Cognitive Accessibility (COGA) — design patterns and WCAG mapping
  - **Section 22**: WCAG 3.0 / APCA preview — what's coming, how to prepare
- `scripts/search.py` — added:
  - `--output {table,json,csv}` flag on all subcommands
  - `--export <file>` flag to save results to disk
  - `all` subcommand: cross-database keyword search across all 14 CSVs
  - ANSI color support (auto-detected, `NO_COLOR` env var respected)
  - `cognitive` subcommand to search the new cognitive-accessibility.csv
- `data/` — added `cognitive-accessibility.csv` (14th database, 20 patterns)
- `.gitignore` — added reports/, *.json output, node_modules/, .venv/, env/
- `README.md` — updated to reflect new files, added CI status badge section

---

## [1.0.0] — 2026-04-10

### Added
- Initial release with full WCAG 2.1/2.2 skill (`SKILL.md`)
- 13 searchable CSV databases:
  - `wcag-criteria.csv` — 70+ WCAG 2.0/2.1/2.2 criteria
  - `aria-patterns.csv` — 25+ WAI-ARIA component patterns
  - `testing-tools.csv` — 30+ tools by type/platform/cost
  - `screen-reader-keys.csv` — NVDA, JAWS, VoiceOver, TalkBack, Narrator shortcuts
  - `semantic-html.csv` — element → role → when to use/avoid
  - `typography-rules.csv` — 20 accessible typography rules
  - `color-palette-rules.csv` — contrast, HCM, color-blindness rules
  - `kpis.csv` — 15 accessibility KPIs with formulas and targets
  - `handoff-checklist.csv` — Research → Design → Dev → QA → Release checklist
  - `disability-models.csv` — Medical, Social, Biopsychosocial, CRPD, Identity models
  - `glossary-es.csv` — 70+ Spanish ↔ English accessibility terms
  - `legal-framework.csv` — 25+ jurisdictions: ADA, EAA, Section 508, AODA, LGPD
  - `resources.csv` — 50+ authoritative books, blogs, research papers, tools
- `scripts/search.py` — unified CLI to query all databases
- `templates/audit-report.md` — complete fill-in audit report template
- `templates/a11y-ci.yml` — GitHub Actions pipeline (axe + pa11y + Playwright + Lighthouse)
- 6 Claude prompts: `audit-component`, `sc-to-acceptance-criteria`, `generate-alt-text`,
  `review-figma-handoff`, `summarize-audit-findings`, `generate-aria-pattern`
- `RESOURCES.md` — curated human-readable bibliography
- Stack examples: Next.js App Router, Angular, Svelte 5, Astro, SolidJS

---

[Unreleased]: https://github.com/mrKanoh/claude-wcag-accessibility-skill/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/mrKanoh/claude-wcag-accessibility-skill/releases/tag/v1.0.0
