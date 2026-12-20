# DECISIONS

Design and scope decisions already taken, with date and reason. Errors and how to prevent them go in `LESSONS.md`, not here.

## 2026-11-06 — Merging to `main` publishes to production

- **Decision:** merging a pull request into `main` counts as publishing. `AGENTS.md` carries the line `- Fusionar publica en producción: sí`, and only Ariel merges.
- **Reason:** `main` is what users clone (the README tells them to clone `main`). There is no separate release channel besides the manual ZIP in `dist/agensi/`.

## 2026-11-14 — WCAG 2.2 AA is the default; WCAG 2.1 AA only when a law or contract requires it

- **Decision:** when designing and building, the skill targets **WCAG 2.2 AA**. It recommends **WCAG 2.1 AA** only when the jurisdiction or the contract names it (for example the US DOJ Title II rule, or EN 301 549 v3.2.1 while it is the version cited in the Official Journal of the EU). W3C states that content that conforms to WCAG 2.2 also conforms to WCAG 2.0 and 2.1 (WCAG 2.2 Abstract, https://www.w3.org/TR/WCAG22/), so meeting 2.2 AA also meets 2.1 AA. The one criterion not carried over is 4.1.1 Parsing, which WCAG 2.2 removed ("Obsolete and removed"). The WCAG 2.1 change log (https://www.w3.org/TR/WCAG21/) says 4.1.1 "should be considered as always satisfied for any content using HTML or XML".
- **Reason:** WCAG 2.2 is the W3C Recommendation in force (published 5 October 2023, source: https://www.w3.org/WAI/standards-guidelines/wcag/new-in-22/), and ETSI published EN 301 549 v4.1.1 on 2026-09-02 (publication date confirmed in the ETSI delivery folder for EN 301 549, etsi.org). That it moves the web requirements from WCAG 2.1 to WCAG 2.2 (Levels A and AA) comes from secondary sources (Deque, Davis Wright Tremaine), as in `data/legal-framework.csv`. That version does not give a presumption of conformity under the EAA until it is cited in the Official Journal of the EU; as of 2026-11-15 this citation was not confirmed (see `data/legal-framework.csv`).

## 2026-11-15 — Text added while moving SKILL.md into references/ (WCAG-STRUCT-1)

- **Decision:** moving the detail of `SKILL.md` into `references/` keeps the text unchanged except headings, links and the known corrections, with three additions decided by the orchestrator:
  - **D1:** forced-colors CSS appears in one block only; the `CanvasText` variant of the focus outline (from the removed duplicate) stays as a one-line comment in that block (`references/typography-color-and-preferences.md`).
  - **D3:** the component examples table lists all 8 examples in `examples/components/`, with the pattern names from `examples/components/README.md` (combobox: from the file itself) (`references/templates-prompts-and-resources.md`).
  - **D4:** the short COGA list under alternative input methods and the full cognitive accessibility section stay apart, in the same file, each with a line pointing to the other (`references/alternative-input-and-cognitive.md`).
- **Reason:** avoid duplicates and keep the index complete without adding new technical content.

## 2026-12-20 — Project frozen; no browser extension or SaaS

- **Decision:** the skill stays published as it is on main; no new features; only targeted fixes when Ariel asks; no browser extension or paid scanning SaaS.
- **Reason:**
  - Free tools already cover single-page and site scans: axe DevTools, WAVE, ARC Toolkit, Lighthouse; Pope Tech has a free tier of 25 pages a month.
  - They use the same engine (axe-core) the product would use.
  - AI-written fixes are already offered by Deque, Level Access, TestParty and BrowserStack.
  - An automated tool cannot claim WCAG conformance; the FTC fined accessiBe USD 1 million in 2025 for that claim (https://www.ftc.gov/news-events/news/press-releases/2025/04/ftc-approves-final-order-requiring-accessibe-pay-1-million).
  - In Latin America the legal duty falls mostly on the public sector, so small businesses have little reason to pay.
- The competitor figures come from a web review by the orchestrator on 2026-12-20 and were not verified again.
