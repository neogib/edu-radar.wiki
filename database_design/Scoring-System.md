# Scoring System

In this section, we will explain the scoring system used to calculate the overall score for each school.
This data is not available in the dataset, so I came up with an original way of calculating the points on a scale from 0 to 100.

## 📌 General Formula

For $n$ subjects over $k$ years:

1. **Compute Weighted Mediana for Each Subject:**

```math
\text{Med}_i = \frac{\sum_{j=1}^{k} (\text{mediana}_{i,j} \times n_{i,j})}{\sum_{j=1}^{k} n_{i,j}}
```

Where:

- $\text{mediana}_{i,j}$ is the mediana for subject $i$ in year $j$.
- $n_{i,j}$ is the number of examinees for subject $i$ in year $j$.

2. **Calculate Overall Score:**

$$
P = \sum_{i=1}^{n} w_i \times \text{Med}_i
$$

Where:

- $w_i$ is the weight assigned to subject $i$, with $\sum w_i = 1$.

This approach ensures that each subject's contribution to the overall score reflects both its assigned importance and the distribution of examinees over the years.

This way even when we don't have data about all subjects or years, we can still calculate a meaningful score for each school.

In addition, high scores from one year with a small number of examinees will not affect the final result so much.

I have chosen the median rather than the average score on the grounds that the median is more robust to extreme results (especially in subjects with large spreads) and better “represents” the typical performance of a school when the number of examinees is small or when the spread of results is large.

## 🧮 Step-by-Step Calculation

### 1. **Gather Data**

For each subject over the past years, collect:

- **Mediana** (median score) for each year.
- **Number of examinees** for each year.

For example:

| Year | Maths: median (%) / n | Polish: median (%) / n | English: median (%) / n |
| ---- | --------------------- | ---------------------- | ----------------------- |
| 2021 | 60 / 50               | 58 / 50                | 55 / 50                 |
| 2022 | 62 / 55               | 61 / 55                | 57 / 55                 |
| 2023 | 65 / 60               | 63 / 60                | 60 / 60                 |
| 2024 | 63 / 52               | 59 / 52                | 58 / 52                 |

Subject weights:

- Maths: 0.4
- Polish: 0.3
- English: 0.3

### 2. **Calculate Weighted Mediana for Each Subject**

For each subject, compute the weighted average of the mediana over the four years, using the number of examinees as weights.

**Maths:**

$$
\text{Med}_m = \frac{(60 \times 50) + (62 \times 55) + (65 \times 60) + (63 \times 52)}{50 + 55 + 60 + 52} = \frac{13,586}{217} \approx 62.6\%
$$

**Polish:**

$$
\text{Med}_p = \frac{(58 \times 50) + (61 \times 55) + (63 \times 60) + (59 \times 52)}{50 + 55 + 60 + 52} = \frac{13,103}{217} \approx 60.4\%
$$

**English:**

$$
\text{Med}_e = \frac{(55 \times 50) + (57 \times 55) + (60 \times 60) + (58 \times 52)}{50 + 55 + 60 + 52} = \frac{12,501}{217} \approx 57.6\%
$$

### 3. **Compute Overall Weighted Score**

Now, apply the subject weights to the respective weighted mediana:

$$
\begin{align*}
P &= (0.4 \times 62.6) + (0.3 \times 60.4) + (0.3 \times 57.6) \\
  &= 25.04 + 18.12 + 17.28 \\
  &= 60.44\%
\end{align*}
$$

**Final Score:** Approximately **60.44 points** on a 0–100 scale.

---
