# Project Execution Plan

This document outlines the end-to-end execution phases for the World Happiness regression modeling project.

## Phase 1: Environment Setup & Data Ingestion
- Initialize project structure.
- Load the dataset `world_happiness_combined.csv`.
- Implement initial parsing to handle semicolon (`;`) separators and correct European decimal formats (`,` to `.`).
- Ensure all numeric strings are cast to appropriate float data types.

## Phase 2: Data Cleaning & Exploratory Data Analysis (EDA)
- Check for and resolve missing or null values.
- Verify basic statistical distributions.
- Identify the strongest linear correlations between the features and the `Happiness score`.
- Drop any redundant columns that do not provide predictive value.

## Phase 3: Feature Engineering & Preprocessing
- Perform categorical encoding on categorical features such as `Regional indicator`.
- Determine whether `Country` should be frequency-encoded, one-hot encoded, or dropped.
- Apply Resampling Methods: Perform initial Train-Test splitting to prepare for modeling.
- Scale the numerical features using standard preprocessing techniques (e.g., StandardScaler).

## Phase 4: Model Training (Algorithm Selection)
Apply models aligned with the course curriculum:
- **Linear Models:** Start with standard OLS Regression. Explore Lasso/Ridge to handle multi-collinearity and perform variable selection. 
- **Non-Linear Models:** Implement a mix of non-linear methods such as kNN (k-Nearest Neighbors), Regression Trees, Random Forest, and Boosting.
- Ensure models fit cleanly without data leakage.

## Phase 5: Evaluation & Refinement
- Utilize Resampling Methods (Cross Validation and Train-Test Validation) to reliably evaluate model generalizability.
- Calculate and compare evaluation metrics: RMSE (Root Mean Squared Error) and R-squared.
- Compare linear vs non-linear algorithms to determine which structure best captures the socioeconomic variance in the Happiness score.

## Phase 6: Finalization
- Clean up code to strictly adhere to the project's coding instructions.
- Export or script the final pipeline.
- Submit final code files.
