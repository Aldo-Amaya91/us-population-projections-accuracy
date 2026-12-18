# How Accurate Were the 2017 U.S. Population Projections?

**A data wrangling project that gathers, cleans and combines two U.S. Census Bureau datasets with Python, pandas, Matplotlib, seaborn and SQLite.**

The U.S. Census Bureau's 2017 National Population Projections described how the U.S. population was expected to grow over the following decades, based on assumptions about births, deaths and migration. Since then, the country has gone through a new census and a pandemic. This project compares those projections with the Bureau's latest official estimates (Vintage 2025) to measure how far they were from the population that the estimates show for 2020–2025.

## Main result

The 2017 projections held up well overall: **they overestimated the U.S. population by only 0.3% to 1.0% a year between 2020 and 2025**, and the gap peaked in 2022 instead of growing year after year. The total hides larger misses: **children under 5 were overestimated by up to 12.8%**, and **Hispanic population growth was 2.7 points higher than projected**.

## Key findings

### 1. The projections ran slightly above the estimates every year

The gap ranged from 1.1 million people in 2020 to 3.3 million in 2022. The vertical axis does not start at zero on purpose: next to a population of more than 330 million, a gap of 1 to 3 million would be almost invisible on a scale from zero, and both lines would look flat. The trade-off is that the gap looks larger than it is. In relative terms, the error peaked at 1.0% in 2022, narrowed to 0.6% in 2024 and rose slightly to 0.7% in 2025.

![Line chart of the 2017 projections against the official estimates of the U.S. population for 2020–2025, with the largest gap, 3.3 million people, in 2022](images/projected_vs_estimated.png)

### 2. The largest misses were at the youngest and oldest ages

Most age groups stayed within ±2% every year, but the projections overestimated children aged 0–4 (by 6.8% in 2020, rising to 12.8% in 2025) and people aged 85 and over (by 5.8% to 8.0% every year). Possible explanations are fewer births than assumed and higher mortality among the oldest people during the pandemic years, but these data cannot confirm the causes.

![Heatmap of the projection error by age group and year, with the largest errors for ages 0–4 and 85 and over](images/projection_error_by_age_group.png)

### 3. Hispanic growth was underestimated

Between 2020 and 2025, the projections came close on the growth of the Black alone population (4.9% projected against 4.4% estimated) but fell short on Hispanic growth (9.9% against 12.6%). The groups follow the Census Bureau's categories and overlap, since Hispanic people can be of any race, so each group is compared separately.

![Grouped bar chart of population growth between 2020 and 2025, projected against estimated, for the total, Black alone and Hispanic populations](images/growth_by_group.png)

## Data challenges

- **An API that only returned the base year.** The Census Data API only returned 2016 for the 2017 projections, so I downloaded the projections file manually and gathered the six estimate files with a `requests` loop.
- **Totals mixed with single ages.** The estimates store the total of all ages as `AGE = 999` (36 rows), which would count the population twice. I removed these rows after checking that the single ages add up exactly to them.
- **Monthly data and short-term projections.** The estimates are monthly, and from August to December 2025 they are short-term projections, not estimates (510 rows). I kept July of each year, the reference date of the projections.
- **Variables in the column headers.** Age was spread across 101 columns in the projections (`POP_0` to `POP_100`), and group and sex were combined in 72 column names in the estimates (such as `BA_MALE`). I reshaped both tables so that each variable forms a column.
- **Two coding systems.** The projections code sex, race and Hispanic origin as numbers, while the estimates use abbreviations in the column names. I translated both into the same labels before merging them, and validated every cleaning step with `assert`.

## Questions

1. How closely did the 2017 projections match the official estimates of the U.S. population in 2020–2025, and did the gap grow over time?
2. Which age groups did the 2017 projections overestimate or underestimate the most?
3. How closely did the 2017 projections anticipate the growth of the Black and Hispanic populations between 2020 and 2025?

## Recommendation

For anyone using these projections today: start from the latest official estimates, and treat the assumptions about births, the oldest ages and migration with extra caution, because that is where the projections missed the most.

## Limitations

The Vintage 2025 estimates are also estimates, so the gaps measure the distance between two official figures, not the exact error against reality. The comparison covers six years and three population groups, the oldest ages are grouped in a single 100+ category, and the 2020 Census changed how race and Hispanic origin are reported, which may affect the comparison by group. The notebook covers these and other limitations.

## Approach

1. **Gather:** downloaded the 2017 National Population Projections manually and the Vintage 2025 monthly population estimates programmatically.
2. **Assess:** identified two data quality issues and two tidiness issues, each checked visually and programmatically.
3. **Clean:** fixed each issue on copies of the raw data and combined both datasets into one table of 3,636 rows and 6 variables (year, group, sex, age, projected and estimated population).
4. **Store:** saved the raw and cleaned data as CSV files and in a SQLite database.
5. **Analyze:** created the age group, the gap and the error as a percentage of the estimate, and answered three questions with charts designed following *Storytelling with Data*.

## Repository structure

```
├── us_population_projections_accuracy.ipynb   # gathering, assessment, cleaning and analysis
├── data/
│   ├── np2017_d1_mid.csv                        # 2017 projections, main series (downloaded manually)
│   ├── nc-est2025-alldata-r-file*.csv           # Vintage 2025 monthly estimates, six files (2020–2025)
│   └── cleaned_data_population.csv              # final dataset: 3,636 rows and 6 variables
├── images/                                      # charts shown in this README
└── requirements.txt
```

Running the notebook also creates `raw_data_projections.csv`, `raw_data_estimates.csv` and `population.db` in `data/`. They are not included in the repository.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook us_population_projections_accuracy.ipynb
```

Then run all cells. The data paths are relative to the repository, and the notebook downloads the estimate files from the Census Bureau only if they are missing from `data/`.

## Data sources

- [2017 National Population Projections Datasets](https://www.census.gov/data/datasets/2017/demo/popproj/2017-popproj.html), U.S. Census Bureau: main series by single year of age, sex, race and Hispanic origin (`np2017_d1_mid.csv`).
- [National Population by Characteristics: 2020–2025](https://www.census.gov/data/datasets/time-series/demo/popest/2020s-national-detail.html), U.S. Census Bureau: Vintage 2025 monthly estimates by age, sex, race and Hispanic origin (NC-EST2025-ALLDATA).

This project was completed as part of the Udacity Data Analyst Nanodegree (project: Real World Data Wrangling with Python).

## Tools

Python 3.10, pandas, NumPy, Matplotlib, seaborn, requests, SQLite and Jupyter Notebook.

## Author

Aldo Amaya
