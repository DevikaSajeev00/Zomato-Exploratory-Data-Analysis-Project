# Zomato-Exploratory-Data-Analysis-Project

Project Overview

This project focuses on Exploratory Data Analysis (EDA) of Zomato restaurant data using Python. The analysis explores restaurant ratings, customer votes, online ordering, table booking, restaurant types, and approximate costs for two people.

Objectives

Analyze customer votes received by different restaurant types.

Identify restaurants with the highest number of votes.

Understand restaurant rating distributions.

Compare online and offline ordering patterns.

Analyze table booking availability.

Compare average ratings and costs across restaurant types.

Tools & Technologies

Python

Jupyter Notebook

Pandas

NumPy

Matplotlib

Seaborn

Dataset Description

The dataset contains 148 records and 7 columns.

The columns include:

Restaurant Name

Online_Order

Book_Table

Rate

Votes

Approx_Cost (For Two People)

Listed_In (Type)

Data Cleaning

The following data cleaning steps were performed:

Converted the Rate column from string/object to numeric (float) by removing /5.

Standardized column names into lowercase.

Renamed the cost column to approx_cost.

Checked for missing values.

Checked for duplicate records.

Data quality results:

Total records: 148

Missing values: 0

Duplicate records: 0

Exploratory Data Analysis

The following questions were explored:

How many customer votes has each restaurant type received?

How many restaurants offer table booking?

Which five restaurants have the highest number of votes?

Is there a relationship between restaurant ratings and customer votes?

What is the average rating for each restaurant type?

Which restaurant type has the highest number of records?

What ratings do restaurants most commonly receive?

Which restaurant type has the highest average cost for two people?

Which order mode (online or offline) gets better ratings?

Which restaurant types have more offline-ordering records?

Key Findings

Restaurant types: Dining has the highest number of records (110).

Customer votes: Dining received the highest total votes (20,363).

Table booking: Only 8 restaurants offer table booking, while 140 do not.

Top voted restaurant: Empire Restaurant received the highest votes (4,884).

Common rating: 3.8 is the most frequently occurring rating.

Average ratings: The 'other' restaurant category has the highest average rating (3.91).

Average cost: Buffet restaurants have the highest average cost for two people (approximately ₹671).

Online vs offline: Online-ordering restaurants have a higher median rating (3.9) compared to offline-ordering restaurants (3.4).

Offline ordering: Dining has the highest number of offline-ordering records (77).

Rating and votes: The correlation between ratings and votes is approximately 0.49, indicating a moderate positive relationship.

Conclusion

This project helped explore restaurant data and identify patterns in customer ratings, votes, ordering preferences, table booking, and costs.

Using Python libraries such as Pandas, Matplotlib, and Seaborn, different data analysis and visualization techniques were applied to understand the dataset and derive meaningful insights.

The project provided practical experience in data cleaning, exploratory data analysis, and data visualization.
