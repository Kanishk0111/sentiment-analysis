# Trader Performance vs Market Sentiment — Primetrade.ai Intern Assignment

## Overview
This project analyzes how Bitcoin market sentiment (Fear/Greed Index) relates to trader behavior and performance on Hyperliquid.

**Datasets used:**
- `fear_greed_index.csv` — Daily Fear/Greed classification (2018–2025, 2,644 rows)
- `compressed_data_csv.gz` — Hyperliquid trade history (211,218 trades, 32 accounts, May 2023–May 2025)

## Setup

```bash
pip install pandas numpy matplotlib seaborn jupyter nbformat
```

## How to Run

```bash
jupyter notebook primetrade_analysis.ipynb
```

Place both CSV files in the same directory as the notebook before running.

## Structure

```
├── primetrade_analysis.ipynb  # Main analysis notebook
├── README.md                  # This file
└── charts/
    ├── chart1_pnl_winrate_by_sentiment.png
    ├── chart2_behavior_by_sentiment.png
    ├── chart3_pnl_distribution_boxplot.png
    ├── chart4_segments_pnl.png
    ├── chart5_heatmap_winrate.png
    └── chart6_size_drawdown.png
```

## Methodology

1. **Data Cleaning:** Both datasets had zero missing values and no duplicates. Timestamps in trader data (IST, `DD-MM-YYYY HH:MM`) were parsed and aligned to date-level granularity.
2. **Merge:** Inner join on `date` — retained 211,218 trade records covering 479 unique days.
3. **Feature Engineering:** Computed daily PnL, win rate, trade frequency, long/short ratio, leverage proxy, and max drawdown per trader. Traders segmented by leverage tier, trade frequency, and win-rate consistency.

## Key Insights

| # | Insight | Evidence |
|---|---------|----------|
| 1 | **Fear days are the most profitable** | Avg daily PnL: Fear=$5,329 vs Greed=$3,318 |
| 2 | **Bullish bias in fear, bearish shift in greed** | Long ratio: 53% (Fear) → 47% (Greed) |
| 3 | **Frequent traders dominate total returns** | Frequent: $496K avg vs Infrequent: $144K avg |

## Strategy Recommendations

**Strategy 1 — Fear Day Aggression Protocol**
> During Extreme Fear days, increase trade frequency, maintain ≥52% long bias, cap position size at 1.5× normal. Win rates and PnL are highest on fear days.

**Strategy 2 — Greed Day Discipline Protocol**
> During Greed days, reduce position sizes 20–30%, shift toward ≤48% long, tighten stops. Win rates dip and overconfidence inflates trade size — dial back exposure.
