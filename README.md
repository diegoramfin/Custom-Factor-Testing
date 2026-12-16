# Custom Factor Testing with Fama-MacBeth

Build four stock-level signals for 21 US large caps and test whether they price next-day returns with Fama-MacBeth regressions and rank information coefficients.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/diegoramfin/Custom-Factor-Testing/blob/main/custom_factor_testing.ipynb)

## Data

Daily adjusted prices from Yahoo Finance, 2015 to 2024.

## What is inside

- 12-1 month momentum, 63-day low volatility, one-week reversal and 3-month momentum, cross-sectionally z-scored
- All factors lagged a day before they meet returns
- Daily Fama-MacBeth cross-sectional regressions
- Daily Spearman ICs with IC IR and t-stats

## Results from the saved run

| Factor | FM t-stat | Mean IC | IC t-stat |
| --- | --- | --- | --- |
| Momentum (12-1) | 0.73 | 0.023 | 3.0 |
| Low volatility | −2.02 | −0.016 | −2.1 |
| Reversal (1 week) | −0.35 | 0.002 | 0.4 |
| Momentum (3 month) | −0.17 | 0.012 | 1.6 |

Momentum ranks stocks somewhat; low volatility worked against you in this period.

## Running it

Open the notebook in Colab and run all cells; the first cell installs what it needs (yfinance). Locally, install the same packages with pip and run it in Jupyter. Data downloads need an internet connection and no API key.

## Known limitations

- 21 stocks per cross-section is small for Fama-MacBeth.
- Daily factor values overlap heavily, so the t-stats are optimistic.

## License

MIT
