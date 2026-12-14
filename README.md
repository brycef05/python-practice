# python-practice

Python experiments in Jupyter notebooks — probability, simulation, and data analysis with numpy, pandas, and matplotlib.

## Projects
- `DICE_EDGE.ipynb` — dice edge analysis: buy/sell a die against random market quotes around its 3.5 expected value; 25 simulations × 10,000 rolls with profit factor, win rate, and alpha vs. a passive benchmark
- `random_draw.ipynb` — card-draw edge: trade each card against a naive market priced at 7.0 while tracking the true expected value of the cards left in the deck; 500-deck simulation with profit factor and t-statistic, plus a 20-deck continuous equity curve
- `cardcountingodds.ipynb` — blackjack card counting: Hi-Lo running/true count over 500 six-deck shoes with a 1–12 unit bet spread and cumulative P&L

## Quant research exercises
Simple exercises in `quant-research-exercises/`:
- `Lin_Reg_experiment.ipynb` — CAPM-style linear regression: two years of NVDA vs. SPY daily returns (yfinance) fit with statsmodels OLS to estimate alpha and beta, with a scatter plot and fitted line
