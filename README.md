# Weather and Agricultural Market Analysis in Bengaluru

## Project Overview

This project investigates the relationships between historical weather conditions and agricultural market activity in Bengaluru, Karnataka.

Using agricultural market data from AGMARKNET and historical weather data from Open-Meteo, the analysis explores patterns in agricultural arrivals, wholesale prices and weather conditions across selected Bengaluru agricultural markets.

The project applies Python-based data analysis, exploratory data analysis, data visualisation and statistical techniques to identify market patterns and examine potential relationships between weather conditions and agricultural activity.

## Project Objectives

The main objectives of this project are:

- Analyse the distribution of agricultural arrivals and wholesale prices.
- Examine monthly and seasonal patterns in agricultural market activity.
- Investigate relationships between weather conditions and agricultural arrivals.
- Explore associations between weather conditions and wholesale prices.
- Compare weather-related correlations across different agricultural commodities.
- Examine how recurring monthly patterns influence observed correlations through seasonal adjustment.

## Datasets

This project uses two primary datasets.

### 1. Agricultural Market Dataset

**Dataset:** APMC Arrivals and Prices (Old Data)  
**Source:** India Data Portal / AGMARKNET  
**Original Data Provider:** Ministry of Agriculture & Farmers Welfare  
**Format:** CSV  
**Filename:** `apmc-arrivals-and-prices-old-data.csv`

**Dataset Website:** [India Data Portal – APMC Arrivals and Prices (Old Data)](https://indiadataportal.com/p/agriculture-marketing/r/moafw-agmarknet_commodities_old-ol-dl-hic)

The agricultural dataset contains historical market information, including:

- Reporting date
- State and district
- Agricultural market centre
- Commodity and variety
- Agricultural arrivals
- Minimum, maximum and modal prices
- Measurement units

#### How to Download the Agricultural Dataset

Follow these steps to obtain the original agricultural dataset:

1. Visit the [India Data Portal – APMC Arrivals and Prices (Old Data)](https://indiadataportal.com/p/agriculture-marketing/r/moafw-agmarknet_commodities_old-ol-dl-hic).
2. Log in to your India Data Portal account.
3. Navigate to the **APMC Arrivals and Prices (Old Data)** dataset page.
4. Locate and click the **Download** button.
5. The portal will process the download request and send the dataset download to your registered Gmail account.
6. Open the email received from the portal and follow the provided download instructions.
7. Download the CSV file and place it in your project data directory.

**Important:** The original dataset contains records from agricultural markets across India. For this project, the downloaded dataset was subsequently filtered to include the selected Bengaluru agricultural markets.

### 2. Historical Weather Dataset

**Source:** Open-Meteo Historical Weather API

The weather dataset contains daily historical observations for Bengaluru, including:

- Mean temperature
- Maximum temperature
- Minimum temperature
- Rainfall
- Precipitation hours
- Maximum wind speed
- Reference evapotranspiration (ET₀)

## Project Scope

The analysis covers:

- **Geographical area:** Selected agricultural markets in Bengaluru.
- **Market centres:** Bangalore and Binny Mill (F&V), Bangalore.
- **Commodities:** 72 agricultural commodities.
- **Study period:** January 2021 to March 19, 2024.

## Tools and Technologies

The project uses Python and its data analysis ecosystem.

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statistical correlation analysis

## Methodology

The analysis follows these main stages:

1. **Data Inspection:** Examining the structure, columns, data types and overall characteristics of both datasets.
2. **Data Cleaning:** Filtering agricultural records by geographical area and measurement units, and preparing the datasets for analysis.
3. **Data Preparation:** Converting reporting dates, preparing weather variables and combining agricultural and weather datasets.
4. **Exploratory Data Analysis:** Examining distributions and identifying patterns in agricultural arrivals, modal prices and weather conditions.
5. **Seasonal Analysis:** Investigating monthly and commodity-level variations in arrivals and wholesale prices.
6. **Correlation Analysis:** Examining relationships between weather variables, agricultural arrivals and modal prices.
7. **Seasonal Adjustment:** Comparing correlations before and after accounting for recurring monthly patterns.
8. **Business Insights:** Interpreting the results and identifying relevant findings, limitations and opportunities for further research.

## Key Findings

The analysis produced several important findings:

- Agricultural arrivals and modal prices displayed right-skewed distributions, indicating considerable variation across commodities and reporting dates.
- Monthly agricultural arrivals varied throughout the year, with October recording the highest average arrivals and July the lowest.
- Individual commodities displayed distinct seasonal arrival and price patterns.
- Overall weather-arrival and weather-price correlations were generally weak.
- Rainfall showed negative correlations with arrivals for 50 of the 72 commodities. However, the median rainfall-arrival correlation was only -0.023.
- Seasonal adjustment weakened several initially observed relationships. For Peas Wet, the rainfall-arrival correlation decreased from -0.310 to -0.074.
- The findings highlight the importance of considering seasonal patterns and individual commodity characteristics when analysing agricultural markets.

## Limitations

The findings should be interpreted considering several limitations:

- The analysis is restricted to two selected agricultural market centres in Bengaluru.
- The weather dataset represents Bengaluru and may not reflect conditions across all agricultural production regions supplying these markets.
- The 2024 agricultural data covers only January 1 to March 19.
- Potential unit-label inconsistencies were identified in certain Coconut records.
- Daily aggregation uses mean arrivals and modal prices rather than total arrivals or volume-weighted prices.
- Correlation does not establish causation.
- Seasonal adjustment does not account for every possible external influence, including long-term trends and unusual market events.

## Conclusion

The project demonstrates how Python-based data analysis and statistical techniques can be applied to investigate relationships between historical weather conditions and agricultural market activity.

Although some commodity-level associations were observed, overall relationships were generally weak. Seasonal adjustment also demonstrated that recurring monthly patterns explain a substantial portion of several initially observed correlations.

Further research incorporating agricultural production data, demand indicators, transportation costs and more geographically detailed weather observations could provide a deeper understanding of agricultural market behaviour.

## Repository Contents

The repository contains the Jupyter Notebook used to perform the analysis, along with the datasets required to reproduce the results.

Additional project files and documentation will be maintained in this repository.

---

**Project:** Weather and Agricultural Market Analysis in Bengaluru  
**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn and Jupyter Notebook  
**Study Period:** January 2021 – March 19, 2024
