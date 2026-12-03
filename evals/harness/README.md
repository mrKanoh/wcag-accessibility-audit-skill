# Activation harness patch (Windows)

`run_eval-windows.patch` fixes skill-creator's `run_eval.py` and `utils.py` so the description trigger measurement runs on Windows and sees the `Skill` call (WCAG-ACT-1). It is a diff against the files as committed; `git apply` takes it also on CRLF copies (checked 2026-12-03); `.claude/skills/skill-creator/` stays untouched.

Measure from a neutral folder, never from this repo: the harness runs `claude -p` in the folder that holds `.claude/`, and in this repo the model reads `SKILL.md`, `references/` and `AGENTS.md` instead of calling the skill. The patched copy and the neutral folder live outside the repo (PowerShell, from the repo root):

```powershell
$R = (Get-Location).Path; $T = "$env:LOCALAPPDATA\Temp\wcag-act-1"; New-Item -ItemType Directory -Force "$T\scripts","$T\proj\.claude","$R\evals\results" | Out-Null
foreach ($f in "run_eval.py","utils.py","__init__.py") { git show "HEAD:.claude/skills/skill-creator/scripts/$f" | Set-Content -Encoding utf8NoBOM "$T\scripts\$f" }
Set-Location $T; git apply "$R\evals\harness\run_eval-windows.patch"; $ok = ($LASTEXITCODE -eq 0); Set-Location "$T\proj"
if ($ok) { $env:PYTHONUTF8 = "1"; $env:PYTHONPATH = $T; python "$T\scripts\run_eval.py" --eval-set "$R\evals\trigger-evals.json" --skill-path $R --runs-per-query 3 --num-workers 1 --timeout 60 --model claude-sonnet-5-5 --verbose > "$R\evals\results\act1-NAME-stdout.json" 2> "$R\evals\results\act1-NAME-stderr.log" } else { "git apply failed" }; Set-Location $R
```

Keep `--num-workers 1`: with several workers each run sees the fake `wcag-accessibility-skill-<id>` skills of the others. Set `WCAG_ACT_TOOL_LOG` to a file path to log the tools the model calls in each run. The neutral folder still loads the user's `~/.claude/CLAUDE.md`, skills and plugins; see `PROGRESS.md`.
