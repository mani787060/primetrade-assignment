# Trader Performance vs. Bitcoin Market Sentiment

### Primetrade.ai — Data Science Internship Assignment

An exploratory data analysis project investigating the relationship between **Bitcoin market sentiment and trader performance** using historical trading data from the Hyperliquid decentralized exchange and the Bitcoin Fear & Greed Index.

---

## 📌 Project Overview

Does market sentiment influence how traders perform?

This project explores the relationship between Bitcoin market sentiment and trading performance by combining two datasets:

- **Hyperliquid Historical Trading Data:** Contains trader accounts, trading activity, profit and loss (PnL), fees, trade direction, position sizes, and timestamps.
- **Bitcoin Fear & Greed Index:** Represents market sentiment through daily sentiment scores and classifications ranging from Extreme Fear to Extreme Greed.

The analysis investigates how trading performance, win rates, position sizes, and trading directions vary across different market sentiment conditions.

The primary objective is to identify meaningful patterns in trader behavior and translate the findings into practical, data-driven trading insights.

## 🎯 Project Objectives

- Explore historical trading activity and Bitcoin market sentiment.
- Clean and preprocess both datasets.
- Combine trading records with daily market sentiment.
- Analyze trader performance across different sentiment categories.
- Compare BUY and SELL trading performance.
- Investigate the relationship between position size and market sentiment.
- Analyze monthly PnL trends.
- Identify top-performing cryptocurrencies and traders.
- Compare individual trader performance across sentiment conditions.
- Develop actionable insights based on the analysis.

## 📂 Datasets

The project uses two datasets.

### 1. Historical Trading Data

**File:** `historical_data.csv`

Contains historical trading records from the Hyperliquid decentralized exchange.

| Information | Description |
|---|---|
| Account | Trader account identifier |
| Coin | Cryptocurrency traded |
| PnL | Profit or loss associated with a trade |
| Fees | Trading fees |
| Direction | BUY or SELL |
| Size | Trade or position size |
| Timestamp | Time associated with the trade |

**Dataset size:** 211,224 rows.

### 2. Bitcoin Fear & Greed Index

**File:** `fear_greed_index.csv`

Contains daily Bitcoin market sentiment information.

| Information | Description |
|---|---|
| Date | Date of sentiment observation |
| Value | Numerical sentiment score |
| Classification | Sentiment category |

The sentiment categories include:

- Extreme Fear
- Fear
- Neutral
- Greed
- Extreme Greed

**Dataset size:** 2,644 rows.

**Analysis period:** May 2023 – May 2025.

> Both datasets are used to investigate historical patterns. The findings should not be interpreted as proof that sentiment directly causes changes in trading performance.

## 🛠️ Tools and Technologies

| Technology | Purpose |
|---|---|
| Python | Data analysis and processing |
| Pandas | Data cleaning, manipulation, grouping, and merging |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |

## 📖 Methodology and Analysis Workflow

The project follows a structured data analysis workflow.

### 1. Imports and Setup

- Import the required Python libraries.
- Configure the analysis and visualization environment.
- Prepare the tools needed for data manipulation and exploration.

### 2. Data Loading and Inspection

Load both CSV datasets and examine their structure.

Key activities:

- Inspect dataset dimensions.
- Review column names and data types.
- Examine sample records.
- Understand the available trading and sentiment information.

### 3. Data Preprocessing and Dataset Merging

Prepare the datasets for combined analysis.

Key activities:

- Parse timestamp and date columns.
- Standardize date information where necessary.
- Check the datasets for missing or inconsistent values.
- Align trading records with their corresponding daily sentiment information.
- Merge the datasets using the relevant date fields.

The merged dataset provides a common foundation for studying trader performance under different market sentiment conditions.

### 4. Overall Trading Statistics

Explore the overall trading activity and performance.

The analysis considers:

- Total trading activity.
- Aggregate PnL.
- Trading performance.
- Account-level activity.
- General patterns in the trading data.

### 5. Performance Across Market Sentiment

Compare trader performance across the different Fear & Greed categories.

Key metrics include:

- Average PnL.
- Win rate.
- Performance under different sentiment conditions.

This helps identify whether trading outcomes vary across different market environments.

### 6. BUY vs. SELL Performance

Investigate how trading direction relates to market sentiment.

The analysis compares:

- BUY trade performance.
- SELL trade performance.
- Average PnL by trading direction.
- Performance differences across sentiment categories.

This section helps explore whether one trading direction performs differently under particular sentiment conditions.

### 7. Trade Size Analysis

Study how position sizes change across market sentiment categories.

The objective is to understand:

- Whether traders increase or decrease position sizes during Fear.
- How position sizing changes during Greed.
- Whether capital allocation patterns differ across sentiment regimes.

### 8. Monthly PnL Trends

Analyze trading performance over time.

Key activities:

- Aggregate PnL by month.
- Identify stronger and weaker performance periods.
- Examine changes in monthly trading profitability.
- Explore the relationship between market conditions and monthly performance.

### 9. Top-Performing Coins

Explore cryptocurrency-level performance to identify assets associated with stronger trading outcomes.

This provides an additional perspective on how performance varies across traded assets.

### 10. Individual Trader Performance

Compare account-level performance using trader-specific metrics.

The analysis explores:

- Individual PnL.
- Win rates.
- Trading performance.
- Differences between trader accounts.

### 11. Trader Performance Across Sentiment

Examine how individual traders perform under different market sentiment conditions.

A sentiment-based heatmap helps compare win rates across accounts and sentiment categories.

This makes it easier to identify traders with relatively consistent performance across changing market environments.

### 12. Strategic Insights

Bring together the findings from the analysis to identify potential trading patterns.

The insights focus on:

- Market sentiment and trader profitability.
- Trading direction and performance.
- Position sizing behavior.
- Monthly performance trends.
- Differences between individual traders.

### 13. Final Summary

Present the major findings and numerical observations from the analysis.

The final summary connects the analytical results with practical interpretations.

## 📊 Key Findings

The following findings are reported by the analysis in this project.

### 1. Extreme Greed and Trading Performance

- Extreme Greed recorded the highest reported average PnL of **$67.89 per trade**.
- The reported win rate was **46.5%**.

### 2. SELL Performance During Extreme Greed

- SELL trades recorded an average PnL of **$114.58**.
- BUY trades recorded an average PnL of **$10.50**.
- This represents an approximately **10.9× difference** in average PnL.

This is an interesting pattern that deserves further investigation rather than being treated as a guaranteed trading strategy.

### 3. Position Sizing During Fear

- Traders reportedly deployed approximately **2.5× larger positions during Fear** compared with other sentiment conditions.

This suggests a potentially interesting relationship between market sentiment and position sizing behavior.

### 4. Consistent Trader Performance

- The best-performing trader recorded a reported win rate of **81.09%** across all sentiment regimes.

### 5. Monthly Performance

- December 2024 was the reported peak month.
- Aggregate PnL reached approximately **$3.01 million**.

### 6. Overall Cohort Performance

- Total reported cohort PnL: **$10.30 million**.
- Number of trader accounts: **32**.
- Analysis period: Approximately two years.

> **Important:** These are descriptive findings from the analyzed data. They do not establish causation, guarantee future performance, or account for every possible trading risk. Average PnL and win rate should also be interpreted alongside trade count, fees, exposure, and risk.

## 🔍 Important Analytical Considerations

When interpreting the results, several factors should be considered:

- **Correlation vs. Causation:** A relationship between sentiment and PnL does not prove that sentiment causes trading outcomes.
- **Sample Size:** Individual traders and sentiment categories may contain different numbers of trades.
- **Trading Fees:** Fees can influence net profitability and should be considered when comparing trading strategies.
- **Market Conditions:** Volatility and broader market movements may also influence performance.
- **Position Size:** Larger positions can increase both potential gains and potential losses.
- **Data Alignment:** Trading timestamps and daily sentiment dates must be aligned consistently.
- **Survivorship and Selection Bias:** The analyzed accounts may not represent every trader or trading strategy.

## 📁 Project Structure

The repository contains the Python analysis file and supporting project documentation and datasets.

```text
primetrade-assignment/
│
├── primetrade_assignment.py   # Main Python analysis file
├── historical_data.csv        # Hyperliquid trading dataset
├── fear_greed_index.csv       # Bitcoin Fear & Greed Index
└── README.md                  # Project documentation
```

*The filename shown above should match the actual Python file uploaded to the repository.*

## 🚀 Getting Started

### Prerequisites

- Python 3.10 or later.
- pip package manager.

### 1. Clone the Repository

```bash
git clone https://github.com/mani787060/primetrade-assignment.git
```

### 2. Navigate to the Project Directory

```bash
cd primetrade-assignment
```

### 3. Install Required Libraries

```bash
pip install pandas numpy matplotlib
```

### 4. Prepare the Datasets

Make sure both CSV files are available in the directory expected by the Python file:

```text
historical_data.csv
fear_greed_index.csv
```

### 5. Run the Analysis

```bash
python primetrade_assignment.py
```

Replace the filename with the actual Python filename if it differs.

## 📈 Skills Demonstrated

This project demonstrates practical experience in:

- Exploratory Data Analysis (EDA).
- Data cleaning and preprocessing.
- Working with multiple datasets.
- Date and time processing.
- Data merging and integration.
- GroupBy and aggregation operations.
- Financial and trading data analysis.
- Statistical comparisons.
- Trader performance evaluation.
- Data visualization.
- Translating analytical findings into business insights.

## 💡 Conclusion

This project explores how Bitcoin market sentiment relates to trader performance on the Hyperliquid decentralized exchange.

By combining historical trading records with the Fear & Greed Index, the analysis examines differences in profitability, trading direction, position sizing, monthly PnL, and individual trader performance.

The findings highlight interesting patterns, particularly around Extreme Greed, SELL trade performance, and position sizing during Fear.

Overall, the project demonstrates how exploratory data analysis can transform raw trading data into meaningful observations and support more informed decision-making.

## 👨‍💻 Author

**Mani Ratan**

- GitHub: [mani787060](https://github.com/mani787060)
- LinkedIn: [Mani Ratan](https://www.linkedin.com/in/mani-ratan-159963289)
- Email: mani787060@gmail.com

---

*Submitted as part of the Primetrade.ai Data Science Internship application process.*

⭐ If you find this project interesting, consider giving the repository a star!
