# Data Quality Monitor

> A Vue.js dashboard that surfaces dataset completeness scores, duplicate detection, and anomaly flagging — backed by a Python Flask API and PostgreSQL database.

---

## 📋 Overview

Data quality is one of the most critical and overlooked parts of any analytics workflow. Before you can analyze data, you have to trust it.

The Data Quality Monitor is a full-stack web application that takes a dataset and returns a detailed quality report — showing what percentage of records are complete, where duplicates exist, which columns have null values, and where anomalies appear. Built to simulate the kind of data validation tooling used in real enterprise data operations environments.

---

## ✨ Features

- **Completeness score** — percentage of non-null values per column and overall dataset
- **Duplicate detection** — identifies and counts duplicate rows with the option to preview them
- **Null value breakdown** — column-by-column null count and percentage heatmap
- **Anomaly flagging** — statistical outlier detection using IQR method on numeric columns
- **CSV upload** — drag and drop a CSV file for instant quality analysis
- **PostgreSQL integration** — connect directly to a database table for live quality monitoring
- **Clean Vue.js UI** — responsive, component-based interface with real-time result rendering

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Front-End | Vue.js 3 |
| Backend API | Python · Flask |
| Data Processing | pandas · NumPy |
| Database | PostgreSQL |
| Styling | CSS3 · Flexbox |

---

## 🏗 Architecture

```
┌─────────────────────────────────┐
│        Vue.js Front-End         │
│                                 │
│  ┌──────────┐  ┌─────────────┐  │
│  │  Upload  │  │   Results   │  │
│  │Component │  │  Dashboard  │  │
│  └────┬─────┘  └──────┬──────┘  │
└───────┼───────────────┼─────────┘
        │               │
        ▼               ▲
┌─────────────────────────────────┐
│       Python Flask API          │
│                                 │
│  POST /analyze   GET /results   │
│                                 │
│  pandas quality checks:         │
│  - completeness score           │
│  - duplicate detection          │
│  - null value breakdown         │
│  - IQR anomaly flagging         │
└────────────────┬────────────────┘
                 │
                 ▼
┌─────────────────────────────────┐
│         PostgreSQL DB           │
│      (or uploaded CSV)          │
└─────────────────────────────────┘
```

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- Python 3.10+
- PostgreSQL (optional — CSV upload works without it)

### Installation

```bash
# Clone the repo
git clone https://github.com/sarahmhalverson/data-quality-monitor.git
cd data-quality-monitor

# Install front-end dependencies
cd frontend
npm install
npm run dev

# Install backend dependencies
cd ../backend
pip install -r requirements.txt
python app.py
```

### Environment Variables

```bash
# backend/.env
DATABASE_URL=postgresql://user:password@localhost:5432/your_db
FLASK_ENV=development
```

---

## 📸 Screenshots

*Screenshots coming soon — project in progress.*

---

## 👩‍💻 Built By

**Sarah Halverson** — sole developer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/sarahmhalverson)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:sarahmhalve@gmail.com)
