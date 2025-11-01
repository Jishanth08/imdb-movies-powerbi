# 🎬 IMDB Movies Analysis using Power BI

## 📘 Project Overview
This project presents an end-to-end **IMDB Movies Data Analysis Dashboard** built in **Power BI**.  
The goal is to uncover insights about movie performance, genres, ratings, runtimes, and directors to guide investment decisions for KiwiScreens.

The report integrates **SQL-based extraction**, **Power BI data modeling**, and **DAX calculations** to transform raw IMDB datasets into actionable visual insights.

---

## 🧩 Data Sources
- **Dataset:** IMDB Non-Commercial Datasets  
  🔗 [https://developer.imdb.com/non-commercial-datasets/](https://developer.imdb.com/non-commercial-datasets/)
- **Files Used:**
  - `movies_sample.csv`
  - `movies_genre_sample.csv`
  - `movies_director.csv`
- Data was extracted from SQLite IMDB database, cleaned, and exported as CSV for Power BI.
- The full dataset (~3 GB) was reduced to representative samples for GitHub hosting.

---

## 🗂️ Folder Structure
IMDB_Movies_Analysis_PowerBI/
│
├── data/
│ ├── movies_sample.csv
│ ├── movies_genre_sample.csv
│ ├── movies_director.csv
│ └── IMDB Simplified Database (not included).txt
│
├── dax queries/
│ └── PARAMETERS SLICERS.txt
│
├── Power BI report/
│ └── IMDB_Movies_PBIX_Link.txt
│
├── Reports/
│ └── IMDB DB (Review).pdf
│
├── Sql scripts.txt
│
└── README.md


---

## 🧱 Database Schema
Relational model used in Power BI:

- **movies** — base table containing `tconst`, `startYear`, `runtimeMinutes`, `averageRating`, `numVotes`
- **movies_genre** — linked by `tconst`, contains genre breakdown
- **movies_director** — linked by `tconst`, maps movies to directors
- **Years** — calendar table derived from `startYear`
- **Min Films** — parameter table for director threshold



---

## 🧮 DAX Measures & Parameters
All DAX calculations and slicer parameters are documented in  
📄 [`dax queries/PARAMETERS SLICERS.txt`](./dax%20queries/--%20=====%20PARAMETERS%20SLICERS%20=====.txt)

These include:
- Weighted Rating  
- Director Avg Weighted  
- Eligible Directors  
- Min Films parameter logic  
- Global Mean Rating  
- Selection Summary banner text  
and more.



---

## 📊 Power BI Dashboards

### 1️⃣ Overview Dashboard
- KPIs: **Total Movies (160K)**, **Avg Rating 6.24**, **Years Covered 2005–2025**
- Charts:
  - *Top 10 Movies per Genre*
  - *Total Movies by RuntimeBucket*
- Dynamic filter banner (“Filters — Genres: All | Years: 2005–2025”)



---

### 2️⃣ Top Rated by Votes
- Shows top 20 movies ranked by **Weighted Rating** (Bayesian formula).  
- Includes `Min Votes` slicer to control low-vote bias.  
- Combo chart compares **Total Movies** vs. **Avg Weighted Rating** by vote buckets.



---

### 3️⃣ Directors Info and Votes by Genre
- Highlights directors’ portfolios (film count vs avg weighted rating).  
- Bubble chart → `x = Director Film Count`, `y = Avg Weighted`, bubble size = votes.  
- Tree map and donut chart show votes by genre.


---

### 4️⃣ Avg Runtime & Rating by Year
- Line charts track changes in **average runtime** and **average rating** from 2005–2025.  
- Constant line at global average for benchmark comparison.


---

### 5️⃣ Genre Share Over Time
- Stacked area chart visualizing top 6 genres’ percentage share of titles per year.  
- Shows relative decline in *Drama* dominance and growth in *Action* after 2020.



---

### 6️⃣ Highly Rated Titles (≥ 7.5)
- Pie chart of genre distribution among high-rated movies.  
- *Documentary* (41%) and *Drama* (26%) dominate.



---

## ⚙️ Data Validation & Wrangling
1. **Schema & Keys:** Verified `movies[tconst]` uniqueness; ensured FK integrity between tables.  
2. **Types & Ranges:** Cast numeric columns; removed invalid runtimes.  
3. **Coverage:** Confirmed 2005–2025 range; created `Years` dimension.  
4. **Null Handling:** Excluded missing ratings/votes from weighted calculations.  
5. **Reasonableness Tests:**  
   - Overall Avg Rating ≈ Global Mean  
   - Weighted Rating bounded [0–10]  
   - Min Films slicer dynamically filters directors  
6. **Visual QA:** Checked slicer interactions and constant lines.  
7. **Performance:** Pre-bucketed runtime/vote bands via `SWITCH` to reduce iteration.



---

## 🎨 Design Rationale
- **Bayesian Weighted Rating** prevents small, low-vote titles from dominating.  
- **Min Votes** and **Min Films** slicers let users test parameter sensitivity.  
- **Runtime** and **Genre Share** expose long-term macro trends.  
- Consistent color palette, axis labels, and filter banner improve clarity.

---

## 💡 Insights & Recommendations
### Key Findings
- Global average rating ≈ 6.24  
- **Documentary (41%)** and **Drama (26%)** lead in high ratings.  
- Average runtime ≈ 95–100 min; slight increase post-2020.  
- Action genre gaining traction after 2020.  
- Directors with ≥ 5 films and Avg Weighted > 6.5 are most consistent.

### Recommendations to CEO
- Prioritize **feature-length Drama and Documentary** projects.  
- Explore **Action** growth pockets post-2020.  
- Invest in directors meeting the Min Films bar and above-average weighted scores.

---

## 📂 Power BI Report (.PBIX)
Due to GitHub’s 100 MB limit, the interactive PBIX file is hosted externally:  
🔗 [Download Power BI Report (Drive Link)]([https://drive.google.com/drive/folders/1DPGoCCIKja5o9iv2xOK47qxfMU8iTfya?usp=drive_link](https://drive.google.com/file/d/1jfSjz4bhTv1j7Hhk6S3csRXKg1LRkkqR/view?usp=sharing)

---

## 🧰 Tools Used
- **Power BI Desktop** – Data modeling and visual design  
- **SQLite** – SQL data extraction  
- **DAX** – Calculated measures and KPIs  
- **Excel/CSV** – Pre-processing  
- **GitHub** – Version control and portfolio sharing  

---

## 🧠 Skills Demonstrated
- Data Modeling & Relationships  
- Advanced DAX Formulas  
- Parameter & Slicer Controls  
- Data Validation & ETL  
- Dashboard Design & Storytelling  
- Business Insight Generation  

---

## 👨‍💻 Author
**Jishanth**  
🎓 Master of Professional Srudies - Data Science, University of Auckland  
💼 Aspiring Data Scientist | Power BI | SQL | Python  
📧 jishanthkrishnan008@gmail.com  
🌐 www.linkedin.com/in/jishanthgopalakrishnan

---

> 🏁 *This project demonstrates complete analytics workflow – from raw data to interactive dashboard, integrating SQL queries, DAX logic, and Power BI visual storytelling.*
