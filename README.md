# 🍽️ Zomato Data Analysis – Exploratory Data Analysis (EDA)

## 📌 Project Overview
This project focuses on Exploratory Data Analysis (EDA) of a Zomato restaurant dataset using Python. The analysis explores restaurant categories, customer votes, ratings, online ordering, table booking, and approximate cost for two people.

## 🎯 Project Objectives
- Understand the structure of the dataset.
- Clean and prepare data for analysis.
- Identify missing values and duplicate records.
- Analyze restaurant categories, ratings, and customer votes.
- Explore online ordering and table booking availability.
- Compare average restaurant ratings and costs.

## 🛠️ Tools & Technologies
- **Python** – Data analysis
- **Jupyter Notebook** – Development environment
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization

## 📂 Dataset Overview
The dataset contains **148 records and 7 columns**.

| Column | Description |
|---|---|
| Restaurant Name | Name of the restaurant |
| Online_Order | Online ordering availability |
| Book_Table | Table booking availability |
| Rate | Restaurant rating |
| Votes | Number of customer votes |
| Approx_Cost | Approximate cost for two people |
| Listed_In(Type) | Restaurant category |

## 🧹 Data Cleaning
The following data-cleaning steps were performed:

- Converted restaurant ratings from text format (e.g., 4.1/5) into numeric values.
- Standardized column names to lowercase.
- Renamed the approximate cost column to `approx_cost`.
- Checked for missing values.
- Checked for duplicate records.

**Result:** No missing values or fully duplicated records were found.

## 📊 Exploratory Data Analysis (EDA)

The project explores the dataset through 10 analytical questions:

1. How many customer votes has each restaurant type received?
2. How many restaurants offer table booking?
3. Which five restaurants have the highest number of votes?
4. Is there a relationship between restaurant ratings and customer votes?
5. What is the average rating for each restaurant type?
6. Which restaurant type is most common in the dataset?
7. What ratings do restaurants most commonly receive?
8. Which restaurant type has the highest average cost for two people?
9. Do restaurants offering online ordering have higher ratings?
10. Which restaurant types have more records without online ordering?

## 💡 Key Findings

1. **Most Common Category:** Dining represents 74.3% of the dataset (110 out of 148 records).
2. **Customer Votes:** Dining restaurants received the highest total votes (20,363).
3. **Table Booking:** Only 8 restaurants (5.4%) offer table booking.
4. **Most Voted Restaurant:** Empire Restaurant leads with 4,884 votes.
5. **Rating & Votes:** Ratings and customer votes show a moderate positive correlation (approximately 0.49).
6. **Highest Average Rating:** The Other category has the highest average rating of 3.91/5.
7. **Overall Rating:** The average restaurant rating is approximately 3.63, with 3.8 as the most frequent rating.
8. **Highest Average Cost:** Buffet restaurants have the highest average cost for two people (671.43).
9. **Online Ordering:** Restaurants offering online ordering have a higher average rating (3.86) than those without it (3.49).
10. **Online Ordering Availability:** Dining has the highest number of records without online ordering (77).

## 📝 Conclusion

The analysis shows that Dining is the most common restaurant category and receives the highest total customer votes. Buffet restaurants have the highest average cost, while the Other category has the highest average rating.

Table booking is uncommon in the dataset, and restaurants offering online ordering show higher average ratings.

These findings describe the 148 supplied records and should not be generalized to all Zomato restaurants.

---

**Project Type:** Exploratory Data Analysis (EDA)  
**Domain:** Food & Restaurant Industry  
**Skills Demonstrated:** Python, Data Cleaning, Data Analysis, Data Visualization
