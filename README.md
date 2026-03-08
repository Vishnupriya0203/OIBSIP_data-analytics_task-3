# OIBSIP_data-analytics_task-3
Airbnb NYC 2019 – Data Cleaning and Exploratory Data Analysis
---
## Project Overview

This project focuses on **data cleaning and exploratory data analysis (EDA)** of the **Airbnb New York City 2019 dataset**. The objective of the analysis is to clean the dataset, handle missing values, remove outliers, and visualize key patterns in Airbnb listings across different neighbourhoods in New York City.

This project was completed using **Python in Jupyter Notebook** as part of **Data Analytics practice and internship learning**.

---

## Objectives

* To clean and preprocess the Airbnb dataset
* To handle missing values and duplicates
* To standardize text data for consistency
* To remove price outliers using the **IQR method**
* To analyze price distribution and listing patterns
* To visualize relationships between variables

---

## Technologies Used

* **Python**
* **Jupyter Notebook**
* **Pandas** – Data manipulation and cleaning
* **NumPy** – Numerical operations
* **Matplotlib** – Data visualization
* **Seaborn** – Statistical data visualization

---

## Dataset

The dataset used in this project is **AB_NYC_2019.csv**, which contains Airbnb listing information such as:

* Listing name
* Host name
* Neighbourhood group
* Room type
* Price
* Number of reviews
* Reviews per month
* Availability

The dataset helps analyze **Airbnb market trends in New York City**.

---

# Project Workflow

## 1. Importing Libraries

Required libraries were imported for data analysis and visualization.

```python
import pandas as pd
import numpy as np
```

---

## 2. Loading the Dataset

The dataset was loaded using Pandas.

```python
df = pd.read_csv("AB_NYC_2019.csv")
```

---

## 3. Data Exploration

Initial exploration was performed to understand the structure of the dataset.

* `df.head()` – Preview first rows
* `df.info()` – Dataset information
* `df.columns` – Column names
* `df.isnull().sum()` – Missing values

---

## 4. Data Cleaning

### Date Conversion

The **last_review** column was converted to datetime format.

```python
df['last_review'] = pd.to_datetime(df['last_review'])
```

### Handling Missing Values

Missing values were filled with appropriate values.

* `reviews_per_month` → filled with **0**
* `last_review` → filled with **default date**
* `name` and `host_name` → filled with **"Unknown"**

---

### Removing Duplicates

Duplicate rows were removed to maintain data accuracy.

```python
df = df.drop_duplicates()
```

---

### Standardizing Text Data

Text columns were converted to lowercase and stripped of extra spaces.

Columns standardized:

* neighbourhood
* room_type
* neighbourhood_group

---

### Removing Price Outliers

Price outliers were removed using the **Interquartile Range (IQR) method**.

This helps eliminate extremely high or unrealistic listing prices that may distort the analysis.

---

## 5. Exploratory Data Analysis (EDA)

### Price Distribution

A histogram was used to analyze the distribution of Airbnb prices.

This helps understand how prices are spread across listings.

---

### Listings per Neighbourhood Group

A **count plot** was created to visualize the number of listings in each neighbourhood group.

---

### Average Price by Neighbourhood Group

The average listing price was calculated for each neighbourhood group.

This helps identify which areas are more expensive for Airbnb stays.

---

### Room Type Distribution

A count plot was used to analyze the distribution of room types such as:

* Entire home/apartment
* Private room
* Shared room

---

### Correlation Heatmap

A **correlation heatmap** was generated to analyze relationships between numerical variables in the dataset.

This visualization helps identify which variables are strongly related.

---

## Key Insights

* Airbnb listings are unevenly distributed across neighbourhood groups.
* Certain neighbourhoods have significantly higher average prices.
* Most listings fall within a moderate price range after removing outliers.
* Room type plays an important role in pricing and availability.

---

## Conclusion

This project demonstrates the importance of **data cleaning and exploratory data analysis** before performing advanced analytics or machine learning. Proper preprocessing helps ensure accurate insights and meaningful data visualization.

---

## Author

**Kaviya N**
Data Analytics Intern

---
