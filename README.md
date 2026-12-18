# Earth Observation Satellites & Launch Vehicles: Data Analysis (1958–2026)

## Project Overview
End-to-end data analytics project featuring Exploratory Data Analysis (EDA), data quality audit, SQL modeling, and an **interactive Power BI dashboard** built on a custom-compiled dataset of **5,695 Earth observation satellite missions** (1958–2026).

**Tech Stack:** Python (Pandas, NumPy, Matplotlib, Seaborn, Plotly), SQL, Power BI, Excel.

## Repository Structure
- `data/` - Cleaned and standardized datasets (`satellites_clean.csv`, `rockets_launches.csv`).
- `notebooks/` - Jupyter Notebook (`eda_analysis.ipynb`) covering data cleaning, domain-driven imputation, statistical analysis, outlier detection, and static/interactive visualizations.
- `sql/` - Analytical SQL queries (`analytical_queries.sql`) demonstrating joins, CTEs, aggregations, and window functions.
- `powerbi/` - Interactive Power BI report file (`Dashboard.pbix`).
- `images/` - Exported static and interactive charts.

## Data Cleaning & Methodology
- **Data Quality Audit & Deduplication:** Audited missing values across 20 attributes, standardized country (90+ entities), sector, and spaceport taxonomies from Russian into English, and verified uniqueness by satellite identifier.
- **Domain-Driven Imputation:** Reduced missing values in dry mass (`dry_mass_kg`) by applying domain knowledge—imputing dry mass equal to launch mass for **262 CubeSats and nanosatellites (`<= 10 kg`)** that lack onboard propulsion systems.
- **Geospatial Enrichment:** Structured launch site coordinates (`lat`, `lon`) and administrative hierarchies for global launch activity mapping.

## Key Analytical Findings
1. **Global Market Concentration:** The USA, USSR/Russia, and China account for the vast majority of Earth observation assets launched since 1958, with recent US and China growth propelled by commercial constellations.
2. **Commercial Space Boom:** Stacked sector analysis (1958–2026) highlights a structural shift from Cold War state and military dominance to exponential growth driven by the **Private** sector after 2014.
3. **Miniaturization Trend:** Decade-over-decade mass heatmap reveals a clear industry transition from heavy multi-ton spacecraft (1970s–1980s) to **Nano (`1–10 kg`)** and **Micro (`10–200 kg`)** satellites in the 2010s–2020s.
4. **Rideshare Revolution:** The average number of satellites deployed per launch date remained at **~1.0** for four decades before surging post-2013—peaking at **~8.8 satellites per launch date in 2017** (driven by record-breaking multi-payload rideshare missions).
5. **Mission Lifespan & Outliers:** Completed mission lifespans exhibit a heavily right-skewed distribution with a **median of 0.87 years** (vs. a **mean of 2.63 years**). Using the IQR method (`> 8.9 years`), **213 long-lived satellite outliers** (up to **53.5 years**) were identified.
6. **Mass Correlation & Spacecraft Design:** Launch mass and dry mass show a strong positive linear correlation (**r = 0.934**), splitting into two distinct operational clusters: low-fuel civil/scientific payloads (75–90% dry mass) and maneuver-heavy military/high-orbit spacecraft with large propellant reserves.

## Visuals

### 1. Global Leaders & Commercial Sector Shift
![Top 10 Countries](images/top_countries.png)
![Launches Trend](images/launches_trend.png)
![Launches by Sector](images/org_type_trend.png)

### 2. Miniaturization & Rideshare Dynamics
![Mass Evolution Heatmap](images/mass_heatmap.png)
![Rideshare Trend](images/rideshare_trend.png)

### 3. Global Launch Infrastructure
![Global Spaceport Map](images/spaceports_map.png)

### 4. Statistical Analysis: Lifespan Outliers & Mass Correlation
![Mission Lifespan Outliers](images/lifespan_boxplot.png)
![Mass Correlation](images/mass_correlation.png)

### 5. Interactive Power BI Dashboard (Demo)


https://github.com/user-attachments/assets/5bf36a91-2ff4-4350-9e72-4a4b047acad8



