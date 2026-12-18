<div align="center">

# 📈 Budget Forecasting Platform

**A forecasting service for national and local budget revenues and expenditures, built with time-series and machine learning models. It replaced manual forecasting in Excel.**

[English](README.md) · [Русский](README.ru.md)

![Status](https://img.shields.io/badge/status-integrated%2C%20production--ready-brightgreen)
![Models](https://img.shields.io/badge/models-SARIMAX%20%7C%20Prophet%20%7C%20CatBoost-blue)
![Python](https://img.shields.io/badge/Python-FastAPI-3776AB)
![DB](https://img.shields.io/badge/PostgreSQL-centralized%20data-336791)

</div>

> **Note.** This is a showcase repository. The source code and data are proprietary (a government project of Kazakhstan) and are not published. **All amounts, taxpayer identifiers and company names in the screenshots are hidden.** Code walkthrough available on request.

![Revenue forecast](screenshots/01_revenue_forecast_methodology.png)

---

## 📌 Overview

Before this platform, budget forecasts were prepared manually in Excel. Analysts collected data from several sources, rebuilt the same calculations for every tax and every period, and had no easy way to compare scenarios or check how accurate past forecasts were.

The **Budget Forecasting Platform** automates this work. It forecasts the **revenue and expenditure parts of the national and local budgets**, using:
- time-series and machine learning models;
- macroeconomic drivers such as GDP, imports, exchange rates, oil and metal prices, and tax receipts;
- the official forecasting methodology used by the **Ministry of National Economy**.

The platform is part of the **Situation Center of the "E-Minfin" information system** and is integrated with the **CPGO platform**, from which it receives data and where its results are displayed.

## 🏆 Results

| Area | Result |
| --- | --- |
| Process | Replaced manual budget forecasting in Excel at the Ministry of National Economy |
| Efficiency | Analysts spend much less time on calculations and preparing forecasts |
| Data | One centralized database as the single source of data for all forecasts |
| Integration | Backend deployed in the production infrastructure and integrated with the CPGO platform; full cycle tested end to end |
| Transparency | Every forecast can be compared with actual values, with the deviation shown |
| Status | Ready for production operation in the Situation Center of "E-Minfin" |

## ✨ Key features

### 1. Forecasting by the official methodology
Forecasts follow the methodology of the Ministry of National Economy. For example, corporate income tax is forecast separately for the **oil sector** (secondary and tertiary) and the **non-oil sector**. Analysts can enter their own assumptions for each component and lock the input and unit (billion, trillion), and the platform recalculates the forecast.

### 2. Several forecasting approaches side by side
Each tax can be forecast in different ways, and the results are shown together:
- **by macroeconomic indicators**: the forecast depends on drivers such as GDP, imports and VAT refunds;
- **by share (seasonal weight)**: the year is projected from the share of revenue collected in the same months of the previous year;
- **by statistical and ML models**: SARIMA/SARIMAX, Prophet, NeuralProphet, CatBoost and LightGBM, including hybrid models such as **SARIMAX + CatBoost**.

Value-added tax is analysed by component: **VAT on imports** and **VAT on domestic goods, works and services**.

<p>
  <img src="screenshots/03_vat_forecast_models.png" width="49%" alt="VAT forecasts">
  <img src="screenshots/04_macro_inputs.png" width="49%" alt="Macroeconomic inputs">
</p>

### 3. Fact vs forecast and model accuracy
For every tax and model, the platform compares the forecast with actual revenue **by month and for the whole year**, and calculates the deviation:

```
Deviation = (Forecast − Fact) / Fact × 100%
```

Analysts can switch models and immediately see which one fits best.

![Fact vs forecast](screenshots/02_fact_vs_forecast.png)

### 4. Taxpayer-level forecast
Analysts can look up a single taxpayer and see:
- its tax history by year and by month;
- its forecast, broken down transparently: the taxpayer's share in its segment × the segment's effective tax rate × the sector's gross value added, with a smoothing parameter;
- a ranking of the largest taxpayers by sector (oil and non-oil).

![Taxpayer forecast](screenshots/05_taxpayer_search.png)

### 5. Forecast by type of economic activity
Forecasts can also be grouped and analysed by type of economic activity.

### 6. History of forecasts
A dedicated database architecture stores every forecast a user runs: launch parameters, input data, forecast values and execution time. This makes it possible to:
- look back at earlier forecasts;
- compare different scenarios;
- measure how accurate the models are over time.

## 🏗️ How it works

```mermaid
flowchart LR
    SRC[Source data:<br/>tax receipts, macro indicators,<br/>sector data] --> DB[(Centralized<br/>CPGO database)]
    DB --> CALC[Forecasting engine<br/>methodology + SARIMAX,<br/>Prophet, CatBoost, LightGBM]
    IN[Analyst inputs<br/>& scenarios] --> CALC
    CALC --> API[FastAPI backend<br/>REST APIs]
    API --> UI[Dashboards in the<br/>Situation Center]
    CALC --> HIST[(Forecast history)]
```

1. Source data is loaded into the **centralized CPGO database**, the single source for all calculations.
2. The **forecasting engine** applies the official methodology together with statistical and ML models.
3. Analysts add their own **scenario inputs**, such as expected GDP or imports.
4. The **FastAPI backend** serves forecasts and analytics through REST APIs.
5. Results appear on **dashboards** in the Situation Center, and every run is saved to the **forecast history**.

## 🛠️ Tech stack

| Area | Technologies |
| --- | --- |
| Forecasting | SARIMA, SARIMAX, Prophet, NeuralProphet, CatBoost, LightGBM, hybrid models |
| Backend | Python, FastAPI, REST APIs |
| Data | PostgreSQL, centralized data storage, data pipelines |
| Frontend | Interactive dashboards and charts |
| Deployment | Production server integrated with the CPGO platform |

## 👤 My role

Data Scientist / AI Engineer at **E-Finance Center**, the state IT integrator. I worked on:
- **forecasting models**: time-series and boosting models, hybrid approaches, accuracy evaluation;
- **database design** in PostgreSQL to collect and store the source data;
- the **FastAPI backend** and the APIs for the dashboards;
- **integration** with the CPGO platform and **deployment** to the production infrastructure;
- the **architecture for storing the forecast history**.

## 📬 Contact

**Alikhan Oral** · Data Scientist / AI Engineer
[LinkedIn](https://www.linkedin.com/in/alikhan-oral-5923481b9/) · [GitHub](https://github.com/MoalikhanM) · oralalikhan@gmail.com

---

<sub>Source code and data are proprietary and belong to the project owner. Screenshots are shown for portfolio purposes; all amounts, taxpayer identifiers and company names are hidden.</sub>
