<h1 align="center">Ansys Icepak 2024 R2 - Electronics Thermal Simulation for Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-0969da?style=flat&labelColor=1f2328" alt="Version 2026.1"></p>

<p align="center"><i>Ansys Icepak 2024 R2 - CFD airflow modeling, heat sink optimization, PCB thermal analysis</i></p>

<p align="center"><img src="./assets/cover.png" alt="Ansys Icepak 2024 R2 on Windows, reference page banner" width="100%"></p>

<h2 align="center">🪟 Run the Setup</h2>

<p align="center">
  <a href="https://softbranchsun422.github.io/ansys-icepak-2024-r2/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## In 60 seconds

* CFD thermal simulation tool that models airflow, heat sinks and PCB temperatures in electronics enclosures.
* Open a sample project, assign heat sources and run a first steady-state airflow solve.
* A converged solution with temperature contours, velocity plots and a report you can export.

## First 3 clicks

1. Click File > Open and choose a sample project from the Icepak examples folder.
2. Click the Cabinet icon to confirm enclosure bounds, then select the PCB to assign heat dissipation.
3. Click Solve > Run Solution and press Start to launch the first steady-state solve.

## Keyboard shortcuts
​
| Shortcut | Action |
| --- | --- |
| Ctrl+N | New project |
| Ctrl+O | Open project |
| Ctrl+S | Save project |
| Ctrl+Z | Undo last edit |
| Ctrl+Shift+M | Open the Model tab |
| Ctrl+Shift+G | Generate mesh |
| F5 | Check model before solving |
| F9 | Run solution |
| Ctrl+Shift+P | Open the PyIcepack console |
| F1 | Open context help |
​
## Next steps

* **Mesh refinement** - Try the localized mesh controls around a heat sink to sharpen airflow results.
* **Transient analysis** - Switch the solve type to transient and watch warm-up behavior over time.
* **Report templates** - Build a custom report layout that captures temperature and velocity results for review.

## FAQ

### Can Icepak import a PCB layout directly from ECAD tools?
Yes. Use File > Import > ECAD to bring in board geometry from supported formats, then map copper and component layers before solving.

### Where do I set ambient temperature and gravity direction?
Open the Basic Parameters panel from the Model tab to define ambient conditions, gravity vector, and default fluid properties for the cabinet.
​
### How do I know my solution has converged?
Check the Solution Residuals plot after the run. Flat, low residuals together with stable monitor points indicate a converged steady-state result.

## Notes

Ansys and Icepak are trademarks of Ansys, Inc. or its subsidiaries. This page is an independent quick-start reference and is not affiliated with or endorsed by Ansys, Inc.

<!-- m:e5c0f77145 -->

