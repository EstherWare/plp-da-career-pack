# Interview Preparation

## Technical questions

### 1. Explain a LEFT JOIN.

A `LEFT JOIN` returns every row from the left table and the matching rows from the right table. If there is no match, the right-side columns are `NULL`. For example, joining `customers` to `orders` this way keeps customers who have never placed an order:

```sql
SELECT c.customer_id, o.order_id
FROM customers AS c
LEFT JOIN orders AS o
  ON o.customer_id = c.customer_id;
```

### 2. How do you handle missing data?

I first measure how much is missing, which fields and groups it affects, and whether the missingness has a pattern. I check the source and business meaning before choosing a treatment: keep it as unknown, correct it from a trusted source, impute it with a justified method, or exclude affected records from a specific calculation. I document the choice and compare results with and without imputation so the denominator and impact remain clear.

### 3. What is the difference between the mean and median?

The mean is the sum of values divided by their count; the median is the middle value after sorting. The mean uses every value and is sensitive to extreme values. The median is more robust to skew and outliers, so I would often report it for skewed measures such as transaction amounts, alongside the mean when both are useful.

### 4. What does a p-value mean?

A p-value is the probability, assuming the null hypothesis and the test assumptions are true, of observing a result at least as extreme as the one measured. It is not the probability that the null hypothesis is true, nor does it measure practical importance. In my PesaPap analysis, the chi-square test gave p=0.0052 for the conversion difference; I would interpret that with the confidence interval, assignment-balance check and experiment design rather than by itself.

### 5. How would you investigate a sudden drop in sales?

First I would confirm that the drop is real by checking date coverage, duplicates, late-arriving records, currency and metric definitions. Then I would compare equivalent periods and decompose revenue into order volume, average order value and price/discount effects. I would segment by product, branch, channel and customer, check stockouts and operational changes, and compare with seasonality or campaign timing. I would test the strongest explanations against the underlying data and report both the size of the effect and the remaining uncertainty.

## Behavioural questions

### 1. Tell me about a time you solved a difficult problem. (STAR)

**Situation:** In the PLP Duka sales and mobile-money agent engagement, the generated agent extract contained 612 transaction rows, including repeated transaction IDs, inconsistent values and records for unknown agents.

**Task:** I needed to prepare a reliable analysis table without silently losing transactions that required governance review.

**Action:** I built a Python and pandas cleaning pipeline to standardise transaction types, parse amounts and dates, remove duplicate transaction IDs, impute invalid amounts with the valid-value median, flag IQR outliers and left-merge agent counties. I retained unmatched agents with a missing county so they remained visible for follow-up.

**Result:** The deduplication left 600 unique transactions, and the output preserved unknown-agent rows for review instead of dropping them. The pipeline and notebook make the cleaning steps reproducible.

### 2. Tell me about a time you worked under pressure. (STAR)

**Situation:** During my healthcare analytics capstone, I had a limited project period to deliver data preparation, analysis and stakeholder-facing outputs from a 17,498-row simulated patient-visit dataset.

**Task:** I needed to complete the analysis and communicate results while avoiding misleading length-of-stay calculations from invalid dates.

**Action:** I organised the work into data-quality review, analysis and reporting. I documented the 4,382 reversed discharge-date records, excluded them only from length-of-stay calculations, and used the remaining 13,116 valid records for that measure before preparing the SQL analysis and project reports.

**Result:** I completed the capstone deliverables and reported a mean length of stay of 282.8 days with its valid-record denominator, alongside the data-quality limitation. This kept the result interpretable rather than hiding the invalid dates.
