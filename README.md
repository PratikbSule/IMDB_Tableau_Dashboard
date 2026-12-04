# IMDb Movies Analysis Dashboard (Tableau)

An interactive Tableau dashboard analyzing **5,562 IMDb titles** across release years, genres, critical ratings, and directors (1915–2025).

🔗 **Interactive Dashboard:** [View Live on Tableau Public](https://public.tableau.com:9443/views/imdb_movies_dashboard6_17963628702680/Dashboard1?:language=en-GB&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

---

## Dashboard Preview

![IMDb Movies Analysis Dashboard](Image/Dashboard.png)

---

## Key Metrics & Insights

* **Dataset Overview:** Covers **5,562 movies** across **2,320 unique directors** with an overall average IMDb rating of **6.76**.
* **Production Growth Over Time:** Movie output remained steady through the mid-20th century before accelerating sharply from the **1990s through the late 2010s**, with a drop-off in the early 2020s reflecting dataset cutoff/release timing.
* **Dominant Genres by Volume:** **Action** (1,577 titles), **Comedy** (1,350 titles), and **Drama** (1,027 titles) account for the largest share of releases in the catalog.
* **Highest-Rated Genres:** Niche and classic categories such as **Western** (8.13) and **Film-Noir** (7.63) hold the highest average ratings, followed by **Biography** (7.23) and **Mystery** (7.16), whereas high-volume genres like **Comedy** average **6.54**.
* **Most Prolific Directors:** **Woody Allen** leads the dataset with **40 movies**, followed by **Clint Eastwood** (32), **Steven Spielberg** (28), **Ron Howard** (24), and **Steven Soderbergh** (23).

---

## Interactive Features

* **Cross-Filtering by Genre:** Click any bar in **Top Genres** to dynamically filter the KPIs, yearly release trend, genre ratings, and top directors for that specific genre.
* **Time-Range Filtering:** Click or drag across years in **Movies by Year** to inspect movie trends and director output during specific eras.

---

## Project Structure

```text
IMDb_Movies_Analysis/
├── README.md
├── image/
│   └── Dashboard.png
└── workbook/
    └── imdb_movies_dashboard.twbx
