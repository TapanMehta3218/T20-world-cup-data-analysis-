# 🏏 T20 World Cup Cricket Data Analytics & Best XI Selection

A data-driven analytics project that utilizes web scraping, python data cleaning, semantic modeling, and interactive Power BI dashboarding to select the **Best Playing XI** from the T20 World Cup (2022).

---

## 📌 Project Overview
Selecting a sports squad is traditionally a highly subjective task influenced by reputation and bias. This project takes a purely data-driven approach to select the ultimate T20 World Cup Playing XI. 

By defining key performance indicators (KPIs) and operational criteria for various roles (Openers, Middle Order Anchors, Finishers/All-rounders, Fast Bowlers, and Spinners), we analyzed performance metrics of all players in the tournament to build a balanced, statistically optimal team.

---

## 🛠️ Tech Stack & Tools
- **Data Collection:** JavaScript (BrightData Web Scraper)
- **Data Cleaning & ETL:** Python (Pandas, Jupyter Notebook, JSON parsing)
- **Semantic Modeling & Calculations:** DAX (Data Analysis Expressions) in Power BI / MS Excel
- **Data Visualization & Dashboard:** Power BI Desktop

---

## 🔄 Data Pipeline Architecture

```
[ESPN Cricinfo Website]
       │
       ▼ (BrightData Javascript Web Scrapers)
[Raw JSON Data]
       │
       ▼ (Python / Pandas Preprocessing & ETL)
[Cleaned CSV Files (Star Schema Dimensions & Facts)]
       │
       ▼ (Power BI Import & DAX Modeling)
[Interactive Executive Dashboard]
```

1. **Web Scraping:** Wrote custom scraping scripts in Javascript to extract four datasets from ESPN Cricinfo: Match Results, Batting Summaries, Bowling Summaries, and Player Details.
2. **ETL & Data Cleaning:** Handled missing values, standardized player names, linked matching scorecard IDs, and cleaned textual representations (e.g. converting match margins, formatting dates) in Python. Exported clean tabular dimension (`dim_*`) and fact (`fact_*`) files.
3. **Data Modeling:** Loaded CSVs into Power BI, designed a **Star Schema** centered around batting/bowling facts with player and match dimension tables.
4. **Calculations:** Formulated custom DAX measures for critical parameters such as strike rates, boundary percentages, economy rates, and dot ball frequencies.

---

## 📊 Player Selection Criteria & Role Definition

To build the squad, players were filtered based on targeted benchmarks:

### 1. Openers (2 Players)
*Anchor the innings and exploit powerplay restrictions.*
- **Criteria:** Runs > 120, Strike Rate (SR) > 130, Average Balls Faced > 15, Out rate / Innings > 3.

### 2. Middle Order / Anchors (2 Players)
*Stabilize the innings, rotate strike, and accelerate in middle overs.*
- **Criteria:** Runs > 120, Strike Rate (SR) > 125, Average Batting Position > 3, Batting Average > 30.

### 3. Finishers / All-Rounders (2 Players)
*High-tempo run scoring in death overs and reliable bowling options.*
- **Criteria:** Runs > 75, Strike Rate (SR) > 130, Batting Position > 4, Overs Bowled > 5 (total), Economy Rate < 9, Bowling SR < 25.

### 4. Specialist Fast Bowlers (3 Players)
*Pick wickets early in powerplay and contain runs in death overs.*
- **Criteria:** Wickets > 8, Economy Rate < 8, Bowling SR < 16, Dot Ball % > 35%.

### 5. Specialist Spinner / Spinner All-Rounder (2 Players)
*Control the run rate in middle overs and pick crucial wickets.*
- **Criteria:** Wickets > 6, Economy Rate < 7, Bowling SR < 20, Dot Ball % > 35%.

---

## 🧮 Key DAX Measures Developed
Here are some of the primary measures used in our dashboard for player analysis:

*   **Boundary %:** `Boundary % = DIVIDE(SUM(fact_batting_summary[Boundary Runs]), SUM(fact_batting_summary[Runs]), 0)`
*   **Strike Rate (SR):** `Strike Rate = DIVIDE(SUM(fact_batting_summary[Runs]), SUM(fact_batting_summary[Balls]), 0) * 100`
*   **Economy Rate (Econ):** `Economy = DIVIDE(SUM(fact_bowling_summary[Runs]), DIVIDE(SUM(fact_bowling_summary[Balls]), 6, 0), 0)`
*   **Dot Ball %:** `Dot Ball % = DIVIDE(SUM(fact_bowling_summary[Dots]), SUM(fact_bowling_summary[Balls]), 0)`
*   **Bowling Strike Rate:** `Bowling Strike Rate = DIVIDE(SUM(fact_bowling_summary[Balls]), SUM(fact_bowling_summary[Wickets]), 0)`

---

## 📂 Repository Structure
- `web_scrapping_codes/`: BrightData javascript scraper scripts.
- `t20_json_files/`: Scraped raw JSON files.
- `t20_data_preprocessing/`: `t20_data_preprocessing.ipynb` contains the Python/Pandas cleaning script.
- `t20_csv_files/`: Cleaned dimensions and fact tables used by Power BI.
- `T20_World_Cup_Best_11_Dashboard.pbix`: The final interactive Power BI dashboard dashboard file.
- `DAX_Measures_and_Calculated_Columns.xlsx`: Catalog of all custom columns & DAX formulas.

---

## 🚀 How to Run locally
1. **Scraping:** (Optional) The scraping scripts in `/web_scrapping_codes` can be executed on BrightData's Web Scraper Platform.
2. **Preprocessing:** 
   - Ensure Python 3 and Jupyter are installed.
   - Run `pip install pandas`
   - Open and execute `/t20_data_preprocessing/t20_data_preprocessing.ipynb` to regenerate the cleaned CSVs from the JSON files.
3. **Dashboard:** 
   - Open `T20_World_Cup_Best_11_Dashboard.pbix` using **Power BI Desktop**.
   - Note: If you receive a data source error, go to **Power Query Editor** -> **Data Source Settings** and change the local file paths of the CSV files to point to the `t20_csv_files` directory on your system.
