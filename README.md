# 📊 Trader Behavior Insights — Bitcoin Fear & Greed × Hyperliquid

> **Assignment Submission** | Junior Data Scientist – Trader Behavior Insights | PrimeTrade.ai

---

## 🧠 Project Overview

This project explores the relationship between **Bitcoin market sentiment** (Fear & Greed Index) and **trader performance** on the Hyperliquid decentralized exchange. Using a combination of exploratory data analysis, statistical insights, and machine learning models, the goal is to uncover hidden patterns that can drive smarter trading strategies.

---

## 📁 Datasets Used

| Dataset | Description |
|---|---|
| `historical_data.csv` | Trade-level data from Hyperliquid — account, coin, execution price, size (tokens & USD), side, timestamp, closed PnL, fees, and more |
| `fear_greed_index.csv` | Daily Bitcoin Fear & Greed Index — timestamp, value (0–100), and classification (Extreme Fear → Extreme Greed) |

---

## 🔍 Key Questions Answered

- Do traders take **more risk** (larger position sizes) during Greed vs Fear periods?
- Is trader **win rate and PnL higher** on Greed days or Fear days?
- Do traders prefer **BUY or SELL** positions based on market sentiment?
- Can we **predict trade profitability** using sentiment as a feature?
- What **trader personas** exist based on behavior patterns?
- Are there **anomalous trades** concentrated around extreme sentiment events?

---

## 📊 Analysis & Visualizations

| Plot | Description |
|---|---|
| Trade Volume by Sentiment | Number of trades and total USD volume across Fear / Neutral / Greed |
| Win Rate & Avg PnL | How profitable traders are under each sentiment condition |
| Trade Size Distribution | Position sizing behavior across sentiment categories |
| BUY vs SELL Ratio | Directional bias of traders during Fear vs Greed |
| PnL Heatmap | Average PnL across Sentiment × Day of Week |
| Fear & Greed Timeline | Historical trend of the index with Fear/Greed zones highlighted |

---

## 🤖 Machine Learning Models

### 1. 🎯 Trade Profitability Prediction
Predicts whether a trade will be profitable using sentiment, trade size, side, and day of week.

| Model | Accuracy |
|---|---|
| Logistic Regression | Baseline |
| Random Forest | + Feature Importance |
| XGBoost | Best Performer |

### 2. 👥 Trader Clustering (K-Means)
Groups traders into personas based on win rate, average PnL, position size, and the sentiment they trade in most.

**Example Clusters:**
- 🔴 **High-Risk Aggressive** — large sizes, low win rate, trades during Greed
- 🟡 **Conservative Low-Volume** — small sizes, moderate win rate
- 🟢 **Sentiment-Aware Strategic** — higher win rate, trades aligned with sentiment shifts

### 3. 🚨 Anomaly Detection (Isolation Forest)
Flags unusual trades with abnormal size/PnL combinations — often concentrated around Extreme Fear or Extreme Greed events.

---

## 💡 Key Insights

1. **Greed drives volume** — more trades and higher USD volume occur during Greed periods
2. **Fear ≠ bad performance** — some traders actually perform better during Fear by shorting or being contrarian
3. **BUY bias during Greed** — traders overwhelmingly go long when sentiment is bullish
4. **Sentiment is a predictive feature** — including Fear & Greed value improves ML model accuracy
5. **Anomalous trades cluster around extremes** — Extreme Fear and Extreme Greed generate the most outlier behavior

---

## 🗂️ Project Structure

```
📦 trader-behavior-insights/
├── 📓 trader_behavior_insights.ipynb   # Main analysis notebook
├── 📄 historical_data.csv              # Hyperliquid trader data
├── 📄 fear_greed_index.csv             # Bitcoin Fear & Greed Index
├── 🖼️ plots/                           # All generated visualizations
│   ├── plot1_volume_by_sentiment.png
│   ├── plot2_winrate_pnl.png
│   ├── plot3_size_distribution.png
│   ├── plot4_buy_sell_ratio.png
│   ├── plot5_heatmap_pnl.png
│   ├── plot6_fg_timeline.png
│   ├── plot7_feature_importance.png
│   ├── plot8_confusion_matrix.png
│   ├── plot9_elbow.png
│   ├── plot10_clusters.png
│   └── plot11_anomalies.png
└── 📄 README.md
```

---

## ⚙️ How to Run

### Option 1 — Local (Jupyter)
```bash
# Clone the repo
git clone https://github.com/rythems/trader-behavior-insights
cd trader-behavior-insights

# Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn xgboost plotly

# Launch notebook
jupyter notebook trader_behavior_insights.ipynb
```

### Option 2 — Google Colab
1. Upload the notebook and both CSV files to Colab
2. Run all cells top to bottom

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Python 3.10 | Core language |
| Pandas & NumPy | Data cleaning & manipulation |
| Matplotlib & Seaborn | Visualizations |
| Scikit-learn | ML models, clustering, anomaly detection |
| XGBoost | Best-performing classification model |

---

## 👤 Author

**Adarsh**
- GitHub: [@rythems](https://github.com/rythems)
- Submission for: **Junior Data Scientist – Trader Behavior Insights @ PrimeTrade.ai**

---

*"While others analyze historical data, this project shapes the future of crypto trading intelligence."*
