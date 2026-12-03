<div align="center">

# 🏦 HDFC Bank Performance Dashboard

### 📊 Deposits & Targets • 💳 Loan Portfolio • 🏢 Branch Performance

<img src="https://img.shields.io/badge/POWER_BI-Interactive_Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black">
<img src="https://img.shields.io/badge/BANKING-Analytics-004C8F?style=for-the-badge">
<img src="https://img.shields.io/badge/REPORT-3_Pages-ED1C24?style=for-the-badge">
<img src="https://img.shields.io/badge/DAX-Measures-0078D4?style=for-the-badge">
<img src="https://img.shields.io/badge/POWER_QUERY-Data_Prep-217346?style=for-the-badge">

**🏦 Banking Data → 🧹 Data Preparation → 🧩 Data Model → 📈 Business KPIs → 💡 Better Decisions**

</div>

---

## 📑 Table of Contents

- [✨ Project Overview](#-project-overview)
- [🎯 Business Objectives](#-business-objectives)
- [🖼️ Dashboard Preview](#️-dashboard-preview)
- [📌 Key Metrics & Analysis](#-key-metrics--analysis)
- [🌟 Key Features](#-key-features)
- [🗃️ Data & Data Model](#️-data--data-model)
- [🧹 Data Preparation Workflow](#-data-preparation-workflow)
- [🎛️ Filters & Interactivity](#️-filters--interactivity)
- [🎨 Dashboard Design](#-dashboard-design)
- [🛠️ Tools & Technologies](#️-tools--technologies)
- [▶️ How to Use](#️-how-to-use)
- [📁 Project Structure](#-project-structure)
- [🧠 Skills Demonstrated](#-skills-demonstrated)
- [💡 Business Questions Answered](#-business-questions-answered)
- [🚀 Future Improvements](#-future-improvements)
- [👩‍💻 Author](#-author)

---

## ✨ Project Overview

The **HDFC Bank Dashboard** is a three-page Power BI report created to explore deposit performance against targets, the loan portfolio, and branch-level performance. It brings important banking metrics into one interactive report, helping users review deposit growth, track target achievement, monitor loan quality, and compare branches across regions and zones.

Instead of switching between many spreadsheets, the report gives decision-makers a single place to move from **deposits and targets** to the **loan portfolio**, and finally to **branch-wise performance and rankings**.

The report is organized into three main pages:

| # | Page | Purpose |
|---|---|---|
| 1 | 📊 **Deposits & Targets** | Track total deposits, targets, achievement %, and year-over-year growth across time, products, and locations |
| 2 | 💳 **Loan Portfolio** | Understand the loan book, active loans, EMI collection, and NPA % by product, status, and branch |
| 3 | 🏢 **Branch Performance** | Compare branches, zones, and cities on deposits, loans, transactions, and ranking |

> 💡 **Main Power BI File:** `HDFC_dashboard.pbix`

---

## 🎯 Business Objectives

- 📊 Give leadership a **single, clear view** of deposit performance against targets.
- 🎯 Measure **target achievement and variance** at branch, zone, and region level.
- 💳 Monitor the **loan book, EMI collection, and NPA %** to keep an eye on portfolio health.
- 🏢 Compare **branches** fairly and spot top performers and under-performers.
- 🗺️ Identify **strong and weak locations** so effort can be focused where it matters.
- 🎛️ Let users **explore the data themselves** with slicers and cross-filtering instead of relying on static reports.

---

## 🖼️ Dashboard Preview

### 📊 Page 1: Deposits & Targets

<p align="center">
<img src="Output/1.%20Deposits%20%26%20Targets.png" alt="Deposits and Targets Dashboard" width="100%">
</p>

A high-level snapshot of deposit performance through KPI cards and interactive visuals. This is the starting point of the report, designed so a user can understand how deposits are tracking against target in a few seconds.

**Key elements:**
- 🔢 KPI cards for Total Deposits, Deposit Target, Achievement %, and YoY Deposit Growth
- 💡 Key Insights card summarizing the page
- 📊 Column chart comparing monthly deposits with target
- 📉 Line chart for quarterly deposit trend
- 🍩 Donut chart for deposit share by product type
- 🗺️ Map showing deposits and achievement % by city
- 📋 Branch table with target, variance, achievement %, loan book, and YoY growth
- 🎛️ Slicers for Region, Zone, Financial Year, Quarter, Month, and Product Type

**What you can learn here:**
- How total deposits compare with the target
- Which products contribute the most to deposits
- Which cities and branches are ahead of or behind target
- How deposits have moved over months and quarters

---

### 💳 Page 2: Loan Portfolio

<p align="center">
<img src="Output/2.%20Loan%20Portfolio.png" alt="Loan Portfolio Dashboard" width="100%">
</p>

Focuses on the size and health of the loan portfolio, including product mix, loan status, EMI collection, and NPA across branches and locations.

**Key elements:**
- 🔢 KPI cards for Total Loan Book, Active Loans, EMI Collection, and NPA %
- 💡 Key Insights card summarizing the page
- 🧩 Treemap for loan book by product
- 📊 Bar chart for product-wise loan book
- 🍩 Donut chart for loan book by loan status
- 📈 Line chart for EMI collection over time
- 🗺️ Map showing loan book, EMI collection, and NPA % by city
- 📋 Branch table with loan book, EMI collection, and NPA %
- 🎛️ Slicers for Branch, Region, Zone, Financial Year, Quarter, and Product Type

**What you can learn here:**
- Which loan products make up most of the loan book
- How the loan book is split by repayment status
- How EMI collection changes over time
- Which locations and branches carry higher NPA

---

### 🏢 Page 3: Branch Performance

<p align="center">
<img src="Output/3.%20Branch%20Performance.png" alt="Branch Performance Dashboard" width="100%">
</p>

Evaluates how branches, zones, and cities perform, with rankings, transaction trends, and a location view.

**Key elements:**
- 🔢 KPI cards for Total Branches, Total Transactions, Avg Transaction, and Best Performing Branch
- 💡 Key Insights card summarizing the page
- 📊 Bar chart for branch-wise deposits
- 📊 Clustered column chart for zone-wise deposits vs. loan book
- 📉 Line chart for transaction trend over time
- 🍩 Donut chart for transactions by type
- 🗺️ Map for branch and city distribution
- 📋 Branch table with deposits, loan book, transactions, achievement %, and rank
- 🎛️ Slicers for City, Region, Zone, Financial Year, Quarter, and Product Type

**What you can learn here:**
- Which branches and zones lead on deposits and loans
- How transaction volumes change over time and by transaction type
- Who the best performing branch is and how others rank
- Where branches are located and how they are distributed

---

## 📌 Key Metrics & Analysis

| Metric / Visual | What it shows |
|---|---|
| 🔢 **KPI Cards** | Headline banking metrics on every page |
| 💰 **Total Deposits** | Overall deposit value across the selected filters |
| 🎯 **Deposit Target & Achievement %** | How actual deposits compare with the set target |
| 📈 **YoY Deposit Growth** | Growth in deposits compared with the previous year |
| 💳 **Total Loan Book & Active Loans** | Size of the loan portfolio and number of live loans |
| 🧾 **EMI Collection** | Repayments collected over time |
| ⚠️ **NPA %** | Share of non-performing loans in the portfolio |
| 🔁 **Total & Avg Transactions** | Transaction volume and average transaction value |
| 🏆 **Rank & Best Performing Branch** | Branch ranking and top performer |
| 🗺️ **Maps** | Geographic distribution of deposits, loans, and branches |

### 📊 Visuals Used in the Report

| Visual Type | Where it is used |
|---|---|
| 🔢 KPI cards | All three pages |
| 🎛️ Slicers | All three pages |
| 📈 Line charts | All three pages |
| 📊 Column and clustered column charts | Deposits & Targets, Branch Performance |
| 📊 Bar charts | Loan Portfolio, Branch Performance |
| 🍩 Donut charts | All three pages |
| 🧩 Treemap | Loan Portfolio |
| 🗺️ Maps | All three pages |
| 📋 Tables / matrix | All three pages |
| 🧭 Page navigator and buttons | All three pages |

*Interactive selections may change the displayed results.*

---

## 🌟 Key Features

- 📊 **Three-page report** covering deposits, loans, and branches.
- 🔢 **KPI cards on every page** for quick scanning of the most important numbers.
- 💡 **Key Insights cards** that summarize each page in plain language.
- 🗺️ **Map-based analysis** for geographic understanding of performance.
- 🎯 **Target vs. actual tracking** with achievement % and variance.
- 💳 **Loan quality monitoring** with EMI collection and NPA %.
- 🏆 **Branch ranking** to compare performance across the network.
- 🎛️ **Slicers on every page** to filter by region, zone, time, and product.
- 🧭 **Sidebar navigation** with page navigator and buttons.
- 🖱️ **Cross-filtering** between visuals for interactive exploration.
- 🎨 **Consistent design** across all pages for an easy-to-follow experience.

---

## 🗃️ Data & Data Model

The source data is stored in the **`Dataset`** folder and loaded into Power BI using **Power Query**. The data is organized into a star-style model where descriptive (dimension) tables filter the transaction and performance (fact) tables through relationships.

| Type | Tables |
|---|---|
| 🧩 **Dimension tables** | `DimBranch`, `DimProduct`, `DimAccount`, `DimDate` |
| 📊 **Fact tables** | `FactTransactions`, `FactLoanRepayments`, `BranchDepositTargets` |
| 🧮 **Measure table** | `Measure Table` (all DAX measures for KPIs) |

**Why this matters:**
- 🔗 Relationships allow one slicer to filter every related visual.
- ⚡ A clean model keeps measures simple and the report fast.
- 🧩 Separating descriptive data from transaction data avoids duplication and errors.
- 🧮 Keeping all measures in one table makes them easy to find and reuse.

---

## 🧹 Data Preparation Workflow

1. 📥 **Import** the source files from the `Dataset` folder into Power BI.
2. 🧹 **Clean** the data in Power Query: fix data types, handle blanks and duplicates, and standardize names.
3. 🔗 **Model** the data: create relationships between dimension and fact tables.
4. 🧮 **Create measures** using DAX for deposits, targets, achievement %, YoY growth, loan book, EMI collection, NPA %, transactions, and ranking.
5. 📊 **Build visuals** and arrange them into the three report pages.
6. 🎛️ **Add interactivity** with slicers, navigation, and cross-filtering.
7. 🎨 **Polish the design** for a consistent, professional look.

---

## 🎛️ Filters & Interactivity

The report includes several ways to explore the data:

- 🎛️ **Slicers:** Every page has slicers to filter the report from different perspectives (region, zone, city, branch, financial year, quarter, month, and product type).
- 🧭 **Page navigator and buttons:** The sidebar lets you move between the three pages.
- 🖱️ **Cross-filtering:** Select a bar, slice, or map location to see how other visuals on the page respond.
- 🔄 **Reset:** Clear or change selections at any time to compare different segments.

---

## 🎨 Dashboard Design

The report uses a consistent, clean banking style:

- 🔵 Dark blue theme with HDFC-style red accents
- 🧭 Sidebar with page navigation and highlighted active page
- 🔢 KPI cards at the top for quick scanning
- 📊 Charts arranged in a clear, easy-to-read grid
- 🎛️ Slicers placed together for convenient filtering
- 🧭 Same layout repeated across all three pages, so users always know where to look

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| **Microsoft Power BI Desktop** | Dashboard development and data visualization |
| **Power Query** | Data import, cleaning, and transformation |
| **DAX** | Measures and analytical calculations |
| **Dataset Files** | Source data for the report |

---

## ▶️ How to Use

### 💻 Requirements

- Microsoft Power BI Desktop (latest version recommended)
- `HDFC_dashboard.pbix`

### 🚀 Steps

1. Download or clone this project repository.
2. Open `HDFC_dashboard.pbix` in Power BI Desktop.
3. Wait for the report to load and refresh the data if required.
4. Start on **Deposits & Targets** to review the main KPIs.
5. Use the sidebar to open **Loan Portfolio** and **Branch Performance**.
6. Apply slicers to focus on specific segments.
7. Clear or change selections to compare different views.

### 💡 Tips

- Click a chart element to filter the other visuals on the page.
- Click the same element again to remove the filter.
- Use the slicers together to narrow down to a specific region, zone, branch, or product.

---

## 📁 Project Structure

```text
📦 HDFC
│
├── 📊 HDFC_dashboard.pbix            # Main Power BI report
├── 📄 README.md                      # Project documentation
│
├── 📁 Assets                         # Icons, images, and design assets
├── 📁 Dataset                        # Source data files
└── 📁 Output                         # Dashboard screenshots
    ├── 1. Deposits & Targets.png
    ├── 2. Loan Portfolio.png
    └── 3. Branch Performance.png
```

---

## 🧠 Skills Demonstrated

- 📊 Power BI dashboard development
- 🧹 Data cleaning and transformation with Power Query
- 🧩 Data modeling and relationships (dimension and fact tables)
- 🧮 DAX measures and KPI creation
- 🎯 Target vs. actual and variance analysis
- 💳 Loan portfolio and NPA analysis
- 🏢 Branch performance and ranking analysis
- 🗺️ Regional and geographic analysis
- 🎛️ Slicers, buttons, and interactive navigation
- 🎨 Dashboard design and layout
- 💡 Communicating insights through business visuals

---

## 💡 Business Questions Answered

- ❓ How are total deposits performing against the target?
- ❓ Which products, regions, and branches are ahead of or behind target?
- ❓ How fast are deposits growing year over year?
- ❓ How large is the loan book, and which products drive it?
- ❓ How healthy is the portfolio in terms of EMI collection and NPA %?
- ❓ Which branches and zones perform best, and which need attention?
- ❓ How do transaction volumes change over time and by transaction type?

---

## 🚀 Future Improvements

- 🔄 Connect the report to a live data source for automatic refresh
- 🔐 Add row-level security so users see only their own region or branches
- 📱 Create a mobile-friendly layout
- 🔔 Add alerts for key KPIs such as achievement % and NPA %
- 📈 Add forecasting for deposits and loan growth
- 🌐 Publish the report to Power BI Service for sharing

---

## 👩‍💻 Author

<div align="center">

### 🌟 Aastha Chodvadiya

**Power BI Dashboard Developer**

`📊 Power BI` · `📈 Data Analytics` · `🧮 DAX` · `🧹 Power Query`

**Project File:** `HDFC_dashboard.pbix`

</div>

---

<div align="center">

### 🏦 Turn banking data into meaningful business insights. 🚀

**📊 Deposits • 💳 Loans • 🏢 Branches**

</div>
