# **Snow Days Analysis - Cross-Country Comparison**

## 1. Project overview

This project analyzes long-term patterns in snow days and snowfall amounts across four countries:
- Canada
- Germany
- Switzerland
- Türkiye

The analysis focuses on two core aspects:

1. Climatic differences in snow occurence
2. Data availability and temporal coverage of historical snow records

By combining snow-related metrics with data coverage indicators, the project highlights both environmental patterns and data quality limitations: In cross-country climate analysis.

---

## 2. Geographical Scope

The analysis covers four countries with distinct climatic and geographical characteristics. 
The time range of the analysis spans from 1990 to 2023, allowing for a long-term comparison of snow-related patterns.

---

## 3. Data Source

Daily meteorological data was retrieved from the Meteostat API.

The dataset includes daily observations of snowfall and related variables, which are aggregated into yearly metrics to support long-term trend analysis.

Each country analysis is based on a selected reperesentative weather station. 
While this approach ensures methodological consistency, it does not represent a full national average.

### Example: Data Retrieval

```python
from meteostat import Daily, Stations
from datetime import datetime

start = datetime(1990, 1, 1)
end = datetime(2023, 12, 31)

stations = Stations().region('CA').fetch(10)
station_id = stations_iloc[0].name

daily = Daily(station_id, start, end).fetch()
```

---

## 4. Methodology

The analysis follows a consistent, step-by-step methodological applied informly across all four coutries.

### 4.1 Station Selection

From erch country, a representative weather stations was selected from the Meteostat station inventory.
Stations were chosen based on data availability and tempral coverage to ensure the most reliable long-term analysis possible.

```python
stations = Stations().region('CH').fetch(10)
stations_id = stations.iloc[0].name
```

The code snippets shows the general approach; country-spesific implementations are shown in the respective notebooks.

### 4.2 Snow Day Definition

A snow day was definied as any day with recorded snowfall greater than zero.
This binary classification allows for a clear and comparable definition of snow occurence acoss regions.

```python
daily['snow_day'] = daily['snow'].gt(0)
```

### 4.3 Yearly Aggregation

Daily snow data was aggregated to yearly metrics to support long-term trend analysis. 

**Yearly Aggregation (yearly metrics)**

1) Create a "year" column from the datetime index:
```python
daily_ca['year'] = daily_ca.index.year
```

2) Aggregate to yearly level:
```python
yearly = (
    daily
    .groupby('year')
    .agg(
        snow_days=('snow_day', 'sum'), # counts true values  (NaN are ignored)
        snowfall_amount=('snow', 'sum') # sums snow values (NaN are ignored)
    )
    .reset_index()
)
```

### 4.4 Data Coverage Assessment 

To evaluate data reliability, yearly data coverage was explicity assessed.
Coverage was defined as the number of days per year with available snowfall observations.

```python
daily['snow_available'] = daily['snow'].notna()
# .notna() is asking, if values are existing. If True: value. If False: NaN

# counting all True values
coverage = (
    daily
    .groupby('year')
    .agg(
        coverage_days=('snow_available', 'sum')
    )
    .reset_index()
)

yearly_region['coverage_ratio'] = yearly_region['coverage_days'] / 365
```

---

## 5. Cross-Country Aggregation

For cross-country comparison, yearly metrics were aggregated into country-level summary statistics.
Only structurally comparable metrics were use.

1) Aggregatin each country:

```python
country_summary = (
    cross_country
    .groupby('country')
    .agg(
        mean_snow_days=('snow_days', 'mean'),
        median_snow_days=('snow_days', 'median'),
        max_snow_days=('snow_days', 'max'),
        mean_snowfall_amount=('snowfall_amount', 'mean'),
        mean_coverage_ratio=('coverage_ratio', 'mean'),
        years_available=('year', 'count')
    )
    .reset_index()
)
country_summary
```

---

## 6. Visualizations

This projects includes a set of visualizations designed to support both country-level analysis and cross-country comparison of snow-related patterns.
All plots are generated using Matplotlib and are based on yearly aggregated metrics.

### 6.1 Counry-Level Time Series Plots

These plots visualize long-term trends within each country based on a representative weather station.

### **a) Yearly Number of Snow Days**

**Canada**

<img src="figures/snow_days_per_year_ca.png" width="600">

---

**Germany**

<img src="figures/snow_days_per_year_de.png" width="600">

---

**Switzerland**

<img src="figures/snow_days_per_year_ch.png" width="600">

---

**Türkiye**

<img src="figures/snow_days_per_year_tr.png" width="600">

---

### **b) Yearly Snowfall Amount**

**Canada**

<img src="figures/snowfall_amount_per_year_ca.png" width="600">

---

**Germany**

<img src="figures/snowfall_amount_per_year_de.png" width="600">

---

**Switzerland**

<img src="figures/snowfall_amount_per_year_ch.png" width="600">

---

**Türkiye**

<img src="figures/snowfall_amount_per_year_tr.png" width="600">

---

### **c) Data Coverage Ratio**

**Canada**

<img src="figures/coverage_ratio_ca.png" width="600">

---

**Germany**

<img src="figures/coverage_ratio_de.png" width="600">

---

**Switzerland**

<img src="figures/coverage_ratio_ch.png" width="600">

---

**Türkiye**

<img src="figures/coverage_ratio_tr.png" width="600">

---

## 7. Conclusion & Key Takeaways

This cross-country analysis highlights substantial differences in both snow-related climate patterns and data availability across the selected countries.

- **Canada** shows the highest number of snow days and snowfall amounts, reflecting its cold continental climate.
However, long-term data coverage is incomplete, which limits temporal consistency despite strong climatic signals.

- **Germany** exhibits comparatively low snow occurence but provides the most consistent and complete data coverage, making it a reliable reference for long-term trend analysis.

- **Switzerland** demonstrates moderate snow activity with very high data completeness.
The combination of alpine geography and reliable records makes Switzerland well.suited for climate trend comparisons.

- **Türkiye** shows low snow-day frequency and very limited data coverage.
While snowfall occurs regionally, sparse temporal coverage restricts robust long-term interpretation.

Overall, this project illustrates that cross-country climate comparisons must account not only for geographical and climate differences, but also for data quality and availability.
Reliable conclusions require both meaningful environmental signals and sufficiently complete historical records.