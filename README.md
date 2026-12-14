<h1 align="center">📊 Sales Analytics Dashboard</h1>

<p align="center">
  An interactive <b>Power BI</b> executive dashboard that turns e-commerce sales data into clear,<br>
  decision-ready insights across sales, operations, products, stores, and customers.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI">
  <img src="https://img.shields.io/badge/DAX-Data%20Modeling-red?style=for-the-badge" alt="DAX">
  <img src="https://img.shields.io/badge/Power%20Query-ETL-blue?style=for-the-badge" alt="Power Query">
  <img src="https://img.shields.io/badge/Pages-7-success?style=for-the-badge" alt="7 pages">
</p>

<p align="center">
  <img src="screenshots/02-executive-summary.png" alt="Executive Summary" width="900">
</p>

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Business Questions Answered](#-business-questions-answered)
- [Key Metrics](#-key-metrics)
- [Dashboard Pages](#-dashboard-pages)
- [Gallery](#-gallery)
- [Tech Stack](#-tech-stack)
- [Project Walkthrough](#-project-walkthrough)
- [Getting Started](#-getting-started)
- [Repository Structure](#-repository-structure)
- [Author](#-author)

---

## 🎯 Overview

This project is a multi-page executive dashboard built to **monitor the most important business metrics, evaluate performance over time, and support strategic decisions** across sales, operations, customers, and product categories.

It combines high-level KPI cards (vs. last year and vs. target) with drill-down pages for geography, promotions, delivery operations, products, and stores, all driven by interactive slicers (Date, Product Category, Channel, Store Type).

## ❓ Business Questions Answered

- How are revenue, profit, and margin performing **vs. last year and vs. target**?
- Which **countries, regions, and channels** drive the most revenue?
- Which **product categories, sub-categories, and brands** are the top performers?
- How well are we **fulfilling orders** (ordered vs. delivered, lead time, orders due)?
- Which **stores** perform best, and how are **customers segmented**?
- What is the effect of **promotions** over time?

## 📈 Key Metrics

Headline figures as shown on the Executive Summary page:

| Metric | Value |
|---|---|
| Total Revenue | **$8.3B** |
| Total Profit | **$4.8B** |
| Profit Margin | **57.4%** |
| Avg. Order Value | **$3,654** |
| Order Count | **2,282,482** |
| Customers | **306** |

> Figures reflect the dashboard's default filters (all dates, all channels).

## 🗂️ Dashboard Pages

| # | Page | What it shows |
|---|------|---------------|
| 1 | **Welcome** | Landing page with a navigation menu |
| 2 | **Executive Summary** | Revenue, profit, margin %, AOV, and order count vs. LY and target; country performance; KPIs over/under target; sales by region and category; revenue trend; sales map |
| 3 | **KPI & Revenue** | Strategic KPI table (actual vs. LY vs. target), revenue by sub-category, ordered vs. delivered amount |
| 4 | **Geography & Promotions** | Each country's share within its continent; active promotions per month (2011–2014) |
| 5 | **Operations** | Orders, delivered orders, avg. unit price, avg. lead time, orders vs. target, orders due |
| 6 | **Products** | Top 10 products, revenue by category/sub-category, sales by brand |
| 7 | **Stores & Customers** | Store performance table, top stores by revenue, customer segmentation, revenue map |

## 🖼️ Gallery

<table>
  <tr>
    <td align="center"><b>KPI & Revenue</b><br><img src="screenshots/03-kpi-and-revenue.png" width="440"></td>
    <td align="center"><b>Geography & Promotions</b><br><img src="screenshots/04-geography-and-promotions.png" width="440"></td>
  </tr>
  <tr>
    <td align="center"><b>Operations</b><br><img src="screenshots/05-operations.png" width="440"></td>
    <td align="center"><b>Products</b><br><img src="screenshots/06-products.png" width="440"></td>
  </tr>
  <tr>
    <td align="center" colspan="2"><b>Stores & Customers</b><br><img src="screenshots/07-stores-and-customers.png" width="440"></td>
  </tr>
</table>

<details>
<summary><b>Welcome page</b></summary>
<br>
<img src="screenshots/01-welcome.png" width="700">
</details>

## 🛠️ Tech Stack

- **Power BI Desktop** – report design and interactivity
- **DAX** – measures and KPIs (YTD, LY, vs. target)
- **Power Query** – data cleaning and transformation
- **Data modeling** – star schema with date, product, store, and geography dimensions

## 🎬 Project Walkthrough

A full video walkthrough of the dashboard is available in [`demo/The_Project.mp4`](demo/The_Project.mp4).

<!-- Tip: for a nicer experience, upload the video to YouTube and replace the line above with:
[![Watch the demo](screenshots/02-executive-summary.png)](https://youtu.be/YOUR_VIDEO_ID)
-->

## 🚀 Getting Started

**Requirements:** [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows) and [Git LFS](https://git-lfs.com/).

```bash
git lfs install
git clone https://github.com/Yehiama7moud/Sales-Analytics-Dashboard-repo.git
```

Then open `report/Sales_Analysis.pbix` in Power BI Desktop.

> ℹ️ The `.pbix` and `.mp4` files are stored with **Git LFS**. If you download the ZIP from GitHub instead of cloning, those two files will be small pointer files, so use `git clone` or download them directly from the file page.

## 📁 Repository Structure

```
Sales-Analytics-Dashboard-repo
├── report/
│   └── Sales_Analysis.pbix      # Power BI report
├── screenshots/                 # Dashboard page previews
├── demo/
│   └── The_Project.mp4          # Video walkthrough
├── .gitattributes               # Git LFS tracking rules
└── README.md
```

## 👤 Author

**Yehia Mahmoud**

[![LinkedIn]([https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/YOUR-HANDLE](https://www.linkedin.com/in/yehia-mahmoud-hamed-saeed-b3a46526a/))
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/Yehiama7moud)

---

<p align="center">If you found this project useful, consider giving it a ⭐</p>
