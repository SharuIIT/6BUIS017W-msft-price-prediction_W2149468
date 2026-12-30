# Predicting Microsoft Stock Prices

6BUIS017W CRM & CM With Business Intelligence, Coursework 2 (Task A)

This project predicts Microsoft's next-day share price using linear regression
and a random forest, and compares both with a simple baseline.

## Files
- `6BUIS017W_CW2_W2149468.ipynb`: the full code, charts and results
- `msft_prices.csv`: the price data used

## Data
- Source: Yahoo Finance (MSFT), downloaded with yfinance
- Extraction date: 30 December 2026
- Period: 20 December 2021 to 18 December 2026 (1,255 trading days)
- Price: adjusted close in USD

## How to run
1. Open the notebook in Google Colab.
2. Click Runtime > Run all.

The notebook downloads the data again from Yahoo Finance. The CSV is a saved
copy of the data behind the reported results.

## Versions
Python 3.13.18, pandas 2.2.3, yfinance 0.2.66, scikit-learn 1.6.1
Random seed: 42
