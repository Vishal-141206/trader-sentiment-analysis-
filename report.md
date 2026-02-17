# Trader Performance vs Market Sentiment  
**Primetrade.ai — Data Science Intern Assignment**

---

## Methodology

Two datasets were used: daily Bitcoin market sentiment and Hyperliquid trade-level data.  
Trades were aligned with sentiment using calendar date.

The analysis pipeline included:

1. Data validation (missing values, duplicates, structure)
2. Timestamp standardization to daily granularity
3. Dataset merge by date
4. Feature engineering:
   - Trade profitability indicator (win / loss)
   - Trade size segmentation (large vs small)
   - Trading frequency segmentation (frequent vs infrequent)
   - Trader consistency segmentation (consistent vs inconsistent)
5. Aggregation of performance and behavioral metrics across sentiment regimes
6. Visualization of distributions and segment comparisons

**Note:** The dataset did not contain explicit leverage values, so leverage-based behavioral analysis was not performed.

---

## Performance Differences Across Sentiment Regimes

### Profitability
Average trader profitability varies significantly across market sentiment.  
Both mean PnL and win rate are highest during **Extreme Greed**, indicating that strongly bullish market conditions produce the most favorable trading environment.

PnL distributions also widen during emotional sentiment regimes, showing increased volatility and larger outcome dispersion.

---

### Behavioral Changes

#### Position Sizing
Trade size distributions show the largest and most variable positions during **Fear** periods.  
This indicates elevated risk-taking when market sentiment is negative.

#### Trading Activity
Trade counts increase when sentiment is emotionally strong (Fear or Greed), suggesting that market emotion drives participation and engagement.

#### Directional Behavior
Directional activity varies across sentiment regimes, reflecting adaptive positioning based on perceived market opportunity.

---

## Trader Segmentation Results

### Large vs Small Traders
Large position traders consistently generate substantially higher average PnL across all sentiment regimes.  
Small traders produce minimal average returns.

**Interpretation:** Profitability strongly scales with capital deployment.

---

### Frequent vs Infrequent Traders
Infrequent traders achieve higher profitability during strongly directional markets, especially Greed and Extreme Greed periods.

**Interpretation:** Selective participation can outperform continuous trading.

---

### Consistent vs Inconsistent Traders
Consistent winning traders achieve their strongest performance during Extreme Fear.

**Interpretation:** Experienced traders are better able to exploit panic-driven price dislocations.

---

## Key Insights

1. Trader profitability and win rate peak during strongly bullish sentiment.
2. Traders take larger and riskier positions during Fear periods.
3. Emotional market regimes increase trading activity and outcome volatility.
4. Capital size is a dominant determinant of profitability.
5. Selective trading can outperform continuous market participation.
6. Skilled traders benefit most from panic-driven market conditions.

---

## Strategy Recommendations

### 1. Risk Management During Fear
Reduce position size and avoid aggressive exposure during negative sentiment regimes due to elevated volatility and risk concentration.

---

### 2. Momentum Participation During Extreme Greed
Increase participation during strong bullish sentiment and prioritize trend-following strategies, where both profitability and win probability are highest.

---

### 3. Capital Scaling
Gradually increase position size as experience and risk management improve, as larger capital deployment is strongly associated with higher returns.

---

## Conclusion

Market sentiment has a measurable impact on trader behavior and performance. Emotional regimes influence participation, risk-taking, and profitability. Bullish sentiment provides the most favorable trading environment, while fear-driven markets encourage aggressive but riskier positioning. Incorporating sentiment awareness into trading decisions can improve both risk management and return potential.
