# Junior Data Analyst – Interview Preparation

**Candidate:** Opolot Nelson  
**Career Focus:** Junior Data Analyst

---

# 1. Technical Interview Questions and Answers

## Question 1: What is the difference between INNER JOIN and LEFT JOIN in SQL?

**Answer:**

An INNER JOIN returns only records that have matching values in both tables.

A LEFT JOIN returns all records from the left table, including records that do not have a matching value in the right table. Where there is no match, SQL returns NULL for the columns from the right table.

For example, consider two database tables:

**Customers**

| customer_id | customer_name |
|---|---|
| 1 | John |
| 2 | Mary |
| 3 | Peter |

**Orders**

| order_id | customer_id | amount |
|---|---|---|
| 101 | 1 | 50000 |
| 102 | 2 | 75000 |

### INNER JOIN example

```sql
SELECT
    Customers.customer_name,
    Orders.order_id,
    Orders.amount
FROM Customers
INNER JOIN Orders
    ON Customers.customer_id = Orders.customer_id;
```

**Expected result:**

| customer_name | order_id | amount |
|---|---|---|
| John | 101 | 50000 |
| Mary | 102 | 75000 |

Peter is excluded because he has no matching order.

### LEFT JOIN example

```sql
SELECT
    Customers.customer_name,
    Orders.order_id,
    Orders.amount
FROM Customers
LEFT JOIN Orders
    ON Customers.customer_id = Orders.customer_id;
```

**Expected result:**

| customer_name | order_id | amount |
|---|---|---|
| John | 101 | 50000 |
| Mary | 102 | 75000 |
| Peter | NULL | NULL |

Peter is included because a LEFT JOIN preserves all records from the left table.

**Business application:**

If I am analysing customer purchasing behaviour, I would use a LEFT JOIN to identify customers who have not placed any orders. This information could help a business identify inactive customers and develop customer-retention strategies.

The main difference is that INNER JOIN returns matching records only, while LEFT JOIN preserves all records from the left table.

---

## Question 2: How do you handle missing data in a dataset?

**Answer:**

I handle missing data by first inspecting the dataset to understand how much information is missing, which columns are affected, and whether the missing values could affect the analysis.

Using Python and Pandas, I can identify missing values as follows:

```python
import pandas as pd

# Check the number of missing values in each column
df.isnull().sum()

# Check the percentage of missing values
(df.isnull().mean() * 100).round(2)
```

After identifying missing values, I select an appropriate treatment depending on the nature of the data.

My approach includes:

1. **Removing records:** If only a small number of records are missing important information and removing them will not introduce significant bias.
2. **Using the mean:** For numerical data that is reasonably symmetrical and does not contain extreme outliers.
3. **Using the median:** For numerical data that is skewed or contains extreme values.
4. **Using the mode:** For categorical data where replacing missing values with the most frequent category is appropriate.
5. **Using an Unknown category:** Where missing categorical information should be retained rather than discarded.
6. **Leaving values missing:** When filling them could introduce misleading assumptions or bias.

Example of filling missing numerical values using the median:

```python
df["age"] = df["age"].fillna(df["age"].median())
```

Example of filling missing categorical values using the mode:

```python
df["department"] = df["department"].fillna(
    df["department"].mode()[0]
)
```

After cleaning, I check the dataset again to confirm that the treatment was successful.

I also document the cleaning decisions to make the analysis transparent and reproducible.

---

## Question 3: When would you use the mean versus the median?

**Answer:**

The mean and median are both measures of central tendency, but they are useful in different situations.

**Mean:** The mean is calculated by adding all values and dividing by the number of observations. It is useful when the data is relatively balanced and does not contain extreme outliers.

**Median:** The median is the middle value after arranging the observations in ascending or descending order. It is more appropriate when the dataset is skewed or contains extreme values.

For example, consider the following monthly salaries:

UGX 500,000; UGX 600,000; UGX 700,000; UGX 800,000; UGX 5,000,000.

The mean is:

\[
\frac{500,000+600,000+700,000+800,000+5,000,000}{5}
= 1,520,000
\]

The median is UGX 700,000.

The mean is higher because the UGX 5,000,000 salary significantly affects the average.

In this situation, I would use the median to represent a more typical salary.

**In summary:** I use the mean when the data is reasonably balanced and the median when extreme values or skewness could distort the average.

---

## Question 4: What is a p-value in statistical analysis?

**Answer:**

A p-value is a statistical measure used in hypothesis testing. It tells us how likely it would be to observe results at least as extreme as those obtained, assuming that the null hypothesis is true.

In hypothesis testing, I normally work with two hypotheses:

- **Null hypothesis (H₀):** There is no statistically significant difference or relationship.
- **Alternative hypothesis (H₁):** There is a statistically significant difference or relationship.

A commonly used significance level is 0.05.

For example:

Suppose a business introduces a new marketing campaign and wants to determine whether it has significantly increased sales.

The hypotheses could be:

- H₀: The marketing campaign has not significantly increased sales.
- H₁: The marketing campaign has significantly increased sales.

If the statistical test produces a p-value of 0.03, and the significance level is 0.05, I would reject the null hypothesis because 0.03 is less than 0.05.

If the p-value is 0.08, I would fail to reject the null hypothesis because 0.08 is greater than 0.05.

However, failing to reject the null hypothesis does not prove that there is no effect.

A p-value does not tell us the probability that the null hypothesis is true. It also does not measure the practical importance of a result.

---

## Question 5: Sales have suddenly dropped by 30%. How would you investigate?

**Answer:**

I would investigate the decline systematically using data validation, exploratory data analysis, SQL, Python, and visualisation tools.

### Step 1: Verify the data

I would first confirm that the 30% decline is genuine and not caused by:

- Missing transaction records.
- Duplicate records.
- Incorrect sales entries.
- Changes in reporting periods.
- Data extraction or system errors.

### Step 2: Compare sales performance

I would compare current sales with previous periods to determine when the decline started and whether it is a sudden or gradual trend.

I would calculate the percentage change using:

\[
\text{Percentage Change} =
\frac{\text{Current Sales}-\text{Previous Sales}}
{\text{Previous Sales}}\times100
\]

### Step 3: Identify affected areas

I would break down the sales data by:

- Branch or location.
- Product category.
- Salesperson.
- Sales channel.
- Customer segment.
- Day, week, or month.

This would help determine whether the decline affects the entire business or specific areas.

### Step 4: Investigate possible causes

I would investigate factors such as:

- Stock shortages.
- Price changes.
- Reduced customer demand.
- Increased competition.
- Marketing changes.
- Operational challenges.
- Seasonal variations.

### Step 5: Visualise the findings

I would use Python libraries such as Matplotlib and Seaborn, or a dashboard tool such as Looker Studio, to create charts showing sales trends and comparisons.

### Step 6: Present recommendations

After identifying the likely causes, I would prepare a report explaining the findings and recommend appropriate actions to management.

For example, if the decline is concentrated in one branch and is associated with stock shortages, I would recommend investigating inventory management and improving product availability.

I would not assume the cause before examining the evidence.

---

# 2. Behavioural Interview Questions – STAR Method

The STAR method helps structure behavioural interview responses using four elements:

- **S – Situation:** Explain the circumstances.
- **T – Task:** Describe your responsibility.
- **A – Action:** Explain what you did.
- **R – Result:** Describe the outcome.

## Story 1: Describe a time you used analytical skills to solve a problem.

**Situation:**

During my PLP Data Analytics training, I worked on a PesaPap Growth Analytics project involving a dataset containing 12,000 mobile-money transaction records.

**Task:**

My responsibility was to analyse the transaction data, identify invalid records, prepare reliable data for analysis, and generate useful findings using SQL and Python.

**Action:**

I used Python and Pandas to inspect and analyse the dataset. I examined the transaction records, applied data validation and cleaning techniques, and used SQL to develop queries for analysing the data.

I also reviewed the results to distinguish valid transactions from invalid ones and organised the findings for reporting.

**Result:**

The analysis identified 8,263 valid transactions and 3,737 invalid transactions out of 12,000 records. I also developed nine SQL analytical queries.

The project strengthened my ability to work with structured datasets, clean data, use SQL, and communicate analytical findings.

## Story 2: Describe a time you demonstrated responsibility and teamwork.

**Situation:**

At Edmart Systems (U) Limited, I support network engineering, graphics design, and office administration responsibilities. There have been occasions when senior team members were unavailable.

**Task:**

I have had to help maintain continuity of work by handling assigned responsibilities and supporting other office operations within my competence.

**Action:**

When the senior network engineer is unavailable, I take responsibility for relevant network engineering duties. I have also supported HR administration when the Acting HR representative is absent.

I organise my work according to priority, communicate with colleagues, and seek guidance when a task requires additional authority or expertise.

**Result:**

These responsibilities have strengthened my adaptability, teamwork, communication, and ability to manage multiple responsibilities. They have also helped me become more confident in taking initiative and contributing to organisational operations.

---

# 3. My Data Analytics Project Experience

The following projects demonstrate my practical experience with data analysis, data cleaning, SQL, Python, reporting, and visualisation.

## Project 1: PesaPap Growth Analytics

**Objective:** Analyse mobile-money transaction records and identify valid and invalid transactions.

**Tools used:**

- Python.
- Pandas.
- SQL.
- Google Colab.
- Data visualisation.

**Key achievements:**

- Analysed 12,000 transaction records.
- Identified 8,263 valid transactions.
- Identified 3,737 invalid transactions.
- Developed nine SQL analytical queries.
- Applied data cleaning and analytical techniques.

**Skills demonstrated:** Data validation, data cleaning, SQL querying, exploratory analysis, and analytical reporting.

## Project 2: Duka Sales and Agent Data Analysis

**Objective:** Explore retail sales and agent-related datasets to understand sales performance and data patterns.

**Tools used:**

- Python.
- Pandas.
- Google Colab.
- Excel.
- Data visualisation.

**Key achievements:**

- Worked with 1,000 simulated retail sales records.
- Explored sales performance across different branches and sales channels.
- Prepared branch-level summaries.
- Applied data exploration and data-cleaning techniques.

**Skills demonstrated:** Data preparation, exploratory data analysis, grouping, aggregation, and reporting.

## Project 3: Student Performance Analysis and Board Reporting

**Objective:** Explore student performance data and communicate findings through a structured analytical report.

**Tools used:**

- Python.
- Pandas.
- Matplotlib.
- Seaborn.
- Google Colab.
- Looker Studio.

**Key achievements:**

- Conducted univariate, bivariate, and multivariate analysis.
- Examined relationships between student performance variables.
- Prepared a board-style analytical report.
- Developed visualisations to communicate findings.

**Skills demonstrated:** Exploratory data analysis, statistical interpretation, data visualisation, and reporting.

## Project 4: Rainfall Advisory Analysis

**Objective:** Analyse rainfall data and develop insights that support rainfall-based advisory decisions.

**Tools used:**

- Python.
- Pandas.
- Google Colab.
- Data visualisation.

**Skills demonstrated:** Data exploration, data analysis, interpretation of patterns, and communicating findings.

---

# 4. Questions I Can Ask the Interviewer

At the end of an interview, I can ask relevant questions to demonstrate interest in the role and the organisation.

1. What types of datasets does the data analytics team work with most frequently?
2. Which tools and technologies does the organisation use for data analysis and reporting?
3. What are the main expectations for someone joining this role during the first three months?
4. How does the organisation use data analysis to support business decisions?
5. Are there opportunities for professional development and further technical training?

---

# 5. Additional Interview Preparation

## My Technical Skills

I can discuss my practical knowledge and experience in:

- **Python:** Data manipulation and analysis.
- **Pandas:** Data cleaning, filtering, grouping, and aggregation.
- **NumPy:** Numerical operations and calculations.
- **SQL:** Querying, filtering, joining, and aggregating data.
- **Statistics:** Descriptive statistics and hypothesis testing.
- **Matplotlib and Seaborn:** Data visualisation.
- **Microsoft Excel:** Data organisation, analysis, and reporting.
- **Looker Studio:** Dashboard development and data presentation.
- **Google Colab and Jupyter Notebook:** Writing and executing analytical code.
- **GitHub:** Version control and presenting project work.

## How I Approach a Data Analytics Task

My general approach to an analytical task is:

1. Understand the business problem and the questions that need to be answered.
2. Obtain and inspect the relevant data.
3. Assess data quality and identify missing, duplicate, or inconsistent values.
4. Clean and prepare the data.
5. Conduct exploratory data analysis.
6. Apply appropriate statistical methods and analytical techniques.
7. Create visualisations to communicate patterns and findings.
8. Interpret the results in relation to the original business problem.
9. Present recommendations supported by evidence.
10. Document the process to make the work reproducible.

---

# 6. Mock Interview – Questions, Responses and Interviewer Feedback

**Practice interviewer:** Peninah  
**Candidate:** Opolot Nelson  
**Purpose:** Practice interview for a Junior Data Analyst position.


**Penina:**

Tell me about yourself and why you are interested in pursuing a career in data analytics.

**Nelson:**

I am a Computer Science graduate with an interest in technology and problem-solving. I became interested in data analytics because I realised that many businesses face challenges in making decisions without properly understanding their data.

I want to use my skills to help organisations analyse their data, identify patterns, and make better decisions. Through my PLP training, I have gained practical experience using Python, SQL, Excel, and data visualisation tools. I have also worked on projects such as PesaPap Growth Analytics, which have strengthened my analytical skills.

**Penina:**

That is a good introduction. You have explained your educational background, your motivation, and the practical skills you have developed. Continue building confidence when presenting your experience, and connect your technical skills to the value you can bring to an organisation.


## Question 2:

**Penina:**

Suppose you are given a dataset containing missing values. How would you handle them before conducting your analysis?

**Nelson:**

First, I would inspect the dataset to identify missing values using Pandas functions such as `isna().sum()` and `info()`.

I would then assess the amount of missing data and understand which columns are affected. Depending on the situation, I may remove records if the missing information is not essential, use the mean or median for numerical data, or use the mode or an Unknown category for categorical data.

I would also check for duplicates and validate the dataset after cleaning to ensure the data is reliable for analysis.

**Penina:**

Good approach. You have explained how to identify missing values and how to choose an appropriate treatment. Remember that the choice between mean and median depends on the distribution of the data and the presence of outliers. Also, avoid removing records without considering how that could affect the analysis.


## Question 3:

**Penina: Question**

Suppose you have a Customers table and a Transactions table. You want to retrieve all customers, including those who have not made any transactions. Which SQL JOIN would you use, and why?

**Nelson:**

I would use a LEFT JOIN because it returns all records from the left table, which in this case is the Customers table, and matching records from the Transactions table.

Customers without transactions would still appear in the results, but their transaction details would show NULL.

**Penina:**

Correct. You have identified the right JOIN and explained why it is appropriate. Always remember to specify which table is on the left side of the JOIN because that determines which records are preserved.


## Question 4:

**Penina:**

Suppose you are analysing employee salaries in a company. Most employees earn between UGX 1 million and UGX 3 million, but one executive earns UGX 30 million. Would you use the mean or median to represent the typical salary, and why?

**Nelson:**

I would use the median because it is less affected by extreme values or outliers.

In this case, most employees earn between UGX 1 million and UGX 3 million, while one executive earns UGX 30 million. That unusually high salary would significantly increase the mean, making it less representative of what most employees earn.

The median gives the middle salary and would better represent the typical employee's earnings.

**Penina:**

Excellent. You correctly identified the outlier and explained how it affects the mean. You also connected your choice of median to the business context.



## Question 5:

**Penina:**

A retail business reports that its sales have suddenly dropped by 30% compared to the previous month. As a Junior Data Analyst, how would you investigate this problem before recommending a solution?

**Nelson:**

First, I would verify the decline using SQL or Python and check the data for missing values, duplicate records, or incorrect entries.

Then I would break down the sales by product, branch, and sales channel to identify where the decline is happening. I would investigate possible causes such as stock shortages, price changes, reduced customer demand, or marketing challenges.

Finally, I would use tools such as Excel or Power BI to present the findings and recommend solutions based on the evidence.

**Penina:**

Good. You have followed a logical process, starting with data validation and moving to identifying affected areas and possible causes. Before making recommendations, ensure that your conclusions are supported by the findings.


## Question 6:.

**Penina:**

Tell me about a time you worked with other people to achieve a common goal. What was your responsibility, and how did you contribute?

**Nelson:**

During my time at university, I served as the TESDA Chairperson. I was responsible for coordinating team members, assigning responsibilities, and ensuring that activities were properly organised.

One challenge was managing members with different schedules and responsibilities. I encouraged communication, coordinated tasks, and worked with the team to ensure everyone understood their roles.

Through teamwork and proper coordination, we were able to work towards our objectives successfully. This experience improved my leadership, communication, and organisational skills.

**Penina:**

That is a relevant example. You have demonstrated leadership, coordination, and communication. When answering this type of question, make sure you clearly explain the outcome of the activity and what you personally contributed.


## Question 7:.

**Penina:**

Tell me about a challenge you encountered while working on a data analytics project. How did you handle it, and what did you learn?

**Nelson:**

During one of my data analytics projects, I encountered a dataset with missing values, duplicate records, and inconsistent information.

I first inspected the dataset using Python and Pandas to identify the problems. I then applied appropriate data-cleaning techniques, checked the records, and validated the dataset before continuing with the analysis.

I completed the analysis after addressing the data-quality issues. The experience taught me the importance of patience, problem-solving, data validation, and attention to detail when working with datasets.

**Penina:**

Good answer. You have explained the challenge, the steps you took, and what you learned. In a real interview, try to identify the specific project and give one concrete example of the data-quality issue you corrected.


---

# 7. Final Interview Preparation Checklist

- [ ] Explain the difference between INNER JOIN and LEFT JOIN.
- [ ] Write and explain basic SQL JOIN queries.
- [ ] Explain how to identify and handle missing data in Pandas.
- [ ] Explain when to use the mean and median.
- [ ] Explain the meaning of a p-value and statistical significance.
- [ ] Describe how to investigate a sudden sales decline.
- [ ] Explain the PesaPap Growth Analytics project and its results.
- [ ] Explain the Duka Sales Analysis project.
- [ ] Explain the Student Performance Analysis project.
- [ ] Practise both STAR behavioural stories using genuine examples.
- [ ] Prepare questions to ask the interviewer.
- [ ] Practise communicating technical findings in simple business language.
- [ ] Complete the actual 20-minute mock interview with a peer or mentor.
- [ ] Update the mock interview reflection using the actual interview date, feedback, and personal observations.

---

**End of Interview Preparation Document**
