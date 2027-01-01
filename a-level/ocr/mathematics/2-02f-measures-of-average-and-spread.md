**Specification:** OCR A Level Mathematics A H240 — 2.02f Measures of average and spread (Data presentation and interpretation).

## What you need to know

A data set can be summarised by two questions: **where is the middle?** (a measure of location, also called a measure of average) and **how far apart are the values?** (a measure of spread). One number never tells the whole story: two classes can share the same mean mark and still behave very differently.

**Analogy:** the average height of a football team tells you the typical player, but not whether every player is about 1.80 m or the squad is a mix of 1.60 m and 2.00 m. You need the average and the spread to picture the squad.

### Measures of location (averages)

1. **Mode**: the value that occurs most often. Use it for qualitative (category) data, where a mean or median has no meaning. A data set can have no mode or several modes.
2. **Median**: put the data in order. If $n$ is odd, the median is the middle value, at position $\frac{n+1}{2}$. If $n$ is even, it is the mean of the two middle values. The median is **resistant**: one extreme value hardly moves it.
3. **Mean**: add all the values and divide by how many there are.

$$\bar x = \frac{\sum x}{n}$$

Here $\bar x$ is the mean, $\sum x$ is the sum of all the values and $n$ is the number of values. The mean uses every value, so it is **not resistant** to outliers, but it is the average that follows simple algebra (coding and combining groups).

The **mid-range** is $\frac{\text{largest}+\text{smallest}}{2}$, a quick but very untypical average.

### Quartiles, percentiles and spread

Put the data in order. **Quartiles** cut the ordered data into four parts; **percentiles** cut it into 100 parts.

1. The lower quartile $Q_1$ is one quarter of the way through: for a short list, the median of the lower half of the data.
2. The upper quartile $Q_3$ is the median of the upper half.
3. The $k$-th percentile is at position $\frac{k}{100}\times n$ in the ordered list (round up to a whole position).

The main measures of spread:

1. **Range** $=$ largest $-$ smallest. It uses only two values, so it is very sensitive to outliers.
2. **Interquartile range** $IQR = Q_3 - Q_1$. It is the span of the middle 50 % of the data, so it ignores extreme values. An **interpercentile range** works the same way for two other percentiles (for example the 10th to the 90th).
3. **Variance** and **standard deviation (SD)** measure spread around the mean. The variance is the mean of the squared deviations from the mean; the SD is its square root:

$$s^2 = \frac{\sum (x-\bar x)^2}{n}, \qquad s = \sqrt{\frac{\sum (x-\bar x)^2}{n}}$$

Here $x-\bar x$ is the deviation of each value from the mean. OCR treats the data as the whole population and writes $\sigma^2$ and $\sigma$ for the variance and SD; the calculation is the same. Use division by $n$ unless a question tells you otherwise. An equivalent form is $s = \sqrt{\frac{\sum x^2}{n} - \bar x^2}$ (see 2.02g).

The SD is a **root mean square deviation**: square each distance from the mean, average the squares, then take the square root to return to the units of the data. So the SD has the same units as the data and the variance has squared units. A larger SD means values sit further from the mean.

### Choosing and comparing

| Average | Best when | Weakness |
|---|---|---|
| Mode | Category (qualitative) data | Ignores most of the data |
| Median | Data skewed or has outliers | Ignores the size of extreme values |
| Mean | Data roughly symmetric, algebra needed | Pulled by outliers |

| Spread | Uses | Weakness |
|---|---|---|
| Range | Only the two extremes | Very sensitive to outliers |
| IQR | The middle half only | Ignores the tails |
| SD | Every value | Affected by outliers |

To **compare two distributions**, make one comparison of average and one of spread, with values in context, then comment on shape. If the mean is greater than the median, the data is skewed to the right (positively skewed); if the mean is less than the median, it is skewed to the left. A box plot with a longer right whisker shows the same right skew.

## Key terms

| Term | Meaning |
|---|---|
| Measure of location | A single value that represents a typical value (mean, median, mode) |
| Mean $\bar x$ | Sum of the values divided by the number of values |
| Median | Middle value of the ordered data; resistant to outliers |
| Mode | The most frequent value or category |
| Resistant (robust) | Hard to change with one extreme value |
| Quartile | Value cutting the ordered data into a quarter |
| Percentile | Value below which a given percentage of the data lies |
| Interquartile range | $Q_3-Q_1$, the span of the middle 50 % |
| Interpercentile range | Difference between two percentiles |
| Variance | Mean of the squared deviations from the mean |
| Standard deviation | Square root of the variance; same units as the data |
| Skew | Lack of symmetry; the side of the longer tail |

## Worked examples

### Example 1 — the three averages
For the data $3, 5, 5, 6, 8, 10$, find the mean, median and mode and comment on the shape.
1. Sum: $3+5+5+6+8+10 = 37$, and $n = 6$ (M1).
2. $\bar x = \frac{37}{6} = 6.17$ (3 s.f.) (A1).
3. The data is ordered, so the median is $\frac{5+6}{2} = 5.5$ (A1).
4. The mode is 5, the value that occurs most often (B1).
5. The mean (6.17) is greater than the median (5.5), so the data is skewed to the right (B1).

### Example 2 — quartiles, IQR and a percentile
The 15 values $12, 14, 15, 18, 20, 22, 24, 25, 27, 28, 30, 31, 33, 35, 41$ are ordered. Find $Q_1$, $Q_3$, the IQR and the 90th percentile, and interpret the IQR.
1. $n = 15$, so the median is the 8th value, $25$.
2. Lower half (first 7 values) $12, 14, 15, 18, 20, 22, 24$: $Q_1 = 18$, the 4th value (M1, A1).
3. Upper half (last 7 values) $27, 28, 30, 31, 33, 35, 41$: $Q_3 = 31$ (M1, A1).
4. $IQR = 31 - 18 = 13$ (A1).
5. 90th percentile: position $0.9\times 15 = 13.5$, so round up to the 14th value, $35$ (M1, A1).
6. Interpretation: the middle 50 % of the values lie within a span of 13, and the top 10 % of values are 35 or more (B1).

### Example 3 — comparing two classes
Class A has mean mark 62 % with SD 8 %. Class B has mean mark 68 % with SD 3 %. Compare the two classes.
1. Averages: class B scored higher on average (mean 68 % compared with 62 %), so B's typical mark is 6 percentage points higher (B1).
2. Spread: class B's SD is smaller (3 compared with 8), so B's marks are less spread out, that is B is more consistent (B1).
3. In context: B did better overall and more reliably, while A has more variation in performance (B1).

### Example 4 — resistant or not
The data $4, 6, 7, 8, 10$ is changed by adding the value 40. Show the effect on the mean and the median.
1. Original: sum $= 35$, $n = 5$, mean $= 7$ (M1, A1); median $= 7$ (A1).
2. New: sum $= 75$, $n = 6$, mean $= \frac{75}{6} = 12.5$ (M1, A1).
3. New median $= \frac{7+8}{2} = 7.5$ (A1).
4. The mean rises by 5.5 while the median rises by only 0.5, so the median is resistant to the outlier and the mean is not (B1).

## Exam technique and mark-scheme wording

- Interpretation marks need context and units: write "the mean mass is 52 g", not "the mean is 52". Do not accept a value with no context.
- Comparison questions need two comparisons (average and spread), and each comparison must quote both values. Accept: "on average class B scored higher (68 % vs 62 %)". Do not accept: "B is bigger" or "B has a higher mean" with no numbers.
- "Give a reason for your choice of average": link to the data. Accept "the median, because the 45-minute journey is an outlier and the median is not affected by it". Do not accept "because the median is best".
- To interpret the SD, say what a typical distance from the mean is: "the marks are typically about 8 percentage points from the mean mark". Do not accept "the SD is the average of the marks" or "the SD is the range".
- To interpret a quartile: "the lower quartile is 18, so 25 % of the values are 18 or below".
- If asked to comment on shape, compare mean and median in words: mean > median means right (positive) skew.
- AO2: comparing distributions in context. AO3: choose and justify a summary measure.

## Common examiner mistakes

1. Confusing variance and SD, or writing "marks squared" for an SD. Correct: the SD has the same units as the data; the variance has squared units.
2. Saying "the SD is the difference between the highest and lowest values". Correct: that is the range.
3. Comparing only the spreads, or only the averages. Correct: compare one average and one spread.
4. Choosing the mean for "typical" data that has an obvious outlier. Correct: use the median and say the outlier does not affect it.
5. Rounding the mean early and losing accuracy later. Correct: keep full calculator accuracy until the final answer.
6. Saying a larger SD means the values are larger. Correct: a larger SD means the values are more spread out.
7. Giving a single value as the "mode" for grouped continuous data. Correct: name the modal class, the class with the highest frequency.
8. Adding the two extremes and dividing by 2 and calling it the median. Correct: that is the mid-range; the median is the middle of the ordered data.

## Self-check quiz

1. For $2, 3, 3, 6, 8$, find the mean, median and mode.
2. For $4, 7, 9, 11, 13, 20$, find the range, $Q_1$, $Q_3$ and the IQR.
3. One set has median 12 and IQR 5. Another set has median 14 and IQR 3. Compare the two sets.
4. Delivery times have mean 24 minutes and SD 5 minutes. Interpret the SD in context.
5. Nine people in a firm earn £22 000 and the owner earns £180 000. Which average best describes a typical salary? Give a reason.
6. A data set has mean 50 and median 45. What does this suggest about its shape?
7. A student writes "the SD of the marks is 6.5 marks squared". What is wrong, and what is the correct statement?

```youtube
id: ujtzGZ1b1pI
title: Measures of Location - Year 1 Statistics [A-level]
channel: 1st Class Maths
```

## Self-check answers

1. Sum $= 22$, so mean $= \frac{22}{5} = 4.4$ (M1, A1); median $= 3$ (A1); mode $= 3$ (A1).
2. Range $= 20 - 4 = 16$ (A1); lower half $4, 7, 9$ gives $Q_1 = 7$ (A1); upper half $11, 13, 20$ gives $Q_3 = 13$ (A1); $IQR = 13 - 7 = 6$ (A1).
3. The second set has the higher typical value (median 14 compared with 12) and the smaller spread (IQR 3 compared with 5), so it is higher on average and more consistent (B1, B1).
4. Delivery times are typically about 5 minutes from the mean of 24 minutes (B1). The SD has the same unit, minutes, as the data (B1).
5. The median, £22 000. Reason: the owner's salary is an outlier that pulls the mean up to £37 800, so 9 out of 10 people earn less than the mean; the median is resistant and equals £22 000 (B1, B1).
6. Mean > median, so the data is skewed to the right (positively skewed): a few large values pull the mean above the median (B1).
7. The SD is not squared. The correct statement is "the SD is 6.5 marks", the same unit as the data (B1). It is the variance, $6.5^2 = 42.25$ marks squared, that has squared units (B1).
