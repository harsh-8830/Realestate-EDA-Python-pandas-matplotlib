# Real Estate Data Exploratory Analysis (EDA)

## Project Title
Real Estate Listings - Exploratory Data Analysis using Python (Pandas & Matplotlib)

## Brief One Line Summary
An exploratory data analysis project on 8,700+ real estate listings to clean the data and find patterns in price, property size, bedrooms, garage, and year built.

---

## Table of Contents

- [Overview](#overview)
- [Problem Statement](#problem-statement)
- [Dataset](#dataset)
- [Tools and Technologies](#tools-and-technologies)
- [Methods](#methods)
- [Visuals](#visuals)
- [Key Insights](#key-insights)
- [Notebook Structure ](#notebook-structure)
- [How to Run This Project?](#how-to-run-this-project)
- [Results & Conclusion](#results--conclusion)
- [Future Work](#future-work)
- [Author & Contact](#author--contact)

## Overview

This project explores a real estate dataset containing thousands of property listings. The goal is to clean messy data, handle missing values and outliers, and visualize patterns that affect property prices.

The analysis is broken into 12 simple steps, each in its own notebook cell with an explanation of what was done and what was found.

---

## Problem Statement

Real estate data often has missing values, inconsistent entries, and extreme outliers that make analysis difficult.

This project aims to:

- Clean and prepare raw real estate data for analysis.
- Identify missing values and handle them properly.
- Remove outliers in price and square footage.
- Understand the distribution of property types and prices.
- Find which features (size, bedrooms, garage, etc.) are related to price.

---

## Dataset

The dataset contains 8,701 property listings with 12 columns.

### Key Attributes

#### Property Information
- Type (single_family, multi_family, etc.)
- Sub Type
- Description Text

#### Price & Size
- List Price
- Square Footage (sqft)
- Stories

#### Rooms & Features
- Bedrooms (beds)
- Bathrooms (baths, baths_full, baths_full_calc)
- Garage
- Year Built

---

## Tools and Technologies

### Language
- Python

### Libraries
- Pandas
- NumPy
- Matplotlib

### Environment
- Jupyter Notebook

---

## Methods

### 1. Data Loading
- Loaded the dataset and checked shape, columns, and data types.

### 2. Missing Value Check
- Looped through each column to find missing values and their percentage.

### 3. Basic Statistics
- Used `describe()` to check min, max, mean, and percentiles of numeric columns.

### 4. Data Cleaning
- Dropped columns (`sub_type`, `stories`) with ~80% missing values.
- Dropped rows with missing description text.
- Filled missing numeric values (sqft, beds, baths, garage, year_built) using median values via a simple function and loop.

### 5. Outlier Removal
- Removed top and bottom 1% of `listPrice` and `sqft` values to reduce the effect of extreme listings.

### 6. Visualization & Analysis
- Bar chart of property type distribution.
- Histogram of list price distribution.
- Scatter plot of price vs square footage with correlation check.
- Average price by number of bedrooms.
- Properties grouped by decade built.
- Comparison of average price with vs without garage.
- Correlation heatmap of all numeric features.

---
## Visuals
- I have attached all visuals of data in this section. this are real visuals in my project
- You can also understand about project and also understand the insights

### 1 Average list price of properties
![Average list price of properties](Visuals/average_list_price.png)

### 2 Average Price with garage vs no garage
![Average Price with garage vs no garage](Visuals/average_price.png)

### 3 Correlation Heatmap by Numeric values
![Correlation Heatmap by Numeric values](Visuals/correlation_heatmap.png)

### 4 Distribution of list Price
![Distribution of list Price](Visuals/distribution_of_listPrice.png)

### 5 List price vs Square footage
![List price vs Square footage](Visuals/listprice_vs_squarefoot.png)

### 6 Number of properties by decade built
![Number of properties by decade built](Visuals/no_of_properties_by_decade_built.png)

### 7 Number of Properties by Type
![Number of Properties by Type](Visuals/no_of_properties_by_type.png)


## Key Insights

### Data Quality
- `sub_type` and `stories` were ~80% missing and were dropped.
- Other numeric columns had ~10% missing values, filled with median.
- Only 6 rows had missing description text and were removed.

### Property Insights
- Single-family homes make up the majority of listings.
- List price distribution is right-skewed - most properties are mid-range, with fewer high-priced listings.

### Price Drivers
- Square footage, bedrooms, and bathrooms show the strongest positive correlation with price.
- Properties with a garage have a higher average price than those without.

### Construction Trends
- Most properties were built in certain decades (mid-to-late 1900s), with fewer pre-1900 properties.

---

## Notebook Structure 

1. Load Data and First Look
2. Check Missing Values
3. Basic Statistics of Numeric Columns
4. Clean the Data
5. Handle Outliers in Price and Sqft
6. Distribution of Property Types
7. Distribution of List Price
8. Relationship Between Price and Square Footage
9. Average Price by Number of Bedrooms
10. Properties by Year Built (Decade)
11. Garage Availability and Its Effect on Price
12. Correlation Between Numeric Features

---

## How to Run This Project?

### Prerequisites
- Python 3
- Jupyter Notebook
- pandas, numpy, matplotlib

### Steps

1. Clone Repository

```bash
git clone https://github.com/harsh-8830/realestate-eda.git
```

2. Place the dataset file (`realestate.csv`) in the project folder.

3. Open `realestate_eda.ipynb` in Jupyter Notebook.

4. Run each cell in order to see explanations, code, and charts.

---

## Results & Conclusion

This project converts a raw, messy real estate dataset into a clean and well-understood dataset, with clear visual insights into property types, pricing trends, and the features that most influence price.

### Benefits

- Cleaner dataset ready for further analysis or modeling.
- Clear understanding of price distribution and outliers.
- Identified key features (sqft, beds, baths, garage) that influence price.
- Simple, easy-to-follow code using basic loops and functions.

---

## Future Work

- Build a price prediction model using machine learning.
- Add location-based analysis (if location data is available).
- Compare price trends across different property types in more detail.
- Automate the cleaning and visualization steps into reusable functions.
- Deploy an interactive dashboard (e.g., using Streamlit or Power BI).

---

## Author & Contact

### Harshal Patil

#### Role
Data Analyst

#### Skills
- Python
- Pandas
- Data Cleaning 
- Matplotlib
- Exploratory Data Analysis
- Data Visualization

#### GitHub
https://github.com/harsh-8830

#### LinkedIn
linkedin.com/in/harshal-patil-6b7207359



---

⭐ If you found this project useful, please give it a star and share your feedback

