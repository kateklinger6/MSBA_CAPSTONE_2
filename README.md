# Finding Tomorrow's Major Donors: PBS Utah Donor Prediction

**Kate Klinger · MSBA Capstone (IS 6813), University of Utah · Fall 2026**

In 2025 Congress cut federal funding for public broadcasting, which left PBS Utah about **\$2 million a year short**. Donors who give **\$1,200 or more a year** make up less than half a percent of donors but a large share of revenue. I built a model that ranks PBS Utah's 145,000 smaller and lapsed donors by how likely each one is to become a major donor next year. On years the model never saw, **its top 1,000 donors include 77% of the people who actually became major donors**. Sorting by last year's gift, the simple rule staff could use today, gets 69%. Among donors who have **never** given at the major level, where staff need the most help, the model raises the share found from 49% to 58%.

| Notebook | What it covers | View |
|---|---|---|
| Exploratory data analysis | Data quality, defining the target, leakage, engagement signals, simple baselines, testing the problem statement | [Rendered report](https://htmlpreview.github.io/?https://github.com/kateklinger6/MSBA_CAPSTONE_2/blob/main/notebooks/EDA_Individual_Kate_Klinger.html) · [Source](notebooks/EDA_Individual_Kate_Klinger.qmd) |
| Modeling | Features, time-based backtest, models vs. baselines, significance test, calibration, drivers, robustness checks, FY2026 prospect queue | [Rendered report](https://htmlpreview.github.io/?https://github.com/kateklinger6/MSBA_CAPSTONE_2/blob/main/notebooks/Modeling_Individual_Kate_Klinger.html) · [Source](notebooks/Modeling_Individual_Kate_Klinger.qmd) |

Both notebooks are **my individual work**, not the team's group submissions. They are written in Quarto (Python), and each rendered report has a table of contents, commented code, and an interpretation after every result.

---

## Business problem

PBS Utah's development officers can personally cultivate about 1,000 donors a year (eight portfolios of 125). Until now there has been no data-driven way to choose those 1,000 from a donor file of more than 140,000. The goal is a **ranked prospect list** that puts officer time where it is most likely to turn a \$250 or \$600 donor into a \$1,200+ donor. The list also has to show *why* each donor is on it, so staff will trust it and act on it.

## Business value

- **More major donors from the same officer time.** At a list of 1,000, the model finds about 8 more of every 100 future major donors than the current-practice rule. Each is a donor giving at least \$1,200 a year, often for many years.
- **It finds donors staff don't already know.** The baselines pick out the \$600 donors that officers are already watching. The extra converters the model finds are mostly **\$100–250 donors** with a soft credit, a long giving record, or a major gift years ago. Those are exactly the people a sort on current giving misses.
- **A plan staff can use.** The output is a working queue. An *Immediate priority* group (ranks 1–1,000) comes with each donor's probability, a likely giving tier, and their top three reasons for being on the list. A *Long-term nurture* watch list (ranks 1,001–5,000) comes with an expected range of converters (about 74–82 for FY2027) that staff can plan around.
- **Money not spent on dead ends.** Passport streaming data and solicitation counts added nothing once giving history was known, so PBS Utah does not need to build data pipelines for them to support this model.

## Results

![Share of next-year converters captured by list size](images/recall_by_list_size.png)

*Held-out test years FY2024–25. At the officer-capacity line (K = 1,000), all three models beat every rule-based baseline. Logistic regression, LightGBM and an ensemble are nearly identical.*

| Method (test years, K = 1,000) | Recall: all eligible donors | Recall: never-major donors | PR-AUC |
|---|---|---|---|
| **Regularized logistic regression (recommended)** | **77%** | **58%** | **0.29** |
| 3-year total giving | 73% | — | 0.10–0.17 |
| Prior-year giving (current-practice rule) | 69% | 49% | 0.10–0.17 |
| Random list | ~1% | ~1% | — |

- The gain over prior-year giving is **statistically significant**: 14 vs. 2 discordant converters in an exact paired (McNemar) test, p = 0.004.
- **LightGBM and an ensemble did no better**, so I recommend the simpler, explainable logistic model.
- **Probabilities are well calibrated** across the list, so the expected number of converters is a number staff can plan with.

![What drives the predictions](images/model_drivers.png)

*Both models agree that giving history drives the prediction: the band of last year's gift, the largest single gift, years of giving, and a past major year. Engagement measures barely register.*

## My individual contribution

I did all of the work in this repository:

- **Built the analysis dataset from nine raw tables.** I found and removed defective duplicate records, reconciled legacy and current gift systems, and built a donor × fiscal-year panel of giving, recency, soft-credit, solicitation and Passport features.
- **Defined the target and the eligible population**, including lapsed donors. Lapsed donors are 75% of eligible donor-years but only 8% of converters, so I report results for each segment separately.
- **Caught data leakage.** Several snapshot fields (the sustainer flag, giving group, major-donor class and University of Utah dollar fields) are rebuilt from future PBS giving, so I excluded them.
- **Tested the project's own success target against the data.** Simple sorting rules already beat the original goal (25% of converters in the top 10%) by a wide margin: 84% recall. I proposed a stricter target instead: beat the best baseline at the 1,000-donor list size officers can actually work.
- **Designed a rolling-origin backtest** in which every prediction uses only data available on its date. I tuned on FY2022–23 and kept FY2024–25 untouched for the final test.
- **Compared models against baselines** with a paired significance test, a calibration check, robustness checks (officer contact, the FY2026 donation surge) and a demographic coverage audit, then **scored the FY2026 prospect queue**.
- **Wrote a combined data dictionary** covering every variable in all nine tables, with a use / drop / leaks status for each ([`docs/data_dictionary_combined.md`](docs/data_dictionary_combined.md)).

## Interview talking points

1. **Validating with time, not random splits.** Random cross-validation would have let the model learn from the future. I explain how the rolling-origin design and feature cut-off dates prevent leakage, and how I found the UofU fields leaking future giving.
2. **Beating the right baseline.** The original success target looked ambitious but was already met by sorting on last year's gift. Reframing success as "beat the best simple rule at a realistic list size" made the project honest and gave it a real bar to clear.
3. **Why the simple model won.** With about 60 converters a year and a mostly additive signal, LightGBM had nothing extra to learn. I chose the model staff can understand and that explains each donor's ranking.
4. **Rare outcomes and noise.** With 0.05% positives, I used recall at K, PR-AUC, lift and a paired test rather than accuracy or ROC-AUC. I also warn that differences of a few points between years fall within the noise.
5. **Negative results are results.** Passport viewing *looked* predictive in the EDA. Once giving level was held fixed, the effect disappeared. That finding saves the client data-engineering work.
6. **What I'd do next.** More than half of past converters had been contacted by an officer. So the next step is an **uplift model**, ranking donors by how much contact *changes* their chance of converting, not just by how likely they are to convert.

## Challenges and lessons learned

- **Messy, multi-system data.** Gifts came from two systems with different keys, and some records were defective copies of real ones. Most of the project's value came from getting the donor-year panel right before any modeling.
- **Leakage hides in plausible fields.** Fields that looked like strong predictors, such as the UofU dollar amounts and the sustainer flag, turned out to be rebuilt from the giving we were trying to predict.
- **Questioning the brief.** Checking the problem statement against the data changed the success metric, the number of giving tiers (from five to two or three) and the time windows the data can support.

## Limitations

- The data are synthetic, and some patterns (gifts clustered at \$600 and \$1,200) may be sharper than in real data.
- Each test year has only 49–88 converters, so results should be read across years rather than from any single year.
- A 3-year model cannot be backtested yet, and giving tiers above \$2,000 are not reliably predictable.

## Tools

Python (pandas, NumPy, scikit-learn, LightGBM, SciPy, matplotlib, seaborn) · Quarto · Git/GitHub

## Repository contents

```
notebooks/
  EDA_Individual_Kate_Klinger.qmd / .html        individual EDA (source + rendered report)
  Modeling_Individual_Kate_Klinger.qmd / .html   individual modeling (source + rendered report)
docs/
  data_dictionary_combined.md / .csv             every variable in all nine tables, with use / drop / leaks status
images/                                          figures used in this README
```

## Reproducing the analysis

The course data (synthetic) are **not stored in this repo**. They are at https://github.com/jefftwebb/donor_prediction_capstone_project, and the large tables use Git LFS:

```bash
git clone https://github.com/jefftwebb/donor_prediction_capstone_project.git
cd donor_prediction_capstone_project && git lfs pull
```

Copy or symlink its `tables/` folder to `data/tables/` in this repo, or edit `DATA_DIR` in the notebooks. Rendering requires [Quarto](https://quarto.org) and Python with `pandas numpy matplotlib seaborn scipy scikit-learn lightgbm jupyter`, plus about 10 GB of RAM. The modeling notebook takes about 5 minutes and writes the scored queue to `data/outputs/`, which is not committed.

```bash
cd notebooks
quarto render EDA_Individual_Kate_Klinger.qmd
quarto render Modeling_Individual_Kate_Klinger.qmd
```

## Project team

Group project with Erin Bednarik, Benjamin Hogan and Samantha Huang, sponsored by PBS Utah (Jason Hoggan and Natalie Benoy).
