# Predicting House Prices with Linear Regression

**OIBSIP · Level 2, Task 1 · Huzaifa Khan**

End-to-end regression project on the Ames Housing dataset (2,930 sales, 82 columns): cleaning, EDA, One-Hot Encoding, modelling, evaluation and interpretation.

## Results (80/20 split, `random_state=42`)

| Model | RMSE | MSE | R² |
|---|---|---|---|
| Linear Regression | $22,804 | 520.0 M | 0.927 |
| Ridge | $22,804 | 520.0 M | 0.927 |
| Lasso | $22,793 | 519.5 M | 0.927 |
| Linear Regression on log price | $19,601 | 384.2 M | 0.946 |

5-fold cross-validation R² for Linear Regression is about 0.90, a fairer expectation than the single test split.

## Key findings
- Living area, basement area, overall quality and neighbourhood raise prices most.
- House age and townhouse/duplex building types are linked to lower prices.
- The raw-price model's residuals are curved and widen for expensive homes; predicting log price reduces this.
- Ridge and Lasso give almost no gain because overfitting is small.

## Structure
```text
House_Price_Prediction/
├── House_Price_Prediction.ipynb
├── dataset/AmesHousing.csv
├── charts/
├── requirements.txt
└── README.md
```

## Run it
```bash
pip install -r requirements.txt
jupyter notebook House_Price_Prediction.ipynb
```

## Dataset source
Dean De Cock, *Ames, Iowa: Alternative to the Boston Housing Data*, Journal of Statistics Education (2011). CSV copy from https://github.com/kwaldenphd/ggplot-intro
