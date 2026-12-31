**Specification:** AQA GCSE Mathematics 8300 (Higher tier) · **Sub-point:** S3 Histograms and cumulative frequency diagrams · **Tier:** Higher

## What you need to know

When a set of data has many different values, we put the values into **groups** (also called **classes**). A group such as "$10 < t \le 20$" means "more than 10 and up to and including 20". This makes the data easier to handle. Two diagrams are used a lot for grouped continuous data:

- a **histogram**, which shows the shape of the distribution;
- a **cumulative frequency graph**, which lets you read off the median, quartiles and percentiles.

### Grouped frequency tables

A grouped frequency table lists **class intervals** and the **frequency** (how many values fall in each interval). Here is an example.

| Time $t$ (minutes) | Frequency |
| --- | --- |
| $0 < t \le 10$ | 6 |
| $10 < t \le 20$ | 12 |
| $20 < t \le 30$ | 9 |
| $30 < t \le 40$ | 3 |

The **class width** of an interval is the difference between the top and bottom values: for $10 < t \le 20$ the class width is $20 - 10 = 10$. You cannot use the numbers as they are to draw a bar chart, because each interval covers a range of values. You need a histogram instead.

### Histograms: frequency density

The key idea of a histogram is that the **area of a bar** is proportional to the frequency. If the class widths are all the same, the bars can simply be as tall as the frequencies. When the class widths are different, you must use **frequency density**:

$$\text{frequency density} = \frac{\text{frequency}}{\text{class width}}$$

The frequency density is the **height** of the bar. This keeps the rule "area = frequency" true for every bar:

$$\text{area of bar} = \text{class width} \times \text{frequency density} = \text{frequency}$$

The axes are labelled **frequency density** (vertical) and the variable (horizontal). Bars are drawn **touching each other**, because the data is continuous.

**How to draw a histogram**

1. Add a class-width column and a frequency-density column to the table.
2. Work out the frequency density for each class: frequency divided by class width.
3. Write a sensible vertical scale that covers the largest frequency density.
4. Draw each bar over its class interval, with height equal to the frequency density.
5. Label both axes. Do not leave gaps between bars.

**How to read a histogram**

- To find the frequency of a class, multiply the class width by the bar height: $\text{frequency} = \text{width} \times \text{height}$.
- To find a frequency density, divide the frequency by the class width.
- A tall bar means a high frequency density, not necessarily a high frequency. A wide bar can represent a large frequency even when it is short.

**Example table with unequal class widths**

| Mass $m$ (kg) | Frequency | Class width | Frequency density |
| --- | --- | --- | --- |
| $0 < m \le 10$ | 8 | 10 | 0.8 |
| $10 < m \le 20$ | 16 | 10 | 1.6 |
| $20 < m \le 30$ | 12 | 10 | 1.2 |
| $30 < m \le 50$ | 10 | 20 | 0.5 |

For the last class: frequency density $= 10 / 20 = 0.5$. The bar is only 0.5 high, but it is twice as wide. Its area is $20 \times 0.5 = 10$, which is the frequency. That works. A common mistake is to draw a bar 10 high for the last class because the frequency is 10. That would make the area 200, which is wrong.

### Why histograms are useful

A histogram shows the **shape** of a distribution: where the data is concentrated, whether it is roughly symmetrical, and whether it has a peak. You can compare two histograms to see how the shapes differ. It is used for **grouped continuous** data or grouped discrete data with wide groups.

### Cumulative frequency

**Cumulative frequency** means a **running total** of the frequencies. Add a cumulative frequency column to a grouped frequency table by adding each frequency to the total so far.

For the times table above:

| Time $t$ (minutes) | Frequency | Cumulative frequency |
| --- | --- | --- |
| $0 < t \le 10$ | 6 | 6 |
| $10 < t \le 20$ | 12 | 18 |
| $20 < t \le 30$ | 9 | 27 |
| $30 < t \le 40$ | 3 | 30 |

The last value in the cumulative frequency column is the total number of values ($30$).

To draw a **cumulative frequency graph**:

1. Plot the cumulative frequency against the **upper class boundary** (the top value) of each class: $(10, 6)$, $(20, 18)$, $(30, 27)$, $(40, 30)$.
2. Plot a starting point at the lower boundary of the first class with cumulative frequency $0$, here $(0, 0)$.
3. Join the points with a smooth curve (or straight line segments if the data is grouped discrete).
4. The graph never goes down. Its highest point is the total frequency.

### Reading values from a cumulative frequency graph

Suppose there are $n$ values.

- The **median** is the value at cumulative frequency $n/2$ (half of the total).
- The **lower quartile** ($Q_1$) is the value at cumulative frequency $n/4$ (one quarter).
- The **upper quartile** ($Q_3$) is the value at cumulative frequency $3n/4$ (three quarters).
- The **interquartile range** is $\text{IQR} = Q_3 - Q_1$. It measures the spread of the middle 50% of the data.
- A **percentile** is the value below which a given percentage of the data lies. For example, the 10th percentile is at cumulative frequency $0.1n$.

To read a value from the graph: start on the vertical axis at the required cumulative frequency, move horizontally to the curve, then move vertically down to read the value on the horizontal axis.

**When to use which diagram**

- Use a **cumulative frequency graph** when you need the median, quartiles, percentiles or interquartile range, or the number of values below or above a certain value.
- Use a **histogram** when you want to see the shape of grouped continuous data, especially with unequal class widths.
- Use a **box plot** to display the median, quartiles and range of a distribution and to compare distributions quickly.

## Key terms

| Term | Meaning |
| --- | --- |
| Class interval | A group of values in a grouped frequency table, for example $10 < t \le 20$ |
| Class width | The difference between the upper and lower class boundaries |
| Frequency | The number of values in a class |
| Frequency density | Frequency divided by class width; the height of a bar in a histogram |
| Histogram | A diagram for grouped continuous data where the area of each bar is proportional to the frequency |
| Cumulative frequency | A running total of the frequencies |
| Upper class boundary | The top value of a class interval, where a cumulative frequency point is plotted |
| Median | The middle value when data is in order; read at cumulative frequency $n/2$ |
| Lower quartile ($Q_1$) | The value one quarter of the way through the data; read at cumulative frequency $n/4$ |
| Upper quartile ($Q_3$) | The value three quarters of the way through the data; read at cumulative frequency $3n/4$ |
| Interquartile range (IQR) | $Q_3 - Q_1$; the spread of the middle half of the data |
| Percentile | The value below which a given percentage of the data lies |

## Worked examples

**Worked example 1 (histogram with equal class widths, 3 marks).** The table shows the time taken by 30 students to complete a task. Draw a histogram.

| Time $t$ (minutes) | Frequency |
| --- | --- |
| $0 < t \le 10$ | 6 |
| $10 < t \le 20$ | 12 |
| $20 < t \le 30$ | 9 |
| $30 < t \le 40$ | 3 |

Every class has width 10, so the frequency densities are:

- $0 < t \le 10$: $6 \div 10 = 0.6$ (M1)
- $10 < t \le 20$: $12 \div 10 = 1.2$ (A1)
- $20 < t \le 30$: $9 \div 10 = 0.9$
- $30 < t \le 40$: $3 \div 10 = 0.3$

Draw bars over each interval with heights $0.6$, $1.2$, $0.9$ and $0.3$. Label the vertical axis "Frequency density" and the horizontal axis "Time (minutes)" (A1). The bars touch.

**Worked example 2 (histogram with unequal class widths, 4 marks).** The table shows the masses of 46 parcels. Work out the frequency density for each class and describe the bar for $30 < m \le 50$.

| Mass $m$ (kg) | Frequency |
| --- | --- |
| $0 < m \le 10$ | 8 |
| $10 < m \le 20$ | 16 |
| $20 < m \le 30$ | 12 |
| $30 < m \le 50$ | 10 |

Class widths: $10$, $10$, $10$ and $20$ (B1).
Frequency densities:
- $8 \div 10 = 0.8$ (M1)
- $16 \div 10 = 1.6$ (A1)
- $12 \div 10 = 1.2$
- $10 \div 20 = 0.5$ (A1)

The last bar covers $30$ to $50$ on the horizontal axis and has height $0.5$. Its area is $20 \times 0.5 = 10$, which matches the frequency.

**Worked example 3 (frequency from a histogram, 2 marks).** In a histogram, the bar for $20 < x \le 30$ has height 4, and the bar for $40 < x \le 45$ has height 3. Work out the frequency for each class.

- For $20 < x \le 30$: class width $= 10$, so frequency $= 10 \times 4 = 40$ (M1 A1).
- For $40 < x \le 45$: class width $= 5$, so frequency $= 5 \times 3 = 15$ (M1 A1).

**Worked example 4 (cumulative frequency graph, 5 marks).** The table shows the lengths of 40 leaves. Draw a cumulative frequency graph and use it to estimate the median, the quartiles and the interquartile range.

| Length $l$ (mm) | Frequency |
| --- | --- |
| $0 < l \le 10$ | 4 |
| $10 < l \le 20$ | 8 |
| $20 < l \le 30$ | 10 |
| $30 < l \le 40$ | 12 |
| $40 < l \le 50$ | 6 |

Running totals: $4$, $12$, $22$, $34$, $40$ (M1).

Plot the points at the upper class boundaries: $(10, 4)$, $(20, 12)$, $(30, 22)$, $(40, 34)$, $(50, 40)$, and start at $(0, 0)$. Join with a smooth curve (A1).

- Total $n = 40$, so the median is at cumulative frequency $20$. Read across from 20 to the curve and down: the value is about $28$ mm (M1 A1).
- Lower quartile: cumulative frequency $n/4 = 10$. This gives about $17.5$ mm.
- Upper quartile: cumulative frequency $3n/4 = 30$. This gives about $37$ mm.
- Interquartile range $= 37 - 17.5 = 19.5$ mm (A1).

The exact readings depend on your curve. Any sensible value within about 1 mm is accepted, and the mark scheme follows through from your readings.

## Exam technique and mark-scheme wording

- **Always show the frequency density column.** A histogram question usually gives a mark for working out frequency density ($\text{frequency} \div \text{class width}$) before any drawing mark.
- **Label the vertical axis "Frequency density".** Writing "Frequency" on the vertical axis of a histogram with unequal class widths loses the accuracy mark.
- **Use the correct scale.** Choose a scale that fits the largest frequency density, and label every axis. Marks are given for a sensible scale.
- **Draw bars touching** for continuous data. For grouped discrete data (for example number of people), bars may still touch in a histogram if the groups are written as class intervals.
- **For a cumulative frequency graph**, remember to plot the cumulative frequency against the **upper class boundary**, and include the point at the lower boundary with cumulative frequency zero. Do not plot against the midpoints.
- **Read the graph carefully.** On a cumulative frequency graph, the median is at $n/2$, not at the midpoint of the axis. An exam answer will say "read at cumulative frequency 20" for a total of 40.
- **Estimate from your own graph** and state the reading. Mark schemes allow a small range for readings from a curve. Do not give an answer that is far outside the range of the data.
- **Percentiles**: for the 10th percentile use $0.1n$, and for the 90th percentile use $0.9n$.
- **Explain what the diagram shows in context.** For example, "The median time is about 24 minutes, so half the students finished in 24 minutes or less."
- **Do not confuse the two diagrams.** A histogram shows frequency density; a cumulative frequency graph shows running totals. A question that asks "use your graph to find the median" needs the cumulative frequency graph.

## Common examiner mistakes

- **Using frequency as the bar height when class widths are unequal.** You must use frequency density, $\text{frequency} \div \text{class width}$. A bar that is too tall gives the wrong area.
- **Forgetting to work out the class width.** For $30 < m \le 50$ the width is $20$, not $30$ and not $50$.
- **Writing "Frequency" on the vertical axis of a histogram.** The label must be "Frequency density".
- **Leaving gaps between histogram bars.** Continuous data has no gaps, so bars should touch.
- **Plotting cumulative frequency against midpoints.** Plot at the top of each class (the upper class boundary).
- **Forgetting the starting point $(0, 0)$** or starting the curve at the first upper boundary. The curve must start at the lower boundary of the first class with cumulative frequency 0.
- **Reading the median at the wrong cumulative frequency.** Use $n/2$, and for quartiles use $n/4$ and $3n/4$. Using $n/2$ on the horizontal axis gives the wrong answer.
- **Confusing cumulative frequency with frequency.** A cumulative frequency of 20 means 20 values so far, not the 20th value on the horizontal axis.
- **Computing frequency from a histogram as "height" only.** Frequency is width $\times$ height. A bar that is 5 wide and 0.8 high has frequency 4.
- **Giving an answer without units or context.** Write "28 mm" or "about 28 minutes", not just "28".

## Self-check quiz

1. State the formula for frequency density in a histogram.
2. A class interval is $10 < t \le 25$ and its frequency is 18. Work out the class width and the frequency density.
3. Complete the cumulative frequency column for the table: $0<t\le5$ frequency 7; $5<t\le10$ frequency 9; $10<t\le15$ frequency 4.
4. On a cumulative frequency graph with total frequency $n = 60$, at what cumulative frequency do you read (a) the median, (b) the lower quartile, (c) the upper quartile?
5. A histogram bar for $40 < t \le 50$ has height 2.5. Work out the frequency.
6. A histogram has a bar for $20 < x \le 30$ with height 3.2 and a bar for $30 < x \le 35$ with height 5. Work out the total frequency of the two classes.
7. Explain why the vertical axis of a histogram with unequal class widths is labelled "frequency density" and not "frequency".
8. The interquartile range of two data sets is 6 and 15. What does this tell you about the two distributions? Which diagram would you use to show this?

```youtube
id: g7Jnrf0g2tQ
title: Drawing Histograms - GCSE Higher Maths
channel: 1st Class Maths
```

```youtube
id: PzBE82c1dfY
title: Cumulative Frequency Diagrams - GCSE Higher Maths
channel: 1st Class Maths
```

## Self-check answers

1. $\text{frequency density} = \dfrac{\text{frequency}}{\text{class width}}$ (B1).
2. Class width $= 25 - 10 = 15$ (B1). Frequency density $= 18 \div 15 = 1.2$ (M1 A1).
3. Running total: $7$, $7 + 9 = 16$ (M1), $16 + 4 = 20$ (A1). The total frequency is 20.
4. (a) Median at $n/2 = 30$ (B1). (b) Lower quartile at $n/4 = 15$ (B1). (c) Upper quartile at $3n/4 = 45$ (B1).
5. Frequency $= \text{width} \times \text{height} = 10 \times 2.5 = 25$ (M1 A1).
6. $20 < x \le 30$: $10 \times 3.2 = 32$ (M1). $30 < x \le 35$: $5 \times 5 = 25$ (M1). Total $= 32 + 25 = 57$ (A1).
7. Because the bars have different widths, so frequency is represented by the **area** of the bar, not its height (B1). Frequency density is frequency divided by class width, so area $=$ width $\times$ height $=$ frequency (B1).
8. The second data set has a much larger spread in the middle 50% of its values; its values are more spread out (B1). The first has the middle half closer together. Use box plots to show the quartiles and compare the spread (B1).
