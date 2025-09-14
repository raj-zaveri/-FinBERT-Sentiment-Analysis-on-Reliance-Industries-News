# -FinBERT-Sentiment-Analysis-on-Reliance-Industries-News
🔹 Project Overview

This project analyzes the relationship between news sentiment and Reliance Industries’ stock returns. Using FinBERT (a BERT model fine-tuned for financial texts), I scored daily news headlines and aggregated them into sentiment metrics. These metrics were then merged with Reliance’s stock data to study their explanatory power.

🔹 Objectives

Compute FinBERT sentiment scores for Reliance-related news articles.

Aggregate daily metrics: mean_score, pos_frac, neg_frac, neu_frac.

Merge daily sentiment with Reliance stock returns.

Test correlations and run lagged regression (yesterday’s sentiment → next-day return).

Identify top influential articles/dates and assess whether sentiment impacts stock returns.

🔹 Data Sources:
- Stock Prices: Downloaded via yfinance (reliance_prices.csv).
- News Articles: Collected via Google News RSS feeds and processed into (reliance_news_final.csv).
- Daily Sentiment Metrics: Aggregated into (reliance_daily_finbert_url.csv).
- Merged Dataset: (reliance(Stock and News Correlation Combined Data).csv) with both stock & sentiment features.

🔹 Methodology:
- Data Cleaning – Parsed & cleaned article titles/URLs, calculated daily stock returns.
- Sentiment Scoring – Applied ProsusAI/finbert to each article → positive, negative, neutral labels + confidence scores.
- Feature Engineering – Aggregated article-level scores into daily averages and fractions. Created lagged features.
- Exploratory Analysis – Plotted time series, sentiment vs. returns, correlation heatmaps.
- Lagged Regression – Tested whether yesterday’s sentiment predicts next-day return.

🔹 Key Findings:
- Correlation Analysis: Very weak correlations (|r| < 0.1) between sentiment and next-day returns.
- Regression Results (OLS):
R² = 0.008 (0.82%) → Sentiment explains <1% of return variation.
- Coefficients were tiny and statistically insignificant.

<b> Conclusion: Reliance’s daily returns are not strongly driven by news sentiment. Large-cap stock movements are dominated by broader market and macroeconomic factors. <\b>

🔹 Limitations & Next Steps:
- URLs carry weak sentiment → scoring titles/full text would yield richer signals.
- Add control variables: market index returns, volatility, trading volume.
- Try classification models (up/down prediction) instead of raw regression.
- Backtest sentiment-based trading strategies with transaction costs.
- Expand dataset: longer horizon, more news sources.

📂 Files in this Repository:
1. Reliance Stock and Sentiment Analysis.ipynb → Jupyter Notebook with full code.
2. reliance_prices.csv → Stock price data.
3. reliance_news_final.csv → News articles dataset.
4. reliance_daily_finbert_url.csv → Daily aggregated sentiment metrics.
5. reliance(Stock and News Correlation Combined Data).csv → Final merged dataset.
6. Final Report.docx → Detailed project report.

🔹 Author

👤 Raj Zaveri
📅 September 2025
