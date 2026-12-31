
# Zomato Exploratory Data Analysis (EDA) Project

## Project Overview

This project explores a Zomato restaurant dataset using Python. It
analyzes restaurant categories, customer votes, ratings, online-ordering
availability, table-booking availability, and approximate cost for two
people. Pandas is used to prepare and summarize the data, while
Matplotlib and Seaborn are used to visualize patterns.

## Objectives

-   Inspect the dataset structure and summary statistics.
-   Prepare rating values and column names for analysis.
-   Check for missing values and duplicate records.
-   Compare restaurant types by votes, record count, average rating, and
    estimated cost.
-   Explore the relationship between ratings, votes, and online-ordering
    availability.

## Tools and Libraries

-   Python
-   Jupyter Notebook
-   Pandas
-   NumPy
-   Matplotlib
-   Seaborn

## Dataset

The supplied CSV contains **148 restaurant records and 7 columns**.

  -----------------------------------------------------------------------
  Column                              Description
  ----------------------------------- -----------------------------------
  `restaurant name`                   Restaurant name

  `online_order`                      Online-order availability

  `book_table`                        Table-booking availability

  `rate`                              Restaurant rating, converted from
                                      `x/5` text to a numeric value

  `votes`                             Number of customer votes

  `approx_cost`                       Approximate cost for two people

  `listed_in(type)`                   Restaurant category
  -----------------------------------------------------------------------

The analysis is performed at the restaurant-record level.

## Data Cleaning

-   Converted ratings from text in `x/5` format to numeric
    floating-point values.
-   Standardized column names to lowercase.
-   Renamed `approx_cost(for two people)` to `approx_cost`.
-   Checked missing values and duplicate rows.
-   The dataset contained **no missing values and no fully duplicated
    rows**.

## Exploratory Data Analysis

The project addresses the following 10 questions using grouped summaries
and visualizations:

1.  How many customer votes has each restaurant type received?
2.  How many restaurants offer table booking?
3.  Which five restaurants have the highest number of votes?
4.  Is there a relationship between restaurant ratings and customer
    votes?
5.  What is the average rating for each restaurant type?
6.  Which restaurant type is most common in the dataset?
7.  What ratings do restaurants most commonly receive?
8.  Which restaurant type has the highest average cost for two people?
9.  Do restaurants offering online ordering have higher ratings?
10. Which restaurant types have more records without online ordering?

## Key Findings

-   **Dining** is the most common category, representing 110 of 148
    records (74.3%).
-   Dining received the highest total customer votes, with **20,363**.
-   Table booking is uncommon: **8 records (5.4%)** offer it, while
    **140 (94.6%)** do not.
-   **Empire Restaurant** has the highest vote count (4,884), followed
    by **Meghana Foods** (4,401). Onesta appears twice among the top
    five records.
-   Ratings and votes have a moderate positive correlation (**r ≈
    0.49**); this association does not imply causation.
-   The **other** category has the highest average rating (**3.91**),
    followed by Buffet (3.84), Cafes (3.77), and Dining (3.57).
-   The overall mean rating is **3.63**, the median is **3.7**, and the
    mode is **3.8**. Observed ratings range from 2.6 to 4.6.
-   **Buffet** has the highest average approximate cost for two
    (**671.43**), followed by other (668.75), Cafes (545.65), and Dining
    (357.27).
-   Records offering online ordering have a higher average rating
    (**3.86**) than records without online ordering (**3.49**).
-   Dining has the most records without online ordering, with **77**
    records marked `No`.

## Conclusion

The analysis shows that Dining is the largest category and has the
highest total votes, while Buffet has the highest average cost for two.
The other category has the highest mean rating but includes few records.
Table booking is uncommon, and online-ordering availability is
associated with higher ratings in this sample.

These findings describe the **148 supplied records** and should not be
generalized to all Zomato restaurants.

## Author
Ghanshyam Kale

