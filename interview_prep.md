# Junior Data Analyst – Interview Preparation

## 1. Technical Interview Questions

### Question 1: What is the difference between INNER JOIN and LEFT JOIN in SQL?

**Answer:**

An INNER JOIN returns only records that have matching values in both tables.

A LEFT JOIN returns all records from the left table, including records that have no match in the right table. Where there is no match, the columns from the right table contain NULL values.

For example, if I wanted to list all customers and their orders, including customers who have never placed an order, I would use a LEFT JOIN.

### Question 2: How do you handle missing data in a dataset?

**Answer:**

First, I inspect the dataset to understand how much data is missing and which columns are affected. I then determine why the values are missing and how important those columns are to the analysis.

Depending on the situation, I may:
- Remove records if only a small number of observations are affected and removal is appropriate.
- Fill numerical missing values using the mean or median.
- Fill categorical missing values using the mode or an appropriate category such as "Unknown".
- Retain missing values where replacing them could introduce bias.

I also document the cleaning decisions to make the analysis transparent and reproducible.

### Question 3: When would you use the mean versus the median?

**Answer:**

The mean is the average of all values and is useful when the data is relatively balanced and has no extreme outliers.

The median is the middle value after sorting the data. It is more appropriate when the dataset contains extreme values or is highly skewed.

For example, when analysing employee salaries, the median may provide a better representation of a typical salary because a few very high salaries can distort the mean.

### Question 4: What is a p-value in statistical analysis?

**Answer:**

A p-value measures how compatible the observed results are with the null hypothesis, assuming that the null hypothesis is true.

A commonly used significance level is 0.05.

If the p-value is below 0.05, the result is considered statistically significant at that level, and we reject the null hypothesis. If it is above 0.05, we fail to reject the null hypothesis.

A p-value does not tell us the probability that the null hypothesis is true, nor does it measure the practical importance of a result.

### Question 5: Sales have suddenly dropped by 30%. How would you investigate?

**Answer:**

I would approach the problem systematically:

1. Verify the data to confirm that the decline is not caused by missing records, incorrect entries, or a reporting issue.
2. Compare sales with previous periods to identify when the decline started.
3. Break down the data by branch, product, region, sales channel, and customer segment.
4. Investigate possible causes such as stock shortages, pricing changes, reduced demand, competition, or operational challenges.
5. Use visualisations to identify patterns and unusual changes.
6. Summarise the findings and recommend practical actions to management.

I would avoid making conclusions before checking the data and identifying the likely cause.

---

## 2. Behavioural Interview Questions – STAR Method

### Story 1: Describe a time you solved a technical problem.

**Situation:** In my role at Edmart Systems (U) Limited, I have been involved in technical assignments involving computer networks, CCTV systems, and access-control solutions.

**Task:** My responsibility has been to help ensure that the systems are installed, configured, and functioning as expected.

**Action:** I approach technical challenges systematically by checking the configuration, inspecting the relevant connections and devices, identifying the likely cause, and testing possible solutions. I also communicate with colleagues when an issue requires additional technical support.

**Result:** This approach helps me troubleshoot problems methodically, reduce unnecessary guesswork, and support the successful delivery of technical assignments.

### Story 2: Describe a time you demonstrated responsibility and teamwork.

**Situation:** At Edmart Systems, I support different technical and administrative responsibilities, including network-related work and office operations.

**Task:** I have had to maintain continuity of work when colleagues or senior team members are unavailable.

**Action:** I take responsibility for assigned duties, organise priorities, communicate with relevant colleagues, and handle tasks within my level of competence. Where a matter requires additional authority or expertise, I seek the appropriate support.

**Result:** I have developed stronger teamwork, communication, adaptability, and problem-solving skills while contributing to the smooth running of the organisation.

---

## 3. Additional Interview Preparation

### My Data Analytics Project Experience

**PesaPap Growth Analytics**
- Analysed 12,000 mobile-money transaction records.
- Identified 8,263 valid transactions and 3,737 invalid transactions.
- Used SQL to develop nine analytical queries.
- Applied Python, Pandas, and data visualisation techniques.

**Duka Sales Analysis**
- Worked with 1,000 simulated retail sales records.
- Explored sales performance across branches and channels.
- Used Python and Pandas for data exploration and summarisation.

**Student Performance Analysis**
- Conducted univariate, bivariate, and multivariate analysis.
- Examined relationships between student performance variables.
- Prepared findings for a board-style report.

### Questions I Can Ask the Interviewer

1. What types of datasets does the data analytics team work with most frequently?
2. Which tools and technologies does the organisation use for data analysis and reporting?
3. What would success look like for someone in this role during the first three months?

### Final Preparation Checklist

- [ ] Practise explaining SQL JOINs using a simple example.
- [ ] Revise data cleaning and missing-value handling.
- [ ] Understand mean, median, and p-values.
- [ ] Practise explaining the PesaPap, Duka, and Student Performance projects.
- [ ] Practise both STAR stories using genuine examples.
- [ ] Prepare questions to ask the interviewer.
