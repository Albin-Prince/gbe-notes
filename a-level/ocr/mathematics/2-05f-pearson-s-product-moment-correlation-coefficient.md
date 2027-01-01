**Specification:** OCR A Level Mathematics A H240 — 2.05f Pearson's product-moment correlation coefficient (Statistical hypothesis testing).

## What you need to know

**Analogy:** imagine drawing the best straight line through a scatter graph. Pearson's $r$ is a score from $-1$ to $+1$ for how tightly the points hug that line: $+1$ is a perfect upward line, $-1$ a perfect downward line, and $0$ is a shapeless cloud with no straight-line trend.

### 1. What $r$ measures

The **product-moment correlation coefficient** $r$ (Pearson's correlation coefficient) measures the strength and direction of the **linear** association between two variables $x$ and $y$ measured on the same items.

- $r$ always lies between $-1$ and $+1$: $-1 \le r \le 1$.
- The **sign** gives the direction: $r > 0$ means $y$ tends to increase as $x$ increases; $r < 0$ means $y$ tends to decrease as $x$ increases.
- The **magnitude** $\lvert r \rvert$ gives the strength: close to 1 is strong, close to 0 is weak.

| Value of $r$ | Interpretation |
|---|---|
| $r = 1$ | Perfect positive linear correlation: all points on a line of positive gradient |
| $r = 0.9$ | Strong positive linear correlation |
| $r = 0.4$ | Weak positive linear correlation |
| $r = 0$ | No linear correlation |
| $r = -0.35$ | Weak negative linear correlation |
| $r = -1$ | Perfect negative linear correlation: all points on a line of negative gradient |

### 2. The formula

Define three sums of products. With $n$ pairs of data:

$$S_{xx} = \sum x^2 - \frac{(\sum x)^2}{n} = \sum (x - \bar x)^2,$$

$$S_{yy} = \sum y^2 - \frac{(\sum y)^2}{n} = \sum (y - \bar y)^2,$$

$$S_{xy} = \sum xy - \frac{(\sum x)(\sum y)}{n} = \sum (x - \bar x)(y - \bar y).$$

Then

$$r = \frac{S_{xy}}{\sqrt{S_{xx}\,S_{yy}}}.$$

Here $\bar x = \frac{\sum x}{n}$ and $\bar y = \frac{\sum y}{n}$ are the means of the two variables. $S_{xx}$ and $S_{yy}$ are always positive; $S_{xy}$ can be positive, zero or negative, and its sign gives the sign of $r$.

### 3. Properties of $r$ you must know

1. $r$ is a pure number with no units (a dimensionless measure).
2. $r$ does not change if the units of $x$ or $y$ are changed, for example from cm to mm, or if a constant is added to all $x$ values. It is unaffected by **coding** (linear transformations of the data).
3. $r$ measures **linear** association only. A strong curved pattern can have $r$ close to 0.
4. $r$ is sensitive to **outliers**: one extreme point can change $r$ a lot.
5. $r = 0$ means no linear correlation, not that there is no relationship.
6. Correlation does not imply **causation**: a strong $r$ does not show that changes in $x$ cause changes in $y$.
7. The gradient $b$ of the regression line of $y$ on $x$ satisfies $b = \frac{S_{xy}}{S_{xx}} = r\frac{s_y}{s_x}$, where $s_x$ and $s_y$ are the standard deviations. So $r$ and the regression gradient always have the same sign.

### 4. Method for calculating $r$

1. Make a table with columns $x$, $y$, $x^2$, $y^2$, $xy$ and total each column.
2. Compute $S_{xx}$, $S_{yy}$ and $S_{xy}$ with the formulas above.
3. Substitute into $r = \frac{S_{xy}}{\sqrt{S_{xx} S_{yy}}}$.
4. Give $r$ to 3 significant figures (or as asked) and interpret the sign, the strength and any context.

## Key terms

| Term | Meaning |
|---|---|
| Bivariate data | Data with two measurements recorded on each item, giving pairs $(x, y)$ |
| Product-moment correlation coefficient $r$ | A number in $[-1, 1]$ measuring the strength and direction of linear association |
| $S_{xx}$ | $\sum x^2 - (\sum x)^2/n$, the sum of squared deviations of $x$ |
| $S_{yy}$ | $\sum y^2 - (\sum y)^2/n$, the sum of squared deviations of $y$ |
| $S_{xy}$ | $\sum xy - (\sum x)(\sum y)/n$, the sum of cross products |
| Positive correlation | $y$ tends to rise as $x$ rises; $r > 0$ |
| Negative correlation | $y$ tends to fall as $x$ rises; $r < 0$ |
| Correlation of $+1$ or $-1$ | All points lie exactly on a straight line |
| Linear association | Association described by a straight-line trend |
| Outlier | A point far from the pattern; it can change $r$ considerably |
| Coding | A linear change of units or shift; $r$ is unchanged by it |
| Causation | Change in $x$ directly causes change in $y$; $r$ alone never proves it |
| Dimensionless | $r$ has no units, so it is comparable between data sets |

## Worked examples

### Example 1 — Calculating $r$ (5 marks)

Five students' scores in two tests were $(1, 2)$, $(2, 4)$, $(3, 3)$, $(4, 5)$ and $(5, 6)$. Calculate Pearson's correlation coefficient and interpret it.

**Solution**

1. Totals: $\sum x = 15$, $\sum y = 20$, $\sum x^2 = 1 + 4 + 9 + 16 + 25 = 55$, $\sum y^2 = 4 + 16 + 9 + 25 + 36 = 90$, $\sum xy = 2 + 8 + 9 + 20 + 30 = 69$. (1 mark)
2. $S_{xx} = 55 - \frac{15^2}{5} = 55 - 45 = 10$. (1 mark)
3. $S_{yy} = 90 - \frac{20^2}{5} = 90 - 80 = 10$. (1 mark)
4. $S_{xy} = 69 - \frac{15 \times 20}{5} = 69 - 60 = 9$. (1 mark)
5. $r = \frac{9}{\sqrt{10 \times 10}} = \frac{9}{10} = 0.9$. (1 mark)
6. There is a strong positive linear correlation between the two test scores.

### Example 2 — Negative correlation (5 marks)

For the pairs $(2, 15)$, $(4, 12)$, $(6, 13)$, $(8, 8)$ and $(10, 7)$, calculate $r$ and the equation of the regression line of $y$ on $x$.

**Solution**

1. $\sum x = 30$, $\sum y = 55$, $\sum x^2 = 220$, $\sum y^2 = 651$, $\sum xy = 290$. (1 mark)
2. $S_{xx} = 220 - \frac{30^2}{5} = 220 - 180 = 40$; $S_{yy} = 651 - \frac{55^2}{5} = 651 - 605 = 46$; $S_{xy} = 290 - \frac{30 \times 55}{5} = 290 - 330 = -40$. (2 marks)
3. $r = \frac{-40}{\sqrt{40 \times 46}} = \frac{-40}{\sqrt{1840}} = -0.933$ (3 s.f.). (1 mark)
4. Gradient $b = \frac{S_{xy}}{S_{xx}} = \frac{-40}{40} = -1$; $\bar x = 6$, $\bar y = 11$, so the line passes through $(6, 11)$: $y - 11 = -1(x - 6)$, that is $y = 17 - x$. The negative gradient agrees with the negative $r$. (1 mark)

### Example 3 — Interpreting values (2 marks)

Interpret $r = 0.92$ and $r = -0.35$ in words.

**Solution**

1. $r = 0.92$: strong positive linear correlation: as the first variable increases, the second tends to increase closely in a straight-line pattern. (1 mark)
2. $r = -0.35$: weak negative linear correlation: as the first variable increases the second tends to decrease, but the points are widely scattered about any line. (1 mark)

### Example 4 — Coding and outliers (4 marks)

(a) Explain the effect on $r$ of multiplying every $y$ value by 2. (b) A data set has $r = 0.85$; one point far from the pattern is removed and $r$ rises to 0.97. Comment.

**Solution**

1. (a) $S_{xy}$ is multiplied by 2 and $S_{yy}$ by 4, so $\sqrt{S_{xx}S_{yy}}$ is multiplied by 2. (1 mark)
2. The factor 2 cancels in numerator and denominator, so $r$ is unchanged. (1 mark)
3. (b) The removed point acted as an outlier that weakened the linear pattern; the remaining data have a stronger positive linear relationship. (1 mark)
4. The analyst should check whether the outlier is a recording error or a genuine unusual value before removing it. (1 mark)

## Exam technique and mark-scheme wording

- **Marks for $r$:** usually one mark for the sums, marks for $S_{xx}$, $S_{yy}$ and $S_{xy}$ (or correct substitution), and an accuracy mark for $r$ to 3 significant figures. Show the formula and the substitution before the answer.
- **Check the sign first.** If $S_{xy} < 0$ then $r < 0$. A sign error is a common accuracy slip.
- **Interpretation wording:** "strong/weak positive/negative linear correlation between [variable 1] and [variable 2]". Include the words **linear** and **correlation**; say "association" only if you also say linear.
- **"Interpret $r$" vs "interpret the gradient"**: $r$ has no units and describes the strength of linear association; the gradient has units (units of $y$ per unit of $x$) and describes the rate of change.
- **AO3 comment marks:** "the correlation is based on only 5 pairs of data, so it may not be reliable"; "correlation does not imply that an increase in $x$ causes an increase in $y$; a third variable may explain both".
- **Allow / do not accept:** allow $r$ rounded to 2 or 3 decimal places if within tolerance of the exact value; do not accept "positive correlation" alone without a strength word such as strong, moderate or weak.

## Common examiner mistakes

1. Dividing by $n$ in the formulas for $S_{xx}$, $S_{yy}$ or $S_{xy}$ and mixing the two versions. Wrong: $S_{xx} = \sum x^2 - (\sum x)^2/n$; both denominators must be $n$.
2. Taking a square root of a negative $S_{xy}$. Wrong: $S_{xy}$ can be negative and is not on its own inside a square root; $r = S_{xy}/\sqrt{S_{xx}S_{yy}}$.
3. Keeping the units of $x$ or $y$ in the answer ("$r = 0.9$ kg"). Wrong: $r$ is dimensionless.
4. Claiming $r = 0.9$ means "90% of the variation is explained" or "90% accurate". Wrong: $r = 0.9$ means a strong positive linear correlation.
5. Saying "correlation 0.9 proves that studying causes higher scores". Wrong: correlation does not imply causation.
6. Interpreting $r = 0$ as "no relationship". Wrong: there may be a strong non-linear relationship.
7. Giving $r = 1.2$ (outside the range). Wrong: recheck the arithmetic, since $-1 \le r \le 1$ always.
8. Mixing up $x$ and $y$ in $S_{xy}$ and getting the wrong sign. Wrong: $S_{xy} = \sum xy - (\sum x)(\sum y)/n$; recheck the sums.

## Self-check quiz

1. State the formula for $r$ in terms of $S_{xx}$, $S_{yy}$ and $S_{xy}$, and define the three quantities.
2. Given $\sum x = 20$, $\sum y = 30$, $\sum xy = 140$, $n = 5$, $\sum x^2 = 110$ and $\sum y^2 = 205$, calculate $S_{xx}$, $S_{yy}$, $S_{xy}$ and $r$.
3. Interpret $r = -0.85$ in words.
4. True or false: "If $r = 0$ there is no relationship between the variables." Explain.
5. A data set has $r = 0.72$. Explain the effect on $r$ of doubling every $x$ value.
6. For a data set $r = 0.6$, $s_x = 4$ and $s_y = 2$. Find the gradient of the regression line of $y$ on $x$.
7. A student says "$r = 0.95$ shows that the number of hours of study causes higher exam marks". Explain the mistake and give another explanation.

```youtube
id: BXXtkYOqAfM
title: Pearson's Product Moment Correlation Coefficient - The formula | ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. $r = \frac{S_{xy}}{\sqrt{S_{xx}S_{yy}}}$, where $S_{xx} = \sum x^2 - \frac{(\sum x)^2}{n}$, $S_{yy} = \sum y^2 - \frac{(\sum y)^2}{n}$ and $S_{xy} = \sum xy - \frac{(\sum x)(\sum y)}{n}$. (2 marks)
2. $S_{xx} = 110 - \frac{400}{5} = 30$; $S_{yy} = 205 - \frac{900}{5} = 25$; $S_{xy} = 140 - \frac{600}{5} = 20$. $r = \frac{20}{\sqrt{30 \times 25}} = \frac{20}{\sqrt{750}} = 0.730$ (3 s.f.). (4 marks)
3. Strong negative linear correlation: as the first variable increases, the second tends to decrease closely in a straight-line pattern. (1 mark)
4. False. $r = 0$ means no **linear** correlation; there may be a strong non-linear relationship, for example a curve. (2 marks)
5. $S_{xy}$ is multiplied by 2 and $S_{xx}$ by 4, so $\sqrt{S_{xx}S_{yy}}$ is multiplied by 2 and the factors cancel. $r$ is unchanged at 0.72. (2 marks)
6. Gradient $b = r\frac{s_y}{s_x} = 0.6 \times \frac{2}{4} = 0.3$. (1 mark)
7. The mistake is assuming causation from correlation. A strong positive linear correlation could be caused by a third variable (for example students who revise more also sleep better) or by a common cause, or the link may be coincidental. Correlation does not imply causation. (2 marks)
