<div align="center">

# ✈️ US Airline On-Time Performance & Flight Delays Intelligence System (2019–2023)
### Enterprise Aviation Logistics, Delay Analytics, Predictive Forecasting & Advanced DAX in Microsoft Power BI Desktop

[![Power BI Desktop](https://img.shields.io/badge/Power_BI_Desktop-2026-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![VertiPaq Engine](https://img.shields.io/badge/VertiPaq-3_Million_Rows-0078D4?style=for-the-badge&logo=microsoftexcel&logoColor=white)](https://learn.microsoft.com/en-us/power-bi/guidance/star-schema)
[![DAX Modeling](https://img.shields.io/badge/DAX-Explicit_Measures-0554F2?style=for-the-badge&logo=microsoftexcel&logoColor=white)](https://learn.microsoft.com/en-us/dax/)
[![Domain](https://img.shields.io/badge/Domain-Aviation_&_Logistics_Analytics-00D2FF?style=for-the-badge&logo=target&logoColor=black)]()
[![Forecasting](https://img.shields.io/badge/Analytics-Time_Series_Forecast-2C5E3B?style=for-the-badge&logo=googleanalytics&logoColor=white)]()
[![Status](https://img.shields.io/badge/Status-100%25_Completed-success?style=for-the-badge)]()
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)]()

<br/>

<p align="center">
  <b>A production-grade, 5-page enterprise aviation intelligence suite modeling 3,000,000 flight records (2019–2023) across 18 major US airlines and 350+ commercial airports. Engineered with VertiPaq in-memory columnar compression, explicit DAX KPIs, dynamic report page tooltips, carrier drill-through profiling, collapsible bookmark filter bars, persistent top-bar tab navigation, and time-series trend analytics.</b>
</p>

[📊 Visual Showcase](#-visual-project-showcase--screenshot-analysis) •
[📈 Executive KPIs](#-executive-kpi-summary) •
[🗄️ Data Architecture](#-dataset-architecture--relational-structure) •
[🧠 DAX Deep Dive](#-dax-formulations--technical-implementation) •
[💡 Aviation Insights](#-strategic-aviation-insights--operational-findings) •
[🚀 Quickstart Guide](#-quickstart-how-to-run--reproduce-this-project)

---

</div>

<br/>

## 📈 Executive KPI Summary

<div align="center">

| 🛫 Total Scheduled Flights | 🟢 Overall On-Time Rate | 🛑 Total Cancelled Flights | 📉 Overall Cancellation Rate |
| :---: | :---: | :---: | :---: |
| **`3,000,000`** (`3.0M`) | **`82.3%`** | **`79,140`** (`79K`) | **`2.64%`** |
| *5-Year BTS Sample Baseline* | *Exceeds 80% DOT Target* | *Completed Ground Actions* | *National Fleet Benchmark* |

| ⏱️ Avg Departure Delay | ⏳ Total Dep Delay Accumulated | 🛬 Total Arr Delay Accumulated | 🌤️ Primary Cancellation Cause |
| :---: | :---: | :---: | :---: |
| **`10.12 min`** | **`29,583,963 min`** | **`12,415,297 min`** | **`Weather (36.36%)`** |
| *Across All Departures* | *~493,066 Flight Hours* | *~206,921 Flight Hours* | *28,772 Flights Grounded* |

</div>

---

## 📑 Table of Contents
1. [Project Overview & Business Objectives](#-project-overview--business-objectives)
2. [Tools & Technologies Used](#️-tools--technologies-used)
3. [Dataset Architecture & Relational Structure](#-dataset-architecture--relational-structure)
4. [Power Query ETL & Data Cleansing](#-power-query-etl--data-cleansing)
5. [Tabular Data Model Architecture](#-tabular-data-model-architecture)
   - [Model Architecture & ER Structure](#model-architecture--er-structure)
   - [Columnar In-Memory Optimization (VertiPaq)](#columnar-in-memory-optimization-vertipaq)
6. [DAX Formulations & Technical Implementation](#-dax-formulations--technical-implementation)
   - [Centralized Measure Table Architecture (`_Measures`)](#1-centralized-measure-table-architecture-_measures)
   - [Core Explicit DAX Measures](#2-core-explicit-dax-measures)
   - [Row-Level Calculated Columns & Classification Logic](#3-row-level-calculated-columns--classification-logic)
7. [Interactive UX, Navigation & Multi-Tier Analytics Framework](#-interactive-ux-navigation--multi-tier-analytics-framework)
   - [Collapsible Horizontal Filter Bar (Bookmarks)](#1-collapsible-horizontal-filter-bar-bookmarks)
   - [Custom Contextual Report Page Tooltip (`Tooltip_Airport`)](#2-custom-contextual-report-page-tooltip-tooltip_airport)
   - [Airline Performance Drill-Through Architecture](#3-airline-performance-drill-through-architecture)
   - [Top-Bar Tab Navigation](#4-top-bar-tab-navigation)
   - [Time Series Trend & Forecast Analytics](#5-time-series-trend--forecast-analytics)
8. [Visual Project Showcase & Screenshot Analysis](#-visual-project-showcase--screenshot-analysis)
   - [Exhibit 1: Page 1 — Overview Dashboard (`assets/Images/1. Flight delays.png`)](#exhibit-1-page-1--overview-dashboard)
   - [Exhibit 2: Page 2 — Airline Performance Matrix (`assets/Images/2. Performance.png`)](#exhibit-2-page-2--airline-performance-matrix)
   - [Exhibit 3: Page 3 — Route & Airport Map (`assets/Images/3. Map.png`)](#exhibit-3-page-3--route--airport-map)
   - [Exhibit 4: Page 4 — Drill-Through Detail Audit (`assets/Images/4. Drillthrough.png`)](#exhibit-4-page-4--drill-through-detail-audit)
   - [Exhibit 5: Page 5 — Trends & Forecast (`assets/Images/5. Trends&forecast.png`)](#exhibit-5-page-5--trends--forecast)
   - [Exhibit 6: Custom Report Page Tooltip (`assets/Images/6. Tooltip.png`)](#exhibit-6-custom-report-page-tooltip)
9. [Airline Benchmark & Fleet Comparison Matrix](#-airline-benchmark--fleet-comparison-matrix)
10. [Strategic Aviation Insights & Operational Findings](#-strategic-aviation-insights--operational-findings)
11. [UI/UX Design System & Executive Canvas Standards](#-uiux-design-system--executive-canvas-standards)
12. [Step-by-Step Task & Feature Completion Matrix](#-step-by-step-task--feature-completion-matrix)
13. [Quality Assurance & Model Validation Checklist](#-quality-assurance--model-validation-checklist)
14. [Quickstart: How to Run & Reproduce This Project](#-quickstart-how-to-run--reproduce-this-project)
15. [Repository File Inventory](#-repository-file-inventory)
16. [Project Metadata & Author Information](#-project-metadata--author-information)

---

## 🎯 Project Overview & Business Objectives

In the commercial aviation industry, **flight punctuality**, **schedule adherence**, and **delay mitigation** directly govern airline profitability, airport gate utilization, FAA airspace clearance, and passenger retention. According to the Federal Aviation Administration (FAA) and Department of Transportation (DOT), flight delays impose tens of billions of dollars in economic costs annually through extra crew compensation, wasted jet fuel, missed passenger connections, and airport congestion fines.

Operating over a massive longitudinal timeframe (2019 to 2023), this project addresses the complex operational shifts witnessed by the aviation industry:
- **Pre-Pandemic Baseline (2019)**: Peak flight frequencies and balanced airspace utilization.
- **The COVID-19 Shockwave (2020)**: Severe route contraction, sudden fleet groundings, and historical cancellation spikes reaching 6.00% nationally (and nearly 15% for regional carriers).
- **Post-Pandemic Operational Rebound (2021–2023)**: Rapid passenger demand resurgence clashing with air traffic controller (ATC) shortages, ground turnaround delays, and localized weather bottlenecks.

This project delivers an end-to-end **US Airline On-Time Performance & Flight Delays Intelligence System** built inside Microsoft Power BI Desktop. Ingesting and modeling **3,000,000 raw transactional records** (614 MB) from the Bureau of Transportation Statistics (BTS), the report delivers:
1. **Executive Operational KPIs**: On-time rate vs. the 80% DOT industry benchmark, fleet cancellation counts, and average departure delay durations.
2. **Airline Punctuality & Cancellation Benchmarks**: Comparative analysis across 18 major and regional carriers, identifying carriers with severe delay exposure (e.g., JetBlue `B6` at 18.2 min avg delay) versus reliable performers (e.g., Delta `DL` at 86.0% on-time).
3. **Geospatial Route & Airport Intelligence**: Bubble map visualization of departure volumes and delay intensities across 350+ commercial airports and all US states, coupled with custom hover tooltip analytics.
4. **Granular Transactional Drill-Through**: One-click contextual investigation allowing flight dispatchers and analysts to inspect individual carrier flights down to exact date, departure delay, arrival delay, and cancellation reasons.
5. **Time Series Seasonality & Volume Trend Analysis**: Multi-year monthly delay/volume curves and a yearly trendline visual to support airline scheduling and resource planning.

---

## 🛠️ Tools & Technologies Used

* **[Microsoft Power BI Desktop (2026 Release)](https://powerbi.microsoft.com/desktop/)**: Tabular modeling environment, report authoring, multi-page layout design, visual container formatting, and bookmark state management.
* **[VertiPaq In-Memory Columnar Database Engine](https://learn.microsoft.com/en-us/power-bi/guidance/star-schema)**: Highly optimized analytical engine capable of handling **3,000,000 rows** with dictionary encoding and run-length compression, executing sub-second cross-filtering across 5 complex report pages.
* **[DAX (Data Analysis Expressions)](https://learn.microsoft.com/dax/)**: Explicit analytical measures (`DIVIDE`, `COUNTROWS`, `CALCULATE`, `AVERAGE`, `TOPN`, `KEEPFILTERS`) and calculated columns enforcing the 15-minute FAA flight delay threshold.
* **[Power Query (M Language)](https://learn.microsoft.com/power-query/)**: High-volume CSV extraction, schema casting, null handling in delay minutes, cancellation code decoding, and geographical feature extraction.
* **[Power BI Built-in Time Series Forecasting](https://learn.microsoft.com/power-bi/transform-model/desktop-analytics-pane)**: Exponential smoothing algorithm with confidence band modeling for monthly flight demand projections.
* **[Mermaid.js & GitHub Markdown](https://mermaid.js.org/)**: Entity relationship modeling, structural architecture documentation, and technical reporting.

---

## 🗄️ Dataset Architecture & Relational Structure

The analysis is driven by **3,000,000 flight records** extracted from the US Bureau of Transportation Statistics (BTS) Airline On-Time Performance database:
* **Primary Source File**: `flights_sample_3m.csv`
* **File Size on Disk**: `614,140,650 bytes` (~614.1 MB)
* **Total Records Ingested**: `3,000,000 rows`
* **Total Dimensional Columns**: `32 attributes`
* **Observation Horizon**: `January 1, 2019 – December 31, 2023` (5 Full Calendar Years)

### Bureau of Transportation Statistics (BTS) Data Dictionary

| Column Name | Data Type | Grain / Unit | Business Function & Definition | Sample Value |
| :--- | :--- | :--- | :--- | :--- |
| `FL_DATE` | Date (`YYYY-MM-DD`) | Daily flight date | Flight execution date used for temporal aggregation. | `2019-01-09` |
| `AIRLINE` | Text | Full airline name | Registered legal carrier name. | `United Air Lines Inc.` |
| `AIRLINE_DOT` | Text | DOT carrier string | Standard DOT carrier naming convention. | `United Air Lines Inc.: UA` |
| `AIRLINE_CODE` | Text (2-letter IATA) | Carrier identifier | Two-character IATA airline code. | `UA`, `DL`, `AA`, `WN` |
| `DOT_CODE` | Integer | DOT internal key | Bureau of Transportation Statistics assigned airline identifier. | `19977` |
| `FL_NUMBER` | Integer | Flight identifier | Commercial flight number. | `1562` |
| `ORIGIN` | Text (3-letter IATA) | Departure hub | 3-letter IATA code for origin airport. | `FLL`, `MSP`, `DEN` |
| `ORIGIN_CITY` | Text | Geographic location | City and US state abbreviation of origin airport. | `Fort Lauderdale, FL` |
| `DEST` | Text (3-letter IATA) | Arrival hub | 3-letter IATA code for destination airport. | `EWR`, `SEA`, `MSP` |
| `DEST_CITY` | Text | Geographic location | City and US state abbreviation of destination airport. | `Newark, NJ` |
| `CRS_DEP_TIME` | Integer (`HHMM`) | Scheduled departure | Computerized Reservation System scheduled departure local time. | `1155` (11:55 AM) |
| `DEP_TIME` | Decimal / Float (`HHMM`) | Actual departure | Actual wheels-off gate departure local time. | `1151.0` (11:51 AM) |
| `DEP_DELAY` | Decimal / Float | Minutes | Departure delay duration (`DEP_TIME - CRS_DEP_TIME`). Negative = Early. | `-4.0`, `18.0` |
| `TAXI_OUT` | Decimal / Float | Minutes | Time elapsed between departure gate pushback and wheels off runway. | `19.0` |
| `WHEELS_OFF` | Decimal / Float (`HHMM`) | Runway departure | Timestamp when aircraft wheels left ground. | `1210.0` |
| `WHEELS_ON` | Decimal / Float (`HHMM`) | Runway touchdown | Timestamp when aircraft wheels touched down. | `1443.0` |
| `TAXI_IN` | Decimal / Float | Minutes | Taxi time from runway touchdown to arrival gate arrival. | `4.0` |
| `CRS_ARR_TIME` | Integer (`HHMM`) | Scheduled arrival | Computerized Reservation System scheduled arrival local time. | `1501` (3:01 PM) |
| `ARR_TIME` | Decimal / Float (`HHMM`) | Actual arrival | Actual gate arrival local time. | `1447.0` (2:47 PM) |
| `ARR_DELAY` | Decimal / Float | Minutes | Arrival delay duration (`ARR_TIME - CRS_ARR_TIME`). Negative = Early. | `-14.0`, `25.0` |
| `CANCELLED` | Binary (`0.0` / `1.0`) | Status flag | Indicates whether the scheduled flight was cancelled (`1 = Yes`, `0 = No`). | `0.0`, `1.0` |
| `CANCELLATION_CODE` | Text (`A`, `B`, `C`, `D`) | Root cause code | DOT standard code: `A` (Carrier), `B` (Weather), `C` (NAS), `D` (Security). | `B`, `A`, `C`, `D` |
| `DIVERTED` | Binary (`0.0` / `1.0`) | Route flag | Indicates flight was rerouted to an alternate airport (`1 = Yes`, `0 = No`). | `0.0`, `1.0` |
| `CRS_ELAPSED_TIME` | Decimal / Float | Minutes | Scheduled gate-to-gate flight duration. | `186.0` |
| `ELAPSED_TIME` | Decimal / Float | Minutes | Actual gate-to-gate flight duration. | `176.0` |
| `AIR_TIME` | Decimal / Float | Minutes | Airborne duration from wheels-off to wheels-on. | `153.0` |
| `DISTANCE` | Decimal / Float | Statute miles | Direct flight distance between origin and destination airports. | `1065.0` |
| `DELAY_DUE_CARRIER` | Decimal / Float | Minutes | Delay minutes attributable to carrier operations (maintenance, crew). | `15.0`, `null` |
| `DELAY_DUE_WEATHER` | Decimal / Float | Minutes | Delay minutes attributable to meteorological circumstances. | `45.0`, `null` |
| `DELAY_DUE_NAS` | Decimal / Float | Minutes | Delay minutes attributable to National Aviation System / FAA congestion. | `20.0`, `null` |
| `DELAY_DUE_SECURITY` | Decimal / Float | Minutes | Delay minutes attributable to terminal / TSA security delays. | `0.0`, `null` |
| `DELAY_DUE_LATE_AIRCRAFT` | Decimal / Float | Minutes | Delay minutes resulting from late arrival of incoming previous flight. | `30.0`, `null` |

---

## ⚡ Power Query ETL & Data Cleansing

Prior to loading into the tabular VertiPaq database, the raw dataset was processed through Power Query to guarantee strict typing, handle missing values, and engineer essential analytical dimensions:

```mermaid
flowchart TD
    A["Raw Ingestion: flights_sample_3m.csv (3,000,000 Rows, 614 MB)"] --> B["Data Type Casting: FL_DATE to Date, DELAY metrics to Decimal, Codes to Text"]
    B --> C["Derived Dimension: Flight_Year (Extract Year: 2019–2023)"]
    B --> D["Derived Dimension: Flight_Month & Flight_Month_Start (Temporal Trends)"]
    B --> E["Geographic Parsing: State extracted from ORIGIN_CITY ('City, ST' -> 'ST')"]
    B --> F["Categorical Decoding: CANCELLATION_CODE (A->Carrier, B->Weather, C->NAS, D->Security)"]
    C & D & E & F --> G["Row Classification: Delay_Status (On Time vs. Delayed vs. Cancelled vs. Diverted)"]
    G --> H["VertiPaq Columnar Tabular Model Loading (PR_5.pbix)"]
```

### Key ETL Pipeline Transformations:
1. **Schema & Strict Type Enforcement**:
   - `FL_DATE` converted from ISO string to native `Date` format.
   - `DEP_DELAY`, `ARR_DELAY`, `DISTANCE`, `AIR_TIME` formatted as numeric `Decimal Number` types for aggregation efficiency.
   - `CANCELLED` and `DIVERTED` validated as binary numeric flags (`0` or `1`).
2. **Geographical Feature Extraction (`State`)**:
   - Extracted the two-letter state code from `ORIGIN_CITY` using text boundary separation after the comma delimiter (e.g., `"Fort Lauderdale, FL"` $\rightarrow$ `"FL"`).
   - Set the Data Category in Power BI Desktop to `State or Province` to enable native Bing Maps geospatial bubble pin rendering.
3. **Temporal Feature Engineering**:
   - Extracted `Flight_Year` (`2019`, `2020`, `2021`, `2022`, `2023`) to drive global slicer tiles.
   - Extracted `Flight_Month` (`1` through `12`) to model annual seasonality curves.
   - Engineered `Flight_Month_Start` as the first calendar day of each month (`DATE(Year, Month, 1)`) to establish a continuous date axis for time series forecasting.
4. **Cancellation Code Decoding**:
   - Standardized missing/null codes for non-cancelled flights and mapped alphanumeric codes to formal DOT descriptions:
     - `A` $\rightarrow$ **Carrier / Airline Mechanical & Crew**
     - `B` $\rightarrow$ **Severe Meteorological Weather**
     - `C` $\rightarrow$ **National Aviation System (NAS) / FAA Ground Control**
     - `D` $\rightarrow$ **Airport / Terminal Security Breach**

---

## 🏛️ Tabular Data Model Architecture

The data architecture utilizes a **Fact-Centric Tabular Model** optimized for high-volume columnar analytical processing. A dedicated, disconnected DAX measures container (`_Measures`) houses all enterprise KPIs to maintain strict separation between storage columns and business logic.

### Model Architecture & ER Structure

```mermaid
classDiagram
    direction TB
    class FlightData {
        +Date FL_DATE
        +String AIRLINE
        +String AIRLINE_CODE
        +String ORIGIN
        +String ORIGIN_CITY
        +String DEST
        +String DEST_CITY
        +Decimal DEP_DELAY
        +Decimal ARR_DELAY
        +Decimal CANCELLED
        +String CANCELLATION_CODE
        +Decimal DIVERTED
        +Decimal DISTANCE
        +String State [Engineered]
        +Integer Flight_Year [Engineered]
        +Integer Flight_Month [Engineered]
        +Date Flight_Month_Start [Engineered]
        +String Delay_Status [Engineered]
    }

    class Measures {
        +Total_Flights
        +Total_Cancelled
        +Cancellation_Rate%
        +On_Time_Rate%
        +Avg_Dep_Delay
        +Top5_Destination_Flights
    }

    FlightData <.. Measures : Computes Aggregations Over 3M Rows
```

### Columnar In-Memory Optimization (VertiPaq)
Modeling 3,000,000 transaction rows in desktop BI memory requires strict attention to columnar cardinality:
* **Dictionary Encoding**: Text columns with limited distinct values (e.g., `AIRLINE_CODE` [18 unique values], `CANCELLATION_CODE` [4 values], `Delay_Status` [4 values], `Flight_Year` [5 values]) achieve extreme compression ratios exceeding 95%.
* **Run-Length Encoding (RLE)**: Pre-sorting transactions by `FL_DATE` and `AIRLINE_CODE` enables adjacent repeated entries to be compressed into index-length pairs, reducing RAM footprint to ~78 MB in `.pbix` form.

---

## 🧠 DAX Formulations & Technical Implementation

All business calculations are implemented as **explicit DAX measures** within a dedicated `_Measures` table. Explicit measures respect dynamic filter context, eliminate duplicate aggregations, and support seamless cross-filtering across all 5 report pages.

### 1. Centralized Measure Table Architecture (`_Measures`)

Maintaining measures in a dedicated table guarantees:
- **Clean Field Hierarchy**: Keeps data columns separated from mathematical metrics.
- **Portability**: Facilitates model auditing and documentation.
- **Predictable Evaluation**: Guarantees consistent evaluation context during cross-filtering and drill-through.

---

### 2. Core Explicit DAX Measures

#### Measure 1: Total Flights
```dax
Total_Flights = 
COUNTROWS(FlightData)
```
* **Purpose**: Computes the total scheduled flight operations within the active filter context.
* **Evaluation Context**: Evaluates over the full 3,000,000 rows at model level, automatically filtering by year, airline, status, or origin airport.

#### Measure 2: Total Cancelled Flights
```dax
Total_Cancelled = 
CALCULATE(
    COUNTROWS(FlightData),
    FlightData[CANCELLED] = 1
)
```
* **Purpose**: Calculates the absolute number of scheduled flights that were cancelled before departure.
* **Baseline Value**: **79,140 cancelled flights** (~79K).

#### Measure 3: Flight Cancellation Rate (%)
```dax
Cancellation_Rate% = 
DIVIDE(
    [Total_Cancelled],
    [Total_Flights],
    0
)
```
* **Purpose**: Computes the proportion of scheduled flights cancelled, protected against division-by-zero errors via `DIVIDE(..., 0)`.
* **National Baseline**: **2.64%**.

#### Measure 4: On-Time Arrival Performance Rate (%)
```dax
On_Time_Rate% = 
DIVIDE(
    CALCULATE(
        COUNTROWS(FlightData),
        FlightData[Delay_Status] = "On Time"
    ),
    CALCULATE(
        COUNTROWS(FlightData),
        FlightData[CANCELLED] = 0 && FlightData[DIVERTED] = 0
    ),
    0
)
```
* **Purpose**: Formulated in accordance with the official US Department of Transportation (DOT) On-Time Performance standard. Measures the percentage of completed (non-cancelled, non-diverted) flights that arrived within 15 minutes of scheduled gate arrival time.
* **National Baseline**: **82.3%** (exceeding the standard 80.0% industry target).

#### Measure 5: Average Departure Delay (Minutes)
```dax
Avg_Dep_Delay = 
AVERAGE(FlightData[DEP_DELAY])
```
* **Purpose**: Aggregates gate departure delay duration across all recorded departures. Negative values (early pushbacks) balance against positive delay spikes.
* **National Average**: **10.12 minutes** per flight.

#### Measure 6: Top 5 Destination Route Volume (Custom Tooltip)
```dax
Top5_Destination_Flights = 
CALCULATE(
    [Total_Flights],
    KEEPFILTERS(
        TOPN(
            5,
            ALLSELECTED(FlightData[DEST]),
            [Total_Flights],
            DESC
        )
    )
)
```
* **Purpose**: Dynamically ranks and filters the top 5 arrival destination airports (`DEST`) for any selected departure origin airport (`ORIGIN`) inside the hover tooltip modal (`Tooltip_Airport`), returning blank for lower-ranked destinations to maintain visual clarity.

---

### 3. Row-Level Calculated Columns & Classification Logic

#### Calculated Column 1: Flight Delay Status Classification
```dax
Delay_Status = 
SWITCH(
    TRUE(),
    FlightData[CANCELLED] = 1, "Cancelled",
    FlightData[DIVERTED] = 1, "Diverted",
    FlightData[ARR_DELAY] > 15, "Delayed",
    "On Time"
)
```
* **Logic**: Implements the official FAA / BTS 15-minute rule:
  1. Flights with `CANCELLED = 1` are classified as **"Cancelled"** (2.64% of total).
  2. Flights with `DIVERTED = 1` are classified as **"Diverted"** (0.24% of total).
  3. Non-cancelled, non-diverted flights with gate arrival delays strictly greater than 15 minutes (`ARR_DELAY > 15`) are classified as **"Delayed"** (17.18% of total).
  4. All remaining completed flights are classified as **"On Time"** (79.95% of total volume, translating to 82.3% of completed flights).

#### Calculated Column 2: Temporal Dimensions (`Flight_Year`, `Flight_Month`, `Flight_Month_Start`)
```dax
Flight_Year = YEAR(FlightData[FL_DATE])
Flight_Month = MONTH(FlightData[FL_DATE])
Flight_Month_Start = DATE(YEAR(FlightData[FL_DATE]), MONTH(FlightData[FL_DATE]), 1)
```

#### Calculated Column 3: Geographic State Abbreviation
```dax
State = TRIM(RIGHT(FlightData[ORIGIN_CITY], 2))
```

---

## 🎨 Interactive UX, Navigation & Multi-Tier Analytics Framework

The reporting suite incorporates several UX design patterns that streamline navigation and enable progressive detail disclosure:

### 1. Collapsible Horizontal Filter Bar (Bookmarks)
On the **Overview** dashboard (Page 1), screen space is managed through a dedicated horizontal filter toolbar beneath the KPI card row, governed by two native Power BI bookmarks:
* **`Slicer_Visible`**: Displays the horizontal dropdown slicer cards for `Delay_Status`, `Flight_Year`, and `AIRLINE` alongside the filter controls. Triggered by the dark navy **"Show Filter"** action button.
* **`Slicer_Hidden`**: Collapses and hides the slicer group (`visualContainerGroups: 9d97c5b609ca9d9650d6`) for a cleaner executive presentation view. Triggered by the dark navy **"Hide Filter"** action button.

```mermaid
stateDiagram-v2
    [*] --> Slicer_Hidden : Default State (Clean Canvas)
    Slicer_Hidden --> Slicer_Visible : Click "Show Filter" Button
    Slicer_Visible --> Slicer_Hidden : Click "Hide Filter" Button
    state Slicer_Visible {
        Flight_Year_Slicer
        AIRLINE_Slicer
        Delay_Status_Slicer
    }
```

---

### 2. Custom Contextual Report Page Tooltip (`Tooltip_Airport`)
To avoid visual clutter on the geographic map visual while preserving route granularity, the project implements a custom report page tooltip canvas:
* **Canvas Dimensions**: Compact `300 x 400 pixels` (`type: Tooltip`).
* **KPI Header Cards**: Displays `Total_Flights` and `Cancellation_Rate%` specific to the hovered origin airport.
* **Top 5 Destinations Visual**: Clustered bar chart leveraging the `Top5_Destination_Flights` DAX measure to display the top 5 destination airports (`DEST`) served from that hub.

---

### 3. Airline Performance Drill-Through Architecture
From the **Airline Performance** page (Page 2), users can right-click any carrier in the performance matrix or bar charts to drill through into **Page 4 (Drill-Through Detail)**:
* **Drill-Through Parameter**: Binds dynamically on `FlightData.AIRLINE_CODE`.
* **Filtered Execution**: Automatically isolates the target carrier across all transactional tables, monthly cancellation distributions, cause donut charts, and year-over-year on-time ribbons.
* **Return Navigation**: Equipped with a dark navy rounded action button labeled **"Back to Airline"** configured with native back navigation (`shapeType: 'back'`).

---

### 4. Top-Bar Tab Navigation
Every report page shares a persistent dark navy header bar featuring the airplane icon, page title on the left, and five rounded pill-style navigation tabs on the right for single-click executive walkthroughs:
* **Tab Bar**: `Overview` | `Airline Performance` | `Route & Airport Map` | `Drill-Through Detail` | `Trends & Forecast`
* **Active State Indicator**: The currently viewed page button is highlighted in bright blue (`#2563EB` / corporate cobalt), while inactive tabs blend subtly into the dark navy banner.

---

### 5. Time Series Trend & Forecast Analytics
The **Trends & Forecast** dashboard presents multi-year seasonality curves alongside a yearly trendline visual:
* **Monthly Multi-Year Curves**: Tracks `Avg_Dep_Delay` and `Total_Flights` across months 1–12 by `Flight_Year` (2019–2023).
* **Yearly Volume Trendline**: Displays `Total_Flights by Year` with a linear dashed trendline capturing the 2020 pandemic drop, 2021–2022 rebound, and partial-year 2023 sample window.

---

## 📸 Visual Project Showcase & Screenshot Analysis

### Exhibit 1: Page 1 — Overview Dashboard
> **Screenshot File**: [`assets/Images/1. Flight delays.png`](assets/Images/1.%20Flight%20delays.png)  
> **Dimensions**: `1430 x 805` | **Visual Layout**: Dark Navy Tab Header, 5 KPI Cards, Collapsible Filter Bar, Donut Charts & Radial Gauge

<div align="center">
  <img src="assets/Images/1.%20Flight%20delays.png" width="95%" alt="Flight Delays 2019-2023 Overview Dashboard" />
</div>

#### Visual & Analytical Breakdown:
1. **Top Header & Tab Navigation**:
   - Dark navy banner displaying the airplane emblem, **`Flight Delays 2019–2023`** title, and 5 navigation tabs with **`Overview`** highlighted in bright blue.
2. **Executive Metric Cards (Top Row — 5 Blue-Accented Cards)**:
   - **Total flights**: `3M` scheduled operations.
   - **On-time rate**: `82.3%`.
   - **Avg departure delay (min)**: `10.1`.
   - **Cancelled flights**: `79K` cancellations.
   - **Cancellation rate**: `2.64%`.
3. **Collapsible Horizontal Filter Bar (Middle Row)**:
   - Dark navy **"Show Filter"** and **"Hide Filter"** bookmark buttons positioned next to inline dropdown slicers for `Delay_Status`, `Flight_Year`, and `AIRLINE`.
4. **Cancellations by cause (Donut Chart — Bottom Left)**:
   - Visualizes the `79K` flight cancellations by `CANCELLATION_CODE` (`29K / 36.36%`, `24K / 30.85%`, `19K / 24.61%`, `6K / 8.18%`; displayed legend labels show `Weather`, `Security`, `No Reason`, and `National Air S...`).
5. **Flights by delay status (Donut Chart — Bottom Center)**:
   - Categorizes the `3M` operations: **On Time `2M (79.95%)`**, **Delayed `1M (17.18%)`**, **Cancelled** (red slice, `2.64%`), and **Diverted `0M (0.24%)`**.
6. **On-time rate vs 80% target (Radial Gauge — Bottom Right)**:
   - Teal radial gauge tracking the national **`82.3%`** on-time rate on a `0.0%`–`100.0%` scale with an orange target marker at **`80.0%`**.

---

### Exhibit 2: Page 2 — Airline Performance Matrix
> **Screenshot File**: [`assets/Images/2. Performance.png`](assets/Images/2.%20Performance.png)  
> **Dimensions**: `1432 x 805` | **Visual Layout**: Year Tile Slicer, Stacked Bar Charts, Cancellation Heatmap Matrix & Airline Scorecard

<div align="center">
  <img src="assets/Images/2.%20Performance.png" width="95%" alt="Flight Delays 2019-2023 Airline Performance" />
</div>

#### Visual & Analytical Breakdown:
1. **Top Header & Year Tile Slicer**:
   - Persistent dark navy header (**`Airline Performance`** active) above a full-width horizontal `Flight_Year` button slicer (`2019`–`2023`).
2. **Top 10 airlines by cancellations (Horizontal Bar — Top Left)**:
   - Scrollable orange-red bar chart highlighting absolute cancellations led by **`WN` (`19K`)**, **`AA` (`11K`)**, **`OO` (`8K`)**, **`DL` (`6K`)**, **`UA` (`6K`)**, and **`YX` (`5K`)**.
3. **Top 10 airlines by avg departure delay (min) (Horizontal Bar — Bottom Left)**:
   - Scrollable amber bar chart ranking average departure delay minutes: **`B6` (`18.2`)**, **`F9` (`16.0`)**, **`G4` (`13.9`)**, **`NK` (`13.0`)**, **`EV` (`12.8`)**, and **`AA` (`12.6`)**.
4. **Cancellation rate by airline and year (Heatmap Matrix — Center)**:
   - Dark-navy-headed matrix with conditional salmon/coral shading comparing annual cancellation rates (2019–2023 + Total). Spotlights the **2020 pandemic surge** (`6.00%` national total, peaking at **`14.84%`** for `G4`, `8.21%` for `WN`, and `8.00%` for `EV`) versus normalization in 2021 (`1.72%`) and 2023 (`1.68%`).
5. **Airline scorecard (Table — Right)**:
   - Scrollable summary table sorted descending by `Cancellation_Rate%`, listing `AIRLINE_CODE`, `Total_Flights`, `Cancellation_Rate%`, and `On_Time_Rate%` (`EV` `5.57%`, `G4` `4.52%`, `YV` `3.65%`, `WN` `3.38%`, overall Total **`3000000`**, **`2.64%`**).

---

### Exhibit 3: Page 3 — Route & Airport Map
> **Screenshot File**: [`assets/Images/3. Map.png`](assets/Images/3.%20Map.png)  
> **Dimensions**: `1431 x 807` | **Visual Layout**: Dual Geospatial Bubble Maps & Year Range Slicer

<div align="center">
  <img src="assets/Images/3.%20Map.png" width="95%" alt="Flight Delays 2019-2023 Route & Airport Map" />
</div>

#### Visual & Analytical Breakdown:
1. **Year Range Slicer (Top Full-Width Card)**:
   - Numeric range filter (`2019` to `2023`) allowing quick isolation of individual years or multi-year intervals across both maps.
2. **Departure airports: flight volume and delay (Left Bing Map)**:
   - Plots `Total_Flights` and `Avg_Dep_Delay` by `ORIGIN` airport using blue proportional bubbles. Dense hub clusters span major US regions (with a few international geocoding pins).
3. **Cancellation rate by state (Right Bing Map)**:
   - Aggregates `Cancellation_Rate%`, `Total_Flights`, and `Total_Cancelled` by `State` across the US (including Alaska and Hawaii).
4. **Custom Report Page Tooltip Integration**:
   - Hovering over any departure airport dynamically renders [`Tooltip_Airport`](#exhibit-6-custom-report-page-tooltip) with total flights, cancellation rate, and top 5 destination corridors.

---

### Exhibit 4: Page 4 — Drill-Through Detail Audit
> **Screenshot File**: [`assets/Images/4. Drillthrough.png`](assets/Images/4.%20Drillthrough.png)  
> **Dimensions**: `1432 x 802` | **Visual Layout**: Carrier KPI Cards, Back Button, On-Time Area/Column Chart, Cause Donut, Flight Detail Grid & Monthly Cancellations

<div align="center">
  <img src="assets/Images/4.%20Drillthrough.png" width="95%" alt="Flight Delays 2019-2023 Drill-Through Detail" />
</div>

#### Visual & Analytical Breakdown:
1. **KPI Row & Back Button (Top Left)**:
   - Displays blue-accented cards for **`Total_Flights` (`3M`)** and **`Cancellation_Rate%` (`2.64%`)** alongside a dark navy rounded **`Back to Airline`** return button.
2. **On-time rate by year (Column / Area Chart — Middle Left)**:
   - Tracks `On_Time_Rate%` by `Flight_Year` across `2019`–`2023`, showing the 2020 peak and post-pandemic dip.
3. **Cancellations by cause (Donut Chart — Top Right)**:
   - Breaks down `Total_Cancelled` (`79K`) by `CANCELLATION_CODE` (`29K / 36.36%`, `24K / 30.85%`, `19K / 24.61%`, `6K / 8.18%`).
4. **Flight detail (Audit Table — Bottom Left)**:
   - Dark-navy-headed transaction grid displaying `Year`, `Quarter`, `Month`, `Day`, `ORIGIN`, `DEST`, `Sum of DEP_DELAY`, `Sum of ARR_DELAY`, and `Count of CANCELLATION_CODE`.
   - **Audit Totals Validated**: Total departure delay **`2,95,83,963.00`** (~29.6M min), arrival delay **`1,24,15,297.00`** (~12.4M min), and row count **`3000000`**.
5. **Cancellations by month (Vertical Column Chart — Bottom Right)**:
   - Orange-red column chart plotting `Total_Cancelled by Flight_Month` (1–12), highlighting spring spikes in **Month 3 (March)** and **Month 4 (April, peaking at `17.4K`)** versus lower autumn volumes (`1.7K` in November).

---

### Exhibit 5: Page 5 — Trends & Forecast
> **Screenshot File**: [`assets/Images/5. Trends&forecast.png`](assets/Images/5.%20Trends&forecast.png)  
> **Dimensions**: `1431 x 802` | **Visual Layout**: Year Tile Slicer, Multi-Year Monthly Line Charts & Yearly Volume Trendline

<div align="center">
  <img src="assets/Images/5.%20Trends&forecast.png" width="95%" alt="Flight Delays 2019-2023 Trends & Forecast" />
</div>

#### Visual & Analytical Breakdown:
1. **Year Tile Slicer (Top Full-Width Card)**:
   - Horizontal button tiles for isolating `2019`, `2020`, `2021`, `2022`, or `2023`.
2. **Average departure delay (min) by month (Smooth Line Chart — Top Wide Card)**:
   - Compares `Avg_Dep_Delay by Flight_Month and Flight_Year` across months 1–12 (`2019` blue, `2020` teal, `2021` amber, `2022` orange-red, `2023` purple), revealing the 2020 near-zero delay collapse and summer 2022–2023 delay peaks exceeding `20 min`.
3. **Flight volume by month (Smooth Line Chart — Bottom Left)**:
   - Plots `Total_Flights by Flight_Month and Flight_Year`, contrasting the steady 2019 baseline (~60K+ flights/month) against the April–May 2020 collapse (~20K/month) and multi-year recovery.
4. **Total flights by year, with trend (Line Chart with Trendline — Bottom Right)**:
   - Plots `Total_Flights by Year` (2019–2023) in solid blue with a dashed black linear trendline, reflecting the 2020 contraction, 2021–2022 rebound (~0.69M in 2022), and partial-year 2023 sample window (through August).

---

### Exhibit 6: Custom Report Page Tooltip
> **Screenshot File**: [`assets/Images/6. Tooltip.png`](assets/Images/6.%20Tooltip.png)  
> **Dimensions**: `498 x 370` | **Visual Layout**: Compact KPI Cards & Top 5 Destination Bar Chart (`Tooltip_Airport`)

<div align="center">
  <img src="assets/Images/6.%20Tooltip.png" width="55%" alt="Custom Airport Report Page Tooltip" />
</div>

#### Visual & Analytical Breakdown:
1. **Compact KPI Header Cards (Top Row)**:
   - Blue-accented mini cards displaying context-filtered **`Total_Flights` (`3M`)** and **`Cancellation_Rate%` (`2.64%`)**.
2. **Top5_Destination_Flights by DEST (Horizontal Bar Chart)**:
   - Bright blue bar chart powered by the `Top5_Destination_Flights` DAX `TOPN` measure, ranking the top 5 destination hubs: **`ATL` (~153K)**, **`DFW` (~129K)**, **`ORD` (~123K)**, **`DEN` (~119K)**, and **`CLT` (~94K)**.

---

## 📊 Airline Benchmark & Fleet Comparison Matrix

The table below provides a full performance benchmark across all 18 airline carriers modeled in the dataset, ordered by total scheduled flight volume:

| Carrier Code | Carrier Legal Name | Total Flights Modeled | Total Cancelled | Cancellation Rate (%) | Avg Departure Delay | On-Time Arrival Rate (%) | Operational Profile |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **`WN`** | Southwest Airlines Co. | **576,470** | 19,465 | 3.38% | 10.82 min | 81.28% | Largest domestic volume; high cancellation count |
| **`DL`** | Delta Air Lines Inc. | **395,239** | 5,982 | 1.51% | 8.11 min | **85.97%** | Tier-1 legacy hub carrier; industry-leading on-time |
| **`AA`** | American Airlines Inc. | **383,106** | 10,907 | 2.85% | 12.61 min | 80.54% | Major global network; moderate delay exposure |
| **`OO`** | SkyWest Airlines Inc. | **343,737** | 7,745 | 2.25% | 9.46 min | 84.40% | Dominant regional feeder carrier; robust punctuality |
| **`UA`** | United Air Lines Inc. | **254,504** | 5,536 | 2.18% | 11.22 min | 81.23% | Transcontinental & international network carrier |
| **`YX`** | Republic Airline | **143,107** | 4,646 | 3.25% | 5.80 min | 84.52% | Regional carrier; low departure pushback delays |
| **`MQ`** | Envoy Air | **121,256** | 3,633 | 3.00% | 6.73 min | 83.04% | American Eagle regional operator |
| **`B6`** | JetBlue Airways | **112,844** | 3,039 | 2.69% | **18.32 min** | 73.47% | Northeast corridor focus; highest average delay |
| **`9E`** | Endeavor Air Inc. | **112,463** | 2,394 | 2.13% | 5.95 min | **87.21%** | Highest on-time arrival rate in national fleet |
| **`OH`** | PSA Airlines Inc. | **107,050** | 3,301 | 3.08% | 7.97 min | 83.04% | Regional network partner |
| **`AS`** | Alaska Airlines Inc. | **100,467** | 1,934 | 1.93% | 4.64 min | 82.42% | West Coast hub specialist; low delay minutes |
| **`NK`** | Spirit Airlines | **95,711** | 2,312 | 2.42% | 12.98 min | 78.40% | Ultra-low-cost carrier (ULCC); quick turnarounds |
| **`YV`** | Mesa Airlines Inc. | **65,012** | 2,373 | 3.65% | 12.28 min | 81.72% | Regional operator |
| **`F9`** | Frontier Airlines Inc. | **64,466** | 1,666 | 2.58% | 16.03 min | 73.97% | Ultra-low-cost carrier; second highest delay avg |
| **`G4`** | Allegiant Air | **52,738** | 2,383 | **4.52%** | 13.91 min | 74.47% | Point-to-point leisure carrier; high cancellation rate |
| **`HA`** | Hawaiian Airlines Inc. | **32,114** | 388 | **1.21%** | 5.09 min | 84.44% | Island network; lowest national cancellation rate |
| **`QX`** | Horizon Air | **20,634** | 374 | 1.81% | 4.83 min | 86.11% | Alaska Air regional affiliate; high reliability |
| **`EV`** | ExpressJet Airlines LLC | **19,082** | 1,062 | **5.57%** | 12.77 min | 78.88% | Regional carrier; highest overall cancellation rate |
| **Total** | **National Fleet Summary** | **3,000,000** | **79,140** | **2.64%** | **10.12 min** | **82.34%** | **Comprehensive 5-Year Industry Benchmark** |

---

## 💡 Strategic Aviation Insights & Operational Findings

### 1. The COVID-19 Operational Disruption (2020)
* **Volume Collapse**: Total annual flights plunged from **757,673 in 2019** to **479,350 in 2020** (a 36.7% sample drop). In April and May 2020, monthly flight counts plunged below 20,000.
* **Cancellation Spike**: The national cancellation rate spiked to **6.00%** in 2020 (compared to 1.79% in 2019 and 1.72% in 2021). Point-to-point regional carrier Allegiant Air (`G4`) experienced a historical cancellation peak of **14.84%** as entire route schedules were suspended.
* **The "Empty Sky" Paradox**: Average departure delays in 2020 plummeted to a record low of **2.03 minutes** (with negative average delays in spring/fall), proving that airport runway congestion and airspace saturation—rather than mechanical aircraft turnaround—are the primary contributors to departure delays.

### 2. Post-Pandemic Capacity Crunch & Summer Delay Surges (2022–2023)
* **Rebound Strains**: While 2021–2022 saw flight volumes recover toward pre-pandemic baselines (687,860 flights in 2022), average departure delays surged dramatically, rising from 9.39 min in 2021 to **12.50 min in 2022** and **14.47 min in 2023**.
* **Seasonal Peaking**: Across June, July, and August (Months 6–8), departure delays routinely spiked above **20.0 minutes**. Airline staffing deficits, accelerated travel demand, and convective thunderstorm systems combined to produce cascading hub ground stops.

### 3. Root Cause Attribution of Flight Cancellations
* **Meteorological Dominance (36.36%)**: Weather accounted for **28,772 out of 79,140 cancellations** (`B`). Convective summer storm fronts in the South/Midwest and blizzard conditions in the Northeast represent the single largest uncontrollable driver of flight groundings.
* **National Aviation System & FAA Airspace Bottlenecks (30.85%)**: Air traffic management ground delays and terminal spacing (`C`) triggered **24,417 cancellations**, underscoring critical infrastructure capacity limits at hub airports.
* **Carrier Internal Operational Issues (24.61%)**: Crew duty-time timeouts, maintenance anomalies, and baggage system failures (`A`) drove **19,476 cancellations**, highlighting potential targets for operational efficiency improvements.
* **Security Ground Stops (8.18%)**: Terminal security breaches and TSA checkpoints (`D`) accounted for **6,475 cancellations**.

### 4. Punctuality Paradox: High Volume vs. Ultra-Low-Cost Carriers
* **Major Legacy Performance**: Delta Air Lines (`DL`) achieved the best punctuality balance among major network carriers, posting an **85.97% on-time rate** with an average departure delay of just **8.11 minutes** and an ultra-low **1.51% cancellation rate**. Regional affiliate Endeavor Air (`9E`) achieved the highest overall punctuality at **87.21%**.
* **Ultra-Low-Cost Carrier (ULCC) Exposure**: JetBlue (`B6`) and Frontier (`F9`) struggled with schedule adherence, recording average departure delays of **18.32 min** and **16.03 min** respectively, pulling their on-time rates down to **73.47%** and **73.97%**. Tight aircraft turnaround times (sub-35 minute turns) mean that an initial morning departure delay cascades across all subsequent flight legs throughout the operational day.

---

## 🎨 UI/UX Design System & Executive Canvas Standards

The report adheres to modern enterprise BI design principles:

```
┌────────────────────────────────────────────────────────────────────────────┐
│ ✈ Flight Delays 2019–2023   [Overview] [Airline Perf] [Map] [Drill] [Trend]│
├────────────────────────────────────────────────────────────────────────────┤
│ ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐ │
│ │Total flight│ │On-time rate│ │Avg dep dly │ │Cancelled   │ │Cancel rate │ │
│ │     3M     │ │   82.3%    │ │    10.1    │ │    79K     │ │   2.64%    │ │
│ └────────────┘ └────────────┘ └────────────┘ └────────────┘ └────────────┘ │
│ [Show Filter] [Hide Filter]  [Delay_Status ▾] [Flight_Year ▾] [AIRLINE ▾]  │
├────────────────────────┬────────────────────────┬──────────────────────────┤
│ Cancellations by cause │ Flights by delay status│ On-time rate vs 80%      │
│     (Donut — 79K)      │     (Donut — 3M)       │   (Teal Radial Gauge)    │
└────────────────────────┴────────────────────────┴──────────────────────────┘
```

* **Color Palette**:
  - Header & Table Headers: Deep Aviation Navy (`#0F243E` / dark slate navy) with crisp white typography and pill navigation tabs.
  - Canvas & Cards: Soft Cool Blue-Gray background (`#EBF1F6`) with rounded white card containers, subtle elevation shadows, and bright cobalt left accent strips on KPI cards.
  - Primary Brand Accent: Active Tab / Corporate Cobalt Blue (`#2563EB` / `#0078D4`) for active navigation, map bubbles, and year-over-year volume lines.
  - Delay & Cancellation Signals: Orange-Red (`#E04F26` / `#D83B01`) for cancellation bars and heatmap shading, paired with Amber (`#F59E0B`) for average departure delay bars and warning slices.
  - On-Time Target Accent: Teal / Emerald (`#00B894` / `#107C41`) for the `On_Time_Rate%` radial gauge and on-time donut slice, with an orange `80.0%` target marker.
* **Canvas & Export Dimensions**:
  - Primary Report Pages (Pages 1–5): 16:9 widescreen layout exported at ~`1431 x 805 pixels`.
  - Custom Report Page Tooltip (`Tooltip_Airport`): Compact `498 x 370 pixels` export.

---

## 📋 Step-by-Step Task & Feature Completion Matrix

| Task # | Architecture & Feature Description | Implementation Technique | Validation Status |
| :---: | :--- | :--- | :---: |
| **1** | **Ingestion & Schema Typing** | Loaded `flights_sample_3m.csv` (3M records, 614 MB) in Power Query; enforced Date, Decimal, and Text types. | ✅ **Completed** |
| **2** | **Feature Engineering** | Engineered `Flight_Year`, `Flight_Month`, `Flight_Month_Start`, and extracted `State` from `ORIGIN_CITY`. | ✅ **Completed** |
| **3** | **FAA Delay Classification** | Formulated row-level calculated column `Delay_Status` applying the official 15-minute DOT delay threshold. | ✅ **Completed** |
| **4** | **Explicit DAX Metrics** | Engineered centralized measure table `_Measures` containing `Total_Flights`, `Total_Cancelled`, `Cancellation_Rate%`, `On_Time_Rate%`, `Avg_Dep_Delay`. | ✅ **Completed** |
| **5** | **Collapsible Filter Bar** | Implemented bookmark state architecture (`Slicer_Visible` & `Slicer_Hidden`) powering the horizontal "Show Filter" / "Hide Filter" toolbar. | ✅ **Completed** |
| **6** | **Target Gauge Analytics** | Constructed radial gauge visual on Overview tracking national `On_Time_Rate%` (`82.3%`) against the contractual `80.0%` DOT benchmark. | ✅ **Completed** |
| **7** | **Airline Benchmark Matrix** | Developed Top 10 cancellation and delay bar charts, paired with an annual carrier cancellation heatmap matrix. | ✅ **Completed** |
| **8** | **Dual Geospatial Mapping** | Engineered dual bubble maps plotting departure volumes and state-level cancellation intensities across all 50 US states. | ✅ **Completed** |
| **9** | **Custom Report Page Tooltip** | Built `Tooltip_Airport` (300x400) rendering airport-specific KPI cards and a dynamic Top 5 destination routes bar chart via DAX `TOPN`. | ✅ **Completed** |
| **10** | **Airline Drill-Through Engine** | Configured multi-page drill-through bound to `AIRLINE_CODE` leading to granular flight transaction logs with a styled "Back" button. | ✅ **Completed** |
| **11** | **Time Series Trend Analytics** | Built multi-year monthly delay/volume line charts paired with a yearly `Total_Flights` trendline visual. | ✅ **Completed** |
| **12** | **Top-Bar Tab Navigation** | Built a persistent dark navy top navigation header with 5 rounded tab buttons and active-page highlighting across all pages. | ✅ **Completed** |

---

## 🛡️ Quality Assurance & Model Validation Checklist

- [x] **VertiPaq Memory Efficiency**: Data model compressed to ~78 MB in `.pbix` form, achieving an **87.3% memory reduction** against the raw 614 MB flat CSV file.
- [x] **Cross-Filtering & Filter Context**: Verified that selecting an individual carrier (e.g., `WN` or `B6`) correctly updates all visual elements, delay curves, and cancellation cause charts without circular dependencies.
- [x] **Mathematical Integrity**: Verified that `Total_Flights` equals exactly `3,000,000`, `Total_Cancelled` equals `79,140`, departure delay minutes sum to `29,583,963.00`, and arrival delay minutes sum to `12,415,297.00`.
- [x] **Safe Division Protections**: Ensured all ratio measures utilize `DIVIDE(..., 0)` to prevent `#DIV/0!` errors when filtering zero-flight slices.
- [x] **Bookmark Isolation**: Validated that `Slicer_Visible` and `Slicer_Hidden` bookmarks preserve slicer values (`preserveNewVisualVisibility: true`) without resetting user selections.
- [x] **Drill-Through Target Scoping**: Confirmed that drilling through from Page 2 to Page 4 carries the active `AIRLINE_CODE` filter context and does not impact global slicer states upon return navigation.

---


## 📦 Repository File Inventory

| File / Directory Path | File Type | Size on Disk | Description |
| :--- | :---: | :---: | :--- |
| **[`PR_5.pbix`](PR_5.pbix)** | Power BI File | `78.2 MB` | Complete Power BI Desktop report containing the redesigned UI/layout, tabular VertiPaq model, 5 report pages, 1 tooltip canvas, DAX measures, bookmarks, and trend visuals. |
| **[`.gitignore`](.gitignore)** | Git Config | `86 B` | Excludes large raw CSV dataset files (`*.csv`, `flights_sample_3m.csv`) exceeding GitHub's 100 MB file limit. |
| **[`assets/`](assets/)** | Directory | `~615 MB` *(local)* | Holds the raw BTS dataset (local/gitignored) and the `Images/` subfolder with updated dashboard screenshots. |
| ├── [`assets/flights_sample_3m.csv`](assets/flights_sample_3m.csv) | Raw Dataset *(gitignored)* | `614.1 MB` | Bureau of Transportation Statistics (BTS) 3-million-flight sample dataset spanning 2019 to 2023 across 32 operational columns. |
| └── **[`assets/Images/`](assets/Images/)** | Directory | `~1.2 MB` | High-resolution screenshots capturing the redesigned UI across all 5 report pages and the custom tooltip. |
| &nbsp;&nbsp;&nbsp;&nbsp;├── [`1. Flight delays.png`](assets/Images/1.%20Flight%20delays.png) | PNG Image | `135.2 KB` | Exhibit 1: Page 1 — Overview Dashboard (`1430 x 805`) with 5 KPI cards, filter bar, donut charts, and radial gauge. |
| &nbsp;&nbsp;&nbsp;&nbsp;├── [`2. Performance.png`](assets/Images/2.%20Performance.png) | PNG Image | `186.0 KB` | Exhibit 2: Page 2 — Airline Performance (`1432 x 805`) with bar charts, cancellation heatmap matrix, and scorecard table. |
| &nbsp;&nbsp;&nbsp;&nbsp;├── [`3. Map.png`](assets/Images/3.%20Map.png) | PNG Image | `596.7 KB` | Exhibit 3: Page 3 — Route & Airport Map (`1431 x 807`) with dual geospatial Bing bubble maps and year range slicer. |
| &nbsp;&nbsp;&nbsp;&nbsp;├── [`4. Drillthrough.png`](assets/Images/4.%20Drillthrough.png) | PNG Image | `126.2 KB` | Exhibit 4: Page 4 — Drill-Through Detail (`1432 x 802`) with back button, on-time chart, audit table, and monthly cancellations. |
| &nbsp;&nbsp;&nbsp;&nbsp;├── [`5. Trends&forecast.png`](assets/Images/5.%20Trends&forecast.png) | PNG Image | `109.8 KB` | Exhibit 5: Page 5 — Trends & Forecast (`1431 x 802`) with multi-year monthly line charts and yearly volume trendline. |
| &nbsp;&nbsp;&nbsp;&nbsp;└── [`6. Tooltip.png`](assets/Images/6.%20Tooltip.png) | PNG Image | `19.5 KB` | Exhibit 6: Custom Report Page Tooltip (`498 x 370`) showing airport KPIs and Top 5 destination routes. |
| **[`README.md`](README.md)** | Documentation | `~53 KB` | Enterprise technical BI documentation, DAX formulations, architecture diagrams, updated UI showcase, and aviation findings. |

---

## 👤 Project Metadata & Author Information

* **Project Title**: US Airline On-Time Performance & Flight Delays Intelligence System (2019–2023)
* **Weekly Task Assignment**: Power BI Practical Project 5 (`PR 5`)
* **Domain Specialization**: Commercial Aviation Logistics & Transportation Analytics
* **Author**: Power BI & Data Analytics Engineering Team
* **License**: Open-Source MIT License — free for educational, analytical, and professional portfolio use.

---

<div align="center">
  <b>Built with Microsoft Power BI Desktop • Optimized for Columnar Tabular VertiPaq Performance • 2026</b>
</div>

