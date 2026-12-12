# Oral-exam practice questions (short model answers; use your own words)

**Data and design**
1. *Why Open-Meteo?* Free, no key, hourly historical weather for any coordinate, documented, CC BY 4.0. The ERA5 model gives gap-free data for 2016-2021.
2. *How did you match accidents to weather?* Convert local `Start_Time` to UTC with the `Timezone` column, round to the nearest hour, join on (City, hour_utc). 2 of 20,000 fell in a daylight-saving hour that is ambiguous or does not exist; we left them unmatched rather than guess.
3. *How do you know the alignment is right?* The accident file has its own airport temperature. It agrees much better with Open-Meteo after the UTC conversion than when local time is wrongly treated as UTC (Stage 3 table).
4. *What is the weather resolution?* About 25 km. Median distance accident to grid-cell centre 11.4 km; 3.3% over 25 km. Local showers can be missed, which pushes results toward zero.
5. *Why did you not use the station precipitation?* It is blank mostly when it was dry in 2016-2018 (missing not at random), so imputing it would be wrong. We used the API value.

**Cleaning and missing values**
6. *Did you remove duplicates or outliers?* No true duplicates. Impossible values (outside physical limits) become missing; extreme but possible values are kept (real storms). One pressure value was affected. 547 accidents share time and place; flagged and tested by removal.
7. *How did you impute wind speed and why that method?* 922 values (4.6%). We hid known values and compared mean and KNN imputation on the hidden cells, with separate tuning and final random seeds, so the choice is evidence-based. Results with observed values only agree.

**Outcome and analysis**
8. *What is `Severity`?* An effect on traffic (delay), not injury. 1-4, with 90% at level 2. We use `high_severity` = 3 or 4 (10.0%).
9. *Why compare within city and year?* Severity ratings range from 0.1% to 68% (share rated 3-4) between city-year cells, more than any weather effect. Pooling lets this confound the comparison; Simpson's paradox examples are in Stage 6.
10. *Why Spearman and not Pearson?* Severity is ordinal and precipitation is mostly zeros; Spearman uses ranks and needs no straight-line or normality assumption.
11. *What is the Holm correction?* We run several tests (5 correlations, 6 conditions). Holm adjusts the p-values so the chance of at least one false alarm per family stays at 5%.
12. *Explain the odds ratio 1.29.* Within the same city and year, the odds of an accident being rated 3-4 are 29% higher in wet hours than dry hours (95% interval 1.11 to 1.49). If 9.2% of dry-hour accidents are high severity, about 11.6% would be in wet hours. It is an association.
13. *Why do correlations show nothing but odds ratios do?* Rain is mostly zero, so a rank correlation across the whole range is a weak tool for a "rain or no rain" effect. They ask different questions.
14. *What is the Cochran-Mantel-Haenszel test?* It combines many 2x2 tables (one per city-year) into one odds ratio and test, comparing like with like. We wrote it by hand and tested it on a small case.

**Limits and ethics**
15. *Can you say weather causes more severe accidents?* No. Traffic volume, time of day and reporting differ between wet and dry hours and were not measured.
16. *Which result is least trustworthy?* The 2020-2021 jump (OR 2.11): in the same years severity labels changed sharply, so a recording change cannot be ruled out. Also, the cut-points were chosen after exploration.
17. *Is your sample representative?* No. Exactly 4,000 per city, round city-year sizes (a quota sample), five cities, almost no snow (18 accidents with a snow or wintry-mix station condition).
18. *Privacy?* No personal data about people, but precise coordinates and times can identify an accident. We dropped 23 columns (e.g. `Description`, `Street`, `Zipcode`), do not redistribute raw rows, and report aggregates.
19. *How did you use AI?* See `AI_Use_Log.md`: the AI drafted code and text, we verified outputs; the report is written by us. Be ready to explain every cell.
20. *If you had more time?* More cities and years, snow regions, traffic counts, a model with several variables at once (with care for overfitting), and a dataset with a consistent severity definition.
