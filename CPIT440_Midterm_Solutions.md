# CPIT-440 Data Mining & Warehousing — Midterm Exam Solutions (SS-2025)

---

## Question 1 (4 marks) — Multiple Choice

**1.** Which of the following is an essential process in which the intelligent methods are applied to extract data patterns?

**Answer: B. Data Mining**

Data mining is the process of discovering patterns, correlations, and anomalies within large data sets using intelligent methods (statistical, mathematical, and computational techniques).

---

**2.** Data Matrix, Document Data and Transaction Data are examples of which type of data set?

**Answer: B. Record**

Record-based data consists of a collection of records, each of which consists of a fixed set of data fields (attributes). Data matrices, document data, and transaction data are all structured as collections of records.

---

**3.** What are the functions of Data Mining?

**Answer: D. All of the above**

Data mining encompasses association and correlational analysis, classification, prediction, characterization, cluster analysis, and evolution analysis. All listed options are valid functions of data mining.

---

**4.** Which of the following is used as the first step in the knowledge discovery process?

**Answer: B. Data cleaning**

In the KDD (Knowledge Discovery in Databases) process, data cleaning is the first preprocessing step where noise, inconsistencies, and errors are removed from the data before further processing.

---

**5.** Data objects with characteristics that are considerably different than most of the other data objects in the data set refers to:

**Answer: B. Outliers**

Outliers are data points that differ significantly from other observations. They lie at an abnormal distance from other values in the data set.

---

**6.** Spatial Data, Temporal Data, Sequential Data, and Genetic Sequence are examples of which type of data set?

**Answer: D. Ordered**

These data types have an inherent ordering (spatial position, time sequence, etc.), making them ordered data sets.

---

**7.** An employer wishes to reach a certain level of savings before retirement. Is this related to which data mining task?

**Answer: B. Regression**

This involves predicting a continuous numerical value (savings amount), which is a regression task. The goal is to predict a target value based on attributes like income, time to retirement, etc.

---

**8.** What is the disadvantage of using histograms to estimate the density of an attribute?

**Answer: A. Bin boundaries can be placed at unfortunate locations, causing empty bins, or too full bins.**

The main disadvantage of histograms is sensitivity to bin placement. Poorly chosen bin boundaries can misrepresent the underlying distribution by creating bins that are either empty or overfull.

---

## Question 2 (5 marks) — OLAP Operations

### 1. Roll Up Operation
Roll up (also called drill-up or aggregation) performs aggregation on a data cube by climbing up a concept hierarchy or by reducing a dimension. It summarizes data by moving from a lower level to a higher level of abstraction.

**Example:** Rolling up sales data from the "city" level to the "country" level. Instead of seeing sales for each city, you see total sales per country.

### 2. Drill Down Operation
Drill down is the reverse of roll up. It navigates from less detailed data to more detailed data by stepping down a concept hierarchy or introducing an additional dimension.

**Example:** Drilling down sales data from "quarter" to "month" — instead of seeing Q1 total sales, you see January, February, and March sales individually.

### 3. Slice Operation
Slice performs a selection on one dimension of the given cube, resulting in a sub-cube (one specific value for one dimension). It is like cutting a single "slice" from the cube.

**Example:** Selecting only data where `Time = "Q1 2025"` — this gives a 2D slice showing all products across all locations for Q1 2025 only.

### 4. Dice Operation
Dice selects a sub-cube by performing a selection on two or more dimensions. It defines a sub-cube by specifying specific values for multiple dimensions.

**Example:** Selecting data where `Time = "Q1" OR "Q2"`, `Location = "Jeddah" OR "Riyadh"`, and `Product = "Electronics"` — this gives a smaller sub-cube from the original cube.

### 5. Pivot Operation
Pivot (also called rotate) rotates the data axes of the cube to provide an alternative presentation/view of the data. It reorganizes the multidimensional data, swapping rows and columns.

**Example:** A table showing products as rows and time as columns can be pivoted to show time as rows and products as columns, providing a different perspective on the same data.

---

## Question 3 (7 marks) — Descriptive Statistics

**Data set:** 10, 12, 8, 10, 15, 14, 10

**Sorted data:** 8, 10, 10, 10, 12, 14, 15

*n = 7*

### 1. Mean

Mean = (Sum of all values) / n

Mean = (10 + 12 + 8 + 10 + 15 + 14 + 10) / 7

Mean = 79 / 7

**Mean = 11.29 (approximately)**

### 2. Median

The sorted data is: 8, 10, 10, **10**, 12, 14, 15

Since n = 7 (odd), the median is the middle value, which is the 4th value.

Median position = (n + 1) / 2 = (7 + 1) / 2 = 4th value

**Median = 10**

### 3. Mode

The mode is the value that appears most frequently.

- 8 appears 1 time
- 10 appears 3 times
- 12 appears 1 time
- 14 appears 1 time
- 15 appears 1 time

**Mode = 10** (appears 3 times)

### 4. Range

Range = Maximum value - Minimum value

Range = 15 - 8

**Range = 7**

### 5. Quartiles

Sorted data: 8, 10, 10, 10, 12, 14, 15

**Q2 (Median) = 10** (the 4th value)

**Q1 (First Quartile):** Median of the lower half (8, 10, 10)
Q1 = 10

**Q3 (Third Quartile):** Median of the upper half (12, 14, 15)
Q3 = 14

**Q1 = 10, Q2 = 10, Q3 = 14**

### 6. Inter-Quartile Range (IQR)

IQR = Q3 - Q1

IQR = 14 - 10

**IQR = 4**

### 7. Five-Number Summary

The five-number summary consists of: Minimum, Q1, Median, Q3, Maximum

| Statistic | Value |
|-----------|-------|
| Minimum   | 8     |
| Q1        | 10    |
| Median    | 10    |
| Q3        | 14    |
| Maximum   | 15    |

**Five-Number Summary: (8, 10, 10, 14, 15)**

---

## Question 4 (4 marks) — Distance Measures

**O1 = (7, 1, 42, 11)**
**O2 = (20, 0, 36, 8)**

### 1. Euclidean Distance

The Euclidean distance formula:

d(O1, O2) = sqrt( (x1-y1)^2 + (x2-y2)^2 + (x3-y3)^2 + (x4-y4)^2 )

d = sqrt( (7-20)^2 + (1-0)^2 + (42-36)^2 + (11-8)^2 )

d = sqrt( (-13)^2 + (1)^2 + (6)^2 + (3)^2 )

d = sqrt( 169 + 1 + 36 + 9 )

d = sqrt(215)

**Euclidean Distance = sqrt(215) ≈ 14.67**

### 2. Manhattan Distance

The Manhattan distance formula:

d(O1, O2) = |x1-y1| + |x2-y2| + |x3-y3| + |x4-y4|

d = |7-20| + |1-0| + |42-36| + |11-8|

d = |-13| + |1| + |6| + |3|

d = 13 + 1 + 6 + 3

**Manhattan Distance = 23**

---

## Question 5 (7 marks) — Chi-Square Test of Independence

### Given Data:

|          | Bachelors | Masters | Total |
|----------|-----------|---------|-------|
| Female   | 54        | 46      | 100   |
| Male     | 44        | 53      | 97    |
| **Total**| **98**    | **99**  | **197** |

**Hypothesis (H0):** Education level and gender are independent.

**Significance level:** α = 0.001

**Critical value:** χ² = 10.828 (for 1 degree of freedom)

### Step 1: Calculate Expected Values

Expected value formula: E = (Row Total × Column Total) / Grand Total

**E(Female, Bachelors)** = (100 × 98) / 197 = 9800 / 197 = **49.75**

**E(Female, Masters)** = (100 × 99) / 197 = 9900 / 197 = **50.25**

**E(Male, Bachelors)** = (97 × 98) / 197 = 9506 / 197 = **48.25**

**E(Male, Masters)** = (97 × 99) / 197 = 9603 / 197 = **48.75**

### Expected Values Table:

|          | Bachelors | Masters |
|----------|-----------|---------|
| Female   | 49.75     | 50.25   |
| Male     | 48.25     | 48.75   |

### Step 2: Compute Chi-Square Statistic

χ² = Σ [(O - E)² / E]

| Cell               | O   | E     | O - E  | (O-E)² | (O-E)²/E |
|--------------------|-----|-------|--------|--------|-----------|
| Female, Bachelors  | 54  | 49.75 | 4.25   | 18.0625| 0.3631    |
| Female, Masters    | 46  | 50.25 | -4.25  | 18.0625| 0.3596    |
| Male, Bachelors    | 44  | 48.25 | -4.25  | 18.0625| 0.3744    |
| Male, Masters      | 53  | 48.75 | 4.25   | 18.0625| 0.3705    |

**χ² = 0.3631 + 0.3596 + 0.3744 + 0.3705 = 1.4676**

### Step 3: Decision

χ² calculated = **1.4676**

χ² critical = **10.828** (at α = 0.001, df = 1)

Since **1.4676 < 10.828**, the calculated chi-square value is **less than** the critical value.

### Conclusion:

**We ACCEPT the null hypothesis (H0).** At the 0.001 significance level, there is **not enough evidence** to reject the hypothesis that gender and education level are independent. Therefore, gender and education level are **statistically independent**.

---

## Question 6 (3 marks) — Frequent Itemset Mining

### Part 1: Frequent Item Sets of size 2 with minimum support of 60%

**Transactions:**
- T1 = {Nike, Under Armour, Puma}
- T2 = {Puma, New Balance}
- T3 = {Adidas, Nike}
- T4 = {Under Armour, Puma, Adidas, New Balance, Nike}
- T5 = {Adidas, Puma, Nike}

Total transactions = 5. Minimum support = 60% = 3/5 transactions.

**Step 1: Count individual item support:**
| Item | Transactions | Count |
|------|-------------|-------|
| Nike | T1, T3, T4, T5 | 4 |
| Under Armour | T1, T4 | 2 |
| Puma | T1, T2, T4, T5 | 4 |
| New Balance | T2, T4 | 2 |
| Adidas | T3, T4, T5 | 3 |

Frequent items (count >= 3): Nike (4), Puma (4), Adidas (3)

**Step 2: Count pairs (size 2 itemsets):**

| Pair | Transactions | Count | Support |
|------|-------------|-------|---------|
| {Nike, Puma} | T1, T4, T5 | 3 | 60% |
| {Nike, Adidas} | T3, T4, T5 | 3 | 60% |
| {Puma, Adidas} | T4, T5 | 2 | 40% |

**Frequent itemsets of size 2 with support >= 60%:**
- **{Nike, Puma}** — support = 3/5 = 60%
- **{Nike, Adidas}** — support = 3/5 = 60%

---

### Part 2: Compute the confidence of {Keyboard, Mouse} → (Keyboard → Mouse)

**Transactions:**
- T1: {Desktop, Mouse, Keyboard, Monitor}
- T2: {Laptop, Keyboard}
- T3: {Keyboard, Mouse, Monitor}
- T4: {Desktop, Monitor}
- T5: {Laptop, Keyboard, Mouse}

**Confidence({Keyboard} → {Mouse})** = Support({Keyboard, Mouse}) / Support({Keyboard})

Transactions containing **Keyboard**: T1, T2, T3, T5 → count = 4

Transactions containing **{Keyboard, Mouse}**: T1, T3, T5 → count = 3

**Confidence = 3/4 = 75%**

---

### Part 3: Find itemset(s) of size 2 with support of 33% and confidence of 100%

**Transactions:**
- T1 = {tree, cup, paper}
- T2 = {book, tomato, pen}
- T3 = {pen, book, tree}
- T4 = {tomato, pen, cup}
- T5 = {tree, paper, book}
- T6 = {pen, book}

Total transactions = 6. Minimum support = 33% = 2/6 transactions.

**Step 1: Count all item pairs that appear together (with count >= 2):**

| Pair | Transactions | Count | Support |
|------|-------------|-------|---------|
| {tree, cup} | T1 | 1 | 16.7% |
| {tree, paper} | T1, T5 | 2 | 33.3% |
| {tree, book} | T3, T5 | 2 | 33.3% |
| {cup, paper} | T1 | 1 | 16.7% |
| {book, tomato} | T2 | 1 | 16.7% |
| {book, pen} | T2, T3, T6 | 3 | 50% |
| {tomato, pen} | T2, T4 | 2 | 33.3% |
| {pen, cup} | T4 | 1 | 16.7% |
| {tomato, cup} | T4 | 1 | 16.7% |
| {tree, pen} | T3 | 1 | 16.7% |

**Pairs with support >= 33%:** {tree, paper}, {tree, book}, {book, pen}, {tomato, pen}

**Step 2: Check confidence = 100% for each pair (both directions):**

**{tomato → pen}:**
- Support({tomato}) = T2, T4 = 2
- Support({tomato, pen}) = 2
- Confidence = 2/2 = **100%** ✓

**{pen → tomato}:**
- Support({pen}) = T2, T3, T4, T6 = 4
- Confidence = 2/4 = 50% ✗

**{tree → paper}:**
- Support({tree}) = T1, T3, T5 = 3
- Confidence = 2/3 = 66.7% ✗

**{paper → tree}:**
- Support({paper}) = T1, T5 = 2
- Confidence = 2/2 = **100%** ✓

**{tree → book}:**
- Support({tree}) = T1, T3, T5 = 3
- Confidence = 2/3 = 66.7% ✗

**{book → tree}:**
- Support({book}) = T2, T3, T5, T6 = 4
- Confidence = 2/4 = 50% ✗

**{book → pen}:**
- Support({book}) = T2, T3, T5, T6 = 4
- Confidence = 3/4 = 75% ✗

**{pen → book}:**
- Support({pen}) = T2, T3, T4, T6 = 4
- Confidence = 3/4 = 75% ✗

**Itemset(s) of size 2 with support >= 33% and confidence = 100%:**
- **{tomato} → {pen}** (support = 33.3%, confidence = 100%)
- **{paper} → {tree}** (support = 33.3%, confidence = 100%)
