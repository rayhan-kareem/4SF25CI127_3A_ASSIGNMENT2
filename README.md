# ✈️ Flight Price Prediction – EDA & Feature Engineering

## 📌 Overview

This project focuses on Exploratory Data Analysis (EDA) and Feature Engineering using the Flight Price Prediction dataset.

The objective is to analyze flight ticket prices, identify patterns, handle data-quality issues, and transform raw data into a clean dataset suitable for future machine learning applications.

## 🎯 Objectives

- Understand and inspect the dataset.
- Identify and handle missing values and duplicate records.
- Perform Exploratory Data Analysis (EDA).
- Analyze factors affecting flight ticket prices.
- Extract useful features from date and time columns.
- Convert flight duration and total stops into numerical values.
- Apply One-Hot Encoding to categorical features.
- Prepare and export the final cleaned dataset.

## 📂 Dataset

**Dataset:** Flight Price Prediction

**Source:** Kaggle

[Download Dataset](https://www.kaggle.com/datasets/shubhambathwal/flight-price-prediction)

### Dataset Features

- Airline
- Date_of_Journey
- Source
- Destination
- Route
- Dep_Time
- Arrival_Time
- Duration
- Total_Stops
- Additional_Info
- Price (Target Variable)

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 📊 Project Workflow

### 1. Data Loading & Inspection
- Load the dataset using Pandas.
- Inspect rows, columns, data types, and statistics.
- Analyze categorical and numerical features.

### 2. Data Quality Assessment
- Identify missing values.
- Check duplicate records.
- Inspect inconsistent values.
- Identify potential outliers.

### 3. Exploratory Data Analysis (EDA)
- Analyze flight price distribution.
- Compare prices across different airlines.
- Explore source and destination price patterns.
- Study the relationship between stops and ticket prices.
- Analyze journey dates, departure times, arrival times, and duration.
- Create visualizations using Matplotlib and Seaborn.

### 4. Feature Engineering
- Extract day, month, and year from journey dates.
- Extract hour and minute from departure and arrival times.
- Convert total stops into numerical values.
- Convert flight duration into total minutes.
- Handle missing and inconsistent values.

### 5. Categorical Feature Encoding
- Apply One-Hot Encoding to Airline, Source, and Destination.
- Combine encoded and numerical features.
- Preserve the target variable Price.

### 6. Final Dataset Validation
- Validate transformed features and data types.
- Check remaining missing values.
- Verify dataset shape and row count.
- Export the final cleaned dataset as CSV.


## 📈 Expected Outcomes

- Understand the factors influencing flight ticket prices.
- Discover meaningful patterns through data visualization.
- Identify and handle data-quality issues.
- Create useful numerical and categorical features.
- Prepare a clean, analysis-ready dataset for future machine learning applications.
