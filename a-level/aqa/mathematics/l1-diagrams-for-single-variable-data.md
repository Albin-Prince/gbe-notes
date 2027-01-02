**Specification:** AQA A-Level Mathematics 7357 — 3.12–3.16, 3.21 Statistics and use of data, L1.

## What you need to know

**Analogy:** a diagram is a map of the data. A bar chart is a row of buildings with equal-width plots; a histogram is a row of plots of different widths, so the area of each plot shows how many people live there, not the height. A picture that makes the area wrong hides the truth.

### 1. Single-variable data

**Single-variable (univariate) data** records one quantity for each item, for example the time each of 60 students takes to get to college. Types of variable:
- **Categorical:** a label or group (car, bus, walk, cycle).
- **Discrete:** counted values (number of buses, $0,1,2,\dots$).
- **Continuous:** measured values on a scale (time, height, mass).

### 2. Bar charts and pie charts (categorical data)

A **bar chart** shows the frequency of each category as a separate bar. The bars have gaps, and the height (or length) of each bar is the frequency. The order of the bars should normally follow the size of the frequencies.

A **pie chart** shows the proportion of each category as a slice of a circle. The angle of a slice is
$$\text{angle}=\frac{\text{frequency}}{\text{total}}\times360^\circ.$$
So a category with 25% of the data gets $0.25\times360^\circ=90^\circ$. Pie charts show proportions well; bar charts make comparison of frequencies easier.

### 3. Box plots

A **box-and-whisker plot** shows five summary values on a ruled scale:

| Feature | Shows |
| --- | --- |
| Left whisker end | Minimum (or smallest value that is not an outlier) |
| Left side of box | Lower quartile $Q_1$ |
| Line inside box | Median $Q_2$ |
| Right side of box | Upper quartile $Q_3$ |
| Right whisker end | Maximum (or largest value that is not an outlier) |

The width of the box is the **interquartile range**: $\text{IQR}=Q_3-Q_1$. It measures the spread of the middle 50% of the data. The full range is $\text{maximum}-\text{minimum}$.

A box plot can show **skew**: if the median sits to the left of the middle of the box and the right whisker is longer, the distribution is positively skewed (a long tail of high values).

### 4. Cumulative frequency graphs

**Cumulative frequency** is the running total of frequencies up to a value. In a table, the cumulative frequency is plotted against the **upper class boundary** (on a continuous scale), and the points are joined by a smooth curve or straight segments.

To read values for $n$ observations:
- lower quartile $Q_1$ at $\frac{n}{4}$,
- median $Q_2$ at $\frac{n}{2}$,
- upper quartile $Q_3$ at $\frac{3n}{4}$.

Go across from that cumulative frequency to the curve, then down to the horizontal axis. With grouped continuous data these are estimates, because the exact data values are not known.

### 5. Histograms

For **grouped continuous data**, a **histogram** has bars that touch. When class widths are unequal, the height of a bar is not the frequency. The vertical axis is **frequency density**:
$$\text{frequency density}=\frac{\text{frequency}}{\text{class width}}.$$
Then
$$\text{area of bar}=\text{frequency density}\times\text{class width}=\text{frequency}.$$
So in a histogram **area, not height, represents frequency**. When all classes have the same width, frequency density is proportional to frequency, and the histogram looks like a bar chart without gaps.

To estimate a frequency from a histogram bar, multiply the bar's width by its height. To estimate the frequency in part of a class, take the area of that part.

### 6. Reading and comparing diagrams

When you describe a distribution from a diagram, give:
1. **Typical value / location:** median or mean.
2. **Spread:** range or IQR.
3. **Shape:** skew and any outliers.
4. **Context:** say what the variable is and include units.

Comparing two box plots: quote both medians (to compare typical values), both IQRs or ranges (to compare spread), and then say which group is larger or more variable, in context.

## Key terms

| Term | Meaning |
| --- | --- |
| Single-variable data | Data recording one quantity for each item |
| Categorical data | Data that label a group |
| Discrete data | Counted data taking separate values |
| Continuous data | Measured data on a continuous scale |
| Bar chart | Chart with separate bars whose height is the frequency |
| Pie chart | Circle divided into slices whose angle is proportional to frequency |
| Box plot | Diagram showing minimum, $Q_1$, median, $Q_3$ and maximum |
| Interquartile range (IQR) | $Q_3-Q_1$, the spread of the middle half of the data |
| Skew | The direction of the longer tail of a distribution |
| Cumulative frequency | Running total of frequencies up to a value |
| Class boundary | Value halfway between the upper end of one class and the lower end of the next |
| Histogram | Chart with touching bars for grouped continuous data |
| Frequency density | Frequency divided by class width; the height of a histogram bar |

## Worked examples

### Example 1: pie chart angles (3 marks)

36 students were asked how they travel to college: 9 walk, 15 take the bus and 12 go by car. Work out the angle of each sector in a pie chart.

Solution: total $=36$, so one student is $\frac{360^\circ}{36}=10^\circ$ (M1). Walk: $9\times10^\circ=90^\circ$ (A1). Bus: $15\times10^\circ=150^\circ$; car: $12\times10^\circ=120^\circ$ (A1). Check: $90+150+120=360$.

### Example 2: histogram with unequal classes (4 marks)

The times $t$ (minutes) taken by 56 students to travel to college are grouped as $0\le t<10$ (frequency 12), $10\le t<20$ (frequency 20) and $20\le t<40$ (frequency 24). Calculate the frequency density for each class and describe the heights of the three bars.

Solution: frequency density $=\frac{\text{frequency}}{\text{class width}}$. For $0\le t<10$: $\frac{12}{10}=1.2$ (M1). For $10\le t<20$: $\frac{20}{10}=2.0$ (A1). For $20\le t<40$: $\frac{24}{20}=1.2$ (A1). The middle bar is the tallest even though the third class has more students, because the third bar is twice as wide; the areas are 12, 20 and 24 (E1).

### Example 3: reading quartiles from a cumulative frequency graph (4 marks)

A cumulative frequency graph for the times of 80 students is used to read: at cumulative frequency 40, 42 minutes; at 20, 30 minutes; at 60, 55 minutes. Estimate the median and the interquartile range.

Solution: the median is at $n/2=40$, giving about 42 minutes (M1 A1). $Q_1$ is at $n/4=20$, giving 30 minutes, and $Q_3$ is at $3n/4=60$, giving 55 minutes (M1). IQR $=55-30=25$ minutes (A1).

### Example 4: comparing two box plots (4 marks)

Two groups of runners, A and B, have times (minutes) shown by box plots.
Group A: minimum 20, $Q_1=40$, median 50, $Q_3=60$, maximum 90.
Group B: minimum 35, $Q_1=40$, median 45, $Q_3=50$, maximum 65.
Compare the two distributions.

Solution: the median time for group B (45 minutes) is lower than for group A (50 minutes), so B was typically faster (B1). The IQR for A is $60-40=20$ minutes and for B is $50-40=10$ minutes (M1). The range for A is $90-20=70$ minutes and for B is $65-35=30$ minutes (A1). Group A's times are more variable (wider box and longer whiskers), and A has a longer upper tail, so A is positively skewed; B is more consistent and also slightly positively skewed, though less so (B1).

## Exam technique and mark-scheme wording

- Label the vertical axis of a histogram **frequency density**. An answer with "frequency" on the axis, or with heights equal to frequencies when widths are unequal, loses marks.
- For a pie chart angle, write the fraction of the total first, then multiply by $360^\circ$. Show the check that angles add to $360^\circ$.
- For quartiles from a cumulative frequency graph, state the positions $\frac n4$, $\frac n2$, $\frac{3n}{4}$. The method mark is for using these positions; the accuracy mark is for the value read correctly.
- "Estimate" tells you that a graph reading is needed. Give the estimate to the accuracy the graph allows (usually the nearest unit or half-unit on the scale).
- When comparing box plots, quote numbers and then interpret. "Group B has a lower median (45 < 50), so B is typically faster" earns both marks.
- For skew from a box plot, refer to the box and whisker lengths: a longer right whisker or a median closer to $Q_1$ means positive skew.

## Common examiner mistakes

1. Remembering area, not height, represents frequency in a histogram.
2. Drawing histogram bars with gaps or with unequal widths and equal heights for equal frequencies.
3. Plotting cumulative frequency against the class midpoint or lower boundary instead of the upper class boundary.
4. Reading the quartile positions as $n/4$, $n/2$, $3n/4$ values on the vertical axis but then going across to the horizontal axis along the wrong line.
5. Confusing the IQR with the full range: IQR $=Q_3-Q_1$ ignores the bottom and top quarters.
6. Saying "the median is 50 marks" without the context or the unit.
7. Working out a pie chart angle by dividing the frequency by 360 instead of by the total.
8. Describing only the typical value and forgetting spread when asked to compare two distributions.

## Self-check quiz

1. 200 customers chose cash (80), card (70) or voucher (50). Find the pie chart angle for each and check that they add to $360^\circ$.
2. A class has width 5 and frequency 15. Another class has width 20 and frequency 28. Find the frequency density of each.
3. A histogram bar has class width 15 and height 2.4. Find the frequency it represents.
4. A cumulative frequency graph has 120 observations. At what cumulative frequencies are $Q_1$, the median and $Q_3$ read?
5. A box plot has $Q_1=42$, median 55 and $Q_3=70$. Find the IQR.
6. An outlier is defined as a value more than $1.5\times\text{IQR}$ above $Q_3$. For the data in question 5, find the upper limit.
7. Explain why frequency density is used on the vertical axis of a histogram with unequal class widths.
8. Group X has median 20 and IQR 8; group Y has median 26 and IQR 4. Compare the two groups, in context.

```youtube
id: rvrJenFJhbs
title: Outliers, Box Plots and Cumulative Frequency - Year 1 Statistics [A-level]
channel: 1st Class Maths
```

```youtube
id: -mkWGFfq94w
title: A-Level Maths: L1-06 [Data: Histograms]
channel: TLMaths
```

## Self-check answers

1. Cash: $\frac{80}{200}\times360^\circ=144^\circ$ (1 mark); card: $\frac{70}{200}\times360^\circ=126^\circ$ (1 mark); voucher: $\frac{50}{200}\times360^\circ=90^\circ$; check $144+126+90=360$ (1 mark).
2. First: $\frac{15}{5}=3$ (1 mark); second: $\frac{28}{20}=1.4$ (1 mark).
3. Frequency $=2.4\times15=36$ (1 mark).
4. $Q_1$ at $\frac{120}{4}=30$ (1 mark), median at $\frac{120}{2}=60$ (1 mark), $Q_3$ at $\frac{3\times120}{4}=90$ (1 mark).
5. IQR $=70-42=28$ (1 mark).
6. Upper limit $=70+1.5\times28=70+42=112$ (1 mark).
7. Because area represents frequency: frequency density $\times$ class width $=$ frequency (1 mark). With unequal widths, equal heights would give different frequencies, so the heights must be scaled to keep area equal to frequency (1 mark).
8. Group Y has the higher median (26 compared with 20), so a typical value in Y is larger (1 mark). Group X has the larger IQR (8 compared with 4), so X is more variable and less consistent (1 mark).
