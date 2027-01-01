**Specification:** OCR A Level Mathematics A H240 — 2.02a Tables and diagrams for single-variable data (Data presentation and interpretation).

## What you need to know

Single-variable data is data about **one** quantity, measured on a set of individuals or objects (for example the heights of 30 students). A table or diagram is a way to organise those numbers so that patterns are visible. OCR tests whether you can read one accurately, choose a suitable one, and describe what it shows in context.

**Analogy:** a table or diagram is like a photograph of the data. A photograph does not change the scene, but a good one shows the shape at a glance (tall, spread out, lopsided). A bad one (wrong camera angle) gives a misleading picture.

### 1. Types of data

| Type | Meaning | Example |
| --- | --- | --- |
| Qualitative | A category, not a number | eye colour, favourite sport |
| Quantitative | A number | mass, time taken |
| Discrete | Countable values, usually whole numbers | number of siblings |
| Continuous | Any value in an interval (measured) | height, time, mass |
| Nominal | Categories with no order | car colour |
| Ordinal | Categories with a natural order | exam grade, agreement level (disagree, neutral, agree) |

### 2. Frequency tables and grouped frequency tables

A **frequency table** lists each value (or class) and how many times it occurs (its frequency). For **grouped** data, classes are intervals such as $160 \le h < 170$. Use class **boundaries** (here 160 and 170) and the class **midpoint** $(160+170)/2=165$ for calculation. The width is the difference between the boundaries, $170-160=10$. Grouping loses the exact values, so any value calculated from a grouped table (mean, etc.) is an **estimate**.

### 3. Diagrams for single-variable data

1. **Bar chart** (or vertical line chart): bars or lines for each category or value; height = frequency. Use for qualitative data or discrete data with few distinct values. Gaps between bars warn that the horizontal scale is categorical. Axes must start at zero and be labelled.
2. **Dot plot**: one dot per observation above a number line. Good for small data sets; shows clusters, gaps and outliers while keeping every value visible.
3. **Stem-and-leaf diagram**: splits each value into a stem (leading digits) and a leaf (last digit). Keeping every leaf means the original values can be recovered. Always give a **key**: $2\mid 7$ means $27$. Leaf rows are ordered from smallest to largest.
4. **Cumulative frequency diagram**: plot (upper class boundary, running total of frequencies). Used for median, quartiles and percentiles.
5. **Box-and-whisker plot**: five values on a scale — minimum, lower quartile $Q_1$, median $Q_2$, upper quartile $Q_3$, maximum. Shows centre, spread (IQR $=Q_3-Q_1$) and skew.

### 4. Reading a stem-and-leaf diagram

The median is the middle value in the ordered list. For $n$ values, its position is $(n+1)/2$. For the quartiles, $Q_1$ is at position $(n+1)/4$ (or the median of the lower half) and $Q_3$ at position $3(n+1)/4$ (or the median of the upper half); OCR accepts either the position method or the lower/upper-half median method, so state the one you use.

- With an even $n$, the median is the mean of the two middle values.
- For a back-to-back stem-and-leaf diagram, the leaves on the left are read outwards (from the stem), so the row still runs smallest to largest from the inside out.

### 5. Comparing two distributions

An OCR comparison question expects three parts:

1. **A measure of average**: compare medians (or means) and say which is higher, **with numbers and units**.
2. **A measure of spread**: compare interquartile ranges (or ranges/standard deviations) and say which is more spread out, **with numbers and units**.
3. **Shape/skew or context**: mention skewness (a long whisker or a long tail in a box plot) or an outlier, or relate the numbers to the real situation.

## Key terms

| Term | Meaning |
| --- | --- |
| Single-variable data | Data about one quantity |
| Qualitative / quantitative | Non-numeric / numeric data |
| Discrete / continuous | Countable / measured data |
| Frequency | The number of observations in a value or class |
| Class interval | The range of values in one group, e.g. $10 \le x < 20$ |
| Class width | Upper boundary minus lower boundary |
| Midpoint | Middle value of a class, used to estimate the mean |
| Stem-and-leaf diagram | Ordered display of every value, split into stem and leaf |
| Key | The sentence explaining how to read a stem-and-leaf diagram |
| Dot plot | One dot per observation above a number line |
| Cumulative frequency | Running total of frequencies |
| Quartiles | $Q_1$, $Q_2$ (median) and $Q_3$, values that split ordered data |
| Interquartile range | $Q_3-Q_1$, the spread of the middle 50 % |

## Worked examples

### Example 1: stem-and-leaf median and quartiles (4 marks)

The stem-and-leaf diagram below shows the masses, in kg, of 13 parcels.

```
1 | 8 9
2 | 0 2 2 3 5
3 | 1 1 4 6 7
4 | 2
```

Key: $2\mid 2$ means 22 kg. Find the median and the interquartile range.

1. Read the ordered list: 18, 19, 20, 22, 22, 23, 25, 31, 31, 34, 36, 37, 42 (2 + 5 + 5 + 1 = 13 values). (B1)
2. Median position $(13+1)/2=7$, so median $= 25$ kg. (M1, A1)
3. $Q_1$ at position $(13+1)/4=3.5$, value midway between the 3rd and 4th: $(20+22)/2=21$ kg; $Q_3$ at position $3(13+1)/4=10.5$, midway between the 10th and 11th: $(34+36)/2=35$ kg. (M1, A1)
4. $\text{IQR}=Q_3-Q_1=35-21=14$ kg. (A1)

### Example 2: reading a grouped frequency table (3 marks)

| Time $t$ (minutes) | $0 \le t < 10$ | $10 \le t < 20$ | $20 \le t < 30$ | $30 \le t < 40$ |
| --- | --- | --- | --- | --- |
| Frequency | 8 | 17 | 12 | 3 |

State the number of values, the class width, and the percentage of journeys that took at least 20 minutes.

1. Total frequency $= 8+17+12+3 = 40$. (B1)
2. Class width $= 10$ minutes (boundaries 10 and 20, or any class). (B1)
3. At least 20 minutes: $12+3=15$ journeys. Percentage $= \frac{15}{40}\times 100 = 37.5\%$. (M1, A1)

### Example 3: comparing two distributions from box plots (3 marks)

Class A has median 62, $Q_1=50$, $Q_3=74$. Class B has median 68, $Q_1=60$, $Q_3=78$. Compare the two classes.

1. Medians: Class B is higher (68 marks against 62 marks), so the typical mark is higher in Class B. (1 mark)
2. Spread: Class A $\text{IQR}=74-50=24$, Class B $\text{IQR}=78-60=18$; Class A's middle 50 % is more spread out (24 against 18). (1 mark)
3. Interpretation in context: Class B has both a higher typical mark and less variation, so Class B performed more consistently well. (1 mark)

## Exam technique and mark-scheme wording

- "State the median": always give the value. Showing only the working earns the method mark but not the accuracy mark.
- "Compare the two distributions": earn three marks with three separate sentences — one on average, one on spread, one on context or shape. Each numerical claim needs the statistic's value and unit.
- "Give one advantage of a stem-and-leaf diagram": say that it shows the original values (all data is kept) and orders the data so the median is easy to find.
- "Give one disadvantage of a grouped frequency table": the exact values are lost, so any mean, median or range is only an estimate.
- "Interpret": translate the numbers into the real-world sentence, e.g. "the typical parcel mass is 25 kg" — do not stop at "the median is 25".
- Do not accept "the median is bigger" without a number, and do not accept "spread" without naming which measure (IQR or range).

## Common examiner mistakes

1. Not giving the key for a stem-and-leaf diagram. Correct: state the key, e.g. $2\mid 2$ means 22 kg.
2. Taking the median as the middle leaf without checking the total $n$ is odd or even. Correct: use position $(n+1)/2$ and average the two middle values when $n$ is even.
3. Comparing only the medians and forgetting spread. Correct: compare an average and a spread, with numbers.
4. Reading a class interval $10 \le t < 20$ as having width 11 because "it includes 10 and 20". Correct: continuous data uses boundaries, so the width is $20-10=10$.
5. Treating a grouped-table mean as exact. Correct: it is an estimate, because each value is replaced by the class midpoint.
6. Drawing a bar chart with an axis that does not start at zero or with unequal gaps between bars. Correct: start at zero and keep bars the same width with equal gaps.
7. Mixing up quartiles: $Q_1$ is the lower quartile and $Q_3$ the upper quartile, and the IQR is $Q_3-Q_1$. Correct: label them and subtract the smaller from the larger.

## Self-check quiz

1. State whether each variable is qualitative, discrete or continuous: (a) number of cars in a car park; (b) brand of phone; (c) time to run 100 m.
2. In a stem-and-leaf diagram with key $3\mid 4$ meaning 34, what is the largest value on the row `2 | 8 8 9`?
3. For $n=20$ ordered values, what position gives the median and what position gives $Q_1$ using the $(n+1)/4$ method?
4. A grouped frequency table has classes $0 \le x < 5$, $5 \le x < 10$, $10 \le x < 15$ with frequencies 6, 14, 5. Find the total frequency and the percentage in the middle class.
5. Give one advantage of a dot plot over a box plot for a small data set.
6. Two distributions have medians 45 and 45, with IQRs 6 and 15. What can you say about them?
7. A box plot has $Q_1=12$, median $=18$, $Q_3=30$. Find the IQR.
8. Explain why a grouped-table mean is called an estimate.

```youtube
id: iQMSpU0bxTc
title: A-Level Maths: L1-01 [Data: An Introduction to Data Presentation]
channel: TLMaths
```

## Self-check answers

1. (a) discrete; (b) qualitative (nominal); (c) continuous. (3 marks)
2. 29. (1 mark)
3. Median at position $(20+1)/2=10.5$, so the average of the 10th and 11th values; $Q_1$ at position $(20+1)/4=5.25$, so the 6th value (or the value one quarter of the way between the 5th and 6th). (2 marks)
4. Total $= 6+14+5=25$; middle class percentage $=\frac{14}{25}\times 100=56\%$. (2 marks)
5. A dot plot shows every individual observation (so clusters, gaps and outliers are visible), whereas a box plot hides the individual values. (1 mark)
6. The same typical value (median 45) but the second distribution is much more spread out (IQR 15 against 6). (1 mark)
7. $\text{IQR}=Q_3-Q_1=30-12=18$. (1 mark)
8. Each exact value is unknown and has been replaced by the midpoint of its class, so the result is only an approximation to the true mean. (1 mark)
