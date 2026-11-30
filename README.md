# 🦠 COVID-19: A Comprehensive SQL Analysis

![SQL Server](https://img.shields.io/badge/database-Microsoft%20SQL%20Server-CC2927)
![Level](https://img.shields.io/badge/level-foundations-lightgrey)

**[📝 Medium article (VentureHQ)](https://medium.com/venturehq/covid-19-a-comprehensive-analysis-56e288fcd513)** · **[LinkedIn article](https://www.linkedin.com/pulse/covid-19-comprehensive-analysis-ali-rizvi/)** · **[🌐 Portfolio](https://alijrizvi.github.io)** · *First published September 29, 2023*

My first SQL project: **20+ queries** on Microsoft SQL Server exploring COVID-19 cases, deaths and vaccinations by country, plus a hypothesis about population density.

---

## 1. The Problem

Public-health teams and the public asked the same questions every day: *How fast is it spreading here? How deadly is it? How quickly are we vaccinating?* And one hypothesis seemed obvious: **denser countries should see faster spread.** Does the data agree?

## 2. What It Does (30 seconds)

1. Loads two tables (**CovidDeaths**, **CovidVaccinations**) into SQL Server.
2. Computes **case rates**, **death rates** (deaths ÷ cases) and **deaths per population** by country and day.
3. Zooms in on the **United States**, then ranks countries and continents.
4. **Joins** deaths with vaccinations to track rollout.
5. **Explores the density hypothesis** in the accompanying article.

Think of it as a **daily weather report for a pandemic**: each query is one instrument (case-rate thermometer, death-rate barometer, vaccination wind gauge), read country by country.

---

## 3. Methodology

| Technique | Why it matters |
|---|---|
| `SELECT` / `WHERE` / `ORDER BY` | Slicing by country and date. |
| Calculated columns with `CAST(... AS decimal)` | Avoids integer division in rates. |
| Filtering nulls in derived metrics | Keeps "no data" from looking like "zero". |
| `GROUP BY` + aggregates | Country and continent rankings. |
| `JOIN` deaths × vaccinations | Combines outcomes with rollout. |

## 4. Key Finding

- **Contrary to intuition, density showed an inverse relationship with infection rate** in this data: more densely populated countries had *lower* recorded rates. Testing, reporting and policy differences likely play a big role, so this is a correlation worth questioning, not a law of nature.

---

## 5. Repository Structure

```text
covid19-sql-server-analysis/
├── COVID19_PortfolioProject   # all SQL queries (T-SQL), commented by purpose
└── LICENSE
```

**Study tip:** this file is plain SQL. Renaming it to `COVID19_PortfolioProject.sql` would give it syntax highlighting on GitHub.

## 6. Quick Start

1. Download the *Our World in Data* COVID-19 dataset and split it into `CovidDeaths` and `CovidVaccinations` tables.
2. Import both into a SQL Server database named `COVID_GuidedProject`.
3. Run the queries in `COVID19_PortfolioProject` top to bottom.

## 7. Credits

Data: [Our World in Data](https://ourworldindata.org/covid-deaths). A guided first project.

---

*Built by [Ali Jazib Rizvi](https://alijrizvi.github.io) · [LinkedIn](https://www.linkedin.com/in/ali-jazib-rizvi) · [Medium](https://medium.com/@alijrizvi).*
