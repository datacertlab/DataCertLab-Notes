# Domain 2 — Data Processing

Data Processing is 20% of the scored exam. It tests the preparation you do before a model sees the
data: describing a Spark DataFrame, removing outliers, choosing a chart, comparing two features,
filling missing values, encoding categories and reshaping skewed numbers. Expect short code in the
options and scenarios that turn on one detail, such as the shape of a distribution or the type of a
column.

The sections follow the order in which you would actually prepare a dataset.

| Exam guide objective | Where it is taught |
|---|---|
| Summary statistics with `.summary()` or dbutils data summaries | Summarising a DataFrame |
| Remove outliers by standard deviation or IQR | Finding and removing outliers |
| Visualizations for categorical or continuous features | Charts for each kind of feature |
| Compare two categorical or two continuous features | Comparing two features |
| Impute with the mean, median or mode; compare the three | Filling missing values |
| One-hot encoding, and when it is or is not appropriate | Encoding categorical features |
| When a log scale transformation is appropriate | When to use a log scale |

Definitions and API behaviour on this page come from the Databricks and Apache Spark documentation.
The comparison tables, the diagrams and the traps are our exam guidance.

---

## Summarising a DataFrame

Before you clean anything, look at what you have. Exploratory data analysis (EDA) asks whether there
are missing values, outliers or skewed distributions that need cleaning or transformation. Three
tools answer it on Databricks.

**`DataFrame.summary()`** computes statistics for numeric and string columns. With no arguments it
returns count, mean, stddev, min, the 25%, 50% and 75% percentiles, and max. You can also name the
statistics you want, and only those rows come back:

```python
df.select("age", "income").summary()                                  # all eight rows
df.select("age", "income").summary("count", "min", "25%", "75%", "max")
```

**`DataFrame.describe()`** computes basic statistics: count, mean, stddev, min and max. There are no
percentiles. The reference itself points you to `summary()` for expanded statistics and for control
over which statistics are computed. Both are meant for exploratory work, so do not build production
code on the schema of their output.

| You need | Use |
|---|---|
| Count, mean, stddev, min, max | `describe()` or `summary()` |
| Quartiles or the median as well | `summary()` |
| Only a chosen set of statistics | `summary("count", "50%", ...)` |
| Histograms and a full per-column profile | `dbutils.data.summarize(df)` or the Data Profile tab |

**`dbutils.data.summarize(df)`** calculates and displays summary statistics for a Spark DataFrame or a
pandas DataFrame, from Python, Scala or R. It reads the complete contents of the DataFrame, so it can
be very expensive on a very large one. By default (`precise=False`) some statistics are approximated
to save time. With `precise=True`, everything except the histograms and percentiles of numeric
columns is exact.

**The Data Profile tab** does the same thing without code. Run `display(df)`, then click **+ > Data
Profile** next to the Table output. The profile shows summary statistics for numeric, string and date
columns and a histogram of each column's values.

---

## Finding and removing outliers

An outlier is a value far from the rest of its column. The exam names two rules for finding them:
one built on the standard deviation, one built on the interquartile range (IQR).

**The standard deviation rule** keeps values within a chosen number of standard deviations of the
mean, often three. You compute the mean and standard deviation with aggregates, then filter:

```python
from pyspark.sql import functions as F

stats = df.agg(F.mean("price").alias("mu"), F.stddev("price").alias("sd")).first()
low, high = stats.mu - 3 * stats.sd, stats.mu + 3 * stats.sd
clean = df.filter((F.col("price") >= low) & (F.col("price") <= high))
```

**The IQR rule** uses quartiles instead. The IQR is the range between the first quartile (Q1) and the
third quartile (Q3). A box plot draws its whiskers no more than 1.5 × IQR beyond Q1 and Q3, and plots
anything further out as an outlier. The same fences make a filter.

```mermaid
flowchart TD
    A["approxQuantile<br/>0.25 and 0.75"] --> B["IQR = Q3 - Q1"]
    B --> C["Fences: Q1 - 1.5 IQR<br/>and Q3 + 1.5 IQR"]
    C --> D["filter rows<br/>inside the fences"]
```

```python
q1, q3 = df.approxQuantile("price", [0.25, 0.75], 0.01)
iqr = q3 - q1
clean = df.filter(F.col("price").between(q1 - 1.5 * iqr, q3 + 1.5 * iqr))
```

Either way, the last step is `filter` (or its alias `where`), which keeps the rows that satisfy the condition.
You remove outliers by filtering to a valid range, never by filling them.

`approxQuantile` takes probabilities as floats between 0 and 1: 0.0 is the minimum, 0.5 the median
and 1.0 the maximum. Its third argument is the relative error. Setting it to 0 computes exact
quantiles, which can be very expensive on large data.

| | Standard deviation rule | IQR rule |
|---|---|---|
| Built on | Mean and standard deviation | Q1, Q3 and the IQR |
| Spark calls | `mean`, `stddev`, then `filter` | `approxQuantile`, then `filter` |
| Effect of extreme values | Pulls the mean and widens the bounds | Quartiles barely move |
| Fits best | Roughly symmetric, bell-shaped data | Skewed data, or data with many outliers |

The last two rows are the point of the comparison. **The median and the quantile range are robust to
outliers; the mean and standard deviation are not.** Spark's `RobustScaler` uses the median and IQR
for exactly that reason. A handful of extreme values inflates the standard deviation, which widens
the bounds and lets those same values survive the filter.

<details>
<summary><b>Self-check — summaries and outliers</b></summary>

1. You need the median of every numeric column in one call. Is `describe()` enough?
2. What does `approxQuantile("x", [0.25, 0.75], 0)` cost you that `0.01` does not?
3. A column has a few values a thousand times larger than the rest. Which outlier rule moves less?
4. What does the Data Profile tab show that `describe()` does not?

Answers: (1) No. `describe()` has no percentiles; use `summary()`, which includes 50%. (2) Exact
quantiles, which can be very expensive. (3) The IQR rule, because quartiles are robust to extreme
values. (4) Histograms of each column, plus statistics for string and date columns.

</details>

---

## Charts for each kind of feature

The type of the feature decides the chart. In a notebook, click **+ > Visualization** above the output
table to open the editor.

| Feature | Chart | What it shows |
|---|---|---|
| One continuous feature | Histogram | How often values fall in each bin: clustered or spread out |
| One continuous feature | Box chart | Median, quartiles, spread, skew and outliers |
| One categorical feature | Bar chart | Counts or values compared across discrete categories |
| Continuous by categorical | Box chart grouped by category | Value ranges compared across categories |
| Two continuous features | Scatter chart | The relationship between the two |
| Proportions of a whole | Pie chart | Shares; not meant for time series |

A **histogram** plots how often a value occurs, and you control the number of bins. It answers
whether values cluster around a few ranges or spread out, and it is the quickest way to spot skew. A
**box chart** summarises the same distribution through its quartiles and can be grouped by a
category, which makes it the right chart for comparing a continuous feature across groups. A **bar
chart** compares discrete categories, so it is the chart for a categorical feature. A **scatter chart**
relates two numerical variables, and colour can add a third, grouping dimension. A **heatmap** uses
colour to show numerical values, warmer colours for the highest.

---

## Comparing two features

How you compare two features depends on whether both are continuous or both are categorical.

| Pair | Method | Spark call |
|---|---|---|
| Two continuous | Pearson correlation | `df.corr("a", "b")` |
| Two continuous, monotonic or ranked | Spearman correlation | `Correlation.corr(df, "features", "spearman")` |
| Two categorical | Contingency table | `df.crosstab("a", "b")` |
| Two categorical | Chi-squared test of independence | `ChiSquareTest.test(df, "features", "label")` |
| Two continuous, visually | Scatter chart | `+ > Visualization` |

**`DataFrame.corr(col1, col2)`** returns the correlation of two columns as one number. It supports
only the Pearson correlation coefficient. For Spearman, or for a whole matrix at once, use
**`pyspark.ml.stat.Correlation`**. It takes a single column of `Vector` objects, such as the output of
a `VectorAssembler`, and supports `"pearson"`, the default, and `"spearman"`.

```python
from pyspark.ml.feature import VectorAssembler
from pyspark.ml.stat import Correlation

vec = VectorAssembler(inputCols=["age", "income"], outputCol="features").transform(df)
matrix = Correlation.corr(vec, "features", "spearman").head()[0]
```

Correlation means nothing for categories. **`crosstab(col1, col2)`** builds a contingency table, a
count of every pair of values. **`ChiSquareTest`** runs Pearson's chi-squared test of independence
for each feature against the label, and every feature and label value must be categorical. Its null
hypothesis is that the two are independent, so a small p-value suggests that they are related.

<details>
<summary><b>Self-check — charts and comparisons</b></summary>

1. Which chart compares house prices across five neighbourhoods?
2. `df.corr("a", "b", "spearman")` fails. Why, and what do you use instead?
3. Two columns hold the region and the product category. Which two Spark tools compare them?
4. A colleague uses a histogram to compare counts of payment methods. What should they use?

Answers: (1) A box chart grouped by neighbourhood. (2) `DataFrame.corr` supports only Pearson; use
`Correlation.corr` on an assembled vector column. (3) `crosstab` for the contingency table and
`ChiSquareTest` for independence. (4) A bar chart, because payment method is categorical.

</details>

---

## Filling missing values

You can drop rows with missing values or fill them in. `dropna()` removes every row that contains a
null or not-a-number (NaN) value, or with `how="all"`, only rows where every value is null. Dropping
is simple, but you lose whatever the rest of the row held. Imputation keeps the row and fills the gap.

| Strategy | What it fills | Suits | Watch out |
|---|---|---|---|
| Mean | The column average | Roughly symmetric numeric data without outliers | Outliers and skew pull it away from typical values |
| Median | The middle value | Skewed numeric data, or data with outliers | Approximated in Spark |
| Mode | The most frequent value | Categorical data, or discrete numbers | Can over-represent one value |

**No single strategy is always right.** To compare and contrast them, inspect the distribution first: a histogram or a box chart
shows skew and outliers, and those decide between mean and median. The median is robust to outliers;
the mean is not.

**Spark ML's `Imputer`** fills missing values with the mean, median or mode of each column. Its
`strategy` defaults to `"mean"`. It is an estimator: `fit` computes the fill values, then the fitted
model's `transform` writes them.

```python
from pyspark.ml.feature import Imputer

imputer = Imputer(strategy="median",
                  inputCols=["income", "age"],
                  outputCols=["income_imp", "age_imp"])
model = imputer.fit(df)
df_filled = model.transform(df)
```

Four details are tested:

- **Input columns must be numeric.** `Imputer` does not support categorical features and may write
  wrong values into them. For a string column, compute the mode with `F.mode` and pass it to
  `fillna`.
- **Missing values are left out of the calculation.** Every null counts as missing and is filled.
- **The median is approximate**, computed with `approxQuantile` at a relative error of 0.001.
- **Placeholders can be treated as missing.** `setMissingValue(0)` imputes every 0.

**`fillna`** writes a value you supply rather than computing one. When a missing value means zero, as
in a count of returns or defects, `fillna(0)` is the right fill; the Databricks EDA tutorial does the same
for easier mathematical processing. `fillna` takes one value, or a dict that maps column names to values:

```python
top_city = df.agg(F.mode("city")).first()[0]
df = df.fillna({"city": top_city, "discount": 0})
```

<details>
<summary><b>Self-check — imputation</b></summary>

1. Income is right-skewed with a few very large values. Mean or median?
2. What does `Imputer()` use when you do not set a strategy?
3. Can `Imputer(strategy="mode")` fill a string column of city names?
4. A sensor writes 0 for "no reading". How does `Imputer` treat those zeros as missing?

Answers: (1) Median, because the mean is pulled by the large values. (2) The mean. (3) No. Its input
columns must be numeric; compute the mode and use `fillna`. (4) `setMissingValue(0)`.

</details>

---

## Encoding categorical features

Many models cannot use raw strings, so categorical data has to become numbers. In Spark that takes
two steps, and usually a third.

```mermaid
flowchart TD
    A["String column<br/>city"] --> B["StringIndexer<br/>city_idx"]
    B --> C["OneHotEncoder<br/>city_vec"]
    C --> D["VectorAssembler<br/>features"]
```

**`StringIndexer`** turns a string column into label indices. By default the most frequent label
gets index 0 (`frequencyDesc`). **`OneHotEncoder`** then maps each index to a binary vector with at
most one value set to one. It takes indices, not strings, which is why the indexer comes first. It
can encode several columns at once, and **`VectorAssembler`** merges the results into one feature
vector.

```python
from pyspark.ml.feature import StringIndexer, OneHotEncoder

idx = StringIndexer(inputCol="city", outputCol="city_idx")
ohe = OneHotEncoder(inputCols=["city_idx"], outputCols=["city_vec"])
```

Two defaults appear in options. **`dropLast=True`** leaves the last category out, because a full set
of indicators always sums to one and is therefore linearly dependent. With five categories the vector
has four slots, and the last category is all zeros. **`handleInvalid`** is `"error"` by default, so
an unseen category throws. `"keep"` gives it an extra index instead.

Whether one-hot encoding is appropriate depends on the model type and on the data sets it learns from, in particular the number of
categories. The exam asks you to explain the choice, so learn the reason in each row.

| Situation | One-hot encoding? | Why |
|---|---|---|
| Linear or logistic regression | Yes | They expect continuous inputs; an index would imply a false order |
| Decision trees, random forests, boosted trees | Usually not needed | Trees handle categorical features; index them instead |
| Thousands of distinct categories | Avoid | The vector becomes huge and sparse; target encoding usually does better |
| A numeric feature with a real order | No | One-hot encoding is for categories |

Trees split on categories directly, and indexing them, for example with `VectorIndexer`, lets trees
and tree ensembles treat them properly. One-hot encoding a tree's inputs spreads one feature across
many sparse columns. For high-cardinality features, **target encoding** maps each category to a
single value related to the target. It usually performs better than one-hot encoding and keeps the
dataset's dimensionality low.

<details>
<summary><b>Self-check — encoding</b></summary>

1. `OneHotEncoder(inputCols=["city"])` fails on a string column. What is missing?
2. A column has six categories. How long is its one-hot vector by default?
3. Which model type gains least from one-hot encoding: logistic regression or a random forest?
4. A `zip_code` column has 30,000 values. What is the better encoding?

Answers: (1) A `StringIndexer` step first, because the encoder takes indices. (2) Five, because
`dropLast` removes the last category. (3) The random forest, because trees handle categorical
features. (4) Target encoding, not one-hot encoding.

</details>

---

## When to use a log scale

A log transform suits a numeric feature, or a regression target, that is strongly right-skewed: most
values are small and a few are very large, often across several orders of magnitude. Prices,
incomes, populations and counts are typical. Taking the log compresses the large values and brings
the distribution closer to normal, which helps many models fit.

It is the wrong tool for data that is already roughly normal and centred on zero, for negative
values, and for categories. It is also not the same as standardising, which rescales values without
changing their shape.

```python
from pyspark.sql import functions as F

df = df.withColumn("log_price", F.log("price"))      # natural log; NULL for 0 or negatives
df = df.withColumn("log_visits", F.log1p("visits"))  # log(1 + x); 0 stays 0
```

| Function | Computes | With a 0 |
|---|---|---|
| `F.log(col)` | The natural logarithm | Returns NULL, as for negatives |
| `F.log1p(col)` | The natural logarithm of the value plus one | Returns 0 |

If the target is log-transformed, the model's predictions are on the log scale too, so convert them
back with the exponential before you report them.

<!-- dcl:links:practice — managed by Github-Tools/sync_course_links.py; edit course_links.json, not this block -->

---

## 🎯 Test Your Knowledge

Covered the domain? Test yourself with the DataCertLab Databricks Machine Learning Associate Practice Tests, then use the traps below as your last check.

👉 [Practice on Udemy](https://www.udemy.com/course/dcl-databricks-cert-machine-learning-associate-practice-tests/?referralCode=FCED0F167E80B3D64AA4)

> 💡 **Tip:** Open the link in a new tab to keep these notes open for reference.

Learn → Practice → Review → Improve

<!-- /dcl:links:practice -->

---

## Traps worth carrying into the exam

- **`describe()` has no percentiles.** `summary()` adds 25%, 50% and 75% and takes a list of
  statistics.
- **`dbutils.data.summarize` reads the whole DataFrame** and approximates by default.
- **Quartiles resist outliers; the mean and standard deviation do not.**
- **`approxQuantile` probabilities run from 0 to 1**, and a relative error of 0 is exact and costly.
- **Histogram for one continuous feature, bar chart for categories**, box chart to compare across
  groups.
- **`DataFrame.corr` is Pearson only.** Categorical pairs need `crosstab` or `ChiSquareTest`.
- **Median for skewed numbers, mode for categories.** Look at the distribution before choosing.
- **`Imputer` defaults to the mean and takes only numeric columns.**
- **`StringIndexer` comes before `OneHotEncoder`**, and `dropLast` leaves one category out.
- **Trees do not need one-hot encoding.** High cardinality calls for target encoding.
- **Log for right-skewed, positive data.** `log1p` copes with zeros.

<!-- dcl:links:footer — managed by Github-Tools/sync_course_links.py; edit course_links.json, not this block -->

---

[🎯 Databricks Machine Learning Associate Practice Tests on Udemy](https://www.udemy.com/course/dcl-databricks-cert-machine-learning-associate-practice-tests/?referralCode=FCED0F167E80B3D64AA4) · [🎬 Databricks Machine Learning Associate video course on Udemy](https://www.udemy.com/course/dcl-databricks-machine-learning-associate-exam-prep/?referralCode=CB6DC9135A7FCDFD8981) · [← Databricks Machine Learning Associate exam overview](README.md) · [All certifications](../README.md)

<!-- /dcl:links:footer -->
