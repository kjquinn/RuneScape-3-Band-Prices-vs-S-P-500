RuneScape 3 Bonds vs. S&P 500
A quantitative analysis comparing the price movements of RuneScape 3 in-game bonds to the S&P 500, testing whether a virtual economy item traded by millions of players shows any statistically meaningful correlation with real-world financial markets.
Overview
A Reddit post claimed that RS3 bond prices predict S&P 500 movements with a correlation of r = 0.428 at a 49-day lag. This project replicates and stress-tests that claim using real price data — pulling S&P 500 history from Yahoo Finance and RS3 bond prices from the WeirdGloop Grand Exchange API — then applies rolling correlation, lag analysis, and formal Pearson significance testing to evaluate whether the relationship holds up.
Tools & Libraries

Python — pandas, numpy, matplotlib, scipy
Financial Data — yfinance (S&P 500 daily closing prices)
Game Data — WeirdGloop API (RS3 Grand Exchange price history, item ID 29492)
Statistics — scipy.stats.pearsonr (correlation + p-value)

Project Structure
CellDescription1.0Imports and setup2.0S&P 500 data pull — daily closing prices Dec 2020 – Dec 2025 via yfinance3.0RS3 bond data pull — full price history from WeirdGloop API4.0Data alignment — normalize indexes, merge on calendar date, remove duplicates5.0Daily return calculation — percentage change formula for both series6.0Rolling statistics — 30-day rolling mean and standard deviation7.0Price normalization — min-max scaling to compare series on the same chart8.0Visual comparison — normalized price chart overlaying both series9.0Lag correlation analysis — tests RS3 as a leading indicator at multiple lag values10.0Lag correlation visualization — bar chart of correlation by lag11.0Volatility comparison — rolling standard deviation over time for both markets12.0Pearson significance test — formal p-value test at optimal lag13.0Findings — written interpretation of results vs. original Reddit claim
Key Findings

The original Reddit finding of r = 0.428 at a 49-day lag was not replicated with updated data
Analysis identified a different optimal lag and correlation value, suggesting the original finding may have been specific to a particular time window
Both series exhibit volatility clustering — periods of high volatility in one market loosely correspond to elevated volatility in the other, which is consistent with both being influenced by broader macroeconomic sentiment rather than one causing the other
The relationship, where present, is more likely explained by shared external drivers (global economic events affecting both real spending and discretionary gaming) than any predictive causal link

How to Run

Open the notebook in Google Colab
Run all cells in order — no file uploads needed, all data is pulled live from APIs
Note: WeirdGloop API returns timestamps in milliseconds; normalization to date-only is handled in Cell 4
