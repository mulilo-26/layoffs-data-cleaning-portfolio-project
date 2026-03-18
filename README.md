# Layoffs Data Cleaning (SQL Project)

## Overview
This project focuses on cleaning and preparing a real-world layoffs dataset using SQL. The goal was to transform raw, inconsistent data into a structured and analysis-ready format.

## Objectives
- Remove duplicate records  
- Standardize inconsistent data entries  
- Handle missing or null values  
- Format data for easier analysis  

## Dataset
The dataset contains information about company layoffs, including:
- Company name  
- Industry  
- Total layoffs  
- Location  
- Date  

## Data Cleaning Steps
The following operations were performed using SQL:

- Removed duplicate rows using window functions  
- Standardized text fields (e.g., company names, industries)  
- Converted date formats into a consistent structure  
- Handled null and missing values  
- Dropped unnecessary columns  

## SQL Skills Used
- SELECT  
- DISTINCT  
- GROUP BY  
- ORDER BY  
- WINDOW FUNCTIONS  
- CASE statements  
- Data type conversion  

## Key Takeaway
Raw data is often messy and unreliable. This project demonstrates how SQL can be used to clean and prepare data, making it suitable for analysis and decision-making.

## Credit
This project was inspired by **AlexTheAnalyst** and adapted from his examples and approach to data cleaning.

## How to Use
1. Import the dataset (`layoffs.csv`) into your SQL environment  
2. Run the SQL script (`data_cleaning.sql`) provided  
3. Use the cleaned dataset for analysis  

## Author
GitHub: [mulilo-26](https://github.com/mulilo-26)