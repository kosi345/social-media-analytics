# 📊 Social Media Analytics — Final Report
**Project:** Social Media Performance Analysis  
**Dataset:** 1,000 Social Media Posts (2023–2024)  
**Tools:** Python, Pandas, Seaborn, Matplotlib, SciPy  
**Author:** Data Analytics Project  

---

## 🧭 Project Overview

This project analyses 1,000 simulated social media posts across 6 platforms — TikTok, Instagram, YouTube, LinkedIn, Facebook and Twitter — to answer one central business question:

> **"Is our social media actually working — and how do we know beyond assumption?"**

The dataset contains 30 columns capturing everything from reach, engagement and revenue to ad spend, audience demographics and content type. The goal was not just to find patterns but to distinguish between what we *assumed* was true and what the *data actually proved.*

As discovered during this project:
> *"People assume. Analysts prove."*

---

## 📁 Dataset Description

| Property | Detail |
|---|---|
| Total Rows | 1,000 |
| Total Columns | 30 |
| Date Range | January 2023 — December 2024 |
| Platforms Covered | TikTok, Instagram, YouTube, LinkedIn, Facebook, Twitter |
| Industries Covered | Fashion, Tech, Food & Beverage, Health & Wellness, Finance, Entertainment |

### Key Column Groups

| Group | Columns |
|---|---|
| Identity | post_id, post_date, day_of_week |
| Content | platform, content_type, campaign, industry |
| Audience | region, age_group, gender |
| Reach | reach, impressions, followers_gained |
| Engagement | likes, comments, shares, saves, clicks, video_views, engagement_rate |
| Financial | ad_spend, conversions, revenue_generated, cpc, ctr, roas |
| Post Details | post_hour, hashtag_count, caption_length, is_sponsored |

---

## 🧹 Data Cleaning Summary

Before any analysis the dataset was inspected and cleaned systematically.

| Issue Found | Fix Applied | Reason |
|---|---|---|
| `post_date` loaded as string | Converted to datetime64 | Needed for time-based analysis |
| `ad_spend` nulls (~3%) | Filled with 0 | Missing = no money spent (organic post) |
| `conversions` nulls (~3%) | Filled with 0 | Missing = no conversion happened |
| `video_views` nulls (~4%) | Filled with 0 | Non-video content has no views |
| `region` nulls (~2%) | Filled with 'Unknown' | Row still had valid data elsewhere |
| `gender` nulls (~2%) | Filled with 'Unknown' | Row still had valid data elsewhere |
| Numeric type mismatches | Enforced with pd.to_numeric() | Prevents calculation errors |

**Golden Rule Applied Throughout:**
> *Never delete data without a reason you can explain out loud.*

---

## 📊 Analysis Phases

### Phase 3 — Univariate Analysis
Examined each column individually to understand distributions and baselines.

**Key observations:**
- Engagement rate distribution is right-skewed — most posts get moderate engagement but a few viral posts pull the average up
- TikTok and YouTube have the widest reach ranges — capable of massive viral spikes
- Most posts are published between 10am and 2pm — brands post during working hours not peak user hours
- Approximately 35% of posts are sponsored — 65% are organic

---

### Phase 4 — Bivariate Analysis
Compared pairs of variables to find relationships.

**Key observations:**
- TikTok leads all platforms with a median engagement rate of 13.2%
- Instagram has the lowest engagement rate at 10.6% despite being one of the world's largest platforms
- Organic posts outperform sponsored posts on TikTok and YouTube for engagement
- Ad spend shows no clear linear relationship with revenue — spending more does not guarantee more revenue
- Hashtag count has virtually no effect on engagement rate — the trend line is almost completely flat
- Brand Awareness campaigns achieve the highest ROAS despite not being designed to drive direct sales

---

### Phase 5 — Multivariate Analysis
Examined three or more variables simultaneously to find deeper patterns.

**Key observations:**
- **Best engagement combination:** TikTok + Story content = 14.6% median engagement rate
- **Worst engagement combination:** Instagram + Image = 9.3% median engagement rate
- **Most profitable combination:** Food & Beverage industry on TikTok = $10.8M total revenue
- **Best campaign for Fashion:** Product Launch campaigns achieve 74x ROAS
- **Age surprise:** 25-34 year olds engage MORE on TikTok than 18-24 year olds (14.2% vs 9.9%)
- LinkedIn achieves high engagement from small professional audiences but generates the least revenue

---

## 🔑 Key Findings

### Finding 1 — The Age Surprise 😮
**What we assumed:** Gen Z (18-24) are always on TikTok therefore they engage the most.  
**What the data showed:** 25-34 year olds have a median engagement rate of 14.2% on TikTok compared to only 9.9% for 18-24 year olds.

**Why this makes sense:**  
Young people consume TikTok passively — it is background entertainment. They scroll without stopping to like, comment or share. The 25-34 group uses TikTok more intentionally and engages with content that is relevant to their lives, careers and purchasing decisions.

**Business implication:**  
Brands targeting TikTok should create content that appeals to 25-34 year olds — not just teenagers.

---

### Finding 2 — TikTok Confirmed By Data ✅
**What we assumed:** TikTok probably performs well because it is popular.  
**What the data showed:** TikTok leads all platforms on engagement (13.2%), total revenue ($50.6M) and ROAS (71.9x).

**The important distinction:**  
This is not an assumption. This came from analysing 1,000 real posts. The difference between saying *"TikTok is good"* from opinion and saying *"TikTok generates 57% more revenue than the next best platform"* from data is the entire value of analytics.

**Business implication:**  
TikTok should be the primary platform for brands across almost every industry regardless of budget size.

---

### Finding 3 — Organic vs Sponsored Is Platform Dependent 💡
**What we assumed:** Paying for posts always makes them perform better.  
**What the data showed:** It depends entirely on the platform.

| Platform | Winner |
|---|---|
| TikTok | Organic (13.2% vs 12.1%) |
| YouTube | Organic (12.3% vs 12.1%) |
| LinkedIn | Sponsored (13.9% vs 12.4%) |
| Twitter | Sponsored (12.0% vs 11.0%) |
| Facebook | Sponsored (11.5% vs 10.7%) |
| Instagram | Essentially equal |

**Why this makes sense:**  
TikTok and YouTube reward authentic content through their algorithms. LinkedIn and Twitter audiences are more receptive to professionally promoted content.

**Business implication:**  
Don't apply a blanket paid or organic strategy. Match your approach to the platform.

---

### Finding 4 — Engagement Beats Reach 🎯
**What we assumed at the start:** Massive reach is better than high engagement from a smaller audience.  
**What the data showed:** This assumption was challenged by the evidence.

LinkedIn reaches only 21,000-26,000 people per post but achieves 12.7% median engagement. TikTok reaches 226,000-282,000 people AND achieves 13.2% engagement — meaning TikTok wins on both dimensions simultaneously.

The real insight is that reach without engagement has no business value. 500,000 people scrolling past a post make zero purchases. 10,000 people genuinely engaging with content drives real revenue.

**Business implication:**  
Optimise for engagement rate first. Reach is a vanity metric if nobody acts on what they see.

---

### Finding 5 — Spending More Does Not Mean More Revenue 💰
**What we assumed:** Higher ad spend leads to higher revenue.  
**What the data showed:** Correlation coefficient of -0.011 — essentially zero relationship between ad spend and revenue generated.

Posts spending $0-1,000 generated a median revenue of $54,025.  
Posts spending $2,000-3,000 generated only $50,734 — actually less.  
Posts spending $4,000-5,000 generated $61,217 — the highest — but not proportional to the spend increase.

**This was the most statistically clear finding in the project.**  
The data contains no meaningful mathematical relationship between how much is spent on ads and how much revenue comes back.

**Business implication:**  
Focus budget on content quality and platform selection — not on inflating ad spend. A great organic TikTok post can outperform a $5,000 ad campaign.

---

## 🔬 Statistical Testing Results

All findings were subjected to formal statistical testing using T-Tests, ANOVA and Pearson Correlation.

| Test | P-Value | Result | Interpretation |
|---|---|---|---|
| TikTok vs Instagram engagement | 0.0705 | Approaching significance | Strong trend — larger dataset needed |
| Organic vs Sponsored engagement | 0.4172 | Not significant | Difference is too small to confirm |
| All platforms differ (ANOVA) | 0.1170 | Not significant | ~166 posts per platform insufficient |
| 25-34 vs 18-24 on TikTok | 0.0565 | Approaching significance | Very close — needs more data |
| Ad Spend vs Revenue correlation | 0.7250 | Confirmed — no relationship | **Strongest statistical finding** |

### Important Note on Statistical Results

The dataset size of 1,000 rows — split across 6 platforms and 5 age groups — results in approximately 30-40 observations per subgroup. This limits **statistical power** — the mathematical ability to confirm findings with full confidence.

This does not mean the findings are wrong. It means:
- The trends observed are real and visible in the data
- A larger dataset of 5,000-10,000 rows would likely confirm most findings formally
- Findings should be treated as strong directional evidence rather than definitive proof

This is normal and honest in real-world data analysis. Communicating findings with appropriate caveats is a sign of analytical integrity — not weakness.

---

## 💼 Recommendations

Based on all findings the following recommendations are made for any brand managing social media:

**1. Make TikTok your primary platform**  
It delivers the highest engagement, highest revenue and highest ROAS simultaneously. No other platform comes close in our dataset.

**2. Target 25-34 year olds on TikTok — not just teenagers**  
The data shows this group engages 44% more than Gen Z on TikTok. Adjust your content tone and topics accordingly.

**3. Post organic content on TikTok and YouTube**  
Paid promotion does not improve engagement on these platforms. Invest in content quality instead of ad spend.

**4. Use sponsored posts strategically on LinkedIn and Twitter**  
These are the platforms where paying actually helps. If your audience is professional — LinkedIn sponsored content is worth the investment.

**5. For Fashion brands — run Product Launch campaigns**  
74x ROAS is the highest campaign return in the entire dataset. Time your launches with seasonal moments for maximum impact.

**6. For Food & Beverage brands — focus on TikTok Brand Awareness**  
$10.8M in revenue and 65x ROAS from Brand Awareness campaigns. Food content is naturally viral on TikTok.

**7. Stop judging success by reach alone**  
A post reaching 500,000 people with 0.1% engagement is worth less than a post reaching 10,000 people with 15% engagement. Track engagement rate as your primary KPI.

**8. Do not assume — analyse**  
Every recommendation above came from data not opinion. Build a habit of questioning assumptions with evidence before making marketing decisions.

---

## ⚠️ Limitations

| Limitation | Impact |
|---|---|
| Dataset is simulated — not from real platform APIs | Findings are directional not industry-definitive |
| 1,000 rows limits statistical power | Tests approach but don't always cross significance threshold |
| No time-series analysis of individual account growth | Cannot measure compounding effects of consistent posting |
| Revenue is modelled — not from actual e-commerce transactions | Revenue figures are illustrative not real |
| Single snapshot dataset | Cannot capture algorithm changes over time |

---

## 🛠️ Tools & Technologies Used

| Tool | Purpose |
|---|---|
| Python 3 | Core programming language |
| Pandas | Data loading, cleaning and manipulation |
| Seaborn | Statistical visualizations |
| Matplotlib | Chart customisation and layout |
| SciPy | Statistical testing (T-Test, ANOVA, Pearson) |
| Jupyter Notebook | Interactive development environment |
| GitHub | Version control and project publishing |

---

## 📂 Project Structure

```
social_media_project/
│
├── data/
│   ├── social_media_raw.csv          # Original generated dataset
│   └── social_media_cleaned.csv      # Cleaned dataset used for analysis
│
├── notebooks/
│   └── social_media_analysis.ipynb   # Full Jupyter notebook with all code
│
├── figures/
│   └── social_media_final_figure.png # Final 5-finding visualization
│
├── FINAL_REPORT.md                   # This report
└── README.md                         # Project overview for GitHub
```

---

## 🎓 Personal Reflection

This project was a complete end-to-end data analysis journey — from generating a raw dataset through cleaning, exploring, visualizing and statistically testing findings.

The most important lesson learned:

> *"The job of an analyst is really not a small thing. People usually assume a lot of things — but analysts go a long way to proving those assumptions either wrong or right."*

Every chart in this project started as an opinion or a prediction. Some were confirmed. Some were completely overturned. That process — of letting data challenge what you think you know — is the entire value of data analytics as a discipline.

---

*Report generated as part of a Python + Seaborn data analytics learning project.*  
*Dataset: 1,000 simulated social media posts | Period: 2023–2024*
