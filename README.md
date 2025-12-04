#  Used Car Sales Analysis — Hybrid vs Other Fuel Types

##  Project Overview

This project analyzes used car sales data in the UK with the objective of understanding how Hybrid vehicles differ from Petrol and Diesel cars in terms of pricing, efficiency, and sales volume.

This analysis supports a marketing strategy focused on increasing sales of Hybrid (and future Electric) vehicles, aligned with the UK government’s target of zero-emission vehicles by 2030.

##  Business Objective

- Understand differences between Hybrid vs non-Hybrid sales
- Identify key factors influencing Hybrid attractiveness
- Define a metric to track progress
- Provide data-driven recommendations

##  Project Structure

- **Code Draft Insight**: Jupyter notebooks with full analysis
- **data**: Dataset used for analysis
- **Presentation**: Slides and presentation recording
- **visuals**: Charts and figures
- **Written Report**: Final written analysis
- **exercise**: Original case study brief (PDF)

##  Data Validation & Cleaning

- Standardized text fields (`model`, `transmission`, `fuelType`)
- Corrected invalid values in `mpg`, `tax`, and `engineSize`
- Reassigned incorrect fuel types using model and efficiency logic
- Imputed missing/invalid `tax` values using median per fuel type

The final dataset is consistent and ready for analysis.

##  Exploratory Data Analysis (Highlights)

- Petrol vehicles dominate sales volume
- Hybrid vehicles form a significant minority
- Hybrid cars achieve higher MPG (fuel efficiency)
- Hybrids tend to have higher price but lower long-term cost

##  Business KPI

**Share of sales by fuel type**

KPI = Vehicles sold by fuel type / Total vehicles sold


This metric should be monitored monthly to track the success of Hybrid-focused campaigns.

##  Key Recommendations

1. Prioritize Hybrid-focused campaigns emphasizing long-term savings
2. Target popular models such as **Yaris**, **Aygo** and **Auris**
3. Monitor fuel-type sales share monthly
4. Enhance future data collection (CO₂ emissions, listing duration)

##  Technologies Used

- Python
- Pandas
- Matplotlib / Seaborn
- Jupyter Notebook
- PowerPoint
- Git / GitHub

##  Author

**Arturo Carreras**
