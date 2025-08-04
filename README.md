Here's a concise and structured **README** summary based on your request:

---

# 📈 S\&P 500 Stock-Picking Project

### Overview

This project explores stock selection within the S\&P 100 by applying two classification methods—Naive Bayes and Classification Tree—to label stocks as “Good” or “Bad” based on engineered financial indicators. Using historical stock data and derived features such as returns, volatility, and momentum, each model predicts the top 10 “Good” stocks. The selected stocks are then used to form two independent portfolios. Performance is evaluated through a Markowitz-style optimization to assess which model better supports stock selection under identical conditions.

### Data Processing and Validation

Historical stock data was sourced from Kaggle due to API constraints and filtered to only include S\&P 100 tickers. Seven engineered features (e.g., 1-month return, RSI, volume spike) were used as inputs for both models. Validation for the Classification Tree involved tuning tree depth and conducting feature ablation to improve the F1 score, while Naive Bayes validation included tuning the `var_smoothing` parameter and thresholding probability outputs. Class imbalance was addressed using `class_weight='balanced'` and probability-based ranking during selection.

### Results and Optimization

The Classification Tree model outperformed Naive Bayes in identifying “Good” stocks, achieving a higher F1 score (0.28 vs. 0.16) and stronger test performance. Markowitz portfolio optimization was used to allocate weights to maximize the Sharpe ratio. The final Classification Tree portfolio achieved a Sharpe ratio of **2.38** and a cumulative return of **1.54**, compared to **1.33** and **1.30**, respectively, for the Naive Bayes portfolio. Minimum weight constraints ensured each selected stock contributed to the portfolio.

### Running the Notebooks

Run the notebooks in the following order:

1. `S&P 500 Stock-Picking Project_Code1.ipynb` – Data processing 
2. `S&P 500 Stock-Picking Project_Code2.ipynb` – classification modeling and validation
3. `S&P 500 Stock-Picking Project_Code3.ipynb` – Markowitz portfolio optimization and model comparison

