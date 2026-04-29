# 🚗 Uber Trip Analysis Dashboard

A multi-page **Power BI Dashboard** (.pbix) that provides end-to-end visibility into Uber trip performance — covering bookings, revenue, distances, vehicle types, locations, and time-based patterns.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Dashboard Pages](#dashboard-pages)
- [Key Metrics (KPIs)](#key-metrics-kpis)
- [Data Model](#data-model)
- [Filters & Slicers](#filters--slicers)
- [Visuals Summary](#visuals-summary)
- [How to Use](#how-to-use)
- [Requirements](#requirements)

---

## Overview

This dashboard is built in **Power BI Desktop (version 1.28, created from Cloud, 2026.03 release)** and is designed to help analysts and business stakeholders explore Uber trip data across three analytical dimensions:

- **Overall performance** (bookings, revenue, distances)
- **Time-based patterns** (hourly, daily, weekly trends)
- **Raw trip-level details** (granular data exploration)

---

## Dashboard Pages

### 1. 📊 Overview Analysis
The main landing page providing a high-level summary of trip performance.

**Visuals included:**
| Visual Type | Description |
|---|---|
| KPI Card Strip | 6 key metrics displayed side-by-side |
| Donut Chart | Booking distribution by **Payment Type** |
| Donut Chart | Booking distribution by **Trip Type (Day / Night)** |
| Pivot / Matrix Table | Breakdown by **Vehicle Type** — Bookings, Booking Value, Avg Booking Value |
| Line Chart | **Total Bookings over time** (by date) |
| Bar Chart | **Total Bookings by Location** |
| Bar Chart | **Most Preferred Vehicle by Pickup Location** |
| Stat Cards | Most Frequent **Pickup Point**, **Drop-off Point**, and **Farthest Trip** |

---

### 2. ⏰ Time Analysis
Dedicated page for understanding when trips happen most.

**Visuals included:**
| Visual Type | Description |
|---|---|
| KPI Card Strip | Same 6 key metrics (context-aware with filters) |
| Area Chart | Bookings by **Pickup Hour (binned)** |
| Line Chart | Bookings by **Day of the Week** |
| Bar Chart | Bookings by **Hour of Day** |
| Matrix / Heatmap Table | Bookings cross-tabulated by **Hour × Day** |

---

### 3. 📋 Details
A fully filterable, drill-through data table showing individual trip records.

**Columns shown:**
- Trip ID (Count)
- Pickup Date
- Pickup Hour
- Vehicle Type
- Passenger Count
- and more trip-level fields

---

## Key Metrics (KPIs)

These six metrics are displayed on every page as a top-level card strip:

| Metric | Description |
|---|---|
| **Total Bookings** | Count of all completed trips |
| **Total Booking Value** | Sum of all trip fares / revenue |
| **Avg Booking Value** | Average fare per trip |
| **Total Trip Distance** | Sum of all trip distances |
| **Avg Trip Distance** | Average distance per trip |
| **Avg Trip Time** | Average duration per trip |

---

## Data Model

The report is built on **three core tables**:

### `Trip Details` *(Fact Table)*
The primary table containing all trip-level records.

Key fields & measures:
- `Trip ID` — Unique trip identifier
- `Pickup Date`, `Pickup Hour` — Temporal dimensions
- `Vehicle` — Vehicle / service type (UberX, SUV, Sedan, etc.)
- `Payment_type` — Payment method used
- `Trip Type (Day/Night)` — Derived flag for day vs. night trips
- `PULocationID` — Pickup location ID (linked to Location Table)
- `passenger_count` — Number of passengers
- `Total Bookings` *(measure)* — Count of trips
- `Total Booking Value` *(measure)* — Total fare revenue
- `Avg Booking Value` *(measure)* — Average fare
- `Total Trip Distance` *(measure)* — Summed distances
- `Avg Trip Distance` *(measure)* — Average distance
- `Avg Trip Time` *(measure)* — Average trip duration
- `Most Frequent Pickup Point` *(measure)* — Top pickup location
- `Most Frequent Dropoff Point` *(measure)* — Top drop-off location
- `Farthest Trip` *(measure)* — Longest trip record

### `Calendar Table` *(Date Dimension)*
Supports time intelligence and date-based filtering.

Key fields:
- `Date` — Full date
- `Day` — Day of the week (Mon–Sun)
- Date Hierarchy (Year → Month → Day)

### `Location Table` *(Location Dimension)*
Maps location IDs to human-readable names.

Key fields:
- `Location` — Location name
- `City` — City-level grouping

### `Dynamic Measure` *(Field Parameter)*
A Power BI field parameter that lets users switch the metric displayed across visuals dynamically from a slicer (e.g., toggle between Total Bookings, Booking Value, Avg Distance, etc.).

---

## Filters & Slicers

All pages include three interactive slicers:

| Slicer | Purpose |
|---|---|
| **Dynamic Measure** | Switch the KPI metric shown across charts |
| **Date** | Filter all visuals to a specific date range |
| **City** | Filter all visuals to a specific city |

A **page navigator** is present on all pages for easy navigation between Overview, Time Analysis, and Details.

---

## Visuals Summary

| Page | Visual Count | Chart Types Used |
|---|---|---|
| Overview Analysis | ~12 | Cards, Donut, Bar, Line, Matrix, Slicer |
| Time Analysis | ~10 | Cards, Area, Line, Bar, Matrix, Slicer |
| Details | ~1 | Table (drill-through) |

**Icon assets used** (registered resources in the .pbix):
- 🚗 Car / Sedan / SUV icons
- 💰 Money icon
- 📏 Distance icon
- 🕐 Clock icon
- 📈 Donut chart icon
- Uber Logo
- Navigation icons (Home, Info, Refresh, Data)

---

## How to Use

1. **Open** the `Uber_Analysis_Dashboard.pbix` file in **Power BI Desktop**.
2. Use the **page tabs** at the bottom (or the on-canvas page navigator) to switch between pages.
3. Use the **Date slicer** to filter data to a specific time range.
4. Use the **City slicer** to zoom into a specific city.
5. Use the **Dynamic Measure slicer** to change the metric shown in charts.
6. Click on any bar, donut segment, or line point to **cross-filter** all other visuals on the page.
7. Navigate to the **Details** page for row-level trip data.

---

## Requirements

| Requirement | Detail |
|---|---|
| **Tool** | Microsoft Power BI Desktop |
| **Minimum Version** | 1.28 (March 2026 release or later recommended) |
| **File Format** | `.pbix` (Power BI Desktop file) |
| **Data Refresh** | Data is embedded in the model — no live connection required to view |
