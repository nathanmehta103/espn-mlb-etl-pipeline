# ESPN MLB ETL Pipeline

## 📋 Project Summary
The **ESPN MLB ETL Pipeline** is a robust, end-to-end data engineering solution designed to extract, transform, and load Major League Baseball (MLB) data sourced via ESPN. This pipeline automates the collection of game schedules, live scores, team statistics, and player metrics, transforming raw JSON/API responses into clean, structured analytical datasets. 

Designed for baseball analysts, data scientists, and sports enthusiasts, this repository provides a repeatable and modular framework for housing baseball data in local storage or data warehouses for advanced downstream analytics and machine learning modeling.

### Key Features
* **Automated Extraction:** Pulls real-time and historical MLB schedule, box score, and team metrics from ESPN endpoints.
* **Data Transformation & Cleansing:** Standardizes timestamps, handles missing data, flattens nested JSON structures, and computes derived baseball metrics (e.g., win-loss differentials, run averages).
* **Flexible Loading:** Stores processed data into structured formats (CSV, Parquet) or relational databases for easy querying.
* **Modular Design:** Written in Python with clearly separated ETL stages to ensure high maintainability and extensibility.

---

## 🛠️ Tech Stack & Tools
* **Language:** Python 3.8+
* **Data Manipulation:** `pandas`, `numpy`
* **API Requests:** `requests`
* **Storage / Output:** CSV / Parquet / SQLite (configurable)

---

## 🚀 Local Run Instructions

Follow these steps to set up and execute the pipeline locally on your machine.

### 1. Clone the Repository
Open your terminal and clone the repository to your local machine:
```bash
git clone https://github.com/nathanmehta103/espn-mlb-etl-pipeline.git
cd espn-mlb-etl-pipeline
```

### 2. Set Up a Virtual Environment (Recommended)
Create and activate a virtual environment to manage dependencies cleanly:
```bash
# Create virtual environment
python -m venv venv

# Activate virtual environment
# On macOS / Linux:
source venv/bin/activate
# On Windows (Command Prompt / PowerShell):
venv\Scripts\activate
```

### 3. Install Dependencies
Install the required Python packages using `pip`:
```bash
pip install --upgrade pip
pip install -r requirements.txt
```
*(Note: If you don't have a `requirements.txt` yet, ensure you at least install `requests` and `pandas`: `pip install requests pandas`)*

### 4. Configure Environment Variables (Optional)
If your pipeline requires custom configurations, API keys, or database connection strings, create a `.env` file in the root directory based on a template or add your parameters:
```bash
cp .env.example .env
```

### 5. Run the ETL Pipeline
Execute the main pipeline script to trigger the extraction, transformation, and loading processes:
```bash
python main.py
```
*(Note: Replace `main.py` with your actual entry-point script name if it differs, e.g., `run_pipeline.py` or `etl/extractor.py`).*

### 6. Verify the Output
Once the script completes successfully, check your output directory (typically `data/processed/` or your configured database) to view the cleaned CSV/Parquet files or database tables ready for analysis.

---

## 📁 Repository Structure
```text
espn-mlb-etl-pipeline/
│
├── .github/workflows/    # CI/CD workflows
├── data/                 # Local data storage (raw & processed)
├── src/                  # Source code modules
│   ├── extract.py        # API extraction scripts
│   ├── transform.py      # Data cleaning and transformation logic
│   └── load.py           # Loading data to storage targets
│
├── main.py               # Main orchestration script
├── requirements.txt      # Project Python dependencies
└── README.md             # Project documentation
```

---

## 🤝 Contributing
Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/nathanmehta103/espn-mlb-etl-pipeline/issues).

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📝 License
Distributed under the MIT License. See `LICENSE` for more information.
