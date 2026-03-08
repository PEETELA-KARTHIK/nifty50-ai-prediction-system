# 📈 NIFTY 50 AI Prediction System

A production-ready, full-stack platform for predicting NIFTY 50 Index movements using multimodal deep learning with Explainable AI (XAI). Built with FastAPI, Next.js, and PyTorch.

[![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)](https://fastapi.tiangolo.com/)
[![Next.js](https://img.shields.io/badge/Next.js-black?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=for-the-badge&logo=PyTorch&logoColor=white)](https://pytorch.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

---

## 📋 Problem Statement

Stock market prediction is inherently complex, involving time-series data, external sentiment, and non-linear patterns. Traditional approaches rely on single-modality models (price data only), producing **black-box predictions** with no transparency. Investors cannot trust predictions they cannot understand, and most academic models never reach production deployment.

## 💡 Solution Overview

This system addresses all three challenges through a **multimodal architecture** that fuses:

1. **Technical Indicators** — RSI, MACD, Bollinger Bands, moving averages, and 20+ engineered features
2. **News Sentiment** — Real-time sentiment scores from financial news and social media (Reddit)
3. **Historical Sequences** — Temporal patterns captured by sequence modeling layers

Predictions are made **transparent** using SHAP-based Explainable AI (XAI), showing exactly which features drove each prediction with modality-level weights.

## ✨ Features

- 📊 **Real-Time Financial Dashboard** — Live NIFTY 50 charts, metrics, and trend visualization
- 🤖 **Multimodal Deep Learning** — PyTorch model combining tabular + sequential data
- 🔍 **Explainable AI (XAI)** — SHAP feature importance, modality weights, and prediction confidence intervals
- 👤 **User Management** — Watchlists, secure notes, custom price alerts
- 🔐 **Secure Authentication** — JWT-based email auth + Google OAuth 2.0
- 📰 **Sentiment Analysis** — Reddit and financial news sentiment integration
- 🔄 **Background Scheduler** — Automated data fetching and model re-inference
- 📡 **WebSocket Support** — Real-time updates to connected clients

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Backend API** | Python 3.11+, FastAPI, Pydantic, SQLAlchemy (async) |
| **Frontend** | Next.js 14, TypeScript, Tailwind CSS |
| **ML Model** | PyTorch (custom multimodal architecture) |
| **Explainability** | SHAP (SHapley Additive exPlanations) |
| **Database** | PostgreSQL (prod) / SQLite (dev) |
| **Cache** | Redis (optional, for sessions) |
| **Authentication** | JWT + Google OAuth 2.0 |
| **Real-time** | WebSocket via FastAPI |
| **Data Sources** | Yahoo Finance, Reddit API, Alpha Vantage |

## 🏗️ System Architecture

```mermaid
graph TD;
    Client[Next.js Frontend] -->|REST / WebSocket| API[FastAPI Backend]
    API -->|Reads/Writes| DB[(PostgreSQL)]
    API -->|Session/Cache| Redis[(Redis)]
    API -->|Inference| Model[PyTorch Prediction Engine]
    Model -->|XAI Insights| SHAP[SHAP Feature Importance]
    API -->|Sentiment| News[Reddit / News APIs]
    API -->|Market Data| Yahoo[Yahoo Finance API]
```

### Data Pipeline

```
Yahoo Finance → Raw OHLCV → Feature Engineering (20+ indicators)
                                    ↓
Reddit API → Sentiment Scores → Multimodal Fusion Layer
                                    ↓
                          PyTorch Model Inference
                                    ↓
                    Prediction + SHAP Explanation → Dashboard
```

## 🚀 Installation

### Prerequisites

- Python 3.11+
- Node.js 18+
- PostgreSQL 15+ (or SQLite for development)
- Redis (optional, for session caching)

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/nifty50-ai-prediction-system.git
cd nifty50-ai-prediction-system
```

### 2. Backend Setup

```bash
cd backend

# Create virtual environment
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Configure environment
cp app/.env.example app/.env
# Edit app/.env with your credentials
```

### 3. Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Configure environment (optional)
echo "NEXT_PUBLIC_API_URL=http://localhost:8000" > .env.local
```

### 4. Run the Application

**Option A — Using the batch script (Windows):**

```bash
run_all.bat
```

**Option B — Manual startup:**

```bash
# Terminal 1: Backend
cd backend
uvicorn app.main:app --reload

# Terminal 2: Frontend
cd frontend
npm run dev
```

- Backend API: `http://localhost:8000`
- Frontend UI: `http://localhost:3000`
- API Docs: `http://localhost:8000/docs` (Swagger UI)

## 📖 Usage

1. **Register/Login** — Create an account or use Google OAuth
2. **View Dashboard** — See live NIFTY 50 charts and current predictions
3. **Explore Predictions** — Click on any prediction to see SHAP explanations
4. **Manage Watchlist** — Add stocks and set custom price alerts
5. **View Sentiment** — Check the latest market sentiment from news sources

## 📁 Folder Structure

```
nifty50-ai-prediction-system/
├── backend/                    # FastAPI application
│   ├── app/
│   │   ├── api/v1/             # API route handlers
│   │   ├── core/               # Database, auth, dependencies
│   │   ├── ml/                 # ML inference & SHAP integration
│   │   ├── models/             # SQLAlchemy ORM models
│   │   ├── services/           # Background scheduler, data fetchers
│   │   ├── config.py           # Pydantic settings management
│   │   ├── main.py             # FastAPI entrypoint
│   │   └── schemas.py          # Pydantic request/response schemas
│   └── app/.env.example        # Environment variable template
├── frontend/                   # Next.js application
│   ├── src/app/                # App router pages
│   ├── src/components/         # Reusable UI components
│   ├── src/lib/                # API client layer
│   └── src/stores/             # Client-side state management
├── training/                   # Model training pipeline
│   ├── 01_data_collection.py   # Data sourcing scripts
│   ├── 02_feature_engineering.py
│   ├── 03_model_training.py    # PyTorch training loop
│   └── 04_export_model.py      # Model export for production
├── models/                     # Exported model weights (gitignored)
├── data/                       # Datasets (gitignored)
├── Documentation/              # Architecture docs
├── .gitignore
├── LICENSE
└── README.md
```

## 🔮 Future Improvements

- [ ] Add Transformer-based temporal encoding (replace LSTM layers)
- [ ] Integrate live WebSocket feeds for real-time price updates
- [ ] Deploy with Docker Compose (FastAPI + Next.js + PostgreSQL + Redis)
- [ ] Add Celery for async model re-training tasks
- [ ] Implement backtesting framework with historical performance metrics
- [ ] Add options chain data as additional modality
- [ ] Mobile-responsive PWA for the frontend

## ⚠️ Production Considerations

- **Never use default secrets** — Generate strong `SECRET_KEY` values for production
- **Revoke exposed credentials** — If you forked this repo, rotate any Google OAuth or API keys
- **Use PostgreSQL** — SQLite is for development only
- **Background Tasks** — Consider Celery + Redis for heavy model re-training workloads

## 👤 Author

**Karthik** — AI/ML Enthusiast & Full-Stack Developer

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
