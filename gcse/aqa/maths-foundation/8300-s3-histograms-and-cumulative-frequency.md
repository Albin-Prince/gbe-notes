**Specification:** AQA GCSE Mathematics 8300 · **Sub-point:** S3 Histograms and cumulative frequency · **Tier:** Higher tier only

> **Higher tier only.** In AQA 8300, S3 (histograms with equal and unequal class intervals and cumulative frequency graphs) is Higher tier content only. Foundation tier students are **not** assessed on this sub-point. It is included here so the Foundation course list is complete; do not spend Foundation revision time on it.

## What you need to know

A histogram and a cumulative frequency graph both handle **grouped continuous data** — data where the values are measured, such as time, mass or length, and grouped into classes. With a grouped frequency table you cannot see the individual values, so these diagrams let you see the shape of the data and estimate values such as the median.

### Histograms

A **histogram** is a bar chart for continuous grouped data. The bars **touch** (there are no gaps) because the data are continuous. The key idea is: **the area of each bar represents the frequency**.

To make the bars fair when classes have different widths, the vertical axis is **frequency density**:

$$\text{frequency density} = \frac{\text{frequency}}{\text{class width}}$$

$$\text{frequency} = \text{frequency density} \times \text{class width}$$

- **Class width** is the difference between the upper and lower class boundaries. For $10 \le x < 20$, the width is $20 - 10 = 10$.
- Think of each bar as a rectangle: the **width** is the class width and the **height** is the frequency density. The **area** of the rectangle is the frequency.
- When class widths are unequal you **cannot** just compare the heights of the bars. A tall bar does not always mean a large frequency if the class is narrow. Compare **areas**.

**Step-by-step: drawing a histogram**

1. Make a table with columns: class, frequency, class width, frequency density.
2. Work out each class width by subtracting the lower boundary from the upper boundary.
3. Work out each frequency density = frequency ÷ class width.
4. Choose a sensible scale for frequency density on the vertical axis (for example 1 unit = 2 small squares).
5. Draw bars with **no gaps** on a continuous horizontal scale.
6. Label both axes (vertical: frequency density) and give the chart a title.

**Step-by-step: estimating a frequency from a histogram**

1. Read the class width for the bar.
2. Read its height (frequency density).
3. Multiply: frequency = frequency density × class width.

### Cumulative frequency

A **cumulative frequency** column adds a running total of the frequencies. The cumulative frequency at the end of a class is the total frequency up to the **upper boundary** of that class.

| Time $t$ (minutes) | Frequency | Cumulative frequency |
| --- | --- | --- |
| $0 \le t < 10$ | 5 | 5 |
| $10 \le t < 20$ | 9 | 14 |
| $20 \le t < 30$ | 14 | 28 |
| $30 \le t < 40$ | 8 | 36 |
| $40 \le t < 50$ | 4 | 40 |

- Plot each point at **(upper boundary, cumulative frequency)**: (10, 5), (20, 14), (30, 28), (40, 36), (50, 40).
- Join the points with a **smooth S-shaped curve**. Do not use a ruler for the curve; it should be smooth, not a set of straight lines.
- The total frequency $n$ is the last cumulative frequency (40 here).
- **Median:** find $n/2$ on the cumulative frequency axis, draw a horizontal line to the curve, then a vertical line down to read the value.
- **Lower quartile (LQ):** read from $n/4$. **Upper quartile (UQ):** read from $3n/4$.
- **Interquartile range** $\text{IQR} = \text{UQ} - \text{LQ}$. It is the spread of the middle 50% of the data.
- To find how many values are **above** a value: draw a vertical line up from that value to the curve, read across to the cumulative frequency, then subtract from $n$.
- A **box plot** summarises the same data: the box runs from LQ to UQ, with the median inside; the whiskers go to the lowest and highest values.

### Reading graphs accurately

- Use a ruler to draw horizontal and vertical lines to the curve.
- Read the value at the centre of the line.
- Answers read from a graph are **estimates**, so a small range of values is accepted.
- Do not forget the units.

## Key terms

| Term | Meaning |
| --- | --- |
| Histogram | A bar chart for continuous grouped data; the area of a bar = frequency |
| Frequency density | Frequency divided by class width; the height of a histogram bar |
| Class width | The difference between the upper and lower class boundaries |
| Continuous data | Data that can take any value in a range, such as time or length |
| Cumulative frequency | A running total of frequencies up to the upper boundary of a class |
| Upper boundary | The largest value that a class can contain (but does not include, for `<`) |
| Quartile | A value that divides the ordered data into four equal parts |
| Lower quartile (LQ) | The value at cumulative frequency $n/4$ |
| Upper quartile (UQ) | The value at cumulative frequency $3n/4$ |
| Interquartile range (IQR) | Upper quartile minus lower quartile; the spread of the middle 50% |
| Median | The middle value; on a cumulative frequency curve it is read at $n/2$ |
| Box plot | A diagram showing lowest, LQ, median, UQ and highest values |

## Worked examples

**Worked example 1 (histogram, frequency density; 4 marks).** A histogram shows the times taken by 68 students to run a race:

| Time $t$ (seconds) | Frequency |
| --- | --- |
| $0 \le t < 10$ | 8 |
| $10 \le t < 20$ | 20 |
| $20 \le t < 40$ | 30 |
| $40 \le t < 60$ | 10 |

Work out the frequency density for each class, and check the total frequency from the bar areas.

The class widths are $10$, $10$, $20$ and $20$.

- $0 \le t < 10$: frequency density $=\frac{8}{10}=0.8$
- $10 \le t < 20$: $\frac{20}{10}=2$
- $20 \le t < 40$: $\frac{30}{20}=1.5$
- $40 \le t < 60$: $\frac{10}{20}=0.5$

Check areas: $0.8\times10=8$, $2\times10=20$, $1.5\times20=30$, $0.5\times20=10$. Total $= 68$. ✓

(M1 for dividing frequency by class width, A1 for each correct density; B1 for the area check)

**Worked example 2 (estimating a frequency from a histogram; 2 marks).** A histogram bar for $60 \le t < 80$ has height (frequency density) $0.25$. Estimate the frequency of this class.

Class width $= 80 - 60 = 20$.

$$\text{frequency} = \text{frequency density} \times \text{class width} = 0.25 \times 20 = 5$$

(M1 for $0.25 \times 20$, A1 for 5)

**Worked example 3 (cumulative frequency curve; 6 marks).** The table shows the time $t$ minutes taken by 40 students to finish a puzzle. Use the cumulative frequency curve to estimate (a) the median, (b) the interquartile range, (c) the number of students who took 30 minutes or more.

| Time $t$ (min) | Frequency | Cumulative frequency |
| --- | --- | --- |
| $0 \le t < 10$ | 5 | 5 |
| $10 \le t < 20$ | 9 | 14 |
| $20 \le t < 30$ | 14 | 28 |
| $30 \le t < 40$ | 8 | 36 |
| $40 \le t < 50$ | 4 | 40 |

(a) $n=40$, so the median is at cumulative frequency $n/2 = 20$. Reading from the curve gives about **24 minutes**.
(M1 for using $n/2$, A1 for reading a sensible value, e.g. 23–25)

(b) LQ at $n/4 = 10$ gives about 17 min; UQ at $3n/4 = 30$ gives about 32 min. $\text{IQR} \approx 32 - 17 = 15$ min.
(M1 for reading both quartiles, A1 for $32-17$; accept 13–17)

(c) At 30 minutes the cumulative frequency is 28. So the number who took 30 minutes or more is $40 - 28 = 12$.
(M1 for subtracting from 40, A1 for 12)

**Worked example 4 (box plot; 2 marks).** A box plot has lowest value 4, lower quartile 10, median 16, upper quartile 24, highest value 30. Work out the interquartile range and describe the spread.

$\text{IQR} = 24 - 10 = 14$. The middle 50% of the values lie within 14 units; the total range is $30 - 4 = 26$, so the data are fairly spread out. (M1 for 24 − 10, A1 for 14)

## Exam technique and mark-scheme wording

- **Histograms:** the most common method mark is for using $\text{frequency density} = \frac{\text{frequency}}{\text{class width}}$. The accuracy mark is for the correct value. Always show the class width you used.
- **Reading a cumulative frequency curve:** show your construction lines on the graph. The mark scheme allows a small range for a value read from a curve; write your answer to the nearest sensible value (for example the nearest minute).
- **"Estimate"** tells you that the answer comes from reading a graph; **"work out"** or **"calculate"** means an exact calculation.
- **"You must show your working"** means method marks are available even if the final answer is wrong. Write down the formula or calculation you use.
- Give **units** and answer in a full sentence where the question asks you to interpret the data.
- For **comparing** distributions, quote the median and the spread and explain what they mean in context.

## Common examiner mistakes

- **Plotting frequency instead of frequency density** on the vertical axis of a histogram. When class widths are unequal this makes the bars wrong; the frequency is the area.
- **Using the wrong class width.** The class width for $10 \le t < 20$ is 10, not 20, and for $20 \le t < 40$ it is 20. Subtract the boundaries.
- **Assuming bars can be compared by height.** With unequal classes, a tall narrow bar can have a smaller frequency than a short wide bar. Compare areas.
- **Plotting cumulative frequency at the lower boundary or midpoint** instead of the upper boundary. Plot the total up to the end of the class.
- **Joining the points of a cumulative frequency curve with straight lines.** Draw a smooth curve.
- **Reading the median at the total frequency** instead of at $n/2$. The median is the middle value, at half the total.
- **Finding the range instead of the interquartile range.** IQR $=$ UQ $-$ LQ, not the largest minus the smallest.
- **Forgetting the units** or not giving the answer as a sentence when asked to describe the population.

## Self-check quiz

1. A class is $20 \le x < 50$ with frequency 18. Work out the frequency density.
2. A histogram bar has class width 10 and height (frequency density) 3.2. How many items does the bar represent?
3. Why is frequency density used on the vertical axis of a histogram?
4. A cumulative frequency curve has total frequency 80. At what cumulative frequency do you read (a) the median, (b) the upper quartile?
5. In the table, the class $10 \le t < 20$ has frequency 12. What is its class width?
6. A cumulative frequency curve shows 24 of 40 students had taken 30 minutes or less. How many took more than 30 minutes?
7. Why must the bars of a histogram touch?
8. A box plot has lower quartile 12 and upper quartile 34. Work out the interquartile range.

```youtube
id: NiAmwLiVGv0
title: Interpreting Histograms - GCSE Higher Maths
channel: 1st Class Maths
```

## Self-check answers

1. Class width $=50-20=30$. Frequency density $=\frac{18}{30}=0.6$. (M1, A1)
2. Frequency $=$ frequency density $\times$ class width $=3.2\times10=32$. (M1, A1)
3. Because the **area** of a bar must represent the frequency; dividing frequency by class width makes the areas correct even when class widths are unequal. (1 mark)
4. (a) Median at $n/2 = 40$. (b) Upper quartile at $3n/4 = 60$. (2 marks)
5. Class width $=20-10=10$. (1 mark)
6. $40-24=16$ students. (M1, A1)
7. The data are continuous, so there are no gaps between the classes; the bars cover the whole range without breaks. (1 mark)
8. $\text{IQR}=34-12=22$. (M1, A1)
