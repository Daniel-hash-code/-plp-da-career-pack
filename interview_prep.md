# Junior Data Analyst Interview Preparation

## Part 1: Technical Interview Questions

### 1. What is the difference between an INNER JOIN and a LEFT JOIN?

An `INNER JOIN` returns only records that have matching values in both tables.

A `LEFT JOIN` returns every record from the left table, including records without a match in the right table. Where there is no match, the right-table columns contain `NULL`.

For example, when analysing customers and transactions, a LEFT JOIN helps identify customers who have not made any transactions.

### 2. How would you handle missing data in a dataset?

I would first identify missing values using tools such as `pandas` with `isnull()` and `isna()`.

I would then investigate why the values are missing and determine the appropriate treatment:

- Remove rows or columns when the missing information is insignificant and removal is justified.
- Use the mean for suitable numerical data without significant skew.
- Use the median when numerical data is skewed or contains outliers.
- Use the mode for suitable categorical data.
- Use a specific category such as "Unknown" where appropriate.

I would document the changes and verify that the treatment does not introduce misleading results.

### 3. What is the difference between the mean and median?

The mean is the sum of all values divided by the number of observations.

The median is the middle value after arranging observations in ascending or descending order.

The mean is affected by extreme values, while the median is more resistant to outliers.

For example, when analysing customer spending, the median may better represent a typical customer if a few customers spend exceptionally large amounts.

### 4. What is a p-value, and how do you interpret it?

A p-value measures how compatible the observed data is with a specified null hypothesis, assuming that the null hypothesis is true.

A small p-value provides evidence against the null hypothesis.

Using a significance level of 0.05:

- If p-value is below 0.05, I would reject the null hypothesis.
- If p-value is equal to or above 0.05, I would fail to reject the null hypothesis.

A p-value does not measure the probability that the null hypothesis is true, nor does it establish practical importance. I would also consider effect size, confidence intervals, sample size and the study design.

### 5. Sales have dropped by 20% this month. How would you investigate?

I would approach the problem systematically:

1. **Validate the data:** Check for missing records, duplicates, incorrect dates and reporting errors.
2. **Compare periods:** Compare the current month with the previous month and the same month in the previous year where available.
3. **Segment the data:** Analyse sales by product, location, customer segment and sales channel.
4. **Investigate possible causes:** Examine pricing changes, stock availability, marketing campaigns, customer behaviour and seasonal patterns.
5. **Identify the main contributors:** Determine which segments account for the largest decline.
6. **Communicate findings:** Present the evidence through charts and a concise report, then recommend actions supported by the analysis.

I would avoid assuming the cause before examining the data.

---

## Part 2: Behavioural Interview Questions — STAR Method

### Story 1: Solving a Data Cleaning Challenge

**Situation:** During my PLP Data Science training, I worked on a retail sales and mobile-money agent data analysis assignment involving datasets that required cleaning before analysis.

**Task:** I needed to prepare the data for reliable analysis by addressing data quality issues and ensuring that records could be used for meaningful summaries.

**Action:** I used Python and pandas to inspect the datasets, identify missing values, duplicates, inconsistent categories and data-type issues, and apply appropriate cleaning steps. I also worked on matching agent records and validating the cleaned data.

**Result:** I developed a reusable data-cleaning workflow and prepared the datasets for further analysis. The experience strengthened my understanding of data quality, validation and reproducible analysis.

### Story 2: Teamwork and Communication

**Situation:** Through my involvement in a church media team, I have participated in photography, videography, graphic design and livestreaming during church activities and events.

**Task:** I needed to contribute to the team's media responsibilities and help ensure that event content was captured and communicated effectively.

**Action:** I collaborated with other team members, carried out assigned media responsibilities, paid attention to the quality of the content and supported livestreaming activities.

**Result:** I contributed to the team's event coverage and developed practical teamwork, communication, coordination and attention-to-detail skills.

---

## Preparation Reminder

Before the interview:

- Practise explaining each technical concept without reading the answer.
- Be ready to write a simple SQL JOIN query.
- Practise identifying and handling missing values using pandas.
- Explain your actual contribution to the PesaPap capstone.
- Prepare to discuss one challenge you faced and how you addressed it.
- Keep behavioural answers structured using Situation, Task, Action and Result.

