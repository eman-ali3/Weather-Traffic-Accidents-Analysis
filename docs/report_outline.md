# Report outline with evidence pointers (for the team to write; 8-10 pages)

This is **not report text**. Write the prose yourselves in your own words. For each section: what to say, and where the evidence is.
Every claim in the report must point to a notebook output, table or figure.

## 1. Introduction (about 0.75 page)
* Research question and why it matters (road safety and weather); state "associations only".
* Define `Severity` honestly: traffic **impact** (1-4), not injury. Evidence: Stage 1 and 9.2.

## 2. Data (about 1.5 pages)
* Source A: 20,000 accidents, 5 cities (Charlotte, Dallas, Houston, Los Angeles, Miami), 2016-2021, 47 columns, 24 kept. Licence CC BY-NC-SA 4.0, citations in README. Evidence: Stage 1 outputs.
* Source B: Open-Meteo Historical Weather API, ERA5 model, hourly, about 25 km grid, 34 requests, saved locally. Evidence: Stage 2 manifest; README.
* Why Open-Meteo was used instead of the station weather columns (precipitation missing not at random; visibility unavailable from the API, so the station column was used). Evidence: Stage 5.
* The sample is a quota sample (4,000 per city, round city-year sizes). Evidence: Stage 9.1 output.

## 3. Methods: preparation (about 1.5 pages)
* Time alignment: local time to UTC, nearest hour, daylight-saving cases not guessed, 2 of 20,000 unmatched. Evidence: Stage 3 report table and alignment test (correct vs wrong alignment).
* Cleaning: no true duplicates; 547 accidents share time and place (flagged, tested by removal); one impossible pressure value. Evidence: `data/processed/cleaning_log.csv`.
* Missing data: wind speed 4.6% imputed with KNN, chosen by hiding known values; precipitation not imputed. Evidence: Stage 5 comparison figure.
* Outcome definition: `high_severity` = Severity 3 or 4 (10.0%).

## 4. Results (about 3 pages)
* 4.1 Severity depends on city and year: figure `final_1_city_year_severity.png`. State the 0.1% to 68% range and the 2020 to 2021 drop.
* 4.2 Pooled correlations are tiny, within-group about zero: `final_2_correlations.png`, tables `spearman_pooled.csv`, `spearman_within_city_year.csv`.
* 4.3 Wet hours: `final_3_wet_hours.png`, `wet_vs_dry_odds_ratios.csv` (1.29; Dallas 1.75; 2020-2021 2.11; 2016-2019 1.09).
* 4.4 Crude vs adjusted: `final_4_crude_vs_adjusted.png`, `exposure_odds_ratios.csv`. Wet and very humid survive Holm; visibility, wind, hot, cold do not.
* 4.5 Robustness: removal of repeated reports (Stage 7.6).
* Optional supporting figures: `weather_vs_severity.png`, `severity_distribution.png`.

## 5. Discussion (about 1.5 pages)
* What the findings mean: modest, uneven, small compared with city and year differences.
* Possible explanations that the data cannot separate: real effect, traffic volume, reporting/labelling change in 2020-2021.
* Why continuous correlations and yes/no odds ratios give different answers (precipitation is mostly zeros).

## 6. Ethics and limitations (about 1 page)
* Quota sample, five cities, no snow; severity meaning; 25 km weather; imputation; post hoc cut-points; multiple testing; privacy (23 columns dropped; coordinates kept); responsible use. Evidence: Stage 9 and decision log 9.7.

## 7. Conclusion (about 0.5 page)
* Answer the question in one paragraph with numbers and the limits; one suggestion for future work (better severity definition, injury data, traffic counts, more cities, snow).

## 8. References and appendices
* The two dataset papers, Open-Meteo citation (see README); software versions (`requirements.txt`); AI use statement (`AI_Use_Log.md`).
