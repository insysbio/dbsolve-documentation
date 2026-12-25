---
title: DBSolve 8 command-line interface
layout: default
lang: en
---

# DBSolve 8 command-line interface

Use `dbsolve-cli.exe` to run an ODE simulation from an SLV model or convert an
SBML Level 2 Version 1 model to SLV. The CLI is included in the Win32 and Win64
packages. Keep it beside `DBSolve.exe` and the runtime DLLs from the same package.

## Run a simulation

Open PowerShell in the DBSolve application folder. Run the supplied
`linear_pathway.slv` example and write the report to your Windows temporary folder:

```powershell
$report = Join-Path $env:TEMP 'dbsolve-linear-pathway.tsv'
.\dbsolve-cli.exe solve-ode-to-file ".\Examples\linear_pathway.slv" --end 100 --variables "X[0],X[1],X[2],V[1]" --output $report
Get-Content -LiteralPath $report -TotalCount 5
```

The report is tab-separated text. `X[0]` is time, `X[1]` and `X[2]` are state
variables, and `V[1]` is a reaction rate. You can also use names defined by the
model. Include time explicitly when you need it in the report.

### Solver and report options

Omitted solver and report options use the settings saved in the SLV.

- `--end NUMBER` sets the final time in model time units.
- `--accuracy NUMBER` sets the solver tolerance. Use a positive number such as `1e-6`.
- `--initial-step NUMBER` sets the initial integration step. Use `0` for automatic
  selection. LSODE adapts subsequent steps.
- `--events on|off` enables or disables events defined in the model.
- `--output FILE` enables report output and selects the destination.
- `--variables "NAME1,NAME2,..."` replaces the saved report list and checks each supplied name.
- `--check-all-variables` checks all entries in the report list.
- `--output-interval NUMBER` sets the spacing between report rows. With a positive
  interval, the report includes time zero, each interval boundary, and the final
  time. Use `0` or omit the option to report at accepted solver steps.

For example, write results at `0`, `0.3`, `0.6`, `0.9`, and `1`. The solver still
uses adaptive internal steps.

```powershell
$report = Join-Path $env:TEMP 'dbsolve-grid.tsv'
.\dbsolve-cli.exe solve-ode-to-file ".\Examples\linear_pathway.slv" --end 1 --accuracy 1e-6 --initial-step 0 --events off --output-interval 0.3 --variables "X[0],X[1],V[1]" --output $report
```

Relative paths on the command line are resolved from the current PowerShell
directory. Absolute paths are accepted. Quote paths containing spaces. If you
omit `--output`, the saved **File output** checkbox and filename apply. A
relative filename saved in the model is resolved beside the model. Output
directories must already exist. A successful export replaces an existing
report at the destination.

## Convert SBML and simulate

From the same application folder, replace `C:\Models\model.xml` with the path
to your SBML Level 2 Version 1 file.

```powershell
$slv = Join-Path $env:TEMP 'dbsolve-imported-model.slv'
$report = Join-Path $env:TEMP 'dbsolve-imported-results.tsv'
.\dbsolve-cli.exe import-sbml "C:\Models\model.xml" --output $slv
if ($LASTEXITCODE -eq 0) {
    .\dbsolve-cli.exe solve-ode-to-file $slv --end 100 --variables "X[0],X[1]" --output $report
}
```

The first command writes an SLV26 file. The second runs the simulation. Review
the imported equations and initial values before relying on the results.

## Help and exit codes

Run `.\dbsolve-cli.exe --help` for usage. PowerShell exposes the result of the
last CLI command as `$LASTEXITCODE`.

- `0` means the command completed successfully.
- `1` means a model, solver, variable-selection, or file error occurred.
- `2` means the command or its arguments were invalid.
- `3` means a dialog blocked the run. The CLI reports the dialog text.
- `4` means the worker exceeded its 180-second time limit.
