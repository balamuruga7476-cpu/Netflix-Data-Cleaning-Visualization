<div align="center">

# NETFLIX DATA CLEANING & VISUALIZATION

### From raw catalogue data to structured insights with Python

**S. BALA MURUGAN** · BCA – Data Science · SRM Institute of Science and Technology, Ramapuram

![Python](https://img.shields.io/badge/Python-Data%20Analysis-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Cleaning-150458?logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-013243?logo=numpy)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Plots-4c72b0)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter)

</div>

---

## 1. Project Overview

This project is an end-to-end **data cleaning, exploratory data analysis (EDA), and visualization** study using a Netflix movies and TV shows dataset. The objective is to turn raw catalogue records into a more consistent, analysis-ready dataset and communicate patterns through clear visualizations.

The workflow covers data inspection, missing-value assessment, duplicate checking, text standardization, date parsing, feature engineering, IQR-based duration outlier detection, exploratory analysis, correlation analysis, and export of the cleaned data.

> **Scope note:** This is an analysis of the dataset snapshot included in this repository. It is not a live connection to Netflix and does not represent Netflix's current catalogue or internal business data.

## 2. Project at a Glance

| Metric | Result |
|---|---:|
| Dataset records | **8,807** |
| Original columns | **12** |
| Movies | **6,131** |
| TV shows | **2,676** |
| Analysis approach | Data cleaning + EDA + visualization |
| Main deliverable | Cleaned CSV + reproducible Jupyter Notebook |

## 3. Business / Analytical Questions

- What is the balance between movies and TV shows in the dataset?
- Which countries and genres appear most frequently?
- How are titles distributed across content ratings?
- How has the number of titles added to the catalogue varied by year?
- What do movie runtimes and TV-show season counts look like?
- Which duration values are potential outliers, and should they be removed?
- What relationships appear among selected numerical and encoded variables?

## 4. Dataset Description

**File:** `netflix_titles.csv`  
**Shape:** 8,807 rows × 12 columns  
**Record type:** One catalogue title per row.

| Column | Description |
|---|---|
| `show_id` | Unique title identifier in the supplied file |
| `type` | Movie or TV Show |
| `title` | Title name |
| `director` | Director information |
| `cast` | Listed cast members |
| `country` | Country or countries associated with the title |
| `date_added` | Date the title was added in the supplied dataset |
| `release_year` | Release year |
| `rating` | Content rating |
| `duration` | Movie runtime or TV-show season count |
| `listed_in` | Listed categories / genres |
| `description` | Short title description |

Country and genre fields can contain multiple values in one record. Counts for these fields are therefore **mentions**, not necessarily unique titles.

## 5. Tools & Technologies

| Technology | How it is used |
|---|---|
| Python | Main programming language |
| Pandas | Loading, inspecting, cleaning, transforming and exporting tabular data |
| NumPy | Numerical operations |
| Matplotlib | Plot creation and customization |
| Seaborn | Statistical plots and correlation heatmap |
| Jupyter Notebook | Step-by-step, reproducible analysis |

## 6. Data Cleaning & Preparation

The notebook follows a transparent preparation process:

1. **Load and inspect** — review dimensions, column names, data types, summary statistics and missing-value counts.
2. **Check duplicates** — identify exact duplicate rows and remove them if present.
3. **Standardize text** — trim leading and trailing whitespace from text fields.
4. **Parse dates** — convert `date_added` into a datetime field using the source date format.
5. **Handle selected missing values** — use `Not Available` for missing descriptive fields such as director, cast, country, rating and duration.
6. **Preserve unknown dates** — leave missing `date_added` values as missing instead of inventing dates.
7. **Export** — save the prepared dataset as `Netflix-Cleaned.csv`.

The complete before-and-after missing-value summary is available in [`outputs/cleaning_report.csv`](outputs/cleaning_report.csv).

## 7. Feature Engineering

The notebook derives additional fields to support analysis:

| Feature | Purpose |
|---|---|
| `duration_value` | Numeric part of the duration field |
| `duration_unit` | Distinguishes minutes from seasons |
| `date_added_year` | Year extracted from `date_added` |
| `is_movie` | Binary indicator: 1 for Movie, 0 otherwise |
| `duration_outlier` | Flags potential duration outliers |

Movie runtime is measured in **minutes**, while TV-show duration is measured in **seasons**. These values are not combined as if they were the same unit.

## 8. Outlier Detection Method

Potential duration outliers are detected separately for movies and TV shows using the **Interquartile Range (IQR)** method:

- IQR = Q3 − Q1
- Lower boundary = Q1 − 1.5 × IQR
- Upper boundary = Q3 + 1.5 × IQR
- Values outside these boundaries are flagged for review.

**Important analytical decision:** Outliers are retained in the cleaned dataset. A very long movie or a TV show with many seasons may be a valid record, so an unusual value should not automatically be treated as an error.

## 9. Exploratory Data Analysis & Visualizations

The charts below are generated from the supplied dataset and are stored in `outputs/charts/`.

| Analysis | Visualization |
|---|---|
| Content type distribution | ![Content type distribution](outputs/charts/content_type_distribution.png) |
| Content type share | ![Content type share](outputs/charts/content_type_share.png) |
| Titles added by year | ![Titles added by year](outputs/charts/titles_added_by_year.png) |
| Top countries | ![Top countries](outputs/charts/top_countries.png) |
| Top genres | ![Top genres](outputs/charts/top_genres.png) |
| Content ratings | ![Content ratings](outputs/charts/content_ratings.png) |
| Duration distribution | ![Duration distribution](outputs/charts/duration_distribution.png) |
| Movie duration outlier detection | ![Movie duration outliers](outputs/charts/movie_duration_outliers.png) |
| TV-show season outlier detection | ![TV season outliers](outputs/charts/tv_season_outliers.png) |
| Correlation heatmap | ![Correlation heatmap](outputs/charts/correlation_heatmap.png) |

## 10. Key Insights

- The dataset contains **8,807 titles**: **6,131 movies** and **2,676 TV shows**.
- Movies represent approximately **69.6%** of the records, while TV shows represent approximately **30.4%**.
- The United States is the most frequently listed country in the country field.
- International Movies is the most frequently listed genre label.
- Movie durations and TV-show season counts have different units and require separate analysis.
- Potential duration outliers are flagged for investigation and retained because they may represent legitimate catalogue entries.
- Correlation analysis is useful for exploring associations, but correlation does not prove cause and effect.

See [`outputs/key_insights.md`](outputs/key_insights.md) for the dataset-derived summary.

## 11. Repository Structure

```text
Netflix-Data-Cleaning-Visualization/
│
├── analysis.ipynb                 # Complete Python analysis notebook
├── netflix_titles.csv             # Original dataset
├── Netflix-Cleaned.csv            # Cleaned and feature-engineered dataset
├── outputs/
│   ├── charts/                    # Generated visualization images
│   ├── cleaning_report.csv        # Missing-value summary
│   └── key_insights.md            # Main findings
├── README.md                      # Project documentation
├── requirements.txt               # Python dependencies
└── .gitignore
```

## 12. How to Run the Project

### Prerequisites

- Python 3.9 or later recommended
- Visual Studio Code with the Python and Jupyter extensions, or Jupyter Notebook
- Git (only if cloning the repository)

### Run locally in VS Code

**1. Download or clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd Netflix-Data-Cleaning-Visualization
```

Replace `YOUR_GITHUB_REPOSITORY_URL` with the URL of your GitHub repository.

**2. Create and activate a virtual environment (recommended)**

Windows PowerShell:

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```

If the `py` command is unavailable, use a Python installation that is added to PATH, or select the installed Python interpreter in VS Code.

**3. Install the required libraries**

```bash
python -m pip install -r requirements.txt
```

**4. Open `analysis.ipynb`** in VS Code and select the `.venv` Python kernel.

**5. Run all cells from top to bottom.** Keep `netflix_titles.csv` in the project root folder.

The notebook creates the analysis outputs and saves the cleaned dataset.

## 13. Project Deliverables

- Reproducible Python notebook (`analysis.ipynb`)
- Original dataset (`netflix_titles.csv`)
- Cleaned and feature-engineered dataset (`Netflix-Cleaned.csv`)
- Visualization gallery (`outputs/charts/`)
- Missing-value report (`outputs/cleaning_report.csv`)
- Key findings (`outputs/key_insights.md`)

## 14. Limitations & Future Improvements

**Current limitations**

- The project analyzes one static dataset snapshot, not live Netflix data.
- Country and genre fields may contain multiple comma-separated values.
- Missing values labelled `Not Available` remain unknown; they are not recovered facts.
- The correlation heatmap is exploratory and does not establish causation.

**Possible next steps**

- Build an interactive dashboard using Power BI or Plotly.
- Add more detailed comparisons by release year, country, rating and content type.
- Add automated data-quality checks and a reusable Python cleaning script.
- Develop a simple content exploration dashboard with filters.

## 15. Skills Demonstrated

`Python` · `Pandas` · `NumPy` · `Data Cleaning` · `Missing-Value Analysis` · `Feature Engineering` · `IQR Outlier Detection` · `Exploratory Data Analysis` · `Matplotlib` · `Seaborn` · `Data Storytelling` · `Jupyter Notebook` · `GitHub Documentation`

---

## Author

**S. BALA MURUGAN**  
BCA – Data Science  
SRM Institute of Science and Technology, Ramapuram

**Project:** Netflix Data Cleaning & Visualization  
**Project domain:** Data Science & Analytics  
**Technologies:** Python, Pandas, NumPy, Matplotlib and Seaborn

*Turning raw data into clear, meaningful insights.*

---

<div align="center">

**Thank you for visiting this project.**

</div>
