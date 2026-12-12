# Retail Banking Credit Risk Analytics

Analysis of a simulated 12,000-loan retail portfolio (2021–2024): default rate, NPA, PD/LGD/EAD,
expected loss, WoE/IV scorecard and vintage analysis.

**Data note:** the dataset is simulated. No real customer data is used.

## Key results
- Default rate 9.2%, gross NPA 6.6%
- Credit score is the strongest risk driver: loans below 600 default at 42.3% vs 1.0% at 800+
- Scorecard test AUC 0.84, Gini 0.67 (logistic regression on WoE inputs)
- Expected loss about ₹45 crore (4.2% of performing exposure)
- The 2024 default improvement is a loan-age effect, not better underwriting (Kaplan-Meier check)

## Run it
[Open the notebook in Google Colab](https://colab.research.google.com/github/vaibhavshelkee10/retail-credit-risk-analytics/blob/main/Credit_Risk_Analytics.ipynb)
Upload `loan_portfolio.csv` when asked.

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, Plotly, scikit-learn

## Author
Vaibhav Shelke · [LinkedIn](https://linkedin.com/in/vaibhavshelkee10)
