# NYC TLC 2025 Taxi Mobility Analysis

This project analyzes 2025 NYC Taxi & Limousine Commission trip data to understand taxi mobility patterns across zones, hours, and service types.

The analysis focuses on two main objectives:

1. **Driver Opportunity**  
   Identify the best zone-hour-service combinations for drivers based on demand, revenue proxy, turnover, efficiency, and service fit.

2. **Local Service Pressure**  
   Detect neighborhoods and routes where demand appears strong but service performance may be weaker, suggesting possible underserved areas.

## Project Structure

- `nyctaxies-process.ipynb`  
  Data cleaning, preprocessing, feature preparation, and intermediate outputs.

- `nyctaxies-analyse.ipynb`  
  Exploratory analysis, scoring models, maps, statistical analysis, PCA/AFC, and final insights.

## Main Techniques Used

- Data cleaning and validation
- Zone and borough-level aggregation
- Hourly demand analysis
- Driver Opportunity Score
- Local Service-Pressure Score
- Geographic visualization
- PCA / AFC statistical validation

## Key Idea

NYC taxi mobility is not one single market. Yellow taxis, green taxis, FHV, and HVFHS follow different spatial, temporal, and operational patterns.  
The project therefore analyzes mobility using **zone + hour + service model** instead of relying only on total trip volume.

Done by Nour Mellah and Oussema Gares
