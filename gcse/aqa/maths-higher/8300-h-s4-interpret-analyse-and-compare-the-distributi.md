**Specification:** AQA GCSE Mathematics 8300 (Higher tier) · **Sub-point:** S4 Averages, quartiles, box plots and comparing distributions · **Tier:** Higher

## What you need to know

Statistics is about describing a set of data with a few numbers. To describe a data set you need two things:

- a **measure of central tendency** (an "average"): a single number that represents the middle or typical value;
- a **measure of spread**: a number that says how spread out the values are.

Two data sets can have the same average but very different spreads. Good answers always comment on **both** the average and the spread, in the context of the question.

### The four averages

| Average | How to find it | When it is useful |
| --- | --- | --- |
| **Mean** | Add all the values, then divide by how many there are | Uses every value. Affected by very large or very small values (outliers) |
| **Median** | Put the values in order and take the middle one (or the mean of the two middle ones) | Not affected much by outliers |
| **Mode** | The value that appears most often | Useful for categories or discrete data; there may be none or more than one |
| **Modal class** | The class interval with the highest frequency in a grouped table | Used for grouped data, where the mode of individual values is not known |

For grouped data you do not know the exact values, so you estimate the mean using the **midpoint** of each class:

$$\text{estimated mean} = \frac{\sum (\text{midpoint} \times \text{frequency})}{\sum \text{frequency}}$$

The midpoint of $10 < t \le 20$ is $(10 + 20) / 2 = 15$. Call this an **estimate**, because the midpoint is only a model for the values in the class.

### Quartiles and the interquartile range

Quartiles split the data into four equal parts. To find them from a **list** of values:

1. Put the values in order.
2. Find the **median**. This splits the list into a lower half and an upper half. If there is an odd number of values, leave the median out of both halves.
3. The **lower quartile** $Q_1$ is the median of the lower half.
4. The **upper quartile** $Q_3$ is the median of the upper half.
5. The **interquartile range** is $\text{IQR} = Q_3 - Q_1$. It measures the spread of the middle 50% of the data.

The **range** is $\text{largest value} - \text{smallest value}$. It uses only two values, so a single outlier can make it very large.

### Box plots

A **box plot** (or box-and-whisker plot) shows the **five-figure summary**:

- the **minimum** value;
- the **lower quartile** $Q_1$;
- the **median** $Q_2$;
- the **upper quartile** $Q_3$;
- the **maximum** value.

The box runs from $Q_1$ to $Q_3$, with a line inside it at the median. The whiskers go from the box out to the minimum and maximum. The width of the box is the IQR. The full width from whisker to whisker is the range.

**How to draw a box plot**

1. Work out the five-figure summary.
2. Draw a straight **scale** with a sensible, even step and include all the values. Label the scale with units.
3. Draw a box from $Q_1$ to $Q_3$ and mark the median inside it.
4. Draw a line (whisker) from the lower end of the box to the minimum and another from the upper end to the maximum.
5. The median line must be labelled, and the plot sits above the scale.

### Outliers

An **outlier** is a value that is very different from the rest of the data. At GCSE, one common rule is that a value is an outlier if it is more than $1.5 \times \text{IQR}$ above the upper quartile or more than $1.5 \times \text{IQR}$ below the lower quartile:

- high outlier boundary: $Q_3 + 1.5 \times \text{IQR}$;
- low outlier boundary: $Q_1 - 1.5 \times \text{IQR}$.

Outliers matter because they can pull the mean towards them and make the range very large. The median and the IQR are much less affected, so they describe the data better when outliers are present. Always think about outliers before choosing which average and spread to compare.

### Comparing two distributions

When you compare two data sets (often shown as two box plots or two cumulative frequency graphs), write sentences in this pattern:

- **On average:** "The median for A is greater than the median for B, so on average A is larger."
- **Spread:** "The IQR for A is smaller than the IQR for B, so the middle 50% of A is more consistent."
- **Range:** "The range for B is larger, so B has more extreme values."
- **Context:** use the actual quantity and units from the question, for example "students in class A took, on average, longer to complete the test."

Do not just say "A is bigger". Say what "bigger" means in the question.

## Key terms

| Term | Meaning |
| --- | --- |
| Mean | Total of all values divided by the number of values |
| Median | The middle value when the data is in order |
| Mode | The value that occurs most often |
| Modal class | The class interval with the highest frequency in grouped data |
| Range | The largest value minus the smallest value |
| Quartile | One quarter of the way through the ordered data. $Q_1$ is the lower quartile, $Q_3$ the upper quartile |
| Interquartile range (IQR) | $Q_3 - Q_1$; the spread of the middle 50% of the data |
| Box plot | A diagram showing the minimum, $Q_1$, median, $Q_3$ and maximum |
| Five-figure summary | The five values needed for a box plot: min, $Q_1$, median, $Q_3$, max |
| Outlier | A value that is unusually far from the rest of the data |
| Measure of central tendency | An average (mean, median, mode, modal class) |
| Measure of spread | A measure of how spread out the data is (range, IQR) |

## Worked examples

**Worked example 1 (quartiles from a list, 4 marks).** Here are the marks of 12 students: 3, 5, 6, 8, 9, 11, 13, 14, 16, 18, 22, 25. Find the median, the quartiles, the range and the interquartile range.

The values are already in order. There are 12 values.

- Median: the 6th and 7th values are 11 and 13, so median $= (11 + 13) / 2 = 12$ (M1 A1).
- Lower half: 3, 5, 6, 8, 9, 11. $Q_1$ is the median of these six values: $(6 + 8)/2 = 7$ (M1).
- Upper half: 13, 14, 16, 18, 22, 25. $Q_3 = (16 + 18)/2 = 17$ (A1).
- Range $= 25 - 3 = 22$.
- IQR $= 17 - 7 = 10$.

**Worked example 2 (draw a box plot, 3 marks).** The times, in minutes, for a group of runners have five-figure summary: min 12, $Q_1$ 18, median 25, $Q_3$ 31, max 40. Draw a box plot.

Draw a scale from 10 to 40, labelled every 5 minutes and labelled "Time (minutes)" (B1). Draw a box from 18 to 31 with a line at 25, and whiskers to 12 and 40 (M1 A1). The box width is the IQR $= 31 - 18 = 13$ minutes. The whisker-to-whisker length is the range $= 40 - 12 = 28$ minutes.

**Worked example 3 (compare two distributions, 4 marks).** Class A and Class B sit a test out of 50. The five-figure summaries are:

| | Min | $Q_1$ | Median | $Q_3$ | Max |
| --- | --- | --- | --- | --- | --- |
| Class A | 20 | 28 | 35 | 42 | 55 |
| Class B | 15 | 24 | 30 | 36 | 70 |

Compare the two classes.

- The median for A is 35 and the median for B is 30, so on average Class A scored higher (B1).
- The IQR for A is $42 - 28 = 14$ and the IQR for B is $36 - 24 = 12$. The middle 50% of B's scores are slightly closer together, so B is slightly more consistent (B1).
- The range for A is $55 - 20 = 35$ and the range for B is $70 - 15 = 55$. Class B has a much larger range, so it has the more extreme scores (B1).
- In context: Class A did better on average, while Class B had more variation overall (B1).

**Worked example 4 (outliers and the mean, 5 marks).** The data set is 4, 5, 6, 7, 8, 9, 10, 32. Show that 32 is an outlier, and explain how it affects the mean and the median.

Ordered data (8 values):

- Median $= (7 + 8)/2 = 7.5$ (M1 A1).
- Lower half 4, 5, 6, 7 gives $Q_1 = (5 + 6)/2 = 5.5$.
- Upper half 8, 9, 10, 32 gives $Q_3 = (9 + 10)/2 = 9.5$ (M1).
- IQR $= 9.5 - 5.5 = 4$. Upper boundary $= Q_3 + 1.5 \times \text{IQR} = 9.5 + 6 = 15.5$. Since $32 > 15.5$, 32 is an outlier (A1).
- Mean with 32: $81 / 8 = 10.125$. Mean without 32: $49 / 7 = 7$.
- The outlier pulls the mean up from 7 to about 10.1, and makes the range 28 instead of 6. The median stays at about 7–7.5, so it is much less affected (A1).

## Exam technique and mark-scheme wording

- **Always compare both average and spread.** A mark is often given for comparing the median (or mean) and another mark for comparing the IQR (or range). A correct answer has two separate sentences.
- **Use the words "on average" and "spread".** Write "The median for A is greater than the median for B, so on average A is larger" and "The IQR for A is smaller, so A is more consistent."
- **Add the context.** Use the real quantity: "the median mass of the apples in bag A is greater", not "A is bigger".
- **Give units** for the average and the spread.
- **Do not say "more consistent" for the bigger IQR.** A smaller IQR or range means the data are closer together (more consistent). A larger spread means less consistent.
- **Show the quartile working.** Write $Q_1 = \ldots$, $Q_3 = \ldots$, IQR $= Q_3 - Q_1$, so an accuracy mark can be awarded even if a later arithmetic slip happens.
- **Read from the graph carefully.** For a cumulative frequency graph, read the median at $n/2$ and the quartiles at $n/4$ and $3n/4$. For a box plot, read the five values off the scale.
- **Use "estimate" for a mean from grouped data.** The mean of grouped data is based on class midpoints, so write "estimated mean".
- **Comment on outliers.** If a question asks whether the mean or the median is a better average, say that an outlier makes the mean less suitable and the median more suitable.
- **Do not draw a box plot without a scale.** A box plot needs an even, labelled scale with units. A box drawn without a scale loses marks.

## Common examiner mistakes

- **Comparing only the average.** A comparison that ignores the spread usually misses a mark. Always mention both the average and the spread.
- **Saying the bigger IQR means "more consistent".** The opposite is true: a bigger IQR means the data are more spread out.
- **Using the range to describe the middle 50%.** The range covers all the data and is easily distorted by extremes; the IQR covers the middle half.
- **Dividing the data into halves incorrectly when there is an odd number of values.** Leave the median out of both halves. Do not count it twice.
- **Forgetting to put the values in order first.** The median and quartiles can only be found from ordered data.
- **Drawing whiskers to something other than the minimum and maximum.** In the GCSE box plot, the whiskers go to the minimum and maximum values.
- **Not using the context.** "A is bigger than B" earns little; "the median height of class A is greater" earns the mark.
- **Forgetting units or misreading the scale.** Make sure the scale step is even and that you include units.
- **Thinking the median changes a lot when an outlier is added.** The mean and range are pulled by outliers; the median and IQR are resistant.
- **Finding a seemingly precise mean from grouped data without calling it an estimate.** The midpoint method gives an estimate, not an exact mean.

## Self-check quiz

1. State the five values shown in a box plot.
2. Find the median and the quartiles of: 2, 4, 5, 7, 8, 10, 11, 13, 15, 16, 18.
3. Explain the difference between the range and the interquartile range.
4. A data set has $Q_1 = 20$, $Q_3 = 32$. Work out the IQR and the upper outlier boundary.
5. Two classes have medians 45 and 50, with IQRs 6 and 15. Write one sentence comparing them on average and one comparing their spread.
6. In a box plot, one group has range 40 and the other has range 12. What does this tell you?
7. Why is the median often a better average than the mean when there is an outlier?
8. The mean of 6 numbers is 14. The numbers are 10, 12, 14, 15, 17 and $x$. Find $x$.

```youtube
id: SUP-mBn2B2E
title: Box Plots and Quartiles - GCSE Higher Maths
channel: 1st Class Maths
```

```youtube
id: WYJBdAPyFmg
title: Quartiles from a List - Corbettmaths
channel: corbettmaths
```

## Self-check answers

1. Minimum, lower quartile, median, upper quartile, maximum (B1).
2. There are 11 values, so the median is the 6th value: 10 (B1). Lower half 2, 4, 5, 7, 8 gives $Q_1 = 5$ (B1). Upper half 11, 13, 15, 16, 18 gives $Q_3 = 15$ (B1).
3. The range $= \text{largest} - \text{smallest}$ and uses all the data; the IQR $= Q_3 - Q_1$ and measures only the spread of the middle 50% (B1). The IQR is not affected by extreme values.
4. IQR $= 32 - 20 = 12$ (B1). Upper boundary $= Q_3 + 1.5 \times \text{IQR} = 32 + 18 = 50$ (M1 A1).
5. On average, the second class scored higher (median 50 vs 45) (B1). The first class is more consistent, because its IQR is smaller (6 vs 15) (B1).
6. The first group's values are more spread out overall (it has more extreme values); the second group is more consistent (B1).
7. An outlier pulls the mean towards it, so the mean no longer represents the typical value. The median is not affected much because it depends on position, not on the size of the outlier (B1).
8. Total $= 6 \times 14 = 84$ (M1). The known values sum to $10 + 12 + 14 + 15 + 17 = 68$ (M1). So $x = 84 - 68 = 16$ (A1).
