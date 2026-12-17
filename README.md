# SWYNEX — Task 02: Exploratory Data Analysis

**Author:** Farhan  
**Domain:** Data Science Internship  
**Dataset:** Adult Census Income (UCI), using the cleaned CSV from Task 1

## Objective

Use descriptive statistics and visualizations to explore the factors associated with annual income above $50,000 and identify considerations for a future classification model.

## Dataset and preparation

- 48,842 records and 15 original columns.
- No null values or question-mark placeholders were found.
- Income labels contained trailing periods in some records. These were standardized to `<=50K` and `>50K` in memory.
- 29 exact duplicate rows before normalization and 53 afterward; all records were retained for this descriptive analysis. Investigate duplicates before modeling.
- Results are unweighted sample statistics. The `fnlwgt` census weight is not treated as a personal income feature.

Source: [UCI Adult dataset](https://archive.ics.uci.edu/dataset/2/adult). The input CSV is the output of Task 1, not a newly downloaded dataset.

## Key findings and modeling implications

| Finding | Implication |
| --- | --- |
| 23.93% earn above $50K; 76.07% earn $50K or less. | Use stratified splitting and class-sensitive metrics; compare with a majority baseline. |
| Median age is 34 versus 43 in the two income groups. | Test nonlinear age effects; assess fairness and avoid deterministic assumptions. |
| Higher-income rates are 15.86% for HS-grad, 41.28% for Bachelors and 54.91% for Masters. | Education may be predictive; avoid redundant education encodings. |
| Mean weekly hours are 38.84 versus 45.45; both medians are 40. | Working hours may add signal but cannot separate the classes alone. |
| Executive-managerial workers have a 47.78% higher-income rate versus 4.14% for other-service. | Encode occupation and handle rare categories cautiously. |
| Education-num has the strongest numeric target correlation shown (r = 0.333). | Test it as a candidate feature; correlation is not model feature importance. |
| 91.74% have zero capital gain; higher-income rates are 20.52% for zero gain and 61.73% for positive gain. | Consider a zero/nonzero indicator and log transformation; check prediction-time availability. |
| Observed higher-income rates are 10.93% for females and 30.38% for males. | Audit subgroup performance and sensitive-feature/proxy effects; do not use group rates to justify discriminatory decisions. |

## Visualizations

![Income distribution](visualizations/01_income_distribution.png)

![Education and income](visualizations/03_education_income.png)

All eight figures are available in `visualizations/` and embedded in the executed notebook.

## Project structure

```text
Task_02_EDA/
├── data/
│   └── cleaned_adult.csv
├── notebooks/
│   └── eda.ipynb
├── visualizations/
│   └── 8 PNG charts
├── README.md
├── requirements.txt
└── .gitignore
```

## Run locally

From the repository root:

```bash
pip install -r requirements.txt
jupyter notebook notebooks/eda.ipynb
```

Open the notebook and choose **Run All**. The notebook includes the statistical outputs, charts and explanations, and regenerates the PNG files.

## Limitations

The Adult dataset is historical and observational. The reported associations are not causal, not current population estimates, and not evidence of deployed model performance. No model is trained for this EDA task. Future model development should address duplicate handling, leakage, class imbalance, sampling weights and fairness.
