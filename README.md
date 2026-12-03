# NISAR L-band Backscatter and Snowpack Dynamics

Analysis of early-season snowpack changes in Gallatin Valley, Montana, using NISAR L-band radar, MODIS snow cover and SNOTEL observations. The project also proposes a methodology for spring surface soil moisture estimation at 60 m pixel spacing using NISAR and SMAP.

[Technical report (PDF)](NISAR_Report_Concise.pdf) · [Analysis notebook](notebooks/01_nisar_analysis.ipynb)

## Study area and data

**Study area:** Gallatin Valley, Montana, USA (45.50–46.00° N, 111.35–110.85° W).  
**Acquisitions:** November 1, 13 and 25, 2026.

| Dataset | Spatial scale | Purpose |
|---|---|---|
| [NISAR L2 GCOV](https://search.asf.alaska.edu/) | 10 m pixel spacing | HH/HV radar backscatter |
| [MODIS MOD10A1 V061](https://nsidc.org/data/mod10a1/versions/61) | Nominal 500 m | Daily snow cover and cloud coverage |
| [MODIS MOD10A1F V061](https://nsidc.org/data/mod10a1f/versions/61) | Nominal 500 m | Cloud-gap-filled snow cover and observation age |
| [Brackett Creek SNOTEL (365)](https://wcc.sc.egov.usda.gov/nwcc/site?sitenum=365&state=mt) | Point observations | Snow depth, SWE and temperature |

## Methodology

1. Inspect, align and crop the three NISAR acquisitions.
2. Apply quality masking, aggregate linear backscatter from 10 m to 60 m and convert to decibels.
3. Generate backscatter maps and quantify temporal changes.
4. Compare radar observations with SNOTEL snowpack dynamics.
5. Aggregate radar power to a common 500 m MODIS grid and analyze snow-cover transitions.
6. Assess sensitivity to MODIS observation-age thresholds of 3 and 7 days.

## Results

![Temporal backscatter changes](outputs/backscatter_changes.png)

| Period | Median HH change (dB) | Median HV change (dB) |
|---|---:|---:|
| November 1–13 | -0.91 | -0.85 |
| November 13–25 | -0.44 | -0.92 |
| November 1–25 | -1.54 | -2.04 |

Both polarizations exhibited an overall decrease in backscatter. During November 13–25, persistent snow regions showed larger reductions than newly snow-covered areas. The latter finding remained consistent under both MODIS observation-age thresholds.

![Backscatter changes by snow-cover transition](outputs/snow_transition_distributions.png)

## Proposed spring soil moisture estimation

Integrate NISAR backscatter, [SMAP soil moisture](https://nsidc.org/data/spl3smp_e/versions/6), MODIS snow cover, SNOTEL observations, topography and land cover on a 60 m prediction grid. Use XGBoost trained on independent soil moisture observations and apply a footprint-weighted SMAP consistency constraint. Evaluate against independent measurements using spatially and temporally separated validation.

The proposed model was not trained or validated in this study. The November analysis describes early-season snow changes, not spring snowmelt. Radar changes cannot be attributed to snow alone; freezing, vegetation, surface roughness and moisture may also contribute. Cloud-gap-filled snow observations introduce additional temporal uncertainty.

## Repository structure

```text
nisar-snowpack-analysis/
├── README.md
├── .gitignore
├── requirements.txt
├── NISAR_Report_Concise.pdf
├── notebooks/
│   └── 01_nisar_analysis.ipynb
├── data/
│   ├── nisar/                 # Download separately
│   └── ancillary/
│       ├── brackett_creek.csv
│       └── modis/             # Download separately
└── outputs/                   # Generated maps and statistics
```

## Reproduce the analysis

From the repository root, create a Python environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
mkdir -p data/nisar data/ancillary/modis outputs
```

Download the original satellite products below, preserving their filenames. The raw satellite imagery is not included in the repository (approximately 22.5 GB in total). NASA Earthdata authentication may be required.

<details>
<summary>Exact satellite product filenames</summary>

**NISAR — `data/nisar/`**

```text
NISAR_L2_PR_GCOV_034_120_A_025_4005_DHDH_A_20261101T122150_20261101T122225_P05036_N_F_J_001.h5
NISAR_L2_PR_GCOV_035_120_A_025_4005_DHDH_A_20261113T122150_20261113T122225_P05036_N_F_J_001.h5
NISAR_L2_PR_GCOV_036_120_A_025_4005_DHDH_A_20261125T122151_20261125T122226_P05036_N_F_J_001.h5
```

Validated L-band GCOV products, track 120, frame 025, ascending, HH/HV, bandwidth 40+5 MHz, processing version P05036.

**MODIS — `data/ancillary/modis/`**

```text
MOD10A1.A2026305.h10v04.061.2026307030349.hdf
MOD10A1.A2026317.h10v04.061.2026319030613.hdf
MOD10A1.A2026329.h10v04.061.2026331031300.hdf
MOD10A1F.A2026305.h10v04.061.2026307031411.hdf
MOD10A1F.A2026317.h10v04.061.2026319032304.hdf
MOD10A1F.A2026329.h10v04.061.2026331031632.hdf
```

The SNOTEL CSV contains daily observations from October 1 to December 2, 2026. If needed, obtain the same fields (WTEQ, SNWD, PREC, TOBS, TMAX, TMIN, TAVG) from the station report linked above.

</details>

Launch Jupyter from the repository root:

```bash
python -m jupyter lab
```

Open `notebooks/01_nisar_analysis.ipynb`, select the project environment and run all cells. Figures and CSV statistics are saved to `outputs/`.

## Author

Nariman Tursaliev — M2 Data Science and AI, Télécom SudParis.
