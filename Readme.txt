Stock market analysis project 
stocks : NMDC , NTPC , RELIANCE , TMCV , TMPV 
Tools : PYTHON , SQL , EXCEL ,POWERBI 

# Indian Stock Market Analysis (NSE)

End-to-end data analysis project covering 5 NSE-listed stocks
(NMDC, NTPC, RELIANCE, TMCV, TMPV) using Python, MySQL, and Power BI.

## Project Overview
- Collected 4 years of historical price data from NSE (2022-2026)
- Cleaned and stored data in a MySQL relational database
- Performed exploratory data analysis: returns, volatility, 
  correlation, benchmark comparison vs Nifty50
- Added technical indicators: SMA, EMA, RSI, MACD, 
  Bollinger Bands, and a Buy/Sell signal system
- Built a 3-page interactive Power BI dashboard

## Tech Stack
Python (pandas, pandas_ta, matplotlib, seaborn) | MySQL | Power BI

## Key Findings
Best performer: NTPC, +161.55% return, lowest volatility among the long-history stocks — steady growth story
Worst performer: TMPV, -47.95% return — but note its short trading history limits reliability
RELIANCE underperformed despite being the largest company — good talking point on size vs returns
Market-wide signal: 52.42% Sell days vs 44.84% Buy days across all 5 stocks — slight bearish tilt in late 2025/2026
TMCV stood out as the only stock with a current 'Buy' signal — newly listed, different cycle
Data limitation to mention: TMCV/TMPV have far shorter history (2025-2026 only) vs NMDC/NTPC/RELIANCE (2022-2025) — correlation and long-period indicators (SMA_200) are less reliable for them
← Back

## Dashboard Preview
### Stock Overview
![Stock Overview]    ("C:\Data analysis project\Stock_market_analysis\reports\Overview_Dashboard.png")

### Stock Comparison
![Stock Comparison]  (C:\Data analysis project\Stock_market_analysis\reports\Comparison_dashboard.png")

### Technical Analysis
![Technical Analysis]("C:\Data analysis project\Stock_market_analysis\reports\Technical_analysis_Dashboard.png")

## Project Structure
stock_market_project/
├── README
├── data/
│   └── Clean/
├── notebooks/
│   ├── 01_data_collection.ipynb
│   ├── 02_sql_loading and eda.ipynb
│   └── 03_technical_indicators.ipynb
├── reports/
│   ├── EDA_summary.xlsx
    ├── closing_price_trends.png
    ├── vs_nifty50.png
    ├── correlation_heatmap.png
    ├── dashboard_overview.png
    ├── dashboard_comparison.png
    ├── dashboard_technical.png
    └── Stock_Market_Dashboard.pbix
└── requirements.txt

## How to Run
1. Clone this repository
2. Install dependencies:
```
   pip install -r requirements.txt
```
3. Set up MySQL and create database:
```
   CREATE DATABASE stock_data;
```
4. Run notebooks in order:
   - `01_data_collection.ipynb` → downloads NSE data
   - `02_sql_loading.ipynb`_eda.ipynb` → loads data into MySQL,exploratory analysis and charts
   - `04_technical_indicators.ipynb` → calculates indicators
5. Open `reports/Stock_Market_Dashboard.pbix` 
   in Power BI Desktop to view dashboard

## Limitations
- TMCV and TMPV have limited trading history (2025-2026 only)
- NSE rate-limits downloads to 1 year per request
- Analysis is for educational purposes, not investment advice

## Author

**[Guganesha M]**  
Aspiring Data Analyst | Python • SQL • Power BI • Excel

[https://www.linkedin.com/in/guganesha-m-8426292a5]  
[https://github.com/guganesha7]