# 12-minute presentation outline (about 10 slides, roughly 70 seconds each)

| # | Slide | Time | Content and evidence |
|---|---|---|---|
| 1 | Title and question | 0:45 | "Is weather associated with how severe an accident is rated?" Associations, not causes |
| 2 | Data | 1:15 | 20,000 accidents, 5 cities, 2016-2021; Open-Meteo ERA5 hourly weather; 34 saved API responses; licences |
| 3 | Pipeline | 1:15 | Simple diagram: raw CSV -> UTC alignment -> merge (2 unmatched) -> clean -> impute wind -> analyse. All reproducible, seed 42 |
| 4 | What severity is | 1:00 | Traffic impact, 90% level 2, outcome = level 3-4 (10%) |
| 5 | Surprise: city and year | 1:30 | `final_1` heatmap: 0.1% to 68%. Why we compare within city-year |
| 6 | Correlations | 1:15 | `final_2`: tiny pooled, about zero within groups |
| 7 | Wet hours | 1:30 | `final_3`: odds ratio 1.29, uneven by city and period |
| 8 | Crude vs adjusted | 1:15 | `final_4`: wet and very humid survive; the rest do not |
| 9 | Limits and ethics | 1:30 | Quota sample, severity labels, 25 km weather, post hoc cut-points, privacy |
| 10 | Conclusion | 0:45 | One-sentence answer, one lesson (confounding can create or hide patterns), questions |

Tips: one message per slide; read every number from the figure; say "associated with", never "causes".
Rehearse slides 5 and 7: they are the ones examiners ask about.
