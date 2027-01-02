**Specification:** AQA A-Level Mathematics 7357 — 3.12–3.16, 3.21 Statistics and use of data, L4.

## What you need to know

**Analogy:** cleaning a data set is like checking a shopping list before you cook: you cross out items that cannot exist, fix obvious slips, and keep a note of what you changed and why. Choosing a diagram is then like choosing the right pan: a pie chart for a cake, a histogram for a loaf.

### 1. Outliers

An **outlier** is a value that lies unusually far from the rest of the data. It may be a genuine extreme value (a very tall student), a recording error (a height of $1700$ cm), or a member of a different population.

A common rule uses the quartiles: a value is an outlier if it lies

$$ \text{below } Q_1-1.5\times\text{IQR} \quad\text{or}\quad \text{above } Q_3+1.5\times\text{IQR}, $$

where $\text{IQR}=Q_3-Q_1$.

**Method to test for outliers:**

1. Put the data in order and find $Q_1$ and $Q_3$ (calculator or half-way through the lower and upper halves).
2. Compute $\text{IQR}=Q_3-Q_1$.
3. Compute the lower limit $Q_1-1.5\,\text{IQR}$ and upper limit $Q_3+1.5\,\text{IQR}$.
4. Any value outside these limits is an outlier; name the value and state which limit it breaks.
5. Say what the outlier might mean (genuine, error, different group) and decide whether to keep it.

**Effect of outliers:** an outlier pulls the mean towards itself and increases the range and standard deviation. The median and IQR are resistant, so they are better summaries when outliers are present. On a **box plot**, the box runs from $Q_1$ to $Q_3$, the line inside is the median, and the whiskers go to the smallest and largest values that are **not** outliers; outliers are plotted as separate points (crosses).

### 2. Cleaning data

**Cleaning data** means checking the raw records before analysing them. Look for:

- **impossible values** (negative times, probabilities above $1$, heights of $1700$ cm);
- **inconsistent units or codes** (one value in metres, the rest in centimetres; codes such as "N/A" or "99");
- **missing values**;
- **duplicated records**;
- **outliers** and extreme typos.

For each problem decide to **correct** it (if the intended value is obvious), **exclude** it (and say how many were excluded and why) or **keep** it (if it is genuine). State the effect: removing an outlier lowers the mean and reduces the range; missing data can bias the results if the missing values are not random. Never delete points just because they spoil the pattern.

### 3. Choosing a presentation

Match the diagram to the type of data:

| Type of data | Good presentation |
| --- | --- |
| Categorical (qualitative) | Bar chart, pie chart, two-way table |
| Discrete numerical, single variable | Bar chart, vertical line graph |
| Continuous numerical, grouped | Histogram (frequency density when widths differ) |
| Distribution of a numerical variable | Box plot, cumulative frequency graph |
| Bivariate numerical data | Scatter diagram, regression line |
| Comparing one numerical variable across groups | Side-by-side box plots |

For a **histogram** with unequal class widths, the vertical axis is **frequency density**:

$$ \text{frequency density}=\frac{\text{frequency}}{\text{class width}}, $$

so the **area** of a bar $=$ frequency. A taller bar can hold a smaller frequency if its class is narrower; compare **areas**, not heights.

### 4. Critiquing a presentation

Check for misleading features:

1. **Truncated or non-zero vertical axis** on a bar chart, which exaggerates small differences.
2. **Frequency instead of frequency density** for unequal class widths (areas then do not represent frequencies).
3. **3-D charts and exploding pie charts**, where size and area are distorted.
4. **Different totals or periods** being compared without saying so.
5. **Averages quoted without spread** or without units.

Always quote values from the diagram in context with units when you interpret it.

## Key terms

| Term | Meaning |
| --- | --- |
| Outlier | A value unusually far from the rest of the data |
| Interquartile range | $Q_3-Q_1$ |
| Outlier limits | $Q_1-1.5\,\text{IQR}$ and $Q_3+1.5\,\text{IQR}$ |
| Resistant | Not changed much by outliers (median, IQR) |
| Box plot | Diagram showing $Q_1$, median, $Q_3$, whiskers and any outliers |
| Cleaning data | Checking data for errors, gaps, duplicates and outliers before analysis |
| Missing value | A record with no value for a variable |
| Frequency density | Frequency divided by class width; equals bar height on a histogram |
| Class width | Difference between the upper and lower class boundaries |
| Categorical data | Data that sorts into named groups |
| Biased sample | A sample that is not representative of the population |
| Misleading axis | A truncated or wrongly scaled axis that exaggerates differences |

## Worked examples

### Example 1: testing for an outlier and its effect (5 marks)

The masses (kg) of 7 parcels are $12,14,15,16,17,19,45$.

1. Test whether $45$ is an outlier using the $1.5\,\text{IQR}$ rule. (M1)(A1)(M1)(A1)
2. State the effect of the outlier on the mean. (A1)

**Solution:** 1. Ordered data: $Q_1=14$ (2nd value) and $Q_3=19$ (6th value), so $\text{IQR}=19-14=5$. (M1)(A1) Upper limit $=19+1.5(5)=26.5$. (M1) Since $45>26.5$, $45$ is an outlier. (A1) 2. Mean with $45$: $\frac{138}{7}=19.7$ kg; without $45$: $\frac{93}{6}=15.5$ kg. The outlier raises the mean by about $4.2$ kg. (A1)

### Example 2: cleaning a data set (5 marks)

A survey records the ages of five people: $34, 41, -2, 29, 250$.

1. Identify the two suspect values. (A1)(A1)
2. State an appropriate action for each. (A1)
3. Explain the effect on the mean age if the suspect values are excluded. (A1)
4. State one other check the researcher should make before analysing. (A1)

**Solution:** 1. $-2$ is impossible because an age cannot be negative, and $250$ is implausible (probably a typo or code). (A1)(A1) 2. Check the original records: correct them if the true values are known; otherwise exclude them and record how many were excluded and why. (A1) 3. The mean of the three valid ages is $\frac{34+41+29}{3}=34.7$ years; with the two values included the mean would be $\frac{352}{5}=70.4$ years, badly distorted. (A1) 4. Check for duplicate records, missing values and consistent units, and check how the sample was selected (possible bias). (A1)

### Example 3: frequency density (4 marks)

A histogram has classes $0$–$10$ (frequency $15$), $10$–$20$ (frequency $12$) and $20$–$40$ (frequency $9$).

1. Calculate the frequency density of each class. (M1)(A1)(A1)
2. Explain why the $0$–$10$ class has the tallest bar even though it does not have the largest frequency. (A1)

**Solution:** 1. $15\div10=1.5$; $12\div10=1.2$; $9\div20=0.45$. (M1)(A1)(A1) 2. Bar height is frequency density, not frequency. The $0$–$10$ class is the narrowest, so its frequency is packed into a smaller width and its bar is tallest; the $20$–$40$ class has frequency $9$ but width $20$, so it is short. Areas are $15$, $12$ and $9$. (A1)

### Example 4: choosing a diagram (4 marks)

Choose and justify a suitable diagram for each situation.

1. The favourite sport of 200 students (categorical). (A1)
2. The times taken by 50 runners, grouped into classes of different widths. (A1)
3. Comparing the ages of two groups, with outliers suspected. (A1)
4. The link between daily temperature and electricity use for 30 days. (A1)

**Solution:** 1. Bar chart (or pie chart): the data are categorical, and a bar chart compares the number in each category. (A1) 2. Histogram with frequency density on the vertical axis, because the data are continuous and class widths differ, so bar areas represent frequencies. (A1) 3. Side-by-side box plots: they show median, quartiles and outliers for each group side by side. (A1) 4. Scatter diagram, because there are two numerical variables recorded on each day; it shows direction, strength and form of the relationship. (A1)

## Exam technique and mark-scheme wording

- **Outlier questions** need the rule, the limits and the comparison: "$45>26.5$ (the upper limit), so it is an outlier". Just saying "it is big" scores nothing.
- **Cleaning data:** name the problem, give the record, and state the action and its effect. Write "excluded because it is impossible, which lowers the mean".
- **Choosing a diagram:** name the diagram **and** give the reason linked to the data type (categorical, continuous, bivariate, distribution).
- **Reading a histogram:** use areas for frequencies and frequency density for heights. State the units of frequency density only if asked.
- **Critique questions** (AO2/AO3) need a specific flaw and its consequence: "the vertical axis starts at $80$, so differences between bars look larger than they are".
- **"Do not accept"**: "the outlier is wrong" (it may be genuine); "remove the outlier" without a reason; "use a bar chart" for grouped continuous data; giving frequencies from histogram heights without multiplying by class width.
- Give units and context in every interpretation: ages in years, masses in kg, times in seconds.

## Common examiner mistakes

1. **Reading a histogram height as frequency.** Correct: frequency $=$ height $\times$ class width (area).
2. **Using the IQR rule without ordering the data first**, so $Q_1$ and $Q_3$ are wrong.
3. **Deleting outliers automatically.** Correct: investigate; state whether the value is genuine, an error or another population, and say how deleting it changes the summary.
4. **Saying the median is changed a lot by an outlier.** Correct: the median is resistant; the mean, range and standard deviation are affected.
5. **Choosing a pie chart for numerical data** or a bar chart for grouped continuous data. Correct: match the diagram to the data type.
6. **Ignoring unequal class widths** when comparing histogram bars. Correct: compare areas, or plot frequency density.
7. **Computing the mean with an impossible value left in** (such as an age of $250$). Correct: clean the data first and say what you removed.
8. **Quoting the flaw in a misleading graph without its effect.** Correct: say how the flawed axis or chart makes the difference look bigger or smaller.

## Self-check quiz

1. State the rule for an outlier using the interquartile range.
2. For $Q_1=12$, $Q_3=20$, find the IQR and the upper outlier limit.
3. Is $35$ an outlier for the limits $3$ and $30$? Explain.
4. A class $40$–$60$ has frequency $14$. Find the frequency density.
5. Which measure of location is resistant to outliers, and which is not?
6. Name two values to check for when cleaning data.
7. Which diagram is best for comparing the medians and spreads of two groups?
8. A bar chart's vertical axis starts at $90$ instead of $0$. Explain why this is misleading.

```youtube
id: SIuylqPE8qs
title: A-Level Maths: L4-01 [Outliers: Using the Quartiles and Interquartile Range]
channel: TLMaths
```

```youtube
id: SfK1Haopk4A
title: A-Level Maths: L4-04 [Data: Cleaning Data Example]
channel: TLMaths
```

## Self-check answers

1. A value is an outlier if it is below $Q_1-1.5\,\text{IQR}$ or above $Q_3+1.5\,\text{IQR}$, where $\text{IQR}=Q_3-Q_1$. (1 mark)
2. $\text{IQR}=20-12=8$; upper limit $=Q_3+1.5(8)=20+12=32$. (2 marks)
3. Yes, because $35>30$ (above the upper limit). (1 mark)
4. $\frac{14}{60-40}=\frac{14}{20}=0.7$. (1 mark)
5. The median is resistant; the mean is not (it is pulled towards extreme values). (1 mark)
6. Any two of: impossible values, missing values, duplicated records, inconsistent units or codes, outliers. (1 mark)
7. Side-by-side box plots. (1 mark)
8. Truncating the axis hides the bottom $90$ units, so differences between the bars look much larger than they really are; comparisons appear exaggerated. (1 mark)
