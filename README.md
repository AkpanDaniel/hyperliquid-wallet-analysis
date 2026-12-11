# hyperliquid-wallet-analysis

# Who Actually Makes Money on Hyperliquid?

An analysis of 45,667 wallets from Hyperliquid's public leaderboard, with an interactive Power BI dashboard.

![Page 1](images/page1.jpg)

## Key findings
- 59.9% of wallets are net losers
- Wallets with $1M+ profit are 4.3% of the total and hold 82.8% of all gains
- The top 1% of wallets by volume account for 70.9% of trading volume
- 56.1% of wallets have not traded in the last 30 days

## Data cleaning
Started with 47,738 wallets. Excluded 1,525 with zero trading volume and 546 whose reported PnL exceeds their total volume traded, leaving 45,667 core wallets. Findings were stable on the clean set.

## Limits
- The file is a leaderboard, not every trader. Net profit is positive, which suggests losing wallets are under-represented.
- PnL is as reported by the leaderboard and may include non-trading gains.
- One person can control several wallets.
- Single snapshot, so no history over time.

## Pipeline
1. `scripts/hl_all.py`: download and flatten the leaderboard JSON, load into SQLite
2. `scripts/hl_check.py`: data quality checks
3. `scripts/hl_final.py`: core-wallet segmentation and summary tables
4. `scripts/hl_curve.py`: concentration curve data
5. `powerbi/`: dashboard and theme.


## Dashboard
- **The Story:** a 100-wallet dot grid built from DAX-generated SVG
- **Explore:** time-window switch, segment comparison, concentration curve
- **Method:** cleaning steps and caveats

## Tools
Python, SQL (SQLite), Power BI, DAX

## Data
Hyperliquid public leaderboard file, downloaded [date].

## Author
Daniel · [https://www.linkedin.com/in/akpan-daniel-b09a1b1a1/]
