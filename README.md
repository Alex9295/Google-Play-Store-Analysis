# Google play Store Analysis & Prediction

## 📋 Project Overview
This project analyzes the Google Play Store dataset containing over 10,000 Android applications. The analysis includes comprehensive data cleaning, 
exploratory data analysis, outlier detection, and visualizations to uncover insights about app categories, ratings, installs, and other key metrics.

## 🚀 Features
Data Processing Pipeline
Data Loading - Importing and initial exploration of the Google Play Store dataset

Data Cleaning - Handling missing values and removing duplicates

Outlier Detection - Removing outliers using Z-score method on ratings

Data Transformation - Converting categorical data to numerical formats

Exploratory Analysis - Statistical summaries and insights generation

Visualization - Creating informative plots and charts

## Key Analyses Performed
Distribution of app categories

Analysis of app ratings and installs

Handling of missing data points

Duplicate removal and data validation

Data type conversion for numerical operations

## 🛠️ Technologies Used
Python 3.x

Pandas - Data manipulation and analysis

NumPy - Numerical operations

Matplotlib - Static visualizations

Seaborn - Statistical data visualization

Jupyter Notebook - Interactive analysis environment

## 📊 Dataset Details
The dataset (googleplaystore.csv) contains 13 columns with 10,841 initial entries:

Columns:
App - Application name

Category - Category the app belongs to

Rating - Overall user rating (0-5)

Reviews - Number of user reviews

Size - Size of the app

Installs - Number of user installs

Type - Free or Paid

Price - Price of the app

Content Rating - Age group the app is targeted at

Genres - An app can belong to multiple genres

Last Updated - Date when the app was last updated

Current Ver - Current version of the app

Android Ver - Minimum required Android version

## 📁 Project Structure
text
GooglePlayStoreAnalysis/
│
├── GooglePlayStoreAnalysis.ipynb  # Main Jupyter notebook with analysis
├── googleplaystore.csv            # Dataset file (not included in repo)
├── README.md                      # This file
└── images/                        # Generated visualizations (if any)

## 📈 Key Findings
Data Quality Issues Identified:
Initial dataset had missing values (especially in Rating column)

Presence of duplicate entries

Inconsistent data types (e.g., Installs stored as strings with "+" and ",")

## Data Cleaning Results:
Initial rows: 10,841

After cleaning: 8,886 rows (removed missing values and duplicates)

After outlier removal: 8,714 rows

## Data Transformations:
Installs column converted from strings like "10,000+" to integers

Reviews column converted to integer type

Outliers removed using Z-score method (|Z| < 3)

## 🎯 Usage
The notebook is organized into logical sections:

Importing Libraries - Load required Python packages

Loading Dataset - Read and preview the data

Exploratory Data Analysis - Initial data exploration

Data Cleaning - Handle missing values and duplicates

Handling Outliers - Remove statistical outliers

Data Type Conversion - Prepare data for analysis

Exploratory Data Visualization - Create insightful plots

## 📊 Visualizations Included
Distribution of app categories (bar plot)

Additional visualizations can be added based on the complete notebook content
