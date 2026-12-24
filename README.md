# Cohort Retention Analyzer

![Python Version](https://img.shields.io/badge/python-3.10%2B-blue.svg)
![Build Status](https://img.shields.io/badge/build-passing-brightgreen.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![Code Style](https://img.shields.io/badge/code%20style-black-000000.svg)

An enterprise-grade exploratory data analytics engine and dashboard for computing, visualizing, and tracking user cohort retention rates over time. Ingest raw user event streams directly into an in-memory **DuckDB** OLAP instance, compute granular retention matrices via **Pandas**, and interactively explore heatmaps and decay curves rendered with **Plotly** and **Streamlit**.

---

## 🎯 Problem Statement & Target Audience

### The Problem
Product managers, data engineers, and growth analysts frequently need to slice raw user event logs into actionable retention heatmaps and survival curves. Existing workflows present severe friction:
- **Writing repetitive SQL**: Crafting complex self-join window queries for cohort offsets is time-consuming and error-prone.
- **Enterprise SaaS Lock-in**: Full-suite tools like Amplitude or Mixpanel are expensive and often disallow custom on-premise execution or raw event processing due to security constraints.
- **Performance Bottlenecks**: Pure Python/Pandas workflows fail or run out of memory when processing millions of raw event logs.

### Target Audience
- **Growth & Product Analysts**: Seeking fast, repeatable cohort visual analytics without managing complex BI infrastructure.
- **Data Engineers**: Looking for a lightweight, self-hostable analytics microservice and dashboard built on top of high-performance DuckDB query capabilities.
- **Startup Founders**: Requiring clear product-market fit (PMF) metrics and decay curves without recurring analytics platform fees.

---

## ✨ Key Features

- **High-Performance Ingest & Processing**: Ingest large Parquet, CSV, or SQL sources into embedded DuckDB instances for high-throughput aggregation and zero-copy data transformations.
- **Multi-Granularity Retention Matrices**: Dynamically calculate daily ($D_N$), weekly ($W_N$), or monthly ($M_N$) retention matrices, complete with absolute counts and percentage ratios.
- **Interactive Plotly & Streamlit UI**: Render customized retention heatmaps, survival decay curves, and initial cohort size distributions with fully interactive tooltips and zoom functions.
- **Flexible Event & Schema Mapping**: UI-driven column mapping engine allowing flexible configuration of User ID, First Event (Signup/Acquisition), and Return Event fields without code modification.
- **RESTful API & Programmatic Export**: Exposes FastAPI endpoints for headless matrix calculations and automated report generation, yielding CSV artifacts and structured JSON metrics.

---

## 📐 Architecture & System Design

The application uses a pipeline pattern: raw data is ingested into an in-memory OLAP database (DuckDB), transformed into domain entities via Pydantic, and served through UI and REST layers.

```
                  ┌─────────────────────────────────────────┐
                  │   Raw Events (CSV / Parquet / SQL)      │
                  └────────────────────┬────────────────────┘
                                       │ Ingest
                                       ▼
                  ┌─────────────────────────────────────────┐
                  │    DuckDB OLAP Engine (src/core.py)    │
                  └────────────────────┬────────────────────┘
                                       │ Aggregation
                                       ▼
                  ┌─────────────────────────────────────────┐
                  │   Pydantic Data Schemas (src/models.py) │
                  └──────────┬────────────────────┬─────────┘
                             │                    │
              Export Payload │                    │ Matrix Data
                             ▼                    ▼
   ┌──────────────────────────────────┐  ┌──────────────────────────────────┐
   │ Export Module (src/export.py)    │  │ Visualizations (src/vis.py)      │
   └────────────────┬─────────────────┘  └────────────────┬─────────────────┘
                    │                                     │
                    ▼                                     ▼
   ┌──────────────────────────────────┐  ┌──────────────────────────────────┐
   │ REST API (src/api.py)            │  │ Dashboard UI (src/main.py)       │
   └──────────────────────────────────┘  └──────────────────────────────────┘
```

### Module Responsibilities

| Module | Description |
| :--- | :--- |
| **`src/models.py`** | Pydantic models defining input mapping specs, retention period settings, dynamic metric aggregations, and standard JSON schemas. |
| **`src/core.py`** | Core analytical kernel utilizing DuckDB query orchestration and Pandas pivot operations for ultra-fast cohort matrix evaluation. |
| **`src/visualizations.py`** | Factory producing Plotly figures: color-scaled retention heatmaps, cohort volume bar plots, and mean decay curves. |
| **`src/export.py`** | Formatting engine responsible for outputting styled pandas CSVs, structural JSON metrics, and standard summaries. |
| **`src/api.py`** | FastAPI REST application exposing cohort calculation endpoints for programmatic consumption. |
| **`src/main.py`** | Streamlit application providing user interaction controls, file upload widgets, visual layouts, and export triggers. |

---

## 🛠️ Technology Stack

- **Core Engine**: Python 3.10+
- **Data Warehouse & OLAP**: DuckDB
- **Data Manipulation**: Pandas, NumPy
- **Data Validation & Schemas**: Pydantic v2
- **Web UI & Interaction**: Streamlit
- **Visualization Factory**: Plotly Interactive Graphics
- **Web API Engine**: FastAPI, Uvicorn
- **Testing Suite**: pytest, pytest-cov

---

## ⚙️ Installation & Virtual Environment Setup

### Prerequisites
- Python `3.10` or higher installed.
- Git repository clone access.

### Setup Instructions

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/daily-project-factory/cohort-retention-analyzer.git
   cd cohort-retention-analyzer
   ```

2. **Create and Activate a Virtual Environment**:
   ```bash
   # On macOS/Linux
   python3 -m venv venv
   source venv/bin/activate

   # On Windows (PowerShell)
   python -m venv venv
   .\venv\Scripts\Activate.ps1
   ```

3. **Install Dependencies**:
   ```bash
   pip install --upgrade pip
   pip install -r requirements.txt
   ```

---

## 🌐 Environment Variables Configuration

Copy the example environment configuration file and adjust variables as needed:

```bash
cp .env.example .env
```

### Supported Configuration (`.env`)

```env
# Application Settings
APP_NAME="Cohort Retention Analyzer"
DEBUG=True
PORT=8501

# DuckDB Settings
DUCKDB_MEMORY_LIMIT="4GB"
DUCKDB_THREADS=4

# API Settings
API_HOST="0.0.0.0"
API_PORT=8000
```

---

## 🚀 Usage Guide

### 1. Running the Interactive Streamlit Dashboard

To launch the visual dashboard interface:

```bash
streamlit run src/main.py
```

Navigate to `http://localhost:8501` in your browser. 

**Workflow**:
1. Upload an event log dataset (`.csv` or `.parquet`).
2. Map fields: `User ID`, `Signup Timestamp`, and `Activity Timestamp`.
3. Select retention granularity: **Daily ($D_N$)**, **Weekly ($W_N$)**, or **Monthly ($M_N$)**.
4. View generated Plotly heatmaps, survival curves, and download export payloads.

---

### 2. Running the REST API Server

To start the FastAPI backend server for programmatic processing:

```bash
uvicorn src.api:app --reload --host 0.0.0.0 --port 8000
```

Access API Documentation at `http://localhost:8000/docs`.

#### Example API Request: Compute Retention

```bash
curl -X 'POST' \
  'http://localhost:8000/api/v1/retention' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{
    "file_path": "data/sample_events.csv",
    "user_id_col": "user_id",
    "signup_time_col": "created_at",
    "event_time_col": "event_at",
    "granularity": "weekly"
  }'
```

---

## 🧪 Automated Testing Instructions

The suite uses `pytest` for unit and integration testing across analytics engines and web APIs.

### Run Unit and Integration Tests

```bash
# Run all tests
pytest

# Run tests with stdout printed
pytest -s

# Run tests with code coverage report
pytest --cov=src tests/
```

### Sample Test Command Pipeline
```bash
pytest tests/test_core.py tests/test_api.py -v
```

---

## 📁 Project Structure

```
cohort-retention-analyzer/
├── .env.example
├── .gitignore
├── requirements.txt
├── README.md
├── src/
│   ├── __init__.py
│   ├── models.py
│   ├── core.py
│   ├── visualizations.py
│   ├── export.py
│   ├── api.py
│   └── main.py
└── tests/
    ├── __init__.py
    ├── test_core.py
    └── test_api.py
```

---

## 🛣️ Roadmap & Future Enhancements

- [ ] **SQL Database Native Connectors**: Direct execution against Postgres, Snowflake, and BigQuery source tables.
- [ ] **Unbounded & Custom Windowing**: Support for un-bracketed and custom interval day aggregations (e.g., $D_1$, $D_7$, $D_30$).
- [ ] **Cohort Segmentation Filtering**: Multi-dimensional filtering UI to slice cohort survival curves by geography, acquire channel, or device type.
- [ ] **Predictive Retention Curve Fitting**: Automatic curve fitting using Weibull distributions to project long-term user LTV and retention asymptotes.

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for details.