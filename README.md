
# Screen Time and Adolescent Mental Health

## Project Overview

This project investigates whether screen time and sleep disturbances can predict future depressive symptoms in adolescents using longitudinal data, statistical analysis, and machine learning.

**Author:** Amanda Kays  
**Institution:** University of Louisville

## Research Questions

- Can screen time predict future depressive symptoms in adolescents?
- Are sleep disturbances a stronger predictor than screen time?
- Does combining screen time and sleep disturbances improve predictive performance?

## Dataset

The dataset consists of 4,810 Swedish adolescents between the ages of 12 and 16.

Measurements were collected at three time points:

- **Baseline (T1):** Screen time
- **Month 3 (T2):** Sleep disturbances
- **Month 12 (T3):** Depressive symptoms (BDI-II)

Dataset source:

[Screen Time vs Mental Health (ML-Ready) - Kaggle](https://www.kaggle.com/datasets/kylefengkfeng209/screen-time-vs-mental-health-ml-ready/data)

The dataset was derived from the longitudinal research conducted by Hökby et al. (2025).

## Methodology

The analysis was conducted using Python and Jupyter Notebook.

The analytical workflow included:

1. Data validation and preprocessing
2. Feature engineering
3. Descriptive statistics
4. Pearson correlation analysis
5. Ordinary least squares regression
6. Baseline model comparison
7. 80/20 training and testing evaluation
8. Five-fold cross-validation
9. Regression diagnostics
10. HC3 heteroscedasticity-robust standard errors

## Key Findings

Screen time demonstrated a statistically significant but weak positive association with future depressive symptoms.

Sleep disturbances demonstrated substantially greater predictive performance than screen time alone.

The combined model achieved the strongest predictive performance, although the additional predictive contribution of screen time was limited.

### Five-Fold Cross-Validation Results

| Model | Mean R² | Mean MAE | Mean RMSE |
|---|---:|---:|---:|
| Baseline | -0.0040 | 5.6574 | 7.7008 |
| Screen Time | 0.0136 | 5.5945 | 7.6332 |
| Sleep Disturbances | 0.1405 | 5.1049 | 7.1230 |
| Combined Model | 0.1500 | 5.0776 | 7.0839 |

## Repository Structure

```text
adolescent-screen-time-mental-health/
├── README.md
├── requirements.txt
├── screen_time_analysis.ipynb
├── data/
├── figures/
└── results/
```

## Reproducing the Analysis

### Step 1: Download the Repository

Download the repository as a ZIP file using the green Code button on GitHub, then extract the contents.

Alternatively, clone the repository:

```bash
git clone https://github.com/AmandaKays/adolescent-screen-time-mental-health.git
```

### Step 2: Install Dependencies

Open a terminal in the extracted repository directory and run:

```bash
pip install -r requirements.txt
```

### Step 3: Download the Dataset

Download the original dataset from the Kaggle link provided above.

Place the following CSV file in the same directory as the Jupyter Notebook:

```text
bdi_and_screen_items.csv
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
screen_time_analysis.ipynb
```

### Step 5: Execute the Analysis

Run all notebook cells sequentially from top to bottom.

The notebook performs data preprocessing, statistical analysis, regression modeling, predictive evaluation, diagnostic testing, and visualization generation.

A fixed random state of 42 is used for data partitioning and cross-validation to support reproducibility.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- Scikit-learn

## Limitations

- Observational data cannot establish causation.
- Questionnaire measurements are self-reported.
- Individual-level demographic and additional behavioral variables are unavailable.
- The dataset represents one completed imputation.
- Regression diagnostics identified heteroscedasticity, non-normal residuals, and potential model misspecification.
- The models have not been externally validated.
- Screen time and sleep disturbances were measured at different time points.

## Conclusion

Screen time alone provides limited predictive value for future adolescent depressive symptoms. Sleep disturbances provide greater predictive information, while combining both variables produces a marginal improvement.

These findings highlight the distinction between statistical significance and practical predictive usefulness.

## Disclaimer

This project was developed for academic and educational purposes. The regression models are not intended for clinical diagnosis or individual mental health risk assessment.
