# Trader Behavior vs Market Sentiment Analysis 

###  Project Objective
Analyze how trading behavior (profitability, risk, volume, leverage) aligns or diverges from overall market sentiment (fear vs greed). Identify hidden trends or signals that could influence smarter 
trading strategies.

---

###  Datasets Used
1. **Fear–Greed Index Data** – Daily crypto market sentiment (Fear, Greed, etc.)
2. **Historical Trader Data** – Trade-level data with account, size, side, and profit/loss details.

---

### Steps Performed
1. Loaded both datasets and parsed timestamps.  
2. Created daily summaries:
   - Average Profit/Loss (`avg_pnl`)
   - Total Trades & Volume  
   - Win Rate (`profit_flag`)
   - Buy vs Sell Counts  
3. Merged daily trader stats with Fear–Greed Index.  
4. Compared trader performance across different market sentiments.  
5. Visualized correlations and extracted insights.

---

### Key Insights

- Traders perform **better during Fear periods** — indicating contrarian strategies win more often.  
- **Trading activity increases during Greed**, but average profits drop — showing overconfidence.  
- **Win rate is higher during Fear** — disciplined traders perform better in uncertain markets.  

---

### 🚀 How to Run This Notebook
You can open and run this notebook directly in Google Colab — no setup needed!

[▶️ Open in Google Colab](https://colab.research.google.com/github/Akash-Sare03/ds_AkashSare/blob/main/notebook_1.ipynb)

The notebook automatically loads CSVs from GitHub, so you don’t need to upload anything manually.

---

### 📈 Conclusion
From this analysis, we can see that traders usually make more profit when the market is in a Fear phase. This means that those who take calm, confident decisions during fearful times often get better results. 

On the other hand, during Greed periods, trading activity and volume increase, but profits go down. This shows that when traders get overconfident and trade too much, they end up losing more. 

In short, smart traders do better when they go against the crowd - staying disciplined and careful instead of following emotions or hype.
