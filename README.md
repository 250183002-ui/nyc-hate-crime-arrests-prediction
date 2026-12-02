# Can complaint details predict a recorded arrest in NYC hate-crime cases?

A logistic regression model correctly classified **74.17%** of held-out NYPD hate-crime complaints, compared with **58.53%** for a model that always predicted the majority class. It identified **328 of 525** complaints with a recorded arrest. The remaining 197 misses explain why this project examines recall alongside accuracy.

[Read the report](report.pdf) · [Explore the notebook](analysis.ipynb)

## Data and outcome

The November 21, 2026 snapshot of the NYPD Hate Crimes dataset contains 4,575 entries. A complaint can appear in several rows, so the analysis groups entries by complaint ID before splitting the data. This leaves **4,217 unique complaints** and 11 predictors.

| Outcome in the downloaded file | Complaints | Share |
| --- | ---: | ---: |
| No recorded arrest ID | 2,468 | 58.53% |
| At least one valid arrest ID | 1,749 | 41.47% |

A complaint counts as positive if **any** linked entry contains a valid arrest ID. A negative label describes the record on the download date. An arrest entered later could change that label.

[NYC Open Data source](https://data.cityofnewyork.us/Public-Safety/NYPD-Hate-Crimes/bqiq-cu78/about_data) · [CSV snapshot used in the analysis](https://drive.google.com/file/d/1K1BUkGL0zqF09eVQsw_Qxof-d62hSBql/view?usp=sharing)

## What the simple model shows

Two indicators produced the largest differences in recorded-arrest rates among five candidates screened on the training set. Their fitted coefficients give a direct interpretation.

| Indicator | Coefficient | Odds ratio |
| --- | ---: | ---: |
| Assault | 1.908 | 6.738 |
| Graffiti | −1.273 | 0.280 |

Holding graffiti status fixed, complaints classified as assault had **6.74 times the estimated odds** of a recorded arrest. Holding assault status fixed, graffiti complaints had **72% lower estimated odds**. For a complaint with neither indicator, the estimated probability was 30.3%. It rose to 74.5% for assault alone and fell to 10.9% for graffiti alone.

## How the full model performs

The full model uses 11 complaint fields, including incident year, offense descriptions, location, and recorded bias motive. Arrest ID and arrest date are excluded from the predictors. A stratified 70/30 split assigns 2,951 complaints to training and 1,266 to testing.

Five-fold cross-validation on the training set selected the regularization strength. The scaler and categorical encoder were fitted separately inside each training fold.

| C | Mean validation accuracy | Test accuracy | Test recall | Coefficient L2 norm |
| ---: | ---: | ---: | ---: | ---: |
| 0.01 | 74.04% | 73.14% | 56.00% | 1.28 |
| **1** | **74.89%** | **74.17%** | **62.48%** | **6.83** |
| 100 | 74.75% | 73.70% | 61.14% | 23.90 |

At **C = 1** and a decision threshold of **0.50**, the model made 939 correct predictions. It missed 197 recorded arrests and flagged 130 complaints that had no arrest ID in the snapshot.

| Actual outcome | Predicted no recorded arrest | Predicted recorded arrest |
| --- | ---: | ---: |
| No recorded arrest | 611 | 130 |
| Recorded arrest | 197 | 328 |

Stronger regularization illustrates the trade-off. Moving from C = 1 to C = 0.01 reduced test accuracy by just 1.03 percentage points, but the model missed **34 additional recorded arrests**. The notebook also examines how changing the decision threshold affects both error types on a separate validation split.

## Reproduce the analysis

1. Download the linked CSV snapshot and save it as `export.csv` in the same directory as `analysis.ipynb`.
2. Install the dependencies and open the notebook.

   ```bash
   python -m pip install jupyterlab pandas numpy matplotlib scikit-learn
   python -m jupyterlab analysis.ipynb
   ```

3. Run all cells in order. The notebook uses random seed `42` and generates the figures from the report.

## Interpretation and limits

The outcome measures whether an arrest ID was recorded by the download date. Recent complaints may have had less time for an arrest to appear. The random test split measures performance within this snapshot. Evaluating future filings would require a chronological split and a consistent follow-up period.

**Author** · Aitzhanova Ayazhan  
**Course** · SDS 307, Modern Regression Analysis
