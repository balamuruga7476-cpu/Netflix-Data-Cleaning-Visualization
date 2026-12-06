## Key Insights

- The supplied dataset contains **8,807 titles** across **6,131 movies** and **2,676 TV shows**.
- Movies account for **69.6%** of the records; TV shows account for **30.4%**.
- **United States (3,689 title-country mentions)** is the most frequently listed country. A title can be associated with more than one country.
- **International Movies (2,752 title-genre mentions)** is the most frequently listed genre. A title can have multiple genre labels.
- The original dataset has **4,307 missing cells**. Selected descriptive fields are labelled `Not Available`; missing `date_added` values are retained as missing rather than guessed.
- Exact duplicate rows detected: **0**.
- Movie durations (minutes) and TV-show durations (seasons) are parsed and assessed separately using the **1.5 × IQR rule**. Potential outliers are flagged and retained, not automatically deleted.
- The correlation heatmap describes relationships among selected numeric/encoded features; it does not demonstrate causation.

> These findings describe the supplied dataset snapshot only. They should not be interpreted as Netflix's live catalogue or current business performance.
