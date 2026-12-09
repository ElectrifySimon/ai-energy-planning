<p align="center">
  <img src="assets/logo.png" alt="" width="72" height="72">
</p>

<h1 align="center">AI in energy planning</h1>

<p align="center">A long read on AI in energy planning, drawn from source.</p>

<p align="center">
  <a href="https://electrifysimon.github.io/ai-energy-planning/"><img alt="live" src="https://img.shields.io/badge/live-open-FFB020?style=flat-square&labelColor=3A434E"></a>
  <img alt="licence" src="https://img.shields.io/badge/licence-MIT-2A323C?style=flat-square&labelColor=3A434E">
  <img alt="stack" src="https://img.shields.io/badge/static%20%2B%20ECharts-2A323C?style=flat-square&labelColor=3A434E">
  <img alt="last commit" src="https://img.shields.io/github/last-commit/ElectrifySimon/ai-energy-planning?style=flat-square&color=2A323C&labelColor=3A434E">
</p>

<p align="center">
  <img src="assets/screenshot.png" alt="AI in energy planning, article view" width="900">
</p>

Long-form article appeared ahead of Energy Planning Week 2026 in Bonn, held from 1 to 4 December 2026, and three of its figures are interactive charts instead of stills. Argument covers where AI enters the planning workflow and what that changes for the models planners already run. Three panels carry numbers, each one tied to a named source, and the remaining panels carry the argument through text alone.

## Summary

| Field | Value |
|---|---|
| What it is | Long-read article with three interactive figures, published ahead of Energy Planning Week 2026 |
| Figures | EU data centre demand, LEAP adoption, solver speed against HiGHS |
| Sources | European Commission 2026, Stockholm Environment Institute 2026, Open Energy Benchmark |
| Published for | Energy Planning Week 2026, Bonn, 1 to 4 December 2026 |
| Build | `python3 build.py` for the article, `python3 gate.py` for the published page |
| Stack | Generated HTML, three ECharts figures, a React island |
| Server | None; the article is written out at build time |

## Interface

Page reads as one article, with the three charts placed where the argument needs them and each chart carrying its source line. Data centre demand compares 68 TWh in 2024 with a projection of 114 TWh for 2030, attributed to the European Commission. An adoption figure counts 65 of 210 countries and territories using LEAP, attributed to the Stockholm Environment Institute. A solver figure reports up to 16 times the speed of HiGHS on the Open Energy Benchmark, labelled on the page as a vendor-reported prototype result rather than a published one.

## Data sources

Each figure names its publisher in the chart, and the build renumbers citations so the numbering follows the reading order. No other series is drawn, and the benchmark result is marked as vendor-reported wherever it appears.

## Local build

```bash
npm install
python3 build.py      # writes the article from src/
python3 gate.py       # writes the published page
```

## Constraints

Three panels carry numbers and the rest carry argument, which makes the page an article with figures, not a data product, and every figure belongs to its publication date.

## Licence

The code in this repository is MIT licensed; see LICENSE. Third-party data republished here remains subject to the terms of its original publisher, and those terms, not the MIT licence, govern its reuse.
