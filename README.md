<div align="center">

# Rooftop Solar Screening from OpenStreetMap Building Footprints

**Oumar Mamoun Ibrahim**, **Mohamad Khairi bin Ishak**, **Mir Umer Jarwar** — University of Sharjah

![Status](https://img.shields.io/badge/Status-SEPS%202026-black)
![Language](https://img.shields.io/badge/Python-3.10%2B-black)
![License](https://img.shields.io/badge/License-MIT-black)

<p>Automated rooftop solar capacity and financial payback screening from street addresses using free OpenStreetMap data and PVGIS.</p>

<img src="manuscript/figures/fig_hero.png" alt="SolarScan workflow on Building W5" width="800">

*Figure 1: Satellite imagery, OpenStreetMap building footprint, manual roof trace, simulated module rows, and 3D render for Building W5 at the University of Sharjah.*

</div>

## Summary

Solar feasibility studies in the United Arab Emirates (UAE) often stall because high-resolution airborne light detection and ranging (LiDAR) scans and 3D city models remain private. SolarScan estimates rooftop solar photovoltaic (PV) capacity, yearly energy yield, and financial payback from an address using free OpenStreetMap (OSM) footprints and the Photovoltaic Geographical Information System (PVGIS). Evaluated against 24 hand-traced building roofs across 5 emirates, correct OSM outlines yield a mean absolute percentage error (MAPE) of 4.4% for roof area. On University of Sharjah Building W5, the pipeline places 431 modules (172.4 kWp) generating 293.9 MWh annually with a 4.6-year financial payback.

## Key results

When OpenStreetMap outlines match building geometry, area estimates achieve 4.4% mean absolute error across all building categories.

| Outline Status | Category | Buildings / Count | Mean Absolute Error / % | Median Absolute Error / % | Pass 10% Bound |
|---|---|---:|---:|---:|:---:|
| Correct | All types | 17 | 4.4 | 4.2 | ✔ |
| | Academic | 3 | 3.8 | 3.8 | ✔ |
| | Commercial | 7 | 5.1 | 5.1 | ✔ |
| | Industrial | 7 | 4.0 | 3.9 | ✔ |
| Flawed | All failure modes | 7 | 194.1 | 31.7 | ✘ |
| Overall | Full benchmark dataset | 24 | 59.8 | 5.5 | ✘ |

## Figures

<p align="center">
  <img src="manuscript/figures/fig_validation.png" alt="Area error distribution across 24 benchmark buildings" width="750"><br>
  <em>Figure 2: Percentage error between OpenStreetMap building footprints and manual ground-truth traces across 24 United Arab Emirates structures.</em>
</p>

<p align="center">
  <img src="manuscript/figures/fig_failures.png" alt="Four failure modes of OpenStreetMap building outlines" width="750"><br>
  <em>Figure 3: Common OpenStreetMap footprint failure modes including missing building sections, open ground, interior courtyards, and multi-level roofs.</em>
</p>

<p align="center">
  <img src="manuscript/figures/fig_tornado.png" alt="Tornado chart showing sensitivity of energy yield and payback time" width="750"><br>
  <em>Figure 4: Sensitivity of financial payback and annual energy output to changes in system cost, electricity rates, and design parameters.</em>
</p>

## Reproduce

The reproduction suite requires Python 3.10 or higher. Install the package in editable mode with development dependencies and run the automated reproduction script.

```bash
git clone https://github.com/IamOumarIbrahim/rooftop-scanning.git
cd rooftop-scanning
pip install -e ".[dev]"

# Run full reproduction pipeline (numbers, tables, figures, tests)
python scripts/reproduce.py

# Verify that generated outputs match committed files
python scripts/reproduce.py --verify

# Run an offline demo or a live pre-feasibility scan
solarscan demo --format both
solarscan scan "Computer Science Department W5 Sharjah" --format both
```

<details>
<summary>Repository layout</summary>

```text
├── data/          # Benchmark building footprints, manual traces, and OSM snapshots
├── experiments/   # Statistical analysis, figure generation, and 3D rendering scripts
├── manuscript/    # LaTeX paper sources, generated tables, and figures
├── results/       # Generated analysis metrics, dataset CSVs, and cross-checks
├── scripts/       # Paper reproduction and validation entry points
├── solarscan/     # Core library, layout engine, PVGIS client, CLI, and GUI
└── tests/         # Unit and integration test suite
```

</details>

## Citation

```bibtex
@inproceedings{ibrahim2026solarscan,
  title     = {Rooftop Solar Screening from {OpenStreetMap} Building Footprints},
  author    = {Ibrahim, Oumar Mamoun and bin Ishak, Mohamad Khairi and Jarwar, Mir Umer},
  booktitle = {Proc. SEPS 2026},
  address   = {University of Sharjah, United Arab Emirates},
  year      = {2026}
}
```

## Affiliation & License

Oumar Mamoun Ibrahim, Mohamad Khairi bin Ishak, and Mir Umer Jarwar, University of Sharjah. Released under the [MIT License](LICENSE).
