# thermal_indices
# Heat-health exploratory modelling for Swiss cities under CH2025 warming levels

This directory contains the code for an exploratory analysis of outdoor heat stress at Swiss
urban stations under the CH2025 climate scenarios. It combines two complementary heat-health
perspectives and explores them with the EMA Workbench (XLRM framework):

- **Population level (epidemiological):** MeteoSwiss heat-warning days, using the nested
  HW2/HW3/HW4 definitions of Senoner et al. (2026).
- **Individual level (physiological):** heat levels for young (18–40) and older (>65) adults,
  derived from the human heat-balance model of Vanos et al. (2023).

The case-study station is Zürich Kaserne (`NABZUE`), an urban NABEL station. Lausanne
(`NABLAU`) is the only other urban station in the open CH2025 data.

---

## Files

| File | Role |
|---|---|
| `heat_health_model.py` | **Single source of truth.** Data loading, heat-level models, the model function `heat_health_model()`, and the EMA setup (uncertainties, levers, outcomes). Change the model only here. |
| `HEATLim.py` | Physiological heat-balance model of Vanos et al. (2023), used unchanged. Source: Zenodo, doi:10.5281/zenodo.10020136. |
| `ema_HeatLimit_CH2025.ipynb` | Main notebook: consistency check, diagnostics without adaptation, EMA runs, result figures, feature scoring and scenario discovery (PRIM). Defines nothing about the model itself. |
| `download_ch2025.py` | Downloads CH2025 DAILY-LOCAL station CSVs from the MeteoSwiss STAC catalogue into `data_dir/<STATION>/`. |
| `copernicus_download.ipynb` | Downloads ERA5 and ERA5-HEAT time series from the Copernicus Climate Data Store for a given location. |
| `ERA5vsCH2025.ipynb` | Mean radiant temperature analyses on ERA5: validation against ERA5-HEAT and derivation of the sun radiant offset used in the model. |

`HEATLim.py` and `heat_health_model.py` must sit in the same folder as the notebooks. On macOS,
EMA worker processes start fresh and import the model from these files; this is why the model
cannot live in notebook cells.

---

## Directory layout

```
UTCI_EMA/
├── data_dir/
│   ├── NABZUE/            CH2025 DAILY-LOCAL CSVs, one folder per station
│   ├── NABLAU/
│   └── BAS/
├── ERA5_Files/            ERA5 and ERA5-HEAT time series (CSV or ZIP)
├── Zurich-Kaserne(NABZUE)/  figures and diagnostic tables
├── HeatLim_ch2025_X<scenarios>_L<policies>.tar.gz     EMA results
├── HeatLim_ch2025_X<scenarios>_noAdaptation.tar.gz    no-adaptation baseline
└── notebooks_scripts_ver2/   this directory
```

---

## Setup

Python 3.12, in a conda environment (here `thermal_indices`).

```bash
conda activate thermal_indices
pip install ema_workbench "pandas>=2.2,<3" numpy scipy matplotlib seaborn pystac-client cdsapi
```

**pandas must be below version 3.** ema_workbench 3.0 relies on behaviour that pandas 3 turned
into errors (`box.inspect()`, `box.select()` and PRIM's pasting step fail). The notebook's own
PRIM helpers work with either version.

Downloading from the Climate Data Store requires a CDS account and API key
(`~/.cdsapirc`); see the CDS documentation.

---

## Workflow

1. **Download CH2025 station data**
   ```bash
   python download_ch2025.py NABZUE
   ```
   or, from Python, restricted to the variables the model uses:
   ```python
   from download_ch2025 import download_station
   download_station("NABZUE", variables=["tas", "tasmax", "hurs", "sfcWind"])
   ```
   Existing files are skipped, so an interrupted download can simply be restarted.

2. **Download ERA5 / ERA5-HEAT** (only needed to re-derive the sun offset) with
   `copernicus_download.ipynb`. Multi-variable time-series requests may arrive as a ZIP archive;
   the reading code in `ERA5vsCH2025.ipynb` handles both ZIP and CSV.

3. **Check the model** — run the setup cells of `ema_HeatLimit_CH2025.ipynb`. They report the
   station, the data folder and the file resolved for each variable and warming level, then run
   `hm.build_model()`, which fails loudly if the EMA definitions, the data and the model function
   disagree.

4. **Diagnostics without adaptation** — all warming levels × all model chains, full sun.

5. **EMA runs** — set `RUN_EMA = True` for the main run and `RUN_BASELINE = True` for the
   no-adaptation baseline; set them back to `False` afterwards so the notebook only loads results.

6. **Analysis** — box plots, feature scoring with noise floors, and PRIM.

---

## The model in brief

**Inputs (CH2025 DAILY-LOCAL):** daily mean temperature `tas`, daily maximum `tasmax`, relative
humidity `hurs`, 10 m wind speed `sfcWind`. 21 climate-model chains provide all four.

**MeteoSwiss heat-warning levels** (daily mean temperature, computed over the full year):

| Index | Definition |
|---|---|
| HW2 | all days with Tmean ≥ 25 °C |
| HW3 | days in runs of ≥ 3 consecutive days with Tmean ≥ 25 °C |
| HW4 | days in runs of ≥ 3 consecutive days with Tmean ≥ 27 °C |

The implementation reproduces the HW2 frequencies, heatwave counts and heatwave durations
reported by Senoner et al. (2026) for NABZUE.

**Physiological heat levels** (Vanos et al. 2023, MJJA, at the daily maximum temperature):

| Level | Condition | Meaning |
|---|---|---|
| L0 | Mmax ≥ 6 METs | no restriction |
| L1 | 3 ≤ Mmax < 6 | moderate activity only |
| L2 | 1.5 < Mmax < 3 | light activity only |
| L3 | Mmax ≤ 1.5 | rest only |
| L4 | not compensable | body heat rises even at rest |
| L5 | not survivable | survivability limit exceeded within 3 h of full-sun exposure at rest |

Mmax is the maximum sustainable metabolic rate. Cut-points follow the activity-intensity classes
of the Ainsworth compendium. L5 describes a worst-case exposure scenario, not a mortality
prediction.

**Key modelling choices**

| Choice | Value | Basis |
|---|---|---|
| Physiological profiles | Vanos et al. (2023), unchanged | survivability nude, liveability 0.36 clo |
| Radiant offset in full sun (Tr − Ta) | 21.3 °C (Zürich) | median ERA5-HEAT excess at the daily-maximum hour, MJJA 1991–2020; Basel-Binningen gives 22.1 °C. Lausanne's own grid cell is lake-dominated, so the Zürich value is used there. Vanos et al. use 15 °C. |
| Survivability window | 3 h | Vanos et al. evaluate 3 h and 6 h; 3 h fits daily-maximum data better |
| Wind at body height | 10 m wind × 0.68 | open-terrain log profile (z0 = 0.01 m), as in thermofeel / biometeo |
| Humidity at the daily maximum | daily-mean vapour pressure held constant | |
| Shading | linear interpolation between Vanos's full-sun and full-shade cases | |
| Hydration | full water replacement assumed | built into HEATLim |
| Skin temperature | fixed at 35 °C | valid for warm conditions only |

**Uncertainties and levers** — see `UNCERTAINTIES` and `LEVERS` in `heat_health_model.py`,
which are the authoritative values. The current design:

| Uncertainty | Range | Basis |
|---|---|---|
| `x_gwl` | ref91-20, GWL1.5, 2.0, 2.5, 3.0 | CH2025 |
| `x_model_idx` | 0–20 | 21 model chains |
| `x_sun_offset` | 10th–90th percentile of the ERA5 offset (Zürich 15.1–24.8 °C) | ERA5-HEAT |
| `x_icl` | 0.30–0.50 clo | light summer clothing |

Sweat capacity and skin wettedness are fixed at Vanos's values; individual variation is treated as
a separate sensitivity analysis.

| Lever | Range | Basis |
|---|---|---|
| `p_tree_canopy` | added canopy fraction | Zürich target: 15.4 % → 25 % canopy by 2050 |
| `p_urban_greening` | added irrigated green/blue space | illustrative |
| `p_ventilation` | relative increase in pedestrian wind | bounded by Chew & Norford (2018) |
| `p_shade_structures` | built shade over pedestrian space | illustrative |

**Outcomes:** `HW2/HW3/HW4_days_per_year`; for young and older adults, `pct_days_*_light_only`
(level ≥ 2), `pct_days_*_uncompens` (level ≥ 4) and `mean_mmax_*`.

---

## Changing the station

1. Download its data: `python download_ch2025.py <STATION>`.
2. In `heat_health_model.py`, set `STATION` and `DATA_DIR`, and add the station to the sun-offset
   table if it has its own value.
3. In the notebook, run `importlib.reload(hm)` — the loader caches files, and reloading clears the
   cache — then rerun the file check and `hm.build_model()`.

---

## Known issues and notes

- **pandas 3** breaks ema_workbench's PRIM tools; use pandas 2.x (see Setup).
- **PRIM log message:** ema_workbench may report an impossible number of "cases of interest"
  (n·(n−1)/2). This is a display quirk; coverage and density are correct.
- **Feature scoring noise floors:** the notebook adds random dummy variables. Compare each
  uncertainty with `x_dummy` and each lever with `p_dummy`.
- **Urban stations:** only `NABZUE` and `NABLAU` are urban in the open CH2025 data. MeteoSwiss
  stations inside cities (e.g. Zürich-Fluntern) are sited in open, vegetated locations.
- **ERA5 grid cells** are ~28 km wide: nearby stations map to the same cell, and cells near large
  lakes give unrepresentative radiant offsets.
- **Not represented:** lateral radiation from building façades, night-time and multi-day heat
  accumulation in the physiological levels, cold stress, dehydration, and population groups
  other than young and older adults.

---

## References

- Ainsworth, B. E. et al. (2011). 2011 Compendium of Physical Activities. *Medicine & Science in Sports & Exercise*, 43(8), 1575–1581.
- Chew, L. W., & Norford, L. K. (2018). Pedestrian-level wind speed enhancement in urban street canyons with void decks. *Building and Environment*, 146, 64–76.
- Di Napoli, C., Hogan, R. J., & Pappenberger, F. (2020). Mean radiant temperature from global-scale numerical weather prediction models. *International Journal of Biometeorology*, 64, 1233–1245.
- Kwakkel, J. H. (2017). The Exploratory Modeling Workbench. *Environmental Modelling & Software*, 96, 239–250.
- MeteoSwiss & ETH Zürich (2025). *Climate CH2025 – Daily Datasets*. doi:10.18751/climate/scenarios/ch2025/data/1.0/
- Senoner, E. et al. (2026). Heat warnings and urban heat in Swiss cities under the CH2025 scenarios (see the paper for the full citation).
- Vanos, J. K. et al. (2023). A physiological approach for assessing human survivability and liveability to heat in a changing climate. *Nature Communications*, 14, 7653.
