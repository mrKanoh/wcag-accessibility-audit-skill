# LESSONS

Errors and risks found while working on this repository, with their root cause and how to prevent them. Decisions already taken go in `DECISIONS.md`, not here.

## 2026-12-02 — Pinning `npx` for a tool the project installs locally (WCAG-CCT-1)

- **What happened:** to clear SkillSpector's RP1 finding, `npx playwright test` and `npx playwright install` in `templates/a11y-ci.yml` and `references/testing-and-screen-readers.md` became `npx playwright@1.65.2 …`. The project installs `@playwright/test` with `npm ci`, so npm could run a different Playwright than the project's, with browsers that do not match, and break the template. Fixed with `npm exec -- playwright …`.
- **Cause:** the version was pinned without checking where the package comes from.
- **Prevention:** before pinning an `npx` command, check whether the package is a dependency of the project the snippet runs in. If it is, use `npm exec -- <bin> …` without a version (it runs the local binary); pin only tools that are fetched just for that command.

## 2026-12-02 — A changed command that still did not work (WCAG-CCT-1)

- **What happened:** `npx axe examples/components/date-picker.html` in `examples/components/README.md` was changed to `npx @axe-core/cli@4.14.1 examples/components/date-picker.html` and presented as a fix. `@axe-core/cli` 4.14.1 turns an argument without a scheme into `http://<path>` (`parseUrl` in `packages/cli/src/lib/utils.ts`), so the command still did not audit the local file. Fixed by serving the folder with `python -m http.server` and passing `localhost` URLs.
- **Cause:** only the package name and version were checked, not what the command does with its arguments.
- **Prevention:** before presenting a changed command as a correction, check in the code or documentation of that exact version that it does what the surrounding text says, or run it.

## 2026-12-02 — Alias list that did not cover every value of the column (WCAG-ALIAS-1)

- **What happened:** the Spanish aliases for `legal --jurisdiction` covered the countries but not every jurisdiction of `data/legal-framework.csv` («Nueva York» returned 0 rows) nor common spellings of one already covered («EE UU» and «EE. UU» without the final dot returned 0).
- **Cause:** the aliases were derived from the example list in the order, not by going through each distinct value of the column.
- **Prevention:** when adding aliases, go through every distinct value of the column and test its usual forms in the other language, with and without dots and spaces.

## 2026-12-02 — Legal rows closed without the regulator's current forecast and with articles cited from memory (WCAG-LEGAL-1)

- **What happened:** the EN 301 549 v4.1.1 rows were closed as «no citation found in the Official Journal» without looking for the expected date published by a regulator (the National Disability Authority of Ireland says the citation is expected on 2026-12-16). Some articles were also cited from a research pass instead of the linked source: Colombia's deadline sat in art. 8, not in a paragraph of art. 3; Ireland's reference to the Annex of Decision 2018/2048 is in Regulation 2(1), while Regulation 5 gives the presumption of conformity.
- **Cause:** the main claim of each row was checked, but not the exact article nor the regulator's latest news.
- **Prevention:** cite an article only after reading it in the linked source; for a standard or rule about to change, look for the regulator's announcement before closing the row.

## 2026-12-03 — Activation measured from the skill's own repo (WCAG-ACT-1)

- **What happened:** `run_eval.py` runs `claude -p` with `cwd` set to the project root (the folder that holds `.claude/`). Run from this repo, the model saw `SKILL.md`, `references/`, `data/` and `AGENTS.md` as project files and answered with `Glob` or `Grep` on them instead of calling the skill: 2/30 positive runs. The harness counts a first tool other than `Skill` as no activation, so the number measured «the model reads the skill's repo», not the description.
- **Cause:** the working folder of the measured process was not checked before measuring.
- **Prevention:** measure a skill's activation from a neutral folder outside its repo (only an empty `.claude/`, no `CLAUDE.md` or `AGENTS.md`), passing the skill with `--skill-path`. Before measuring, check the `cwd` of the subprocess and that the fake command is created in the neutral folder's `.claude/commands/`. A neutral folder does not exclude the user's `~/.claude/CLAUDE.md`, skills or plugins, which still load and can send the model to `Glob` first: for a clean number also run without them (see `claude --help`: `--bare`, `--setting-sources`) or in real use. Neither is tested: `--bare` only authenticates with `ANTHROPIC_API_KEY` or an `apiKeyHelper` (never OAuth), and the `--setting-sources` help does not say it excludes `~/.claude/CLAUDE.md`; the harness passes no extra options to `claude -p`, so using either means changing it.
