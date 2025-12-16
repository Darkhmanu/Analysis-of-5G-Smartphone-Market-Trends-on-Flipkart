PROJECT TITLE:
Analysis of 5g Smartphone Market Trends on Flipkart

PROJECT OVERVIEW:
This project performs an end-to-end data analysis on Flipkart 5G smartphone data.
The workflow includes web scraping, data cleaning, feature engineering, and
exploratory data analysis (EDA) to understand how ratings and price (used as a
gross income proxy) relate to smartphone specifications.

The project is implemented in three phases using Jupyter Notebooks.

--------------------------------------------------

PROBLEM STATEMENT:
Perform Exploratory Data Analysis (EDA) to analyze Ratings and Final Price
and study their relationship with all other available numerical
and categorical features using statistical methods and visualizations, and
draw meaningful conclusions.

--------------------------------------------------

PROJECT STRUCTURE:

Phase 1 Webscraping.ipynb
- Web scraping of Flipkart 5G smartphone data

Phase 2 Cleaning the dataset.ipynb
- Data cleaning and preprocessing

Phase 3 EDA visualization.ipynb
- Exploratory Data Analysis and visualization

flipkart_5g_mobiles_raw.csv
- Dataset extracted using webscraping 

flipkart_5g_mobiles_cleaned.csv
- Cleaned dataset used for EDA

README.txt
- Project documentation

--------------------------------------------------

TOOLS AND LIBRARIES USED:
- Python
- Requests
- BeautifulSoup
- Pandas
- NumPy
- Matplotlib
- Seaborn

--------------------------------------------------

PHASE 1: WEB SCRAPING
Objective:
To collect real-world smartphone data from Flipkart.

Steps:
- Implemented pagination to scrape multiple pages
- Used custom headers to avoid request blocking
- Added time delays to mimic human browsing behavior
- Extracted the following attributes:
  Brand, RAM, ROM, Battery, Processor (raw text),
  Display size and resolution, Rating, MRP,
  Final Price, Discount

Outcome:
A raw, unstructured dataset containing smartphone specifications and pricing.

--------------------------------------------------

PHASE 2: DATA CLEANING AND PREPROCESSING
Objective:
To transform raw scraped data into a clean, structured dataset.

Steps:
- Handled missing and inconsistent values
- Converted price and specification columns to numeric types
- Cleaned and normalized processor names using regex
- Removed marketing noise such as warranty text and GPU names
- Segregated numerical and categorical features

Final Columns:

Numerical:
ram, rom, battery, rating, mrp, final_price, discount, display_inch

Categorical:
brand, processor, display_resolution

Outcome:
A cleaned and analysis-ready dataset saved as
flipkart_5g_mobiles_cleaned.csv

--------------------------------------------------

PHASE 3: EXPLORATORY DATA ANALYSIS (EDA)
Objective:
To analyze ratings and price with respect to all other features.

Univariate Analysis:
- Numerical variables:
  Mean, median, standard deviation, distribution shape,
  histograms, box plots, violin plots, KDE plots
- Categorical variables:
  Frequency, percentage distribution,
  count plots, bar plots, pie charts

Bivariate Analysis:
- Continuous vs Continuous:
  Correlation analysis, scatter plots
- Categorical vs Continuous:
  GroupBy analysis, box plots
- Categorical vs Categorical:
  Crosstab and heatmaps

Multivariate Analysis:
- Pivot tables
- Heatmaps
- Multi-variable scatter plots

--------------------------------------------------

KEY INSIGHTS:
- Final price is right-skewed, indicating premium outliers
- Ratings show weak correlation with price
- RAM and processor have stronger influence on pricing than battery or display size
- Certain brands dominate specific processor categories
- Higher specifications do not always guarantee higher ratings

--------------------------------------------------

CONCLUSION:
This project demonstrates a complete data analysis workflow by converting raw
web-scraped data into meaningful insights using data cleaning, statistical
analysis, and visualization techniques.

--------------------------------------------------

PROJECT SUMMARY:
Performed end-to-end EDA by scraping, cleaning, and analyzing Flipkart smartphone
data using univariate, bivariate, and multivariate techniques to derive insights
on ratings and pricing.

--------------------------------------------------

FUTURE ENHANCEMENTS:
- Build a Power BI dashboard
- Apply machine learning models for price prediction
- Automate the scraping pipeline
- Extend analysis to non-5G smartphones

--------------------------------------------------

AUTHOR:
P Manohar Reddy
Aspiring Data Scientist
