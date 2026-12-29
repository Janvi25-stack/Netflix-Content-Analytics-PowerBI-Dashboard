# Netflix Content Analytics Dashboard (Power BI)

An interactive Power BI dashboard analyzing the public Netflix Movies & TV Shows dataset (`netflix_titles`), styled with a custom dark Netflix-inspired theme.

> **Disclaimer:** Practice project using a public dataset; not affiliated with Netflix. The Netflix logo and name belong to Netflix.

---

## Dashboard Overview

![Netflix Content Analytics Dashboard](./Netflix_png.png)

### Key KPIs
* **Total Titles:** 8,804 (`DISTINCTCOUNT` of `show_id`)
* **Total Movies:** 6,128 (69.60%)
* **Total TV Shows:** 2,676 (30.40%)
* **Total Directors:** 4,524
* **Total Genres:** 43

---

## Key Insights
* **Content Split:** Movies make up **69.60%** of the catalog, while TV Shows account for **30.40%**.
* **Top Ratings:** **TV-MA** and **TV-14** lead the catalog (`UR` appears as a small tail label in the source data).
* **Top Genres:** **International Movies**, **Dramas**, and **Comedies** are the highest-volume categories.
* **Release Trend (1990+):** Title releases surged between 2015 and 2020 before tapering off in this dataset.

---

## Data Source
Netflix Movies and TV Shows dataset (`netflix_titles`), public Kaggle dataset by Shivam Bansal (`netflix-shows`).

---

## Files
- `Netflix.pbix`: Power BI file
- `Netflix_demo.mp4`: Video walkthrough/demo of the interactive dashboard
- `Netflix_pdf.pdf`: PDF preview for mobile viewing
- `Netflix_png.png`: Dashboard image

---

## Data Cleaning & Modeling
* **Power Query:** Filtered out blank/empty `type` entries and erroneous duration values (`66 min`, `74 min`, `84 min`) from the `rating` column.
* **DAX Measures:** Built custom measures using `DISTINCTCOUNT` and `FORMAT(..., "#,##0")` so KPI cards, the donut center (`8,804`), and visual labels all reconcile cleanly.
* **Visual Filtering:** Trimmed the **Content by Release Year** area chart to `release_year >= 1990` to highlight the 2015–2020 peak.

### Key DAX Measures

```dax
Total Titles = 
DISTINCTCOUNT(netflix_titles[show_id])

Total Titles Card = 
FORMAT([Total Titles], "#,##0")

Total Movies = 
CALCULATE(
    DISTINCTCOUNT(netflix_titles[show_id]),
    netflix_titles[type] = "Movie"
)

Total TV Shows = 
CALCULATE(
    DISTINCTCOUNT(netflix_titles[show_id]),
    netflix_titles[type] = "TV Show"
)

Total Directors = 
DISTINCTCOUNT(netflix_titles[director])
