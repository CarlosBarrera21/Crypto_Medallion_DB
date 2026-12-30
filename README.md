# Crypto Medallion Data Pipeline (AWS S3 & Databricks)

An end-to-end Data Engineering project implementing the **Medallion Architecture (Bronze, Silver, Gold)** to ingest, transform, analyze, and visualize daily cryptocurrency market data from the CoinGecko API.

Built with **Python, PySpark, SQL, AWS S3, Databricks Serverless, Unity Catalog, Delta Lake, and Databricks BI Dashboards**.

---

## Architecture & Orchestration

The entire workflow is orchestrated as a daily automated **Databricks Job** running on Serverless compute, ensuring strict task dependencies from raw API ingestion to dashboard refresh:

`Ingest_data_from_coingecko` → `bronze` → `silver` → `gold` → `Final_dashboard`

<img width="1291" height="633" alt="image" src="https://github.com/user-attachments/assets/f49d6599-f827-440c-836b-ba27ce850bce" />


### Layers Breakdown

* **Ingestion (`00_ingest_to_s3`)**: Fetches daily market data for tracked cryptocurrencies (`BTC`, `ETH`, `SOL`, `HYPE`, `JUP`) from the CoinGecko API and lands the raw files into an **AWS S3** bucket.
* **Bronze Layer (`bronze`)**: Loads raw data from AWS S3 into Delta tables inside Databricks Unity Catalog, preserving the original structure for traceability.
* **Silver Layer (`silver`)**: Cleans, types, and deduplicates the data (handling schema consistency and proper date/timestamp formatting).
* **Gold Layer (`gold`)**: Creates analytics-ready Delta tables modeled for BI consumption:
  * `daily_market_summary`: Aggregated daily metrics (Market Cap, Volume, 24h Price Change).
  * `top_movers`: Daily classification of gainers and losers based on 24h percentage change.
  * `crypto_7d_trends`: Rolling 7-day trend metrics (price change, percentage change, market cap rank, and market cap variation).

---

## Interactive Dashboard (Databricks BI)

The pipeline concludes by automatically refreshing the **Crypto Medallion Dashboard**, structured into two pages to separate daily snapshots from historical trends:

### 1. Resumen (Daily Snapshot)
Filtered by global `date` (`Today` by default) and `symbol` controls:
* **KPI Cards**: Total Market Cap, Average 24h Change (%), and Total Trading Volume.
* **Top Movers**: Bar chart highlighting daily gainers vs. losers per token.
* **Total Volume**: Daily trading volume breakdown by cryptocurrency.

<img width="1389" height="744" alt="image" src="https://github.com/user-attachments/assets/4708fb86-74e1-4fe9-a04d-c3e2d2e07851" />



### 2. Histórico (Trends & Rankings)
* **Historical Price Trend**: Log-scale line chart tracking daily average prices over time (configured with ignored single-day filters to preserve full temporal trends).
* **7-Day Crypto Trends**: Detailed ranking table with conditional formatting (green/red) for positive and negative 7-day performance.

![Dashboard Historical Tab](images/historico.png)

---

## Repository Structure

```text
crypto-medallion-pipeline/
├── notebooks/
│   ├── 00_ingest_to_s3.ipynb
│   ├── bronze.ipynb
│   ├── silver.ipynb
│   └── gold.ipynb
├── dashboard/
│   └── Crypto medallion dashboard.lvdash.json
├── images/
│   ├── pipeline.png
│   ├── resumen.png
│   └── historico.png
├── .gitignore
└── README.md
