# Small business loan defaults

The default gap fell from 12.83 to 1.33 percentage points after comparing loans with a similar mix of approval years and terms.

**Team of four** | [Open interactive dashboard](https://paras-an.github.io/sba_loan_default_analysis/) | [Read the PDF](docs/SBA_Report.pdf) | [Analysis notebook](notebooks/SBA_Loan_Default_Analysis.ipynb)

**Analysis and tools** · Python with pandas and Matplotlib for loan analysis and visualisation.

**Interactive dashboard** · HTML for structure, CSS for layout and styling, and JavaScript for charts and filters.

![Dashboard showing annual defaults and the recession comparison](docs/preview.png)

## The question

Did small business loans estimated to end during the Great Recession have unusually high default rates? A lender comparing two loan books needs to know how much of the difference reflects the loans in each book.

## Findings

* Of 846,235 loans, 148,195 were charged off (17.51%).
* The 2007 fiscal year cohort had the highest rate (42.8%). The lowest was 1993 (1.9%).
* Among loans with terms below 240 months, the recession group recorded 32.29% against 19.46% outside the window. Reweighting raised the outside rate to 30.96%.
* Loans up to $25,000 recorded 27.5%, compared with 8.6% above $500,000.

## Method

Python and pandas clean dates, outcomes and amounts. We estimate end dates using 30 days per month. Within each approval year and term band, we apply the outside default rate to the number of loans inside the window. Matplotlib plots annual rates.

## Problems and solutions

* Missing outcomes could dilute rates. We removed them before defining a default.
* A raw comparison mixed different loan terms. We restricted both groups to terms below 240 months and checked that every comparison group had observations outside the window.
* **Added after the original project.** Excluding 799 unusual records gave a 1.40 point gap. Finer term bands gave 2.44 points. The dashboard lists both checks alongside the main estimate.

## Limitations

Only 4,240 of 22,234 defaults in the recession group were charged off during December 2007 to June 2009. Recorded terms may reflect outcomes. Recent cohorts had less follow up. Industry was unknown for 21.4% and location undefined for 34.8%. These are descriptive associations.

## Explore or reproduce

* [Method and validation](docs/method.md) explains the comparison, exclusions and checks.
* [Sensitivity results](outputs/tables/sensitivity.csv) show how the estimate changes.
* [Data guide](data/README.md) describes the input and exported fields.

## Dashboard controls

Select a coin stack to inspect a year. Switch from All loans to Similar loans to see the gap after adjustment. The loan explorer filters by approval year, industry and amount. The map always shows the full sample. Select a state for its loan count and default rate.

## Run locally

Download the repository and open `docs/index.html` in a browser. No server is needed. To regenerate it, follow [data instructions](data/README.md), install dependencies with `python3 -m pip install -r requirements.txt`, open `jupyter lab` from the repository root and run the notebook in order.

## Credits

Original analysis by a team of four. Portfolio maintained by Paras Yadav. National SBA data via Kaggle, documented by Li, Mickel and Taylor (2018). Data rights remain with the source.
