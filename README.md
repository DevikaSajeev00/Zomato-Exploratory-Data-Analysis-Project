# Zomato-Exploratory-Data-Analysis-Project

## Project Overview
This project focuses on Exploratory Data Analysis (EDA) of Zomato restaurant data using Python. The analysis explores restaurant ratings, customer votes, online ordering, table booking, restaurant types, and approximate costs for two people.

## Objectives
- Analyze customer votes received by different restaurant types.
- Identify restaurants with the highest number of votes.
- Understand restaurant rating distributions.
- Compare online and offline ordering patterns.
- Analyze table booking availability.
- Compare average ratings and costs across restaurant types.

## Tools & Technologies
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Dataset Description
The dataset contains **148 records and 7 columns**.

The columns include:
- Restaurant Name
- Online_Order
- Book_Table
- Rate
- Votes
- Approx_Cost (For Two People)
- Listed_In (Type)

## Data Cleaning
The following data cleaning steps were performed:

1. Converted the Rate column from string/object to numeric (float) by removing `/5`.
2. Standardized column names into lowercase.
3. Renamed the cost column to `approx_cost`.
4. Checked for missing values.
5. Checked for duplicate records.

**Data quality results:**
- Total records: 148
- Missing values: 0
- Duplicate records: 0

## Exploratory Data Analysis

The following questions were explored:

1. How many customer votes has each restaurant type received?
2. How many restaurants offer table booking?
3. Which five restaurants have the highest number of votes?
4. Is there a relationship between restaurant ratings and customer votes?
5. What is the average rating for each restaurant type?
6. Which restaurant type has the highest number of records?
7. What ratings do restaurants most commonly receive?
8. Which restaurant type has the highest average cost for two people?
9. Which order mode (online or offline) gets better ratings?
10. Which restaurant types have more offline-ordering records?

## Key Findings

- **Restaurant types:** Dining has the highest number of records (110).
- **Customer votes:** Dining received the highest total votes (20,363).
- **Table booking:** Only 8 restaurants offer table booking, while 140 do not.
- **Top voted restaurant:** Empire Restaurant received the highest votes (4,884).
- **Common rating:** 3.8 is the most frequently occurring rating.
- **Average ratings:** The 'other' restaurant category has the highest average rating (3.91).
- **Average cost:** Buffet restaurants have the highest average cost for two people (approximately ₹671).
- **Online vs offline:** Online-ordering restaurants have a higher median rating (3.9) compared to offline-ordering restaurants (3.4).
- **Offline ordering:** Dining has the highest number of offline-ordering records (77).
- **Rating and votes:** The correlation between ratings and votes is approximately 0.49, indicating a moderate positive relationship.

## Conclusion

This project helped explore restaurant data and identify patterns in customer ratings, votes, ordering preferences, table booking, and costs.

Using Python libraries such as Pandas, Matplotlib, and Seaborn, different data analysis and visualization techniques were applied to understand the dataset and derive meaningful insights.

data cleaning, exploratory data analysis, and data visualization.
