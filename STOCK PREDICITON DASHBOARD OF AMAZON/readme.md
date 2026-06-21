# 📈 Stock Market Analytics Dashboard — Amazon (AMZN)
### Interactive Stock Market Dashboard built using Power BI with Live API Data

---

## 🖥️ Dashboard Preview

> *Add your dashboard screenshot here*

---

## 👤 About This Project

This is a **self-built Power BI project** developed as part of my data analytics and business intelligence learning journey. The dashboard connects to a live financial API and presents an interactive, professional dark-themed analytics dashboard for Amazon (AMZN) stock market data.

**Built by:** Prithul Joshi
**Tools Used:** Power BI Desktop, Power Query (M Language), DAX, Financial Modeling Prep API
**Dataset:** Real-time + 5 years of historical daily stock data via REST API

---

## 🎯 Project Objectives

- Connect Power BI directly to a live financial REST API using the Web connector
- Parse and transform raw JSON API response data using Power Query
- Build custom DAX measures for real-time price tracking and volume analysis
- Design a professional dark-themed dashboard from scratch
- Enable interactive time-based filtering using Year and Month slicers
- Visualize stock price movements using a Candlestick chart custom visual

---

## 📊 Dashboard Features

### KPI Cards Row
- **Ticker** — Stock symbol (AMZN)
- **Open** — Opening price of the selected period
- **High** — Highest price of the selected period
- **Low** — Lowest price of the selected period
- **Close** — Closing price of the selected period

### Visuals
| Visual | Description |
|---|---|
| 🕯️ Historical Candlestick Chart | Shows daily Open/High/Low/Close price movements with green (bullish) and red (bearish) candles |
| 📈 Historical Volume Line Chart | Tracks daily trading volume trend over selected time period |
| 🔵 Price Correlation Scatter Chart | Analyzes correlation between High and Low price movements |
| 📅 Year Slicer | Filter data by year (2017–2022) using tile buttons |
| 📅 Month Slicer | Filter data by month using tile buttons |

---

## 🔌 API Setup & Data Connection

### Step 1 — Get Your Free API Key
1. Register at [Financial Modeling Prep](https://site.financialmodelingprep.com/developer/docs)
2. Free tier allows **250 API requests per day**
3. Copy your personal API key after registration

### Step 2 — API Endpoints Used

**Real-Time Stock Quote:**
```
https://financialmodelingprep.com/api/v3/quote/AMZN?apikey=YOUR_API_KEY
```

**Historical Daily Price Data:**
```
https://financialmodelingprep.com/api/v3/historical-price-full/AMZN?apikey=YOUR_API_KEY
```

### Step 3 — Load Into Power BI
1. Open Power BI Desktop
2. Home → **Get Data → Web**
3. Paste the API URL → Click **Connect**
4. Power Query opens with the JSON data
5. Expand the records and set correct data types
6. Click **Close & Apply**
7. Repeat for the historical data endpoint

---

## 🔧 Power Query Transformations

- Connected to Financial Modeling Prep REST API via Web connector
- Parsed and expanded nested JSON records and lists
- Set correct data types — date (datetime), prices (decimal), volume (whole number)
- Removed null and error rows from price columns
- Verified auto-generated relationship between Quote table and Historical table via Ticker key
- Added Year and Month helper columns from date field for slicer filtering

---





## 🚀 How to Run This Project

### Prerequisites
- Power BI Desktop — [Download free here](https://powerbi.microsoft.com/desktop)
- Financial Modeling Prep API Key — [Register free here](https://site.financialmodelingprep.com)

### Steps
1. Clone or download this repository
2. Open `StockDashboard.pbix` in Power BI Desktop
3. Go to **Home → Transform Data**
4. In each Web query step — replace `YOUR_API_KEY` with your actual API key
5. Click **Close & Apply**
6. Dashboard refreshes automatically with live data
7. Use Year and Month slicers to explore different time periods

---

## 🧠 Key Learnings From This Project

- How to connect Power BI to a live REST API using the Web data connector
- Parsing complex nested JSON responses in Power Query using M Language
- Understanding Row Context vs Filter Context in DAX
- Using custom visuals (Candlestick) from Power BI AppSource
- Designing a professional dark-themed financial dashboard from scratch
- Using tile-style slicers for better user experience on date filtering

---

## 📌 Future Improvements

- [ ] Add more stocks (AAPL, MSFT, TSLA, GOOGL) for multi-stock comparison
- [ ] Add Price Change % and 52 Week High/Low KPI cards
- [ ] Add Volatility Score and Bullish/Bearish Days DAX measures
- [ ] Add Investment Return Simulator using What-If Parameter
- [ ] Add a second Stock Comparison page
- [ ] Schedule automatic data refresh on Power BI Service

---

---

> ⭐ If you found this useful, feel free to star the repository!