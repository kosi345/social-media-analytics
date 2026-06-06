# 📱 Social Media Analytics Project

> *"People assume. Analysts prove."*

A complete end-to-end data analytics project analysing **1,000 social media posts** across 6 platforms to uncover what actually drives engagement, revenue and return on ad spend — beyond assumption.

---

## 🚀 Quick Summary

| Finding | Result |
|---|---|
| Best platform for engagement | **TikTok** — 13.2% median engagement rate |
| Best platform for revenue | **TikTok** — $50.6M total, 71.9x ROAS |
| Most engaged age group on TikTok | **25-34** — not Gen Z as assumed |
| Organic vs Sponsored | **Organic wins** on TikTok & YouTube |
| Ad spend vs Revenue | **No relationship** — spending more ≠ more revenue |
| Best content combination | **TikTok + Story** = 14.6% engagement |

---

## 📊 Final Figure

![Social Media Analytics Key Findings](figures/social_media_final_figure.png)

---

## 🛠️ Tools Used

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-4C9BE8?style=flat)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat&logo=scipy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)

---

## 📁 Project Structure

```
social_media_project/
│
├── data/
│   ├── social_media_raw.csv          # Original generated dataset
│   └── social_media_cleaned.csv      # Cleaned dataset
│
├── notebooks/
│   └── social_media_analysis.ipynb   # Full analysis notebook
│
├── figures/
│   └── social_media_final_figure.png # Key findings visualization
│
├── FINAL_REPORT.md                   # Detailed findings & recommendations
└── README.md                         # This file
```

---

## 🔄 How To Run This Project

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/social_media_project.git
cd social_media_project
```

### 2. Install dependencies
```bash
pip install pandas matplotlib seaborn scipy jupyter
```

### 3. Launch Jupyter Notebook
```bash
jupyter notebook
```

### 4. Open the notebook
Navigate to `notebooks/social_media_analysis.ipynb` and run all cells from top to bottom.

---

## 📋 Dataset Description

The dataset contains **1,000 rows and 30 columns** covering:

| Category | Columns |
|---|---|
| Identity | post_id, post_date, day_of_week |
| Content | platform, content_type, campaign, industry |
| Audience | region, age_group, gender |
| Reach | reach, impressions, followers_gained |
| Engagement | likes, comments, shares, saves, clicks, engagement_rate |
| Financial | ad_spend, conversions, revenue_generated, cpc, ctr, roas |
| Post Details | post_hour, hashtag_count, caption_length, is_sponsored |

---

## 🔍 Analysis Phases

| Phase | Description |
|---|---|
| 1 — Setup | Library installation and environment configuration |
| 2 — Cleaning | Null handling, type fixing, feature engineering |
| 3 — Univariate | Single variable distributions and baselines |
| 4 — Bivariate | Two variable relationships and comparisons |
| 5 — Multivariate | Three+ variable deep pattern analysis |
| 6 — Final Figure | Publication ready 5-finding visualization |
| 7 — Statistical Testing | T-Tests, ANOVA and Pearson Correlation |

---

## 🔑 Key Findings

### 1. The Age Surprise
Gen Z (18-24) are assumed to be TikTok's most engaged audience. The data shows 25-34 year olds engage **44% more** (14.2% vs 9.9%). Young people scroll passively — older millennials engage intentionally.

### 2. TikTok Dominates — Confirmed By Data
TikTok leads on engagement (13.2%), revenue ($50.6M) and ROAS (71.9x). This is not an assumption — it is what 1,000 posts of data showed.

### 3. Organic vs Sponsored Depends on Platform
Organic wins on TikTok and YouTube. Sponsored wins on LinkedIn and Twitter. There is no one-size-fits-all answer.

### 4. Engagement Beats Reach
High reach with low engagement has no business value. A small highly engaged audience drives more revenue than a massive passive one.

### 5. Ad Spend Has No Relationship With Revenue
Pearson correlation of -0.011 — essentially zero. Spending more on ads does not generate more revenue. Content quality and platform choice matter far more than budget size.

---

## ⚠️ Limitations

- Dataset is simulated — findings are directional not industry-definitive
- 1,000 rows limits statistical power — tests approach but don't always cross the 0.05 significance threshold
- Revenue figures are modelled — not from actual e-commerce transactions

---

## 🎓 What I Learned

This project taught me that data analytics is not about making charts. It is about the discipline of questioning what you think you know and letting evidence — not opinion — guide decisions.

> *"The job of an analyst is really not a small thing. People usually assume a lot of things — but analysts go a long way to proving those assumptions either wrong or right."*

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

*Built with 🐍 Python | Dataset: 1,000 simulated social media posts (2023–2024)*
