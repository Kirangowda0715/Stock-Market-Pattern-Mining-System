# 📉 StockMind: Pattern Mining & Relation Clustering System

> **A professional-grade terminal for detecting hidden market correlations using Association Rule Mining and AI-driven Anomaly Detection.**

[![FastAPI](https://img.shields.io/badge/Backend-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/Frontend-React-61DAFB?style=flat-square&logo=react&logoColor=black)](https://reactjs.org/)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)

## 🌟 Overview

StockMind is an advanced financial analytics platform designed to move beyond simple technical indicators. It treats the stock market as a complex data network, using **Unsupervised Learning** and **Frequent Pattern Mining** to identify relationships between assets that are invisible to the naked eye.

### 🚀 Key Features

*   **🧬 Relation Clustering:** Uses **K-Means** to group stocks based on fundamental and behavioral features (P/E Ratio, Market Cap, Volatility) to identify sector-agnostic peers.
*   **🔗 Association Rule Mining:** Implements the **Apriori algorithm** to discover high-confidence movement correlations (e.g., "If Stock A rises and B falls, Stock C has an 85% probability of rising").
*   **🚨 Anomaly Detection:** Leverages **Isolation Forests** to detect price and volume irregularities, providing early warning signals for potential market shifts.
*   **⚖️ Unified Backtesting Engine:** A high-precision engine that validates mining-derived signals against historical data, calculating **Sharpe Ratio**, **Max Drawdown**, and **Win Rate**.
*   **📊 Institutional Dashboard:** A modern, responsive UI built for data-heavy interactions and real-time visualization.

## 🛠️ Tech Stack

### Backend
- **Framework:** FastAPI (Asynchronous API)
- **Intelligence:** Scikit-learn, Mlxtend, NumPy, Pandas
- **Database:** SQLAlchemy (ORM), SQLite
- **Provider:** Yahoo Finance Integration

### Frontend
- **Framework:** React 18 (Vite)
- **Styling:** TailwindCSS
- **Visuals:** Recharts, Lucide Icons

---

## ⚙️ Setup Instructions

### 1. Prerequisites
- Python 3.10+
- Node.js 18+

### 2. Backend Setup
```bash
cd backend
# Create a virtual environment
python -m venv venv
source venv/bin/activate # Windows: venv\Scripts\activate
# Install dependencies
pip install -r requirements.txt
# Run the server
uvicorn main:app --reload --port 8000
```
The API will be available at `http://localhost:8000`. The SQLite database will be initialized automatically.

### 3. Frontend Setup
```bash
cd frontend
# Install dependencies
npm install
# Run the development server
npm run dev
```
The dashboard will be accessible at `http://localhost:5173`.

---

## 📂 Project Structure
- `/backend`: FastAPI application, mining engines, and backtesting logic.
- `/frontend`: React application and dashboard components.
- `/docs`: Detailed architecture and system guides.

## 📄 License
Distributed under the MIT License. See `LICENSE` for more information.

---
**Developed by [Your Name]** - *Showcasing Financial Engineering & Data Mining Expertise.*
