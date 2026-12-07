# 🚀 ML Efficiency Analyzer

> **Compare Machine Learning algorithms based on Accuracy, Memory Usage, Computational Cost, and Inference Time.**

![GitHub repo size](https://img.shields.io/github/repo-size/vishakha2121/ml-efficiency-analyzer?color=blue)
![GitHub stars](https://img.shields.io/github/stars/vishakha2121/ml-efficiency-analyzer?style=social)
![GitHub forks](https://img.shields.io/github/forks/vishakha2121/ml-efficiency-analyzer?style=social)
![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)
![React](https://img.shields.io/badge/React-18+-61DAFB.svg)
![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-009688.svg)
![Gemini API](https://img.shields.io/badge/Gemini-API-orange.svg)

---

## 📌 Why I built this? (Motivation)

While learning Machine Learning, I realized that **accuracy alone is misleading**. A model that is 2% more accurate but 10x slower and uses 10x more memory is often the wrong choice for production. 

I built this tool to visualize the full tradeoff — **Accuracy vs Memory vs Computational Cost vs Inference Time** — in a single, clean dashboard. No more guessing which algorithm to use.

---

## ✨ Key Features

- 📁 **Dataset Upload:** Upload your own CSV dataset or choose from built-in datasets (Iris, Wine, Breast Cancer).
- ⚙️ **Multiple Algorithms:** Select from 7+ ML algorithms (Logistic Regression, Random Forest, SVM, KNN, Decision Tree, Naive Bayes, Gradient Boosting).
- 📊 **4 Core Metrics:** Benchmarks every algorithm on:
  - ✅ **Accuracy**
  - 💾 **Memory Usage** (via `psutil` & `tracemalloc`)
  - ⏱️ **Computational Cost** (Training Time)
  - ⚡ **Inference Time** (Prediction Latency)
- 📈 **Interactive Charts:** Beautiful visualizations (Bar, Radar, Scatter) using Recharts.
- 🤖 **AI Insights:** Integrated with **Google Gemini API** for smart, natural-language recommendations.
- 📥 **Export Results:** Download your benchmark reports in CSV/JSON format.
- 🌙 **Modern UI:** Fully responsive, dark mode with glassmorphism effects.

---

## 🧠 Deep Dive: Why these 4 Metrics?

This project focuses on the **4 pillars of ML model efficiency**:

| Metric | What it means | How it's measured | Why it matters |
|--------|---------------|-------------------|----------------|
| **Accuracy** | How often the model predicts correctly. | `sklearn.metrics.accuracy_score` | It tells you *if* the model is good. |
| **Memory Usage** | RAM consumed during training and prediction. | `tracemalloc` (peak) + `psutil` (process RAM delta) | Critical for edge devices, mobile apps, and limited servers. |
| **Computational Cost** | CPU time and effort to train the model. | `time.perf_counter()` around `.fit()` | Time is money. Slow models cost more in cloud bills. |
| **Inference Time** | Speed of making a single prediction. | `time.perf_counter()` around `.predict()` (averaged) | Real-time apps (like fraud detection) cannot wait. |

---

## 🛠️ Tech Stack

**Frontend:**
- **React.js (Vite)** — Fast, modern frontend framework.
- **TailwindCSS** — Utility-first CSS for beautiful, responsive UI.
- **Recharts** — Composable charting library for React.
- **Axios** — Promise-based HTTP client for API calls.
- **React Router** — For smooth client-side routing.

**Backend:**
- **Python (FastAPI)** — High-performance web framework for APIs.
- **Scikit-learn** — Industry standard for ML algorithms.
- **Pandas & NumPy** — Data manipulation and numerical computing.
- **SQLAlchemy + SQLite** — ORM and lightweight database for storing results.
- **`psutil` & `tracemalloc`** — For accurate memory and time profiling.

**AI Integration:**
- **Google Gemini API** — To generate natural language recommendations based on benchmark results.

---

## 📂 Full Project Structure

```text
ml-efficiency-analyzer/
│
├── backend/
│   ├── app/
│   │   ├── main.py                  # FastAPI entry point
│   │   ├── config.py                # Env variables
│   │   ├── database.py              # DB connection
│   │   ├── models.py                # DB Models
│   │   ├── schemas.py               # Pydantic schemas
│   │   ├── routers/                 # API endpoints
│   │   ├── services/                # Core logic (ML, Gemini)
│   │   ├── ml/                      # Algorithms & Profiling
│   │   └── utils/                   # Helpers & Loggers
│   ├── database/                    # SQLite DB files
│   ├── uploads/                     # User uploaded datasets
│   ├── tests/                       # Pytest files
│   ├── requirements.txt
│   └── .env.example
│
├── frontend/
│   ├── src/
│   │   ├── api/                     # Axios calls
│   │   ├── components/              # Reusable UI (Buttons, Cards, Charts)
│   │   ├── pages/                   # Dashboard, Results, etc.
│   │   ├── hooks/                   # Custom React hooks
│   │   ├── utils/                   # Formatting helpers
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── tailwind.config.js
│   ├── package.json
│   └── .env.example
│
├── docs/                            # Architecture & screenshots
├── .gitignore
└── README.md


# Navigate to backend
cd backend

# Create virtual environment
python -m venv venv

# Activate virtual environment
# Windows:
venv\Scripts\activate
# Mac/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Setup environment variables
# Rename .env.example to .env and add your GEMINI_API_KEY
# Example: GEMINI_API_KEY=your_key_here

# Initialize database
python database/init_db.py

# Run the server
uvicorn app.main:app --reload


# Open a new terminal and navigate to frontend
cd frontend

# Install dependencies
npm install

# Setup environment variables
# Rename .env.example to .env and set VITE_API_BASE_URL=http://localhost:8000

# Run the development server
npm run dev