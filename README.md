<div align="center">

<img src="docs/media/portfolio-banner.svg" alt="Driver vs Car — The Science of Speed" width="100%">

**Speed is measurable. Performance is complex.**

![Python](https://img.shields.io/badge/Python-5B2A86?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-BB2879?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-5B2A86?style=for-the-badge&logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-BB2879?style=for-the-badge&logo=scipy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-5B2A86?style=for-the-badge&logo=jupyter&logoColor=white)

[![Explore notebooks](https://img.shields.io/badge/EXPLORE_NOTEBOOKS-EC4899?style=for-the-badge)](#06--explore-the-research)
[![Original project](https://img.shields.io/badge/ORIGINAL_PROJECT-5B2A86?style=for-the-badge&logo=github&logoColor=white)](https://github.com/NigelXheri/f1-driver-vs-car)

[Overview](#01--beyond-the-stopwatch) · [Dataset](#02--the-dataset) · [Race pace](#04--what-determines-race-pace) · [Career analysis](#05--the-science-of-a-drivers-career) · [Notebooks](#06--explore-the-research) · [Authors](#11--project-authors)

</div>

---

## 01 / Beyond the Stopwatch

Formula 1 performance reflects the interaction of driver ability, machinery, circuit characteristics and race conditions.

This collaborative data science project investigates those relationships using historical lap timings and driver career records. It combines exploratory data analysis, feature engineering, statistical inference and visualization to understand measurable performance patterns.

The research follows two complementary directions: **race performance** and **driver career progression**. Rather than assigning a percentage of performance to the driver or the car, it examines associations and the limits of the available evidence.

## 02 / The Dataset

<div align="center">

| Lap timings | Observed seasons | Observed races |
| :---: | :---: | :---: |
| **639,293** | **31** | **588** |
| **149 drivers** | **42 circuit IDs** | **577,990 selected pace laps** |

*Snapshot: March 10, 1996 – November 8, 2026. The final season is partial.*

</div>

| Input | Purpose |
| --- | --- |
| Lap timings | Individual driver-lap observations |
| Race results | Constructor affiliation, points and finishing positions |
| Race calendars | Dates and circuit identifiers |
| Circuit metadata | Length, turn count and circuit type |
| Pit stops | Identification of matched pit-stop laps |

These counts describe observed coverage, not a guarantee of complete historical records.

## 03 / From Raw Data to Research

```mermaid
flowchart TD
 A[Data collection] --> B[Data quality assessment]
 B --> C[Data preparation and feature engineering]
 C --> D[Race performance analysis]
 C --> E[Driver career analysis]
 D --> F[Visualization and interpretation]
 E --> G[Statistical inference]
 G --> F
 classDef plum fill:#2A1235,stroke:#8B5CF6,color:#FBCFE8
 classDef pink fill:#5B2A86,stroke:#EC4899,color:#FBCFE8
 class A,B,C plum
 class D,E,F,G pink
```

### Data quality assessment

| Check | Recorded result |
| --- | ---: |
| Exact duplicate records | 0 |
| Repeated lap keys | 0 |
| Unusable timing durations | 0 |
| Races with conflicting metadata | 0 |
| Missing race start times | 150,951 |
| Missing lap positions | 16 |

Timing strings were converted into numeric seconds without discarding the original values. Missing values were retained rather than artificially filled.

### Race pace filtering

The exploratory pace sample excludes first laps, matched pit-stop laps, candidate mass-delay race-laps and observations outside ±20% of the race median.

**577,990 of 639,293 observations retained (90.41%).**

Candidate mass delays are flagged when at least five drivers and at least half of those observed on the race lap record timings more than 100% above the race median. These selection rules are heuristics, not confirmed labels for interruptions.

## 04 / What Determines Race Pace?

### A — Circuit characteristics

The analysis aggregates race medians at circuit level and normalizes timings by circuit length where appropriate.

| Comparison | Pearson correlation |
| --- | ---: |
| Circuit length vs absolute lap time | **0.756** |
| Turn count vs seconds per kilometre | **0.087** |

| Circuit type | Median seconds/km |
| --- | ---: |
| Permanent | 17.945 |
| Street | 18.149 |

Street circuits recorded approximately 1.14% higher median seconds per kilometre. Statistical significance was not established for this contrast.

<div align="center">
<img src="src/result_showcase_website/assets/03_lap_time_analysis-cell-10-0.png" alt="Original notebook scatterplot: circuit length against median lap time" width="80%">
<p><em>Original saved circuit-analysis figure.</em></p>
</div>

### B — Driver performance

Teammates are matched by constructor, race and lap number. The overall median absolute difference across **242,133 matched lap pairs** is **0.611 seconds**, before the additional five-second gap restriction used in season comparisons.

| Selected 2024 comparison | Median advantage of first driver |
| --- | ---: |
| Verstappen vs Pérez | 0.564 s |
| Norris vs Piastri | 0.212 s |
| Russell vs Hamilton | 0.013 s |

The season charts retain pairs with an absolute gap of at most five seconds and drivers with at least 100 paired laps. Matching teammates reduces some differences in machinery but does not isolate driver skill from tyres, setup, traffic or strategy.

### C — Constructor performance

Each lap is compared against the median across drivers in the same race and lap number. Results are aggregated by driver-race and then constructor-race.

| Constructor | 2024 median relative pace | Eligible races |
| --- | ---: | ---: |
| McLaren | **−0.930%** | 24 |
| Ferrari | −0.759% | 24 |
| Red Bull | −0.682% | 21 |
| Mercedes | −0.522% | 23 |
| Aston Martin | +0.203% | 20 |
| Haas | +0.273% | 23 |
| Alpine | +0.372% | 20 |
| Williams | +0.406% | 19 |
| RB | +0.420% | 21 |
| Sauber | +0.779% | 22 |

Negative values indicate faster relative pace. McLaren leads this descriptive metric, but teams have different eligible race samples. These results represent the combined driver–car–team package.

### D — Race progression

Lap times are normalized against each driver's median selected lap time in the same race. The analysis retains drivers who reached at least 90% of the recorded race distance in laps.

| Race phase | Median relative lap time |
| --- | ---: |
| 0–10% | +1.432% |
| 10–20% | +0.940% |
| 20–30% | +0.539% |
| 30–40% | +0.266% |
| 40–50% | +0.049% |
| 50–60% | −0.168% |
| 60–70% | −0.456% |
| 70–80% | −0.650% |
| 80–90% | −0.827% |
| 90–100% | −0.742% |

Selected laps generally become faster as races progress. Fuel load, tyre changes, traffic and strategy are possible explanations, but their individual effects are not established.

## 05 / The Science of a Driver's Career

<div align="center">

| Initially selected | Available drivers | Early/later comparison |
| :---: | :---: | :---: |
| **20** | **15** | **12** |

</div>

Seasonal features include average age, elapsed career year, points-based rank, wins, podiums, win rate and podium rate. All complete seasons tied at a driver's best recorded rank are retained. Partial 2026 is excluded from the career comparisons.

### Age at peak performance

| Best recorded rank | Drivers | Mean driver-level peak age |
| --- | ---: | ---: |
| First | 10 | 28.347 years |
| Second or third | 5 | 27.278 years |

<div align="center">
<img src="src/result_showcase_website/assets/02_driver_career_eda-cell-43-0.png" alt="Original driver career ranking heatmap" width="90%">
<p><em>Original saved driver-career figure.</em></p>
</div>

### Experiment A — Welch's independent two-sample t-test

Does average peak age differ between the two groups?

| Statistic | Recorded value |
| --- | ---: |
| Mean difference | 1.069 years |
| t-statistic | 0.726 |
| Two-sided p-value | 0.4832 |
| 95% confidence interval | −2.179 to +4.317 years |
| Significance threshold | 0.05 |

**Decision:** Do not reject the null hypothesis. The sample provides insufficient evidence of a difference in average peak age.

### Experiment B — Early career versus later career

The first three observed participation seasons are compared with subsequent seasons for drivers with debut coverage. Spearman rank correlation and permutation testing with Holm correction assess the two prespecified relationships.

| Comparison | Spearman ρ | Permutation p | Holm-adjusted p |
| --- | ---: | ---: | ---: |
| Early mean rank vs later mean rank | 0.5804 | 0.0527 | 0.1054 |
| Early mean rank vs later best rank | 0.1418 | 0.6596 | 0.6596 |

Neither adjusted p-value is below 0.05. A moderate association in the first comparison does not establish reliable predictive performance.

## 06 / Explore the Research

| Notebook | Research focus |
| --- | --- |
| [00 — Dataset construction](notebooks/00_build_dataset_csvs.ipynb) | Flattening raw lap records into CSV |
| [01 — Lap times EDA](notebooks/01_lap_times_eda.ipynb) | Coverage, quality checks and timing distributions |
| [02 — Lap performance](notebooks/02_lap_performance.ipynb) | Circuit characteristics, teammates, constructors and race phases |
| [02 — Driver career EDA](notebooks/02_driver_career_eda.ipynb) | Feature engineering, peak performance and hypothesis testing |
| [03 — Lap time analysis](notebooks/03_lap_time_analysis.ipynb) | Consolidated exploratory pace findings |

Notebook 03 summarizes the lap-performance research; it is not an independent replication.

## 07 / Technology Stack

| Area | Technologies |
| --- | --- |
| Programming | Python |
| Data manipulation | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Statistical inference | SciPy |
| Research environment | Jupyter Notebooks |
| Version control | Git, GitHub |

## 08 / Run the Research Showcase

The project includes a static website for exploring the saved findings. From a terminal:

```bash
git clone https://github.com/sarapetro/f1-driver-vs-car.git
cd f1-driver-vs-car
python -m http.server 8000 --bind 127.0.0.1 --directory src/result_showcase_website
```

Open **http://127.0.0.1:8000**. Use `python3` if required by your environment.

To explore the Python analysis, open the linked notebooks in Jupyter with the required libraries and datasets available. The stored outputs can be inspected without rerunning the research.

## 09 / Research Limitations

- Historical circuit layouts may differ from the metadata snapshot.
- Observational comparisons cannot causally separate driver skill, car design and race conditions.
- Pit-stop records are available from 2011 onward; missing earlier records do not imply no stop occurred.
- Career analysis uses a small selected cohort, with incomplete early-career coverage for some drivers.
- The partial 2026 season is excluded from peak and early/later career comparisons.
- Reconstructed points-based ranks may differ from official standings, including Sprint points and tie-break rules.
- Notebook 01 exports `lap_times.csv`, whereas the later pace notebooks expect `lap_times_cleaned.csv`. Review the input/output paths before attempting an end-to-end rerun.

All numerical results above come from saved notebook outputs. The analyses have not been rerun for this portfolio README.

## 10 / Conclusion

Formula 1 performance cannot be reduced to a single variable.

The research reveals measurable patterns across circuit characteristics, teammates, constructors and race phases. Career analysis also shows considerable variation in when drivers achieve their strongest recorded results.

The findings provide descriptive insight, not a causal division of performance between driver and car.

---

## 11 / Project Authors

**Nigel Xherimeja · Sejbi Koromani · Sara Petro**

Collaborative Formula 1 data-analysis project. This repository is a personal portfolio fork of the original group project.

[Original group project](https://github.com/NigelXheri/f1-driver-vs-car)

<div align="center">
<img src="docs/media/portfolio-footer.svg" width="100%" alt="THE SCIENCE OF SPEED — Research beyond the race result. Portfolio by Sara Petro">
</div>
