# DBSolve: Documentation and Tests

This repository is intended for creating and storing DBSolve documentation, as well as tests and benchmarks for model conversion and simulation.

DBSolve Optimum is software for building, analyzing, and simulating kinetic models of biological systems. It is used in systems biology and quantitative systems pharmacology (QSP), including model calibration and visualization of simulation results.

## Repository structure

- [`examples/`](examples/) — example DBSolve models and experimental data; see [examples/README.md](examples/README.md) for details.
- [`historical/v8.41.33/`](historical/v8.41.33/) — user manuals for version 8.41.33 in Russian and English.
- Tests and benchmarks for conversion and simulation are planned for this repository.

## Links

- [DBSolveOptimum on SourceForge](https://sourceforge.net/projects/dbsolve/) — installers and project resources.
- [Gizzatkulov et al., DBSolve Optimum (2010)](https://doi.org/10.1186/1752-0509-4-109) — an article on the software and visualization of simulation results.

## Reproducibility reports

This section presents automated format-conversion checks.

| Test set | Conversion check | **Latest release** |
| --- | --- | --- |
| sbmlteam/sbml-test-suite | SBML L2V1 → DBSolve | [![SBML L2V1 conversion](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Finsysbio%2Fdbsolve-documentation%2Freports%2Fsbml-report%2Freleases%2Flatest%2Fl2v1%2Fbadge.json)](https://hetalang.github.io/format-conversion-test-suite/report/?ref=https%3A%2F%2Fraw.githubusercontent.com%2Finsysbio%2Fdbsolve-documentation%2Freports%2Fsbml-report%2Freleases%2Flatest%2Fl2v1%2Freport.json) |
| sbmlteam/sbml-test-suite | SBML L2V1 → Heta → DBSolve | [![SBML L2V1 conversion](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Finsysbio%2Fdbsolve-documentation%2Freports%2Fsbml-heta-dbsolve-report%2Freleases%2Flatest%2Fl2v1%2Fbadge.json)](https://hetalang.github.io/format-conversion-test-suite/report/?ref=https%3A%2F%2Fraw.githubusercontent.com%2Finsysbio%2Fdbsolve-documentation%2Freports%2Fsbml-heta-dbsolve-report%2Freleases%2Flatest%2Fl2v1%2Freport.json) |
| sbmlteam/sbml-test-suite | SBML L2V5 → Heta → DBSolve | [![SBML L2V5 conversion](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Finsysbio%2Fdbsolve-documentation%2Freports%2Fsbml-heta-dbsolve-report%2Freleases%2Flatest%2Fl2v5%2Fbadge.json)](https://hetalang.github.io/format-conversion-test-suite/report/?ref=https%3A%2F%2Fraw.githubusercontent.com%2Finsysbio%2Fdbsolve-documentation%2Freports%2Fsbml-heta-dbsolve-report%2Freleases%2Flatest%2Fl2v5%2Freport.json) |
| sbmlteam/sbml-test-suite | SBML L3V1 → Heta → DBSolve | [![SBML L3V1 conversion](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Finsysbio%2Fdbsolve-documentation%2Freports%2Fsbml-heta-dbsolve-report%2Freleases%2Flatest%2Fl3v1%2Fbadge.json)](https://hetalang.github.io/format-conversion-test-suite/report/?ref=https%3A%2F%2Fraw.githubusercontent.com%2Finsysbio%2Fdbsolve-documentation%2Freports%2Fsbml-heta-dbsolve-report%2Freleases%2Flatest%2Fl3v1%2Freport.json) |

## License

Documentation created for this repository is licensed under [CC BY 4.0](LICENSE), unless otherwise noted. DBSolve software and third-party materials are subject to their own terms.
