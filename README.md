# QuickBite Delivery Analytics

End-to-end analysis of a messy food-delivery dataset: about 194,000 orders from four Pakistani cities (Lahore, Karachi, Islamabad, Peshawar) over 12 months. The data is dirty and misleading, and three managers each have a chart arguing for a different budget decision. This project cleans the data, tests each claim, and ends with a two-page memo for the CEO.

## The three proposals tested

| Proposal | Claim | What the data says |
|---|---|---|
| Triple the promo budget | Promo orders get higher ratings | **Contradicted.** The national gap (+0.17 stars) is a Simpson's paradox. Inside every city, promo orders rate about 0.11 stars lower. Islamabad has both the highest ratings and the heaviest promo use. |
| Hire 30% more riders in Lahore | Delivery times are out of control | **Not supported.** Lahore is slower in raw minutes only because its trips are longer. Against the promised ETA, on-time rate and workload per rider it matches the other cities. |
| Roll out the new app design | The April release was a success | **Contradicted for Android.** A payment bug in v5.0.0 (10 April to 13 May) cost about 680 orders, roughly PKR 2M. iOS was unaffected. |

## What the analysis covers

- **Data audit and cleaning:** 7 problems found and fixed, each logged in `q1_cleaning_log.csv`:
  - 1,733 duplicate rows
  - 14 spellings for 4 cities
  - 8,358 Karachi timestamps stored in UTC instead of local time
  - 1,000 order values stored x100
  - 382 placeholder delivery times of 999 minutes
  - 368 negative delivery times
  - 3,353 iOS ratings of 0 that mean "not rated"
- **Distributions:** skewed delivery times and log-normal order values, restaurant revenue concentration (Gini 0.60, top 20% of restaurants earn 63%), and selection bias in ratings (late customers rate less often).
- **Time patterns:** growth of about 21%, a Friday prayer dip, Ramadan demand shifting from lunch to iftar and sehri, and incident detection (weekly data catches the Android bug that monthly data hides).
- **Confounding:** Simpson's paradox, tips vs delivery time with a causal diagram, a correlation matrix with three kinds of misleading correlation, and overplotting alternatives.
- **Operations:** a city comparison, fog (Lahore +3.7 minutes), a rain threshold near 10 mm, and rider fatigue. Lateness is flat for a rider's first 6 orders of the day, then rises about 1.5 minutes per extra order, even after controlling for hour of day and rider.
- **Chart critique:** three misleading slides recreated and corrected side by side.
- **Decision memo:** `q1_memo.pdf`, two pages with four figures.
- **Interactive view:** a Plotly explorer with a city dropdown and a month slider.

## Files

```
q1_analysis.ipynb      main notebook (outputs saved, so the charts show on GitHub)
q1_memo.pdf            two-page memo to the CEO
q1_cleaning_log.csv    one row per cleaning decision, with rows affected
q1_figures/            memo figures (200 dpi)
data/                  put the four CSV files here (see below)
```

## Run it

```bash
pip install pandas numpy matplotlib seaborn scipy statsmodels plotly reportlab pypdf
jupyter notebook
```

Open `q1_analysis.ipynb` and choose **Restart & Run All**. Paths are relative to the notebook folder. `reportlab` is only needed to regenerate the memo PDF.

### Data

The notebook reads these files from `data/`, which are not included in this repository:

- `orders.csv`
- `restaurants.csv`
- `riders.csv`
- `weather_daily.csv`

## Tools

Python, pandas, NumPy, Matplotlib, seaborn, SciPy, statsmodels (STL decomposition, regression), Plotly and ReportLab.
