# World Happiness Prediction Project

## Overview
The goal of this project is to build a machine learning model capable of predicting a country's Happiness Score based on various socio-economic metrics. The project utilizes a decade of historical data from the World Happiness Report (2015-2024).

## Context 
Global happiness is a measurable metric that reflects the quality of life, governance, and economic stability across different nations. By analyzing features such as GDP, life expectancy, and social support, we can uncover patterns and quantify how much these factors contribute to the overall well-being of a population.

## Dataset Details
The dataset used for this project is `world_happiness_combined.csv` which contains data aggregated from 2015 to 2024. 

### Target Variable
- `Happiness score`: A numeric score evaluating the happiness level of the population.

### Key Predictor Variables (Features)
- `Country`: Name of the country.
- `Regional indicator`: Geographical region classification.
- `GDP per capita`: Economic output relative to the population.
- `Social support`: Perceived level of societal support.
- `Healthy life expectancy`: Average healthy years a citizen is expected to live.
- `Freedom to make life choices`: Perceived freedom in personal life choices.
- `Generosity`: Measure of giving and charity.
- `Perceptions of corruption`: Public perception of corruption in government/business.
- `Year`: The reporting year from 2015 to 2024.

## Project Objectives
1. Perform basic data cleaning to handle regional formatting (e.g., European decimals and semicolon delimiters).
2. Conduct exploratory data analysis to understand the relationships between the socioeconomic factors and happiness.
3. Engineer suitable features and prepare the data for training.
4. Train baseline and advanced regression models.
5. Evaluate standard metrics to conclude which models provide the highest predictive accuracy.
