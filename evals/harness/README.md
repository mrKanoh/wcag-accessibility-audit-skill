# Activation harness patch (Windows)

`run_eval-windows.patch` fixes skill-creator's `run_eval.py` and `utils.py` so the description trigger measurement runs on Windows and sees the `Skill` call (WCAG-ACT-1). It is a diff against the files as committed (LF); `.claude/skills/skill-creator/` stays untouched.

To repeat the measurement (PowerShell; the patched copy lives outside the repo):

```powershell
$R = (Get-Location).Path; $T = "$env:LOCALAPPDATA\Temp\wcag-act-1"; New-Item -ItemType Directory -Force "$T\scripts" | Out-Null
foreach ($f in "run_eval.py","utils.py","__init__.py") { git show "HEAD:.claude/skills/skill-creator/scripts/$f" | Set-Content -Encoding utf8NoBOM "$T\scripts\$f" }
Set-Location $T; git apply "$R\evals\harness\run_eval-windows.patch"; Set-Location $R
$env:PYTHONUTF8 = "1"; $env:PYTHONPATH = $T; python "$T\scripts\run_eval.py" --eval-set evals/trigger-evals.json --skill-path . --runs-per-query 3 --num-workers 1 --timeout 60 --model claude-sonnet-5-5 --verbose
```

Keep `--num-workers 1`: with several workers each run sees the fake `wcag-accessibility-skill-<id>` skills of the others. Set `WCAG_ACT_TOOL_LOG` to a file path to log the tools the model calls in each run.
