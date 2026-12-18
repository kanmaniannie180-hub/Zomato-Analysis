<p align="center">
  <img src="assets/readme/banner.png" alt="Zomato restaurant analysis dashboard banner" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black" alt="Power BI">
  <img src="https://img.shields.io/badge/DAX-Measures-blue" alt="DAX">
  <img src="https://img.shields.io/badge/Power%20Query-ETL-2ea44f" alt="Power Query">
  <img src="https://img.shields.io/badge/Data-Visualization-orange" alt="Data visualization">
  <img src="https://img.shields.io/badge/Business-Intelligence-cb202d" alt="Business intelligence">
  <img src="https://img.shields.io/badge/Project-Completed-success" alt="Completed">
</p>

<h3 align="center">🍴 Turning 9,551 restaurant records into an interactive market-intelligence dashboard – filter by country, cuisine, price, rating and service in one click.</h3>

---

## 📌 Table of contents

- [🏆 At a glance](#-at-a-glance)
- [📖 Overview](#-overview)
- [📷 Dashboard preview](#-dashboard-preview)
- [🎯 Objectives](#-objectives)
- [❓ Business questions](#-business-questions)
- [🏗️ BI architecture](#️-bi-architecture)
- [📂 Dataset](#-dataset)
- [🧹 Data preparation](#-data-preparation)
- [🧮 DAX measures](#-dax-measures)
- [📊 Dashboard components](#-dashboard-components)
- [💡 Key insights](#-key-insights)
- [📈 Business impact](#-business-impact)
- [🖥️ How to use](#️-how-to-use)
- [🎓 Skills demonstrated](#-skills-demonstrated)
- [🚀 Future enhancements](#-future-enhancements)
- [👩‍💻 Author](#-author)

---

## 🏆 At a glance

<p align="center">
  <img src="assets/readme/kpis.png" alt="KPI cards: 9,551 restaurants, 145 distinct cuisines, 20K cuisines served, 1,208 localities" width="95%">
</p>

| 🌍 15 countries | 🔎 7 interactive filters | 📄 2 report pages | 🗺️ Live map view |
|:---:|:---:|:---:|:---:|

---

## 📖 Overview

The food industry runs on data – customer preferences, cuisines, ratings, pricing and service options. This project turns the **Zomato Restaurant Dataset** into an **interactive Power BI dashboard** that helps restaurant owners, delivery platforms and analysts make faster, data-driven decisions.

It covers:

| 🌍 Market distribution | 🍲 Cuisine popularity | ⭐ Customer ratings | 🚚 Online delivery |
|:---:|:---:|:---:|:---:|
| 📅 **Table booking** | 💰 **Pricing patterns** | 📍 **Market penetration** | 🔎 **Restaurant drill-down** |

---

## 📷 Dashboard preview

### 🖥️ Overview page
<p align="center">
  <img src="assets/readme/dashboard_overview.png" alt="Overview page with filters, KPI cards, rating donut, world map and country bar chart" width="100%">
</p>

**Includes:** 🔎 7 slicers · 📌 KPI cards · 🍩 rating donut · 🗺️ world map · 📊 country and cuisine charts

### 🔍 Drill-down page
<p align="center">
  <img src="assets/readme/dashboard_drilldown.png" alt="Drill-down page with a filterable restaurant-level table" width="100%">
</p>

**Includes:** restaurant-level table with ID, name, country, city, locality, cuisines and rating, filterable by country, city, cuisine and rating.

---

## 🎯 Objectives

| Area | Goals |
|---|---|
| 🌍 **Market analysis** | Map restaurant presence by country, city and locality · find the strongest markets |
| 🍲 **Cuisine analysis** | Rank popular cuisines · compare diversity by location · relate cuisines to ratings |
| ⭐ **Customer experience** | Profile the rating distribution · spot top-rated cuisines and locations |
| 🚚 **Service models** | Measure online-delivery and table-booking adoption across regions |
| 📊 **Business intelligence** | Turn raw data into an interactive decision tool |

---

## ❓ Business questions

```mermaid
flowchart LR
    Q(("💡 Business<br/>questions"))
    Q --> M["🏙️ Market presence<br/>Which countries, cities and<br/>localities lead?"]
    Q --> C["🍲 Cuisine performance<br/>What's most popular<br/>and best rated?"]
    Q --> R["⭐ Customer ratings<br/>How satisfied are<br/>customers?"]
    Q --> S["🚚 Service availability<br/>How common are delivery<br/>and table booking?"]
    Q --> G["📈 Growth strategy<br/>Where are the expansion<br/>opportunities?"]

    style Q fill:#cb202d,stroke:#7a1018,color:#fff
```

---

## 🏗️ BI architecture

```mermaid
flowchart LR
    subgraph SRC["📥 Source"]
        A["Zomato dataset<br/>CSV + Excel<br/>9,551 records"]
    end
    subgraph ETL["🧹 Power Query"]
        B["Remove duplicates"] --> C["Handle missing values"]
        C --> D["Fix data types"]
        D --> E["Standardise currency"]
        E --> F["Engineer features<br/>rating & service flags"]
    end
    subgraph MODEL["🧮 Data model"]
        G["DAX measures<br/>counts · averages · adoption"]
    end
    subgraph VIZ["📊 Report"]
        H["🖥️ Overview page<br/>KPIs · map · charts"]
        I["🔍 Drill-down page<br/>restaurant table"]
    end
    A --> B
    F --> G
    G --> H
    G --> I
    H <-->|"navigate"| I

    style SRC fill:#eef6ff,stroke:#257de0
    style ETL fill:#fff8e6,stroke:#f2a600
    style MODEL fill:#fff4ec,stroke:#f47230
    style VIZ fill:#fdecee,stroke:#cb202d
```

---

## 📂 Dataset

| Property | Details |
|---|---|
| 📦 Source | Zomato Restaurant Dataset |
| 📑 Records | 9,551 restaurants |
| 🌍 Coverage | 15 countries · 1,208 localities |
| 🗃️ Format | CSV and Excel |

<details>
<summary>📋 <b>Feature dictionary</b></summary>

| Feature | Description |
|---|---|
| Restaurant ID | Unique identifier |
| Restaurant Name | Name of the restaurant |
| Country / City / Locality | Location hierarchy |
| Cuisines | Cuisine types offered |
| Aggregate Rating | Customer rating |
| Rating Color / Rating Text | Rating classification |
| Has Online Delivery | Delivery availability |
| Has Table Booking | Booking availability |
| Average Cost for Two | Cost estimate |
| Currency | Local currency |

</details>

---

## 🧹 Data preparation

```mermaid
flowchart TB
    A["📥 Raw dataset"] --> B["🧹 Cleaning<br/>duplicates · nulls"]
    B --> C["🔄 Transformation<br/>types · currency"]
    C --> D["🛠️ Feature engineering<br/>rating categories · service flags"]
    D --> E["🧮 DAX calculations"]
    E --> F["🔍 Exploratory analysis"]
    F --> G["📊 Dashboard build"]
    G --> H["💡 Business insights"]
```

| Step | What was done |
|---|---|
| 🗑️ Duplicate removal | Unique restaurant IDs guaranteed |
| 🩹 Missing values | Nulls identified and corrected where possible |
| 🔢 Data types | Columns converted, numeric fields standardised |
| 💱 Currency | Cost normalised for cross-country comparison |
| ⭐ Rating categories | Excellent · Very Good · Good · Average · Poor · Not rated |
| 🚚 Service flags | Indicators for online delivery and table booking |

---

## 🧮 DAX measures

| Measure | Purpose |
|---|---|
| 🍽️ **Restaurant Count** | Total restaurants in the current filter context |
| 🍲 **Distinct Cuisine Count** | Cuisine diversity |
| 🧾 **Cuisines Served** | Total cuisine offerings across restaurants |
| 📍 **Presence in Locality** | Number of localities covered |
| ⭐ **Average Rating** | Overall customer satisfaction |
| 🚚 **Delivery Availability** | Online-delivery adoption |
| 📅 **Table Booking Availability** | Reservation adoption |

---

## 📊 Dashboard components

| Visual | Shows |
|---|---|
| 🔎 **Slicers** | Country · Average cost for two · Online delivery · Table booking · Cuisines · Aggregate rating · Rating colour |
| 📌 **KPI cards** | Restaurant count · distinct cuisines · cuisines served · locality presence |
| 🍩 **Rating donut** | Share of restaurants in each rating category |
| 🗺️ **World map** | Restaurant concentration by country |
| 📊 **Country bar chart** | Restaurant count by country |
| 📊 **Cuisine chart** | Cuisine count by rating and country |
| 📋 **Drill-down table** | Restaurant-level detail with its own filters |

---

## 💡 Key insights

<p align="center">
  <img src="assets/readme/rating_distribution.png" alt="Rating distribution bar chart" width="90%">
</p>

| | Insight | Business takeaway |
|:---:|---|---|
| 🇮🇳 | **India leads the dataset** by a wide margin | A large, highly competitive market – the core focus for partnerships |
| ⭐ | **"Average" is the largest rating group (39%)**, and **36%** of restaurants rate Good or better | Clear headroom to lift restaurants into the higher rating bands |
| 🏅 | **Only 3% earn "Excellent"** | Top performers stand out – ideal benchmarks and featured partners |
| 🍲 | **North Indian, Chinese, Fast Food and Mughlai** dominate | Proven demand – and space for differentiated cuisines |
| 🚚 | **Online delivery is widely offered** | Delivery is now central to competitiveness |
| 📅 | **Table booking is less common than delivery** | An opportunity to grow reservation services |
| 📍 | **Some localities have low restaurant presence** | Candidate areas for expansion |

---

## 📈 Business impact

```mermaid
flowchart LR
    D["📊 Dashboard"] --> O["🍽️ Restaurant owners<br/>benchmarking · customer preferences<br/>service optimisation"]
    D --> P["🚚 Delivery platforms<br/>market analysis · partnerships<br/>demand planning"]
    D --> A["📈 Business analysts<br/>market intelligence · trends<br/>strategic planning"]
    D --> I["💼 Investors<br/>market evaluation · expansion<br/>investment decisions"]

    style D fill:#cb202d,stroke:#7a1018,color:#fff
```

---

## 🖥️ How to use

1. 📥 Download the `.pbix` file from this repository.
2. 🖥️ Open it in **Power BI Desktop**.
3. 🔗 Check the dataset connection and **Refresh** if prompted.
4. 🔎 Use the slicers – country, cost, delivery, booking, cuisine and rating.
5. 🔍 Switch to the **Drill-down** page for restaurant-level detail.

---

## 🎓 Skills demonstrated

| | | |
|---|---|---|
| 📊 Business intelligence | 🎨 Data visualisation | 🟡 Power BI development |
| 🧹 Data cleaning (Power Query) | 🧮 DAX calculations | 🖥️ Dashboard design |
| 🔍 Exploratory data analysis | 💼 Business analytics | 🗺️ Geospatial visuals |

---

## 🚀 Future enhancements

| | Enhancement | Details |
|:---:|---|---|
| 📅 | **Time-series analysis** | Track rating trends over time |
| 💰 | **Pricing intelligence** | Average cost for two by city and cuisine |
| 🤖 | **Predictive analytics** | Rating prediction · success-factor analysis · recommendations |
| 🔗 | **Real-time data** | Live API feeds and review streams |
| 📱 | **Advanced features** | Forecasting · automated reporting · smart insights |

---

## 👩‍💻 Author

**Annie Darling Kanmani A**
🎓 Department of Artificial Intelligence and Data Science
🏛️ SRM Madurai College for Engineering and Technology

---

## 📜 License

Intended for 🎓 educational purposes, 📊 data analytics learning, 💼 business intelligence demonstrations and 🏫 academic projects.

---

<p align="center">
  <b>📊 Data → 📈 Insights → 💡 Decisions → 🚀 Business Growth</b><br><br>
  ⭐ If you found this dashboard useful, consider giving the repo a star!
</p>
