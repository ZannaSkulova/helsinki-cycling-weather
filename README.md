# Does weather keep Helsinki off the bike? Cyclist counts, season and weather 2023-2025

**Status:** work in progress. Data cleaning is done; analysis, regression and the Power BI report are next.

**Method:** data cleaning, descriptive statistics, linear regression · **Tools:** Python (pandas, matplotlib), Power BI
**Data:** [Helsinki cyclist counts](https://hri.fi/data/en/dataset/helsingin-pyorailijamaarat) (City of Helsinki, CC BY 4.0), hourly counts from automatic counters, 2023-2025, 6 of 21 counting points · [Weather observations, Helsinki Kaisaniemi](https://en.ilmatieteenlaitos.fi/download-observations-questions) (Finnish Meteorological Institute, CC BY 4.0), daily values

## Question
How much do season and weather (temperature, rain, snow) change the number of cyclists in Helsinki, and do some routes keep their cyclists in winter better than others?

## Key findings
Coming after the analysis step.

## Approach
1. **Data cleaning** (done):
   - Selected 2023-2025: several counters had interruptions in 2021-2022 and COVID-19 changed travel patterns.
   - Selected 6 counting points with the most complete data in different parts of the city. Four points with 41-62% missing values were excluded.
   - Summed hourly counts to daily totals; days with fewer than 23 hours of data are treated as missing (23 hours because of the daylight saving time change).
   - Detected counter outages with a two-step rule (unusually low day, then long runs of zero hours during the day). Only periods when the counter was not measuring are removed, never days with low traffic.
2. **Exploratory analysis** (next): seasonal pattern per counting point, weekday vs weekend, weather effects.
3. **Model** (next): linear regression of daily cyclists on temperature, rain, snow, weekend and public holidays.
4. **Power BI report** (next).

## Limitations
- Weather comes from one station (Kaisaniemi); local weather in other parts of the city can differ.
- Kulosaaren silta has a counter gap from February to early May 2024; its reason is not documented.
- Only 6 counting points; results describe these routes, not all cycling in Helsinki.
- The analysis shows relationships, not causes.

## How to run
```
pip install -r requirements.txt
```
Download the two source files (links above) into `data/raw/` and run `notebooks/ZS_Helsinki_cycling_weather.ipynb` from top to bottom.

## Repository structure
```
data/raw/        source files (cyclist counts, counter locations, weather)
data/processed/  cleaned daily data (created by the notebook)
notebooks/       data cleaning and analysis
powerbi/         Power BI report (coming)
```

## Yhteenveto suomeksi
Projektissa tutkin, miten vuodenaika ja sää vaikuttavat pyöräilijämääriin Helsingissä. Käytän kaupungin avointa dataa pyöräilijälaskureista ja Ilmatieteen laitoksen säähavaintoja vuosilta 2023-2025. Datan siivous on valmis, analyysi ja Power BI -raportti ovat työn alla.

## Data sources and licences
- Helsingin pyöräilijämäärät: Helsingin kaupunkiympäristön toimiala, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- Weather observations: Finnish Meteorological Institute, [CC BY 4.0](https://en.ilmatieteenlaitos.fi/open-data-licence)
- Code: MIT License

---
Author: Zanna Skulova
