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
