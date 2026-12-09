# Zomato  Exploratory Data Analysis(EDA)Project
## Project Overview
This project performs Exploratory Data Analysis (EDA) on a Zomato
restaurant dataset using Python. It examines restaurant categories,
customer votes, ratings, online-ordering and table-booking availability,
and approximate cost for two people.
## Objectives
- Inspect the dataset structure and summary statistics.
- Prepare ratings and column names for analysis.
- Check for missing values and duplicate records.
- Compare restaurant types by votes, count, average rating, and
  estimated cost.
- Explore ratings in relation to votes and online-ordering
  availability.
## Tools and Libraries
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
## Dataset
The supplied CSV contains 148 restaurant records and 7 columns:

  Column                          Description
  Restaurant Name               Restaurant name
Online_Order                  Online-order availability
Book_Table                    Table-booking availability
Rate                          Restaurant rating in x/5 format
Votes                         Number of customer votes
Approx_Cost(For Two People)   Approximate cost for two people
Listed_In(Type)               Restaurant category

The analysis is performed at restaurant-record level.
## Data Cleaning
- Converted ratings from text in x/5 format to numeric values.
- Standardized column names to lowercase.
- Renamed the approximate-cost column to approx_cost.
- Checked missing values and duplicate rows.
Data quality result: No missing values and no fully duplicated rows
were found in the 148 records.
Exploratory Data Analysis
The project investigates these questions using grouped summaries and
## visualizations:
1. How many customer votes has each restaurant type received?
2. How many restaurants offer table booking?
3. Which five restaurant records have the highest number of votes?
4. Is there a relationship between restaurant ratings and customer
   votes?
5. What is the average rating for each restaurant type?
6. Which restaurant type is most common in the dataset?
7. What ratings do restaurants most commonly receive?
8. Which restaurant type has the highest average cost for two people?
9. Do restaurants offering online ordering have higher ratings?
10. Which restaurant types have more records without online ordering?
## Key Findings
- Dining is the largest category, representing 110 of 148 records
  (74.3%).
- Dining restaurants received the highest total votes: 20,363.
- Table booking is available in 8 records (5.4%); 140 records (94.6%)
  do not offer it.
- Empire Restaurant has the highest vote count (4,884), followed by
  Meghana Foods (4,401). Onesta appears twice among the top five
  records.
- Ratings and votes have a moderate positive correlation
  (approximately 0.49); this association does not imply causation.
- The Other category has the highest average rating (approximately
  3.91/5).
- The overall mean rating is approximately 3.63, the median is
  3.7, and the most frequent rating is 3.8. Ratings range from
  2.6 to 4.6.
- Buffet has the highest average approximate cost for two people
  (671.43).
- Records with online ordering have a higher average rating (3.86)
  than records without online ordering (3.49).
- Dining has the most records without online ordering: 77.
## Conclusion
In this dataset, Dining is the most common restaurant category and has
the highest total customer votes, while Buffet has the highest average
approximate cost for two. The Other category has the highest mean
rating, although it contains relatively few records. Table booking is
uncommon, and online-ordering availability is associated with higher
ratings in this sample.

These findings describe only the 148 supplied records and should not
be generalized to all Zomato restaurants.

---

# Author
Reshma A
