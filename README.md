# Alzheimer’s Disease Data Analysis

## Overview  
This notebook performs data cleaning, exploratory data analysis (EDA), and feature engineering on a dataset related to Alzheimer’s Disease and mental distress. The focus is on understanding the distribution of mental distress cases, identifying data quality issues, and exploring temporal and regional patterns in the dataset.

## Features  
- Data loading and inspection  
- Handling missing values through imputation and column removal  
- Creation of a regional classification feature based on state abbreviations  
- Distribution analysis with normality tests and Box-Cox transformation  
- Encoding categorical variables and correlation heatmap visualization  
- Visualization of mental distress case counts by location and year  

## Tech Stack  
- Python  
- Jupyter Notebook / Google Colab  
- Pandas, NumPy, Seaborn, Matplotlib  
- scikit-learn (LabelEncoder)  
- statsmodels, scipy (statistical testing and transformations)  
- xgboost  
- Warnings suppression for cleaner outputs  

## How to Use  
1. Clone or download the repository.  
2. Open the notebook `alzheimers-disease-data-cleaning-eda.ipynb` in Jupyter or Google Colab.  
3. Ensure the dataset CSV file (`Alzheimer_s_Disease_and_Healthy_Aging_Data_20241027.csv`) is in the working directory or uploaded to the environment.  
4. Run the notebook cells sequentially to reproduce data cleaning, EDA, and visualizations.  

## Status  
This notebook is organized and documented for GitHub presentation with clear markdown explanations and professional code structure.