# 🌍 Air Quality Observatory — Power BI Dashboard

An interactive Power BI report analysing **daily air quality and weather for 31 global megacities** (Aug 2022 – Nov 2026). It answers three questions:

1. **Where is the air worst, and how often is it unhealthy?**
2. **When does pollution peak?** (smog seasons, long-term trend)
3. **Does the weather explain it?** (rain, wind, temperature)

![Global Overview](screenshots/01_overview.png)

---

## 📊 Report pages

| Page | What it shows |
|---|---|
| **Global Overview** | KPI tiles with sparklines, world bubble map coloured by AQI, city league table, share of healthy days by region |
| **City Deep Dive** | Daily AQI with 30-day rolling average, AQI gauge, smog-season heatmap (year × month), health impact guide |
| **Pollutants & Health** | City scorecard with PM2.5-vs-WHO progress bars, monthly pollutant trends, region comparison |
| **Weather Impact** | Rain and wind effect on AQI, wind-vs-AQI scatter, seasonal rainfall vs AQI, temperature vs AQI |

| | |
|---|---|
| ![City Deep Dive](screenshots/02_city.png) | ![Pollutants](screenshots/03_pollutants.png) |
| ![Weather](screenshots/04_weather.png) | |

---

## 💡 Key insights

Across **48,383 city-days** (31 cities, Aug 2022 – Nov 2026):

- **Clean air is rare.** Only **17.7%** of city-days rated *Good*, while **13.3%** were *Unhealthy* or worse (US AQI > 150). The average US AQI is **91** (*Moderate*).
- **PM2.5 breaks the WHO guideline most of the time.** **63.5%** of city-days exceeded the WHO 24-hour limit (15 µg/m³), and the average is **1.9×** the limit. PM2.5 is the dominant pollutant overall.
- **The most polluted city is Riyadh, driven by desert dust rather than smog.** Its average AQI is **265**, with average PM10 of **350 µg/m³**, and **36%** of its days were *Very Unhealthy* or *Hazardous*. It's followed by **Delhi (177)**, **Beijing (158)** and **Jakarta (154)**.
- **Western Europe is cleanest:** **London (44)**, **Madrid (46)** and **Berlin (47)**.
- **Wind matters more than rain.** AQI is **38% lower on windy days** (≥ 20 km/h: 73 vs 116 on calm days) and **15% lower on rainy days** (82 vs 96 on dry days).
- **Delhi's worst month is May, not winter.** Pre-monsoon dust pushes its AQI to **237** in May. The monsoon cleans the air to its yearly low in **September (131)**, before it climbs again from November.
- **It's getting worse.** The all-city average AQI rose from **88 in 2023** to **95 in 2025**.

---

## 🧱 Data model

Star schema built in Power Query:

```
            ┌──────────┐
            │   City   │  Region > Country > City hierarchy, lat/long
            └────┬─────┘
                 │ 1:*
┌──────────┐  ┌──┴───────────┐  ┌──────────────┐
│   Date   ├──┤ Air Quality  ├──┤ AQI Category │  EPA bands, colours, health advice
└──────────┘  │ (fact, daily)│  └──────────────┘
 calendar,    └──────────────┘
 season       48K rows: weather + 8 pollutants + US/EU AQI

 _Measures (≈60 DAX measures)     KPI Tiles (config table for SVG cards)
```

- **CsvPath** Power Query parameter: change one value to repoint the source.
- Shared, non-loaded staging query (`AQI Source`) feeds all tables, so the file is read and typed once.
- Raw fact columns are hidden, and implicit measures are disabled. Every number comes from a measure.

---

## 🧮 DAX highlights

Measures are organised in display folders:

| Folder | Examples |
|---|---|
| Air Quality | Avg US AQI, Peak US AQI, Avg PM2.5 / PM10 / NO₂ / O₃ / SO₂ / CO |
| Health Risk | Unhealthy Days %, Good Days %, Days Above WHO PM2.5 %, PM2.5 × WHO Limit |
| Weather | AQI on Rainy vs Dry Days, Rain Cleaning Effect %, AQI on Windy vs Calm Days |
| Trend | Avg US AQI PY, AQI YoY %, AQI 30-Day Rolling (`DATESINPERIOD`) |
| Ranking | City AQI Rank (`RANKX` + `ISINSCOPE`), Most Polluted / Cleanest City (`TOPN`), Dominant Pollutant |
| Formatting | AQI Colour (EPA band hex for conditional formatting), dynamic selection label |
| SVG Visuals | KPI Tile, AQI Gauge, PM2.5 WHO Bar |

**SVG visuals generated in DAX.** The KPI cards, gauge and progress bars are not custom visuals. They are DAX measures that build SVG images (`dataCategory = ImageUrl`):

- **One reusable `KPI Tile` measure** drives all 20 cards. A hidden config table (`KPI Tiles`) holds each card's label, metric, number format and accent colour, and each card is a table visual filtered to one key.
- Each tile computes a **monthly sparkline** on the fly (`SUMMARIZE` → `ADDCOLUMNS` → `RANKX` for x-position → `CONCATENATEX` into SVG `polyline` points) plus a *"Peak month"* callout.
- The **AQI gauge** places its marker with trigonometry (`COS`/`SIN`) over static EPA colour arcs.

```dax
VAR _pts =
    ADDCOLUMNS(
        _months,
        "@x", _x0 + DIVIDE(RANKX(_months, 'Date'[Month Year Sort], , ASC) - 1, MAX(_n - 1, 1)) * _w,
        "@y", _yb - DIVIDE([@v] - _min, _rng) * _h
    )
VAR _line = CONCATENATEX(_pts, FORMAT([@x], "0.0", "en-US") & "," & FORMAT([@y], "0.0", "en-US"), " ", 'Date'[Month Year Sort], ASC)
```

---

## 🎨 Design

- **Designed canvas:** each page has an SVG background with an icon sidebar, header and panel frames. Visuals sit transparently on top.
- **Custom JSON theme** (`AQI_Dark_Theme.json`): dark palette, typography, and transparent visual containers.
- **Colour means something:** official US EPA AQI colours are used consistently (map bubbles, bars, heatmap, gauge, tiles).
- Icon-based page navigation built from transparent buttons over the canvas.

---

## 🛠 Built with

- **Power BI Desktop**, saved as a **PBIP project** (TMDL semantic model + PBIR report), so every measure, table and visual is readable plain text and works with Git.
- Power Query (M), DAX, SVG, JSON theme

---

## 📁 Dataset

**Global Cities Air Quality & Climate (2022–2026)** from Kaggle, sourced from [Open-Meteo](https://open-meteo.com/) (Copernicus CAMS air-quality and ERA5 weather reanalysis).
31 cities · 25 countries · 48,383 daily rows · licence **CC0 1.0 (public domain)**.

---

## ▶️ How to open

1. Clone the repo and download the CSV from Kaggle.
2. Open `AirQuality.pbip` in Power BI Desktop (latest version).
3. *Transform data → Manage parameters → `CsvPath`*: point it to your CSV, then **Refresh**.
4. If the map is blank: *File → Options → Security → enable "Use Map and Filled Map visuals"*.
