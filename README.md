# Volatility Exercises

Three short notebooks on measuring implied and realised volatility.

| Notebook | Question |
|---|---|
| [`01_volatility_risk_premium.ipynb`](01_volatility_risk_premium.ipynb) | Do NIFTY 50 options price in more volatility than the market delivers? |
| [`02_implied_volatility_solvers.ipynb`](02_implied_volatility_solvers.ipynb) | How can implied volatility be found from an option price? |
| [`03_spx_volatility_smile.ipynb`](03_spx_volatility_smile.ipynb) | How does implied volatility change with the strike for S&P 500 options? |

## 1. Volatility risk premium

Compares India VIX with the 10-day realised volatility of the NIFTY 50. The premium was mostly positive from late May to mid-July 2026, but slightly negative at the end.

![Volatility risk premium](figures/volatility_risk_premium.png)

## 2. Implied volatility solvers

Newton-Raphson and bisection both give 11.93% for a NIFTY call. The option chain showed 12.06%.

## 3. SPX volatility smile

Implied volatility falls from about 45% at the lowest strikes to about 9% just above the index level.

![SPX volatility smile](figures/spx_volatility_smile.png)

## Limitations

- India VIX looks forward 30 days, while realised volatility looks back 10 days, so the premium is a simple proxy.
- The smile uses last traded prices, which can be old. This causes the isolated spikes.

## Run it

```bash
pip install -r requirements.txt
jupyter lab
```

Notebooks 1 and 3 download live data from Yahoo Finance, so new results will differ. Notebook 3 asks for an expiry date.
