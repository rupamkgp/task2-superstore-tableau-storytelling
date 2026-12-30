# Task 2: Data Visualization and Storytelling (Superstore Dataset)

## Repository Structure
```text
Data_Visualization_and_Storytelling/
├── Dataset/
│   └── Sample - Superstore.csv                              # Raw dataset (9,994 rows, 2014–2017)
├── Final_Result/
│   ├── images/
│   │   ├── Screenshot 2026-12-30 at 8.44.18 PM.png          # Full dashboard overview
│   │   ├── Screenshot 2026-12-30 at 8.44.48 PM.png          # KPI summary table
│   │   ├── Screenshot 2026-12-30 at 8.44.59 PM.png          # Monthly sales vs. profit trend
│   │   ├── Screenshot 2026-12-30 at 8.45.12 PM.png          # Sub-category profit chart
│   │   └── Screenshot 2026-12-30 at 8.45.28 PM.png          # Regional profit map
│   └── pdf/
│       └── storyboard.pdf                                   # Exported Tableau Storyboard (4 pages)
└── README.md                                                # Project overview, KPIs & insights
```

---

## Objective
Create interactive visualizations and an executive storyboard analyzing the **Sample - Superstore** dataset (**2014–2017**) to uncover revenue drivers, profit leaks, seasonal trends, and regional performance patterns.

* **Tool Used:** Tableau Public
* **Live Interactive Dashboard:** [Superstore Sales & Profit Story (Tableau Public)](https://public.tableau.com/shared/C6FZWDP9Y?:display_count=n&:origin=viz_share_link)
* **Dataset:** [`Dataset/Sample - Superstore.csv`](Dataset/Sample%20-%20Superstore.csv) (9,994 records, Jan 2014 – Dec 2017)
* **Storyboard Report:** [`Final_Result/pdf/storyboard.pdf`](Final_Result/pdf/storyboard.pdf) (4-page PDF: title page + 3 story points)

---

## Key Performance Indicators (KPIs)
| Metric | Value |
| :--- | :--- |
| **Total Sales** | $2,297,201 (`$2,297,200.86`) |
| **Total Profit** | $286,397 (`$286,397.02`) |
| **Overall Profit Margin** | 12.47% |
| **Total Orders** | 5,009 |
| **Total Units Sold** | 37,873 |
| **Total Line Items** | 9,994 |

---

## Dashboard & Visuals Preview

### Full Dashboard Overview
![Superstore Dashboard](Final_Result/images/Screenshot%202026-12-30%20at%208.44.18%E2%80%AFPM.png)

### Monthly Trend (Sales vs. Profit)
![Monthly Trend](Final_Result/images/Screenshot%202026-12-30%20at%208.44.59%E2%80%AFPM.png)

### Sub-Category Profit Breakdown
![Sub-Category Profit](Final_Result/images/Screenshot%202026-12-30%20at%208.45.12%E2%80%AFPM.png)

### Regional View (State-Level Profit)
![Regional View](Final_Result/images/Screenshot%202026-12-30%20at%208.45.28%E2%80%AFPM.png)

### KPI Summary Table
![KPIs Summary](Final_Result/images/Screenshot%202026-12-30%20at%208.44.48%E2%80%AFPM.png)

---

## Storyboard Outline (`Final_Result/pdf/storyboard.pdf`)
1. **Overall Performance:** Executive summary of total sales, profit, margin, seasonal trends, sub-category profit, and regional map.
2. **Where We Lose Money:** Focused view of sub-category profitability highlighting loss-making categories (**Tables**, **Bookcases**, and **Supplies**).
3. **Key Recommendations:** Actionable steps to cut losses, protect Q4 margins, and scale top-performing categories and states.

---

## Key Insights & Recommendations
1. **Eliminate Losses in Tables, Bookcases & Supplies:**
   **14 of 17** sub-categories are profitable, led by **Copiers ($55,618)**, **Phones ($44,516)**, and **Accessories ($41,937)**—followed by **Paper ($34,054)** and **Binders ($30,222)**. Losses are concentrated in **Tables (-$17,725)**, **Bookcases (-$3,473)**, and **Supplies (-$1,189)**. Reviewing pricing, capping discounts, and optimizing shipping costs on **Tables** is the single biggest lever to lift net profit.
2. **Double Down on Top Profit Drivers:**
   Prioritize inventory, marketing, and cross-selling for high-margin sub-categories (**Copiers**, **Phones**, **Accessories**, **Paper**, and **Binders**).
3. **Address Q4 Margin Compression:**
   Monthly sales show strong year-over-year growth with sharp Q4 spikes—peaking at **$118,448 in November 2017** (profit: **$9,690**) and **$96,999 in December 2016** (profit: **$17,885**)—followed by steep early-year drops. Monthly profit remains relatively flat (**$0K–$18K**, with brief dips below zero). Tightening peak-season discounting and fulfillment costs will help revenue surges convert into higher net profit.
4. **Audit High-Loss States While Scaling Winners:**
   Investigate regional discounting and fulfillment costs in the largest loss-making states: **Texas (-$25,729)**, **Ohio (-$16,971)**, **Pennsylvania (-$15,560)**, **Illinois (-$12,608)**, and **North Carolina (-$7,491)**. At the same time, replicate winning strategies from top performers such as **California ($76,381)**, **New York ($74,039)**, and **Washington ($33,403)**.
5. **Lift Overall Profit Margin Above 12.5%:**
   Curbing losses in **Tables/Bookcases/Supplies** and moderating heavy Q4 discounting can noticeably raise the current **12.47%** overall margin across the **$2.30M** revenue base.
