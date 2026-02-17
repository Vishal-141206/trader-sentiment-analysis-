# Trader Performance vs Market Sentiment  
**Primetrade.ai — Data Science Intern Assignment**

---

## Project Overview
This project analyzes how Bitcoin market sentiment (Fear / Greed index) influences trader behavior and performance on the Hyperliquid trading platform.

The objective is to evaluate whether emotional market regimes affect:
- Trader profitability
- Win probability
- Trading activity
- Position sizing behavior
- Performance across different trader segments

The analysis also derives actionable trading rules based on observed patterns.

---

## Datasets

### 1. Bitcoin Market Sentiment
Daily sentiment classification representing overall market psychology:
- Extreme Fear
- Fear
- Neutral
- Greed
- Extreme Greed

---

### 2. Hyperliquid Historical Trader Data
Trade-level dataset including:
- Account identifier
- Trade size (USD)
- Execution price
- Trade direction
- Closed Profit and Loss (PnL)
- Timestamp

Each trade was aligned with the corresponding daily sentiment value.

---

## Methodology

### Data Preparation
- Loaded and validated both datasets (shape, missing values, duplicates)
- Converted timestamps to daily format
- Merged trades with sentiment by date
- Removed unmatched sentiment rows (minimal)
- Engineered analytical features:
  - Profit indicator (win / loss)
  - Trade size groups (large vs small)
  - Trading frequency groups (frequent vs infrequent)
  - Trader consistency groups (consistent vs inconsistent)

**Note:** The dataset did not contain leverage information, so leverage-based analysis was not performed.

---

## Analysis Performed

### Performance Analysis
- Average PnL by sentiment
- Win rate by sentiment
- Profit distribution comparison

### Behavioral Analysis
- Trade size distribution by sentiment
- Trading activity levels
- Directional trading behavior

### Trader Segmentation
- Large vs Small position traders
- Frequent vs Infrequent traders
- Consistent vs Inconsistent traders

---

## Visual Evidence (Charts Produced)

1. **PnL Distribution by Market Sentiment**  
   Shows profit variability and extreme outcomes across sentiment regimes.

2. **Win Rate by Market Sentiment**  
   Compares probability of profitable trades.

3. **Trade Size Distribution by Sentiment**  
   Reveals risk-taking behavior under different emotional conditions.

4. **Large vs Small Trader Performance**  
   Demonstrates impact of capital size on profitability.

---

## Key Insights

### 1. Profitability peaks during Extreme Greed
- Highest average PnL and highest win rate
- Strong bullish conditions create the most favorable trading environment

---

### 2. Traders take larger and riskier positions during Fear
- Largest trade sizes observed when sentiment is negative
- Indicates aggressive positioning or emotional trading behavior

---

### 3. Emotional markets increase trading activity and volatility
- Trade counts and profit dispersion increase in Fear and Greed regimes
- Market emotion drives participation and outcome variability

---

### 4. Large traders dominate profitability
- Large position traders consistently generate much higher returns
- Small traders show minimal average profitability

---

### 5. Selective trading outperforms constant trading
- Infrequent traders achieve strong profits during strong trends
- Strategic participation can outperform continuous activity

---

### 6. Skilled traders exploit panic-driven markets
- Consistent traders perform strongly during Extreme Fear
- Indicates ability to capitalize on market dislocations

---

## Strategy Recommendations

### Risk Management During Fear
- Reduce position size and exposure
- Avoid aggressive entries
- Focus on capital preservation

---

### Momentum Participation During Extreme Greed
- Increase participation in strong bullish trends
- Favor trend-following strategies
- Align positions with market direction

---

### Capital Scaling
- Profitability increases significantly with position size
- Gradual capital scaling improves long-term performance

---

## Repository Structure

```
TRADER-SENTIMENT-ANALYSIS/
│
├── data/
│   ├── fear_greed_index.csv
│   └── historical_data.csv
│
├── analysis.ipynb
│
├── report.md
└── README.md
```

---

## How to Run

Install dependencies:
```
pip install pandas numpy matplotlib seaborn
```

Run the analysis:
```
jupyter notebook analysis.ipynb
```

---

## Tools Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn

---

## Conclusion
Market sentiment has a measurable impact on trader behavior and performance. Emotional market regimes influence risk-taking, trading participation, and profitability. Bullish sentiment provides the most favorable trading conditions, while fear-driven markets encourage aggressive but riskier behavior.

Understanding sentiment dynamics can improve trading strategy, risk management, and decision-making.

---
