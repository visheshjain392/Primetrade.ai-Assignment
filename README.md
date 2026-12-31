# Primetrade.ai Assignment — Trader Activity and Market Sentiment

Historical analytics assignment exploring associations between Bitcoin Fear & Greed sentiment labels and Hyperliquid trade records. This repository documents a learning exercise, not a verified trading strategy or evidence of causal influence.

## Repository files

- [notebook/analysis.ipynb](notebook/analysis.ipynb) — pandas preparation, daily grouping, descriptive comparisons and a plotting example.
- [requirements.txt](requirements.txt) — unpinned Python dependencies.
- [outputs/pnl_vs_sentiment.png](outputs/pnl_vs_sentiment.png) — existing output artifact; the committed image is blank in the December 2026 review, so it is not usable as evidence of any observed result.

## Reproduce with authorized data

The notebook expects two CSV files at these relative paths when opened from the `notebook/` directory:

- `../data/fear_greed_index.csv` — date and sentiment classification.
- `../data/historical_data.csv` — trade records, including Account, Side, timestamps and Closed PnL.

The repository does not include a `data/` directory. The original assignment README referenced [sentiment data](https://drive.google.com/file/d/1PgQC0tO8XN-wqkNyghWc_-mnrYv_nhSf/view?usp=sharing) and [historical data](https://drive.google.com/file/d/1IAfLZwu6rJzyWKgBToqwSmmVYU6VbjVs/view?usp=sharing). Availability, source provenance and redistribution rights have not been verified. Use only authorized copies; do not publish account-level data.

Install dependencies in a separate Python environment:

```sh
python -m pip install -r requirements.txt
cd notebook
jupyter notebook analysis.ipynb
```

Use a pandas version that supports the notebook's mixed-date parsing option. Versions are not pinned; a complete fresh execution has not been verified.

## What the notebook computes

- Strips headers, renames selected trade fields and derives dates from the recorded IST timestamps.
- Left-joins trade rows to sentiment classifications by date; removes missing sentiment for the boxplot.
- Sums recorded Closed PnL per account/date, counts rows by day and calculates the fraction of rows with positive Closed PnL.
- Cross-tabulates recorded Side values by sentiment and labels accounts Frequent when their row count exceeds 50, otherwise Rare.

These are descriptive calculations. Row counts need not represent unique trades, positive Closed PnL frequency is not necessarily a position-level win rate, and Buy/Sell cannot establish net long/short position without additional position data.

## Review and limits

The 31 December/1 January source review identified two reproducibility concerns:

1. The date join has no explicit uniqueness/cardinality validation. If a date appears twice in sentiment, a single fictional trade with PnL 100 could expand to two rows with summed PnL 200. Verify one appropriate sentiment record per date and reconcile row counts and totals before interpreting aggregates.
2. The notebook saves the plot before displaying it, then calls `plt.savefig` again in a later cell. The committed PNG is blank. Regenerate the chart from authorized input in a fresh run, retain one explicit figure save before display, and verify the resulting image before sharing it.

No fresh dataset, model, statistical test, trade strategy, financial outcome or prediction has been validated in this review. Any apparent sentiment relationship may reflect other market factors or sample selection. No leverage, trade or investment recommendation is made.

The repository contains a file named `LICENSE`, but its current text is not a recognizable license grant. No rights to redistribute the underlying data or third-party assets are claimed by this README.
