# System Architecture & Technical Deep-Dive

This document outlines the engineering decisions and mathematical models powering the **StockMind** platform.

## 🏛️ High-Level Design

StockMind follows a decoupled **Client-Server architecture**. The system is designed to handle high-compute data mining tasks asynchronously in the backend while providing a low-latency, responsive experience in the frontend.

### System Overview
```mermaid
graph TD
    User([User]) <--> Frontend[React Dashboard]
    Frontend <--> API[FastAPI Gateway]
    
    subgraph "Intelligence Engine"
        API --> Mining[Mining Modules]
        API --> BT[Backtesting Engine]
        Mining --> Clustering[K-Means Clustering]
        Mining --> Association[Apriori Pattern Mining]
        Mining --> Anomaly[Isolation Forest Detection]
    end
    
    subgraph "Data Layer"
        Mining <--> DB[(SQLite + SQLAlchemy)]
        BT <--> YF[Yahoo Finance API]
        DB <--> YF
    end
```

---

## 🧬 Intelligence Modules

### 1. Relation Clustering (Unsupervised Learning)
- **Algorithm:** K-Means.
- **Feature Set:** P/E Ratio, Market Cap, 52-Week High/Low, and Volatility.
- **Objective:** To identify "behavioral peers." For example, a tech stock and a biotech stock might cluster together during high-volatility periods, revealing non-sector correlations.
- **Optimization:** Features are standardized using `StandardScaler` to ensure the Euclidean distance calculation is not biased by varying scales (e.g., Market Cap in billions vs. P/E ratio).

### 2. Association Rule Mining (Frequent Pattern Discovery)
- **Algorithm:** Apriori / FP-Growth.
- **Transaction Modeling:** Price movements are discretized into states (e.g., UP, DOWN, NEUTRAL).
- **Metric Logic:** We mine for rules with a minimum **Confidence** of 0.6 and **Support** of 0.1. 
- **Business Logic:** This identifies sequences of events. *Rule: {AAPL: UP, MSFT: UP} => {GOOGL: UP}* suggests a strong intra-sector momentum correlation.

### 3. Anomaly Detection
- **Algorithm:** Isolation Forest.
- **Why Isolation Forest?** Unlike Z-Score or IQR, Isolation Forest is effective in high-dimensional space and doesn't assume a normal distribution.
- **Scoring:** Outliers are identified based on their "isolation" in a set of random trees. This is used to flag potential "pump-and-dump" scenarios or flash crashes.

---

## ⚖️ Backtesting Engine

The backtester is a custom event-driven simulation engine.

### Signal Aggregation Logic
The engine can combine signals from multiple mining modules using a **Weighted Voting Mechanism**:
- **Unanimous:** Only trade if all modules (Anomaly, Clustering, Association) agree.
- **Majority:** Trade if 2 out of 3 modules agree.
- **Weighted:** Modules are assigned confidence weights (e.g., Anomaly = 0.5, Association = 0.3, Clustering = 0.2).

### Performance Metrics
We calculate institutional-grade metrics to evaluate strategy robustness:
- **Annualized Return:** Normalized yearly performance.
- **Sharpe Ratio:** Risk-adjusted return calculation.
- **Max Drawdown:** Peak-to-trough decline during the testing period.

---

## 🛠️ Performance Optimizations
1.  **Asynchronous I/O:** FastAPI's `async` endpoints ensure the server remains responsive even during heavy data fetching from Yahoo Finance.
2.  **ORM Caching:** SQLAlchemy is used to minimize redundant API calls by caching historical fundamental data locally.
3.  **Vite HMR:** Frontend development is optimized with Vite for near-instant hot module replacement.
