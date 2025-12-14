# Google Play Store Analysis:

# Project Overview:

This project delivers an end-to-end data analysis of the Google Play Store ecosystem, aimed at understanding Android app market dynamics through data cleaning, exploratory analysis, visualization, and user sentiment assessment.
The analysis combines app metadata and user reviews to generate actionable insights for developers, product managers, and business stakeholders.

# Objectives:

Clean and prepare Google Play Store datasets for accurate analysis

Explore app distribution across categories

Analyze key metrics such as ratings, installs, app size, and pricing

Perform sentiment analysis on user reviews

Create compelling visualizations and an executive-level report

Derive insights aligned with data visualization best practices

# Datasets:
# 1. Apps Dataset:

Contains metadata for Android applications:

App name

Category

Rating

Reviews count

Size

Installs

Price

Content rating

# 2. User Reviews Dataset:

Contains user-generated app reviews:

App name

Translated review text

Review sentiment indicators

# Data Preparation:

Removed duplicate app records

Cleaned and converted data types:

Installs (string → numeric)

Price (string → numeric)

Size (KB/MB → MB)

Ratings and reviews to numeric

Handled missing and invalid values

Created derived metrics to support analysis

# Analysis Performed:
# 1. Category Exploration:

Distribution of apps across categories

Identification of dominant app categories

# 2️. Metrics Analysis:

Rating vs installs relationship

App size vs rating analysis

Price distribution (free vs paid apps)

Popularity patterns across categories

# 3️. Sentiment Analysis:

Polarity scoring of user reviews using NLP

Classification into:

Positive

Neutral

Negative sentiments

Sentiment distribution across the dataset

# Visualizations:

The project includes high-quality, presentation-ready visualizations such as:

Top app categories by count

Rating vs installs scatter plot

App price distribution

App size vs rating analysis

User review sentiment distribution

All figures are available in the /visuals directory.

# Executive Report:

An executive-level PDF report summarizes:

Key market metrics

Visual insights

Strategic observations

Actionable recommendations

# Location:

reports/Google_Play_Store_Executive_Report.pdf

# Project Structure:
Google-Play-Store-Analysis-Professional/
│
├── data/
│   ├── apps_cleaned.csv
│   └── reviews_with_sentiment.csv
│
├── visuals/
│   ├── category_distribution.png
│   ├── rating_vs_installs.png
│   ├── price_distribution.png
│   ├── size_vs_rating.png
│   └── sentiment_distribution.png
│
├── notebook/
│   └── Google_Play_Store_Analysis.ipynb
│
├── reports/
│   └── Google_Play_Store_Executive_Report.pdf
│
├── README.md
└── requirements.txt

# Key Insights:

A small number of categories dominate the Google Play Store ecosystem

High install counts are not strictly correlated with higher ratings

Free apps constitute the majority of the marketplace

App size and performance can influence user ratings

User sentiment analysis provides valuable feedback beyond ratings

# Business Recommendations:

Focus on high-demand categories when developing new apps

Optimize app size and performance to improve user experience

Use sentiment insights alongside ratings for product improvement

Adopt data-driven monetization strategies for paid apps

# Tools & Technologies:

Python

Pandas & NumPy

Matplotlib

TextBlob (NLP)

Jupyter Notebook

ReportLab (PDF reporting)

# How to Run:
pip install -r requirements.txt
jupyter notebook notebook/Google_Play_Store_Analysis.ipynb

# Author:

Pratyush Kumar
Data Analytics Portfolio Project