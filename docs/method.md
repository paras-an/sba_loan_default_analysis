# How to read the loan comparison

[Project overview](../README.md) | [Notebook](../notebooks/SBA_Loan_Default_Analysis.ipynb) | [Results](../outputs/tables/sensitivity.csv)

## Which loans count?

| Step | Rows retained | Reason |
| :--- | ---: | :--- |
| Read the national file | 899,164 | One row per loan record |
| Require a recorded outcome | 897,167 | Missing outcomes cannot be classified as repaid |
| Limit approval fiscal years to 1990 through 2010 | 847,980 | Keep the original study period |
| Require a disbursement date | 846,235 | Estimate the end date |

The default rate is the number of recorded charge offs divided by the number of retained loans. The dashboard uses counts to recompute rates when filters change. Averaging subgroup percentages would give small groups too much weight.

## Why are there two outside rates?

The estimated end date equals disbursement plus 30 days per recorded month. The window runs from 1 December 2007 through 30 June 2009 inclusive. All 68,856 loans inside this window have terms below 240 months.

Including all 777,379 loans outside the window gives a 16.2% default rate. Restricting the outside group to the 636,716 loans below 240 months raises this to 19.5%. This is the unadjusted comparison used in the headline.

## How does adjustment work?

1. Split both groups by approval fiscal year and recorded term. The original bands cover 0 to 36, 37 to 60, 61 to 84 and 85 to 239 months.
2. Compute the outside default rate within each combination.
3. Multiply that rate by the corresponding inside loan count. Add the expected defaults and divide by the total inside count.
4. Subtract the adjusted outside rate from the inside rate. Use unrounded values throughout.

This procedure is called direct standardisation. The notebook checks that every occupied inside group has an outside rate and that the weights cover all inside loans.

## Added after the original project

| Specification | Inside | Outside, adjusted | Gap in percentage points |
| :--- | ---: | ---: | ---: |
| Original bands | 32.29% | 30.96% | 1.33 |
| Exclude unusual records | 32.25% | 30.85% | 1.40 |
| Ten narrower bands | 32.29% | 29.85% | 2.44 |

Each check changes one feature of the original comparison. The exclusion check removes 799 records with missing state, zero term, disbursement after 2014 or disbursement more than one year before approval. The finer bands end at 12, 24, 36, 48, 60, 72, 84, 120, 180 and 239 months.

## What could change the conclusion?

Recorded terms may have changed after distress. Of 782 zero term loans, 90.9% were charged off. This warrants checking the original contracts. It does not prove that terms were shortened. Only 4,240 of 22,234 inside defaults were charged off within the window. Measuring recession exposure would require better event timing and comparable observation periods.

## Rebuild and verify

Run the notebook in order. It writes grouped tables into `outputs/tables/` and combines their dashboard payload with `src/dashboard.html` to generate `docs/index.html`. Edit the template before rebuilding. The screenshot is separate and should be refreshed after visual changes.

With all filters reset, check for 846,235 loans and 148,195 defaults. Select fiscal year 2007 alone and confirm 71,516 loans and 42.8%. The comparison panel and state map keep their original populations. The year, industry and amount charts reflect the filters.
