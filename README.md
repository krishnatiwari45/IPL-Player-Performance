# 🏏 IPL Players Performance Analysis

An end-to-end data analytics project on IPL player statistics (2008–2023): raw data cleaning and analysis in **MySQL**, and an interactive dashboard in **Power BI**.

![IPL](IPL.jpg)

---

## 📌 Project Overview

This project analyses season-wise batting, bowling and fielding records of IPL players to answer questions such as:

- Who has scored the most centuries?
- Which year saw the highest number of centuries?
- Who are the top all-rounders?
- Who are the best fielders (most catches)?
- How has the average batting average changed over the years?

The workflow: **Raw CSV → Clean in MySQL → Analyse with SQL → Visualise in Power BI**.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| MySQL | Data cleaning and analysis |
| Power BI (DAX) | Interactive dashboard |
| CSV | Source dataset |

---

## 📂 Repository Structure

```
├── IPL_Dataset.csv                      # Raw dataset (359 rows, 24 columns)
├── IPL_data_cleaning.sql                # Data cleaning queries
├── IPL_data_analysis.sql                # Analysis queries
├── IPL_PLayers_Performance_Report.pbix  # Power BI dashboard file
├── IPL_PLayers_Performance_Report.pdf   # Dashboard export (PDF)
├── IPL.jpg                              # Cover image
└── README.md
```

---

## 📊 Dataset

- **Records:** 359 player-season rows
- **Players:** 74 unique players
- **Period:** 2008 – 2023
- **Columns (24):**
  - **Batting:** Matches_Batted, Not_Outs, Runs_Scored, Highest_Score, Batting_Average, Balls_Faced, Batting_Strike_Rate, Centuries, Half_Centuries, Fours, Sixes
  - **Fielding:** Catches_Taken, Stumpings
  - **Bowling:** Matches_Bowled, Balls_Bowled, Runs_Conceded, Wickets_Taken, Bowling_Average, Economy_Rate, Bowling_Strike_Rate, Four_Wicket_Hauls, Five_Wicket_Hauls

---

## 🧹 Data Cleaning (SQL)

Performed in `IPL_data_cleaning.sql`:

1. Created the `ipl` database and imported the CSV into the `cricket_data` table.
2. Fixed the corrupted `Year` column name (BOM character issue) and set it to `INT NOT NULL`.
3. Removed rows with `"No stats"` and incomplete 2024 season data.
4. Cleaned `Highest_Score` by removing the `*` (not-out marker), e.g. `82*` → `82`, and later converted the column to `INT`.
5. Rounded `Batting_Average` and `Batting_Strike_Rate` to 2 decimal places.
6. Dropped the unused `Best_Bowling_Match` column.

---

## 🔍 Analysis (SQL)

Performed in `IPL_data_analysis.sql`:

- Total centuries and half-centuries per player
- Player with the highest batting average
- Average runs per match for each player
- Total wickets taken by each player
- Top 5 all-rounders using a composite score (batting average + bowling average)
- Year-wise trend of average batting average
- Year with the highest number of centuries
- Players with both fours and sixes (similar batting styles)
- Top fielders by catches taken
- Overall highest score in the dataset

---

## 📈 Power BI Dashboard

The dashboard (`.pbix` / `.pdf`) includes:

- **Players with the most centuries** – Jos Buttler leads with 5, followed by KL Rahul (4), Shubman Gill and Virat Kohli (3 each), and Shikhar Dhawan (2)
- **Year with the highest centuries** – 2023
- **Top all-rounders** – Abhishek Sharma, Devon Conway, Vijay Shankar, B. Sai Sudharsan, Abdul Samad
- **Top fielders by catches** – MS Dhoni (142) and Dinesh Karthik (141) lead the chart
- **Batting average by year** – trend line from 2008 to 2023
- **Highest score in IPL** – 140

---

## 💡 Key Insights

- **2023** recorded the highest number of centuries in the dataset.
- Wicketkeepers dominate the catches chart, with **MS Dhoni** and **Dinesh Karthik** far ahead of the rest.
- Batting averages fluctuate year to year, with no steady upward trend.

---

## ▶️ How to Run

1. Open MySQL and run `IPL_data_cleaning.sql` after importing `IPL_Dataset.csv` into a table named `cricket_data` (database `ipl`).
2. Run `IPL_data_analysis.sql` to reproduce the analysis.
3. Open `IPL_PLayers_Performance_Report.pbix` in Power BI Desktop to explore the dashboard.

---

## 🚀 Future Improvements

- Add team-wise and venue-wise analysis
- Use a better all-rounder metric (e.g. weighting runs and wickets instead of averaging batting and bowling averages)
- Add 2024 season data once complete
- Publish the dashboard to Power BI Service

---

## 👤 Author

**Krishna Tiwari**
Aspiring Data Analyst | SQL • Excel • Power BI • Python
📍 Mumbai, India

🔗 [LinkedIn](#)https://www.linkedin.com/in/krishnatiwari45/ · [[GitHub](#)](https://github.com/krishnatiwari45) · ✉️ krishnatiwari6315@gmail.com
