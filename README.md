# Data Analysis Portfolio: Camera Dataset and Instagram Audit

Two standalone data analysis mini-projects using Python (pandas), SQL (SQLite) and Tableau Public. Both include the limits of the data, so the findings are observations rather than proof.

---

## 1. Digital Camera Dataset Analysis (1994–2007)

**Question:** How did camera model counts and average max resolution change across release years and brands, and where are the data quality limits?

**Dataset:** Kaggle "1000 Cameras" (1,038 camera models, 21 brands)
**Tools:** Python (pandas), SQLite, Tableau Public

![Dashboard](dashboard.png)

**Live dashboard:** [View on Tableau Public](https://public.tableau.com/views/DigitalCameraDatasetOverview19942007/DigitalCameraDatasetOverview19942007)

### What I did
- Cleaned the data: standardised column names, created a `brand` column from the model name, and replaced impossible zero values (for example weight and zoom) with missing values.
- Wrote SQL queries (`GROUP BY`, `HAVING`, `ORDER BY`, `COUNT`, `AVG`) for brand and yearly summaries.
- Built a two-chart Tableau dashboard from the SQL summary files.

### Findings
- Average max resolution (image width in pixels) rose from 784 in 1996 to 3,290 in 2007, about 4.2 times.
- Annual model counts rose from 32 in 1998 to over 100 per year from 2003 to 2007.
- Olympus has the most models (122), followed by Sony (116) and Canon (115).
- The top 10 of 21 brands cover 884 of 1,038 models (about 85%).

### Limitations
- 1994 and 1995 are excluded from the line chart because each has only 1 camera. 1996 has only 4 cameras.
- One 2004 camera has a max resolution of 0. It is treated as missing and not counted in that year's average.
- Some brands have very few unique prices (for example HP: 46 models, 1 price), which may suggest placeholder prices. Price results should be treated cautiously.
- Model counts show how many models a brand released in this dataset, not sales or quality.

---

## 2. Instagram Audit (10 posts)

**Question:** Which formats and themes in a small log of a family photography account got the most views, engagement and follows?

**Tools:** Python (pandas)

### Findings
- 10 posts: 40,444 views and 17 new follows in total.
- One Reel (13,983 views) brought 11 of the 17 follows.
- Posts with few views had high engagement rates, but very few people saw them.
- The most-viewed Reel had the lowest engagement rate (1.6%).

### Limitations
- Only 10 posts, 9 of them Reels, so formats cannot be compared.
- Posts have different ages, so older posts had more time to collect views.
- One additional collaboration Reel was excluded because its insights were not available.
- This data does not show why some Reels did better.

---

## Files
| File | Description |
|---|---|
| `camera_analysis.ipynb` | Cleaning and SQL analysis of the camera dataset |
| `camera_dataset.csv` | Original Kaggle file |
| `cameras_cleaned.csv` | Cleaned version created by the notebook |
| `brand_summary.csv`, `yearly_summary.csv` | SQL outputs used in the Tableau dashboard |
| `dashboard.png` | Dashboard screenshot |
| `insta_audit.ipynb` | Instagram analysis |
| `insta_audit.csv` | Post data used in the Instagram analysis |

## How to run
Open the notebooks in VS Code or Jupyter with Python 3 and pandas installed. Keep the CSV files in the same folder as the notebooks.
