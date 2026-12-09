# Interview Preparation

## Technical Question 1
### Explain a LEFT JOIN.

A LEFT JOIN returns all records from the left table and matching records from the right table. If there is no match, NULL values are returned for the right table columns.

Example:

Customers LEFT JOIN Orders

All customers appear in the result, including those who have not placed orders.

---

## Technical Question 2
### How do you handle missing data?

I first identify missing values using data-profiling techniques. Depending on the situation, I may:

- Remove rows with excessive missing values
- Replace values using mean, median or mode
- Use business rules to fill missing information
- Investigate the source of missing data

---

## Technical Question 3
### Mean vs Median

Mean is the arithmetic average of values.

Median is the middle value after sorting data.

Median is preferred when data contains outliers because it is less affected by extreme values.

---

## Technical Question 4
### What is a p-value?

A p-value measures the strength of evidence against the null hypothesis.

A small p-value suggests that the observed result is unlikely to have occurred by chance and may be statistically significant.

---

## Technical Question 5
### How would you investigate a sudden drop in sales?

I would:

1. Validate the data.
2. Compare current and previous periods.
3. Segment sales by product, location and customer group.
4. Check operational factors such as stock shortages.
5. Review marketing and external market factors.
6. Form hypotheses and test them with additional analysis.

---

# Behavioural Question 1

## Tell me about a time you solved a difficult problem.

### Situation
During a healthcare analytics project, I worked with a large patient dataset containing missing values and inconsistent date formats.

### Task
My responsibility was to prepare clean and reliable data for analysis.

### Action
I performed data-quality checks, standardized formats, removed duplicates and validated the cleaned dataset using Python and SQL.

### Result
The cleaned dataset enabled accurate analysis and dashboard creation, leading to actionable recommendations for healthcare operations.

---

# Behavioural Question 2

## Tell me about a time you worked under pressure.

### Situation
While completing a capstone project, several deliverables had to be submitted within a limited time.

### Task
I needed to complete data cleaning, analysis, dashboard development and presentation preparation before the deadline.

### Action
I created a work schedule, prioritized tasks and reviewed progress daily.

### Result
All project requirements were completed and submitted successfully within the timeline.
