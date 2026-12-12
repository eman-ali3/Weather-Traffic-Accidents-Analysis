# The Impact of Weather Conditions on Traffic Accident Severity: A Data-Driven Analysis

CS414 *Introduction to Data Science*, Tanta University. Team semester project (track 2).

**Research question.** Is weather (temperature, humidity, precipitation, visibility, wind) associated with how severe a
traffic accident is rated, once we compare accidents of the same city and year?
This project studies **associations only**, never causes.

## Main findings (details and exact numbers are in the notebook)
* Pooled over all 20,000 accidents, every weather variable has a very small rank correlation with `Severity` (|rho| up to 0.087).
* Inside city-year groups these correlations fall to about zero (|rho| up to 0.014, none significant after Holm adjustment).
* Wet hours (odds ratio 1.29, 95% CI 1.11 to 1.49) and very humid hours (1.20, 1.06 to 1.36) keep a modest association with
  severity 3-4. It is uneven: clear in Dallas, absent in Houston and Miami, and only detectable in 2020-2021.
* Severity ratings differ far more between cities and years (0.1% to 68% rated 3-4) than between weather conditions.
  The meaning of `Severity` appears to change over time, and the CSV is a quota sample of unknown method (Stage 9).

## Data sources
| | Source A: accidents | Source B: weather |
|---|---|---|
| What | US Accidents sample, `us_accidents_sample.csv` (20,000 rows, 47 columns; 5 cities: Charlotte, Dallas, Houston, Los Angeles, Miami; 2016-2021), supplied with the course | Open-Meteo **Historical Weather API** (`https://archive-api.open-meteo.com/v1/archive`), model `era5`, hourly, units F / mph / inch |
| How obtained | file given to the team; kept unmodified in `data/raw/` | 34 requests (one per city and year, plus one day of padding), saved unchanged in `data/raw/weather/` with `_manifest.json` |
| Licence (read on the source pages) | **CC BY-NC-SA 4.0** (Kaggle dataset page, "US Accidents (2016 - 2023)") | API data **CC BY 4.0** (open-meteo.com/en/licence); ERA5 reanalysis data originate from Copernicus Climate Change Service (C3S) |
| Attribution | Moosavi, Samavatian, Parthasarathy, Ramnath. "A Countrywide Traffic Accident Dataset", 2019. And: Moosavi, Samavatian, Parthasarathy, Teodorescu, Ramnath. "Accident Risk Prediction based on Heterogeneous Sparse Data: New Dataset and Insights", ACM SIGSPATIAL (27th), 2019 | Zippenfenig, P. (2023). Open-Meteo.com Weather API [Computer software]. Zenodo. https://doi.org/10.5281/ZENODO.7970649. "Weather data by Open-Meteo.com" (https://open-meteo.com/) |

Notes: the free Open-Meteo API is for non-commercial use (check their terms page if you reuse the project commercially).
CC BY-NC-SA 4.0 means non-commercial use, credit given, and derived material shared under the same licence.
**Check with the instructor whether the accidents CSV may be submitted/shared with the project**; the raw rows contain
precise coordinates and times of real accidents (see Stage 9).

## Project structure
```
Weather_Traffic_Project/
  README.md  AI_Use_Log.md  requirements.txt
  notebooks/Weather_Traffic_Analysis.ipynb   <- the whole analysis (Stages 0-9), runs top to bottom
  data/raw/            us_accidents_sample.csv (unmodified) and weather/ (34 API responses + manifest)
  data/processed/      every intermediate table written by the notebook
  reports/figures/     17 PNGs (final_1 ... final_4 are the report figures)
  reports/tables/      6 CSV result tables of Stage 7
  docs/                report_outline.md, presentation_outline.md, oral_exam_QA.md
```

## How to run
1. Python 3.13 (developed on 3.13.2). Create a virtual environment and install:
   ```
   python -m venv .venv
   .venv\Scripts\activate          (Windows)   or   source .venv/bin/activate
   pip install -r requirements.txt
   ```
2. Start Jupyter from the project folder and open `notebooks/Weather_Traffic_Analysis.ipynb`:
   ```
   jupyter notebook
   ```
3. **Kernel > Restart & Run All** (about 4 to 5 minutes on the development laptop with the weather files already saved; verified 89 of 89 code cells run, no errors, on 2026-12-12). The notebook finds the project root itself, uses relative paths, and a fixed seed (`SEED = 42`).
   * If `data/raw/weather/` already holds the 34 files, **no internet is needed**: the saved responses are read.
     Missing files are downloaded again (a pause between requests keeps within the API's limits).
   * Command-line alternative: `jupyter nbconvert --to notebook --execute --inplace notebooks/Weather_Traffic_Analysis.ipynb`.
4. Results appear in `data/processed/`, `reports/figures/` and `reports/tables/`.

## Notebook outline
0 Setup - 1 Data acquisition and provenance - 2 Weather data from Open-Meteo - 3 Integration (UTC alignment and merge) -
4 Data audit and cleaning - 5 Missing values and imputation - 6 Exploratory analysis - 7 Statistical analysis -
8 Final visualizations - 9 Ethics, limitations and responsible use.

## Reproducibility and integrity rules followed
* Raw files are never edited; the CSV SHA-256 is recorded and re-checked in Stage 4.
* Every merge/filter/imputation prints its row counts; unmatched accidents (2) are listed with the reason.
* Fixed random seed; tests (`assert`) after each important operation.
* AI-assisted code is marked `# AI-assisted`; see `AI_Use_Log.md`.

## Limits (short version, full discussion in Stage 9)
Five cities only; quota sample of unknown method; severity = traffic impact, not injury, and not consistent across years;
25 km reanalysis weather; wind speed imputed for 4.6% of accidents; cut-points for yes/no weather conditions were chosen
after exploration; associations, not causes.
