# 📈 Nifty 500 Momentum Strategy (Clenow Method)

A backtest implementation of the **Clenow Momentum Strategy** applied to the **Nifty 500 Index**, inspired by the book *"Stocks on the Move"* by Andreas F. Clenow.

---

## 🚀 Overview

This project tests a **systematic momentum-based investing strategy** on Indian equities using:

* Nifty 500 universe
* Relative strength ranking
* Volatility-adjusted position sizing
* Periodic rebalancing

---

## 🧠 Strategy Logic

1. Select stocks from the Nifty 500 universe
2. Calculate momentum (typically 90–180 day returns)
3. Rank stocks based on momentum
4. Filter top-performing stocks
5. Allocate capital using volatility scaling
6. Rebalance portfolio periodically

---

## 📊 Features

* Historical backtesting (10 years)
* Benchmark comparison (Nifty 500)
* Performance metrics
* Equity curve visualization

---

## 🛠️ Installation

```bash
pip install -r requirements.txt
```

---

## ▶️ Run the Project

If using notebook:

```bash
jupyter notebook notebooks/Nifty500_Momentum.ipynb
```

Or if converted to script:

```bash
python src/strategy.py
```

---

## 📦 Requirements

* pandas
* numpy
* yfinance
* scipy
* matplotlib
* seaborn
* tqdm

---

## 📈 Sample Output

* Equity curve vs benchmark
* Drawdown analysis
* Portfolio performance

---

## ⚠️ Disclaimer

This project is for **educational purposes only**.
It is **not financial advice**. Trading involves risk.

---

## 💡 Future Improvements

* Add transaction costs
* Live trading integration
* Factor combination (momentum + value)
* Optimization of rebalance frequency

---

## 🤝 Contributing

Feel free to fork and improve!

---
