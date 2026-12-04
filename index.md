### Wang Cui (`MC64143`) | Data Science Portfolio

### About Me

I am **Wang Cui (`MC64143`)**, a postgraduate student studying data science and business analytics in **CISC7204: Data Science and Data Visualization** (Class B · Team 05 · Pair 13) at the University of Macau. I enjoy exploring real-world retail datasets, building reproducible Python data pipelines, and communicating honest statistical evidence through clear visualizations.

This website showcases my **Semester Project**, **Practice 09 Portfolio Project**, and **Coursework Repositories**.

---

### Technical Skills

- **Programming & Data Engineering**: Python, SQL (MySQL), multi-table joins, automated cleaning pipelines, data dictionaries & schema auditing
- **Data Analysis & Machine Learning**: `pandas`, `NumPy`, `scikit-learn` (Logistic Regression, Random Forest, training-only pipelines), PR-AUC / Average Precision, 95% Wilson confidence intervals, time-block bootstrap resampling, probability calibration
- **Data Visualization & Storytelling**: `Matplotlib`, `Seaborn`, Alberto Cairo's visual design guidelines (*Truthful, Functional, Beautiful, Insightful*)
- **Tools & Workflow**: JupyterLab / Jupyter Notebook, Git, GitHub Pages, Markdown

---

### Featured Project 1 (Semester Project): First-Order Delivery Experience & 180-Day Repeat Purchasing in Brazil

- **Project Status**: **Completed** (December 2026 · Class B · Team 05 · Pair 13)
- **Project Repository**: [View the code and README (`wangcui92/data-science-project`)](https://github.com/wangcui92/data-science-project)
- **Technical Demo Video (≤ 5 min)**: [Watch Technical Walkthrough on YouTube](https://youtu.be/qYd0W9C7bNk)
- **Datasets**: Brazilian E-Commerce Public Dataset by Olist (`99,441` raw orders, 2016–2018; primary) & UCI Online Retail II (`1,067,371` UK transaction lines; separate reference, never pooled)

#### 1. Research Question
> *Among Olist customers who had no other observed eligible purchase within 14 days after their first delivered order, to what extent do first-order delivery duration, delivery lateness, voucher payment share, and review scores (all available by Day 14) predict whether the customer makes another purchase within the next 180 days, after controlling for basic order and geographic characteristics?*

#### 2. Key Visualizations & Findings

![Overall 180-Day Repeat Rate with 95% Wilson CI](images/fig_16_1_overall_wilson.png)

![Held-Out Test Average Precision and Sensitivity Checks](images/fig_frozen_ap_and_sensitivity.png)

- **Leakage-Free Landmark Cohort (`n = 48,594`)**: Starting from `99,441` raw orders (`96,470` valid delivered orders across `93,350` unique customers), enforcing a strict post-delivery Day-14 landmark and full 180-day follow-up prior to `31 August 2018` yields `48,594` eligible customers with **`769` repeat purchasers (`1.58%`, 95% Wilson CI `[1.48%, 1.70%]`)**, while systematically accounting for `44,756` (`48%`) exclusions.
- **Honest Weak-Signal Finding**: On the chronologically held-out test set (`n = 9,718`; `144` repeat buyers, `1.48%` prevalence), adding Day-14 experience features lifts Logistic Regression Average Precision from **`0.0199`** (controls-only) to **`0.0201`** (**`+0.0002`**, 95% time-block bootstrap CI **`[-0.0006, 0.0012]`** crossing zero), while Random Forest reaches **`0.0182`** and the dummy baseline is **`0.0148`**. Sensitivity checks confirm robustness: removing reviews gives AP **`0.0206`**, and a 90-day horizon gives AP **`0.0115`**.
- **My Role (`Pair 13`)**: Led data acquisition, provenance logging, `DATA_DICTIONARY.md`, and audit reconciliation (resolving a `48`-customer replication discrepancy and `6` `is_delayed` flag mismatches); co-built `data_cleaning_pipeline.py` and empirical presentation Slides 9–14 with LU YINHAI; independently authored all four Public Presentation Forum Q&A responses (Teams 01–04); served as Designated Scribe across four weekly meetings and Independent Reviewer of the Final Report.
- **Key Limitation**: Enforcing complete 180-day follow-up excludes `48%` of unique delivered customers (late 2018 under-coverage), and off-platform purchases are unobserved—so 180-day non-repurchase is reported strictly as an inactivity proxy rather than permanent churn.

---

### Featured Project 2 (Practice 09): E-commerce User Growth, Repurchase and Retention Analysis

- **Project Status**: Completed
- **Project Repository**: [View the code and README (`wangcui92/data-science-project`)](https://github.com/wangcui92/data-science-project)
- **Dataset**: Brazilian E-Commerce Public Dataset by Olist on Kaggle (~100,000 real orders from 2016 to 2018)

#### 1. Research Questions

When running an online marketplace, getting new customers is expensive, so keeping existing customers is important. In this exploratory project, I investigated:
1. Sales Growth: How did sales and orders trend over time? What was the impact of major shopping events like Black Friday?
2. Repurchase Rate: How many customers actually came back for a second purchase? How do repeat buyers compare to one-time buyers?
3. Cohort Retention: When we group users by the month of their first purchase, how well does the platform retain them over 12 months?
4. Customer Segmentation (RFM): How can we divide customers into practical groups using Recency, Frequency, and Monetary value to see where revenue comes from?

#### 2. Methods

- **Data Cleaning and Merging**: Filtered for delivered orders (`order_status == 'delivered'`), converted purchase timestamps to datetime, and combined order timestamps, item details, unique customer identifiers (`customer_unique_id`), and translated product categories using `pandas`.
- **Metrics, Cohort Retention & RFM**: Computed GMV, unique customers, AOV, repeat purchase rates, 12-month cohort retention heatmaps, and 8 practical RFM segments.

#### 3. Visualizations and Key Findings

##### Finding 1: Over 97% of Customers Bought Only Once, but Repeat Buyers Spend Double

![Customer Base and Spending Comparison](images/repurchase_analysis.png)

Only 2.98% (2,742 people) of customers made more than one purchase, while 97.02% of users bought just once and never returned. However, repeat customers spend an average of 265.80 BRL—almost twice as much as one-time buyers (137.14 BRL).

##### Finding 2: Retention is Low Overall, but Black Friday Wakes Up Past Buyers

![Cohort Retention Heatmap](images/retention_trend.png)

Across almost all cohorts, monthly retention in regular months ranges between 0.3% and 0.8%, with clear diagonal spikes in November 2017 (Black Friday) across prior cohorts.

##### Finding 3: Sales Grew Rapidly and Peaked in November 2017

![Monthly GMV and Order Growth](images/monthly_gmv_growth.png)

Monthly sales peaked during Black Friday in November 2017 at 973,978 BRL across 7,187 orders, then stabilized at 800k–900k BRL per month.

##### Finding 4: Two Single-Buyer Groups Generate 78% of Total Revenue

![RFM Customer Segmentation](images/rfm_segmentation.png)

Potential Loyalists and About-to-Sleep customers together account for 78.0% of revenue, while Champions (1.4% of users, 1,305 customers) average over 300 BRL per customer.

#### 4. Practical Business Takeaways & Limitations

- **Takeaways**: Recommend complementary cross-category items within 30–60 days of the first durable-goods purchase, and leverage major promotional events like Black Friday to reactivate dormant accounts.
- **Limitations**: No browsing/traffic logs, no customer acquisition cost (CAC) data, and data ends in 2018.

---

### Additional Coursework Repository (Assignments 01 & 02 / Labs)

- **Repository**: [View `wangcui92/CISC7204-MC641431-2026GitHub` on GitHub](https://github.com/wangcui92/CISC7204-MC641431-2026GitHub)
- **Highlights**: Includes *Assignment 01 Preliminary Project Proposal & Macau Tourism Carrying Capacity / CPI Analysis*, *Lab 01 Used Cars Pricing*, *Lab 02 Laptop Pricing*, and *Module 06 Practice & Final Projects*.

---

### Peer Review and Improvement

I asked a classmate to review my portfolio draft and committed concrete improvements based on their feedback:
1. Clarified that the cohort retention heatmap X-axis represents months elapsed since the first order and added domain context explaining why Olist's durable-goods B2C marketplace naturally exhibits a ~1.58%–3% repeat rate — documented in [commit `4b547a2`](https://github.com/wangcui92/data-science-portfolio/commit/4b547a2) (*"Enhance index.md: improve cohort retention interpretation and add durable goods business context based on peer review feedback"*).
2. Expanded the portfolio with our finalized **Semester Project** (`48,594` frozen landmark cohort, Wilson CIs, PR-AP model comparison, sensitivity checks, and a ≤5-minute technical Demo Video walkthrough) in [commit `38aeab9`](https://github.com/wangcui92/data-science-portfolio/commit/38aeab9), and converted all repository/video links to explicit clickable hyperlinks.

### Future Development

In future iterations, I plan to:
- Add interactive Plotly dashboards for non-technical stakeholders.
- Extend the Olist retention study with Cox proportional hazards survival analysis, Brazil credit-card installment (*parcelas*) features, and Portuguese review text mining.
