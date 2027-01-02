**Specification:** AQA A-Level Mathematics 7357 — 3.12–3.16, 3.21 Statistics and use of data, L3.

## What you need to know

**Analogy:** an average tells you where the centre of a set of readings sits, and a measure of spread tells you how far the readings are scattered around it. Swimmers can have the same average lap time but one swims every lap at the same speed (small spread) while the other is fast one lap and slow the next (large spread).

### 1. Measures of central tendency

A measure of **central tendency** is a single value that represents the "middle" of a data set.

- **Mean:** add all values and divide by the number of values, $\bar x=\frac{\sum x}{n}$. It uses every value, so it is affected by extremes. For grouped data use class midpoints: $\bar x=\frac{\sum fx}{\sum f}$.
- **Median:** the middle value when the data are in order. If $n$ is even, take the mean of the two middle values. It is **resistant** to outliers because it depends only on position.
- **Mode:** the most frequent value (or class). It is the only average that works for qualitative (non-numerical) data.
- **Quartiles:** $Q_1$ is the lower quartile (one quarter of the way through the ordered data), $Q_2$ the median and $Q_3$ the upper quartile. With a list, split it into a lower and upper half; for a cumulative frequency graph or a grouped table read off at $n/4$, $n/2$ and $3n/4$.

Choose the average that suits the data: the mean for symmetric numerical data with no extreme values; the median for skewed data or data with outliers; the mode for categorical data or when the most common value matters.

### 2. Measures of variation

- **Range $=$ maximum $-$ minimum.** It uses only two values and is very sensitive to outliers.
- **Interquartile range:** $\text{IQR}=Q_3-Q_1$. It measures the spread of the middle 50% and is resistant to outliers.
- **Variance** and **standard deviation** measure spread about the **mean**. The variance is the mean square deviation:

$$ \sigma^2=\frac{\sum (x-\bar x)^2}{n}=\frac{\sum x^2}{n}-\bar x^2. $$

The **standard deviation** is the positive square root:

$$ \sigma=\sqrt{\frac{\sum (x-\bar x)^2}{n}}=\sqrt{\frac{\sum x^2}{n}-\bar x^2}. $$

Facts to know:

1. $\sigma\ge0$; $\sigma=0$ only when every value is the same.
2. $\sigma$ has the **same units as the data** (variance has units squared).
3. A larger $\sigma$ means values are more spread out about the mean.
4. The second form, $\sqrt{\frac{\sum x^2}{n}-\bar x^2}$, is often quicker when using a table.
5. AQA uses the divisor $n$ in these formulae; use the formula the question states.

### 3. Standard deviation for grouped and frequency data

1. Make a table with value $x$, frequency $f$, then columns $fx$ and $fx^2$ (or $x^2$).
2. Find $n=\sum f$, $\sum fx$ and $\sum fx^2$.
3. Mean $=\frac{\sum fx}{n}$; variance $=\frac{\sum fx^2}{n}-\bar x^2$; standard deviation $=\sqrt{\text{variance}}$.
4. If classes are grouped, $x$ is the class midpoint, so the mean and standard deviation are **estimates**.

### 4. Comparing data sets

To compare two groups, quote **both** a measure of location and a measure of spread, in context, with units. For example: "on average type A is heavier (mean $250$ g against $248$ g), and type A is more consistent because its standard deviation is smaller ($2.1$ g against $5.4$ g)". A single number comparison earns one mark; the interpretation earns the second.

### 5. The effect of outliers and changing values

- Adding a very large value **increases the mean**, the **range** and the **standard deviation**, but may leave the **median** and **IQR** unchanged or barely changed.
- Adding the same constant to every value increases the mean by that constant; the standard deviation does not change.
- Multiplying every value by a positive constant multiplies both the mean and the standard deviation by that constant.

## Key terms

| Term | Meaning |
| --- | --- |
| Mean | Sum of the values divided by the number of values, $\bar x=\sum x/n$ |
| Median | Middle value of the ordered data |
| Mode | Most frequent value or class |
| Lower quartile $Q_1$ | Value with one quarter of the data below it |
| Upper quartile $Q_3$ | Value with three quarters of the data below it |
| Range | Maximum minus minimum |
| Interquartile range | $Q_3-Q_1$, the spread of the middle 50% of the data |
| Variance | Mean of the squared deviations from the mean |
| Standard deviation | Square root of the variance; spread about the mean in the data's units |
| Class midpoint | Middle value of a class interval, used for grouped data |
| Resistant | Not much changed by extreme values (median, IQR) |
| Skewed | Data with a long tail on one side; the mean is pulled towards the tail |
| Frequency, $f$ | Number of times a value or class occurs |

## Worked examples

### Example 1: mean and standard deviation of a list (4 marks)

The data are $2,5,5,8,10$. Find the mean and the standard deviation.

**Solution:** Mean $=\frac{2+5+5+8+10}{5}=\frac{30}{5}=6$. (M1)(A1) Deviations from $6$: $-4,-1,-1,2,4$; squares $16,1,1,4,16$; sum $=38$. Variance $=\frac{38}{5}=7.6$, so $\sigma=\sqrt{7.6}=2.76$ (3 s.f.). (M1)(A1)

### Example 2: grouped frequency table (5 marks)

A sample of 20 items has the distribution below. Find the mean and the standard deviation.

| Value $x$ | $1$ | $2$ | $3$ | $4$ |
| --- | --- | --- | --- | --- |
| Frequency $f$ | $5$ | $8$ | $4$ | $3$ |

**Solution:** $\sum f=20$; $\sum fx=5(1)+8(2)+4(3)+3(4)=5+16+12+12=45$; $\sum fx^2=5(1)+8(4)+4(9)+3(16)=5+32+36+48=121$. Mean $=\frac{45}{20}=2.25$. (M1)(A1) Variance $=\frac{121}{20}-2.25^2=6.05-5.0625=0.9875$, so $\sigma=\sqrt{0.9875}=0.994$ (3 s.f.). (M1)(A1)(A1)

### Example 3: comparing two groups (4 marks)

Machine A fills bags with mean mass $250$ g and standard deviation $2.1$ g. Machine B fills bags with mean mass $248$ g and standard deviation $5.4$ g. Compare the machines.

**Solution:** Machine A fills bags that are, on average, heavier: mean $250$ g against $248$ g. (A1) Machine A is more consistent (less variable), because its standard deviation is smaller: $2.1$ g against $5.4$ g. (A1) For machine A, typical bag masses lie within about $2.1$ g of $250$ g; for B they spread about $5.4$ g around $248$ g. (A1) If the target is $250$ g, choose A: it is closer to the target and more consistent. (A1)

### Example 4: the effect of an outlier (4 marks)

The data are $4,5,6,7,8$. Find the mean and median. A value of $40$ is added. Find the new mean and median and comment.

**Solution:** Original mean $=\frac{30}{5}=6$; median $=6$. (M1)(A1) With $40$: sum $=30+40=70$ and $n=6$, so new mean $=\frac{70}{6}=11.67$ (3 s.f.). Ordered data $4,5,6,7,8,40$: median $=\frac{6+7}{2}=6.5$. (M1)(A1) The mean rose from $6$ to $11.7$ while the median changed only from $6$ to $6.5$: the mean is pulled towards the outlier, the median is resistant.

## Exam technique and mark-scheme wording

- **Show the sums.** Write $\sum x$, $\sum x^2$, $n$ before substituting; method marks come from correct use of the formula, not the final answer.
- **Give units and context:** "mean mass $=250$ g", "standard deviation $=2.1$ g". Standard deviation has the same units as the data.
- **Comparison questions** need three sentences: value for A, value for B, conclusion in context ("A is more consistent because …"). Quote the numbers.
- **Grouped data:** state that the mean and standard deviation are estimates because the raw values are unknown and midpoints are assumed.
- **Calculator:** use the statistics mode for a large set, but write down $\sum x$ and $\sum x^2$ so the examiner sees the method.
- **"Do not accept"**: a negative standard deviation; "the mean is more than the median" without the comparison being used to comment on skew; giving the variance when the question asks for the standard deviation.
- For **AO3** questions on skewed data or outliers, recommend the **median and IQR** and say why.

## Common examiner mistakes

1. **Forgetting to take the square root** at the end: the variance is $7.6$ but the standard deviation is $2.76$.
2. **Using the wrong divisor** or mixing $n$ and $n-1$ within one calculation; use the divisor the question states.
3. **Dividing by the number of classes** instead of $\sum f$ in a frequency table.
4. **Giving a negative standard deviation.** The square root is always positive (or zero).
5. **Giving the standard deviation in squared units.** It has the same units as the data.
6. **Using the mean for categorical data.** Use the mode (or a table/diagram).
7. **Comparing groups using only the mean.** A comparison needs both an average and a measure of spread.
8. **Quoting the summarised calculator value without the sums** when the question says "show your working".

## Self-check quiz

1. Find the mean of $3,7,9,11$.
2. Find the median and the mode of $2,3,3,6,8,9$.
3. What does the standard deviation measure, and in what units is it?
4. What is the standard deviation of $5,5,5,5$?
5. Which measure of spread is resistant to outliers, and which common measure of spread is not?
6. For the data $1,3,5,7$, find the mean and the standard deviation.
7. Group A has mean $30$ and standard deviation $4$. Group B has mean $30$ and standard deviation $8$. Compare the groups.
8. Every value in a data set is increased by $5$. State the effect on the mean and on the standard deviation.

```youtube
id: 6FM_ycOZvSc
title: Measures of Central Tendency - Year 1 Statistics [A-level]
channel: 1st Class Maths
```

```youtube
id: oLX8lSadLjk
title: Variance and Standard Deviation - Year 1 Statistics [A-level]
channel: 1st Class Maths
```

## Self-check answers

1. $\frac{3+7+9+11}{4}=\frac{30}{4}=7.5$. (1 mark)
2. Ordered already; $n=6$, median $=\frac{3+6}{2}=4.5$; mode $=3$ (occurs twice). (2 marks)
3. It measures the spread of the values about the mean; it has the same units as the data. (1 mark)
4. $\sigma=0$, because every value equals the mean $5$ and all deviations are zero. (1 mark)
5. The interquartile range is resistant to outliers; the range is not, because it uses only the maximum and minimum. (1 mark)
6. Mean $=\frac{16}{4}=4$; squared deviations $(1-4)^2+(3-4)^2+(5-4)^2+(7-4)^2=9+1+1+9=20$; variance $=\frac{20}{4}=5$; $\sigma=\sqrt{5}=2.24$ (3 s.f.). (2 marks)
7. The means are equal ($30$ each), so on average the groups are the same. Group A is more consistent because its standard deviation is smaller ($4$ against $8$): its values are less spread out around $30$. (2 marks)
8. The mean increases by $5$; the standard deviation is unchanged (every value moves by the same amount, so the spread does not change). (2 marks)
