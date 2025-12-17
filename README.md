🌍  United States Greenhouse Gas Emissions Analysis – Databricks Project
<img width="1336" height="642" alt="Emission dashboard" src="https://github.com/user-attachments/assets/7137216f-8afa-4324-ad71-13daa43e0369" />


📌 Project Overview

This project analyzes Greenhouse Gas (GHG) emissions data using Databricks, Delta Tables, and SQL.
The dataset (Emission.csv) was ingested into Databricks and transformed into multiple Delta tables to power an interactive dashboard that provides insights into emissions distribution across locations, states, and counties.

The goal of this project is to:

Understand emission patterns geographically

Identify high-emission states and counties

Measure emissions on a per-person basis

Enable data-driven environmental insights through dashboards

🗂 Dataset

Source File: Emission.csv

Platform: Databricks

Storage Format: Delta Tables

Key Fields:

Latitude

Longitude

State abbreviation

County/State name

Population

GHG emissions (metric tons CO₂e)

🛠️ Technologies Used

Databricks

Apache Spark SQL

Delta Lake

Databricks Dashboards

GitHub

📊 Delta Tables & Transformations
1️⃣ Location Data (Emissions by Geography)

Used to plot emissions on a map using latitude and longitude.

```
 select 
    latitude,
    longitude,
    `GHG emissions mtons CO2e` as Emissions
from emissions.default.emissions_data; 
```

Purpose:

Visualize emission hotspots geographically

Enable map-based dashboard visualizations

2️⃣ Emissions Per Person

Calculates per-capita emissions to normalize data by population.
```
select 
    county_state_name,
    population,
    cast(replace(`GHG emissions mtons CO2e`, ',', '') as double) /
    cast(replace(population, ',', '') as double) as emissions_per_person
from emissions.default.emissions_data
order by emissions_per_person desc;
```

Purpose:

Identify counties with disproportionately high emissions

Compare environmental impact relative to population size

3️⃣ Total Emissions Per State

Aggregates total emissions at the state level.
```
select 
    state_abbr,
    sum(
        cast(replace(`GHG emissions mtons CO2e`, ',', '') as double)
    ) as total_emissions
from emissions_data
group by state_abbr
order by total_emissions desc
limit 10;
```

Purpose:

Highlight top 10 emitting states

Support ranking and comparison in dashboards

4️⃣ County “Shaming” (Highest Emitting Counties)

Identifies counties with the highest total emissions.
```
select 
    county_state_name,
    population,
    cast(replace(`GHG emissions mtons CO2e`, ',', '') as double) as total_emissions
from emissions_data
order by total_emissions desc
limit 10;
```

Purpose:

Spot counties contributing the most to emissions

Support accountability and targeted policy insights

📈 Dashboard Insights
🔍 Key Findings

A small number of states contribute a disproportionately large share of total GHG emissions.

Some counties show extremely high emissions per person, indicating industrial or energy-intensive regions.

Population-normalized metrics reveal hidden insights that total emissions alone cannot show.

Geospatial mapping clearly highlights emission hotspots, making patterns easy to interpret visually.

📊 Dashboard Features

🌎 Interactive map of emissions by location

📉 Bar charts of top emitting states and counties

📐 Per-capita emissions comparison

🔎 Filterable views for deeper exploration
