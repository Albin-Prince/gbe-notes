**Specification:** OCR A Level Mathematics A H240 — 2.02d Informal interpretation of correlation (Data presentation and interpretation).

## What you need to know

**Correlation** describes how closely two variables follow a linear (straight-line) relationship, and in which direction. This note is about interpreting correlation informally — from the scatter diagram and from the value of the product-moment correlation coefficient $r$ — before you meet the formal hypothesis test in 2.05.

**Analogy:** correlation is like judging how tidy a queue of people is. A perfectly straight single-file line is correlation $+1$ (or $-1$); a loose crowd that still drifts in one direction is weak correlation; a circular crowd has no linear correlation at all, even if it is very organised.

### 1. The product-moment correlation coefficient $r$

The correlation coefficient $r$ measures the strength and direction of the **linear** association between two variables. It is calculated from the same sums of squares used for the regression line:

$$r=\frac{S_{xy}}{\sqrt{S_{xx}\,S_{yy}}}, \qquad S_{yy}=\sum y^2-\frac{(\sum y)^2}{n}$$

- $r$ is a number between $-1$ and $+1$: $-1\le r\le 1$.
- $r=+1$: perfect positive linear correlation (all points on a straight line with positive gradient).
- $r=-1$: perfect negative linear correlation (all points on a straight line with negative gradient).
- $r=0$: no linear correlation. The points may still show a **non-linear** pattern (e.g. a curve).
- $|r|$ measures strength: values close to 1 mean strong linear correlation; values close to 0 mean weak or no linear correlation.

| Value of $r$ | Informal description |
| --- | --- |
| $r=1$ or $r=-1$ | Perfect positive / negative linear correlation |
| $0.9 \le r < 1$ (or $-1 < r \le -0.9$) | Very strong |
| $0.7 \le |r| < 0.9$ | Strong |
| $0.4 \le |r| < 0.7$ | Moderate |
| $0 < |r| < 0.4$ | Weak |
| $r=0$ | No linear correlation |

These bands are a guide, not exact rules: OCR accepts any reasonable description, as long as you also give the direction.

### 2. Sign and magnitude

- The **sign** tells you the direction: $r>0$ means as $x$ increases, $y$ tends to increase; $r<0$ means as $x$ increases, $y$ tends to decrease.
- The **magnitude** $|r|$ tells you the strength: the closer to 1, the tighter the points lie to a straight line.
- $r=-0.9$ is just as strong as $r=+0.9$; the minus sign is only the direction.

### 3. Calculating $r$ — numbered steps

1. List $x$ and $y$ and find $\sum x$, $\sum y$, $\sum x^2$, $\sum y^2$, $\sum xy$ and $n$.
2. Compute $S_{xx}=\sum x^2-\frac{(\sum x)^2}{n}$, $S_{yy}=\sum y^2-\frac{(\sum y)^2}{n}$ and $S_{xy}=\sum xy-\frac{(\sum x)(\sum y)}{n}$.
3. Substitute: $r=\dfrac{S_{xy}}{\sqrt{S_{xx}S_{yy}}}$.
4. Check the sign (same sign as $S_{xy}$) and that $-1\le r\le 1$; a value outside this range means a slip.
5. Interpret in context: direction, strength and linear form.

### 4. What $r$ does not tell you

- **It measures only linear correlation.** A perfect curve (e.g. $y=x^2$ for $x$ from $-3$ to $3$) can have $r=0$ even though the relationship is exact.
- **It ignores subgroups.** Two separate clusters can give a strong overall $r$ even when there is no relationship inside each cluster.
- **It is affected by outliers.** One extreme point can push $r$ close to $\pm1$ or down near 0.
- **It says nothing about causation.** A strong $r$ does not prove that $x$ causes $y$ (see 2.02e).
- **It has no units**, and the value of $r$ is unchanged by changing the units of either variable.

### 5. Interpreting a scatter diagram informally

1. Direction: positive, negative or none.
2. Strength: strong, moderate or weak.
3. Form: linear or non-linear.
4. Anything unusual: outliers, clusters or subgroups.
5. Context sentence: what the direction means for the real variables.

## Key terms

| Term | Meaning |
| --- | --- |
| Correlation | The strength and direction of a linear association between two variables |
| Product-moment correlation coefficient | $r=\frac{S_{xy}}{\sqrt{S_{xx}S_{yy}}}$, a number from $-1$ to $1$ |
| Positive correlation | Both variables tend to increase together |
| Negative correlation | One variable tends to decrease as the other increases |
| Perfect correlation | All the points lie exactly on a straight line, $r=\pm1$ |
| Zero correlation | No linear relationship, $r=0$ |
| $S_{xx}$ | $\sum x^2-\frac{(\sum x)^2}{n}$, a measure of the spread of $x$ |
| $S_{yy}$ | $\sum y^2-\frac{(\sum y)^2}{n}$ |
| $S_{xy}$ | $\sum xy-\frac{(\sum x)(\sum y)}{n}$, a measure of how $x$ and $y$ vary together |
| Outlier | A point far from the overall pattern, which can distort $r$ |
| Subgroup | A distinct group in the data with its own pattern |
| Non-linear relationship | A relationship that is a curve, not a straight line |

## Worked examples

### Example 1: interpreting $r$ (2 marks)

Data on the distance driven (miles) and the value of 20 second-hand cars gave $r=-0.84$. Interpret this value.

1. The value is negative, so cars driven further have lower values on average. (1 mark)
2. The magnitude is close to 1, so the correlation is strong: the points lie fairly closely to a straight line. (1 mark)

### Example 2: calculating $r$ (5 marks)

For $n=5$ pairs of values: $\sum x=15$, $\sum y=25$, $\sum x^2=55$, $\sum y^2=145$, $\sum xy=83$. Find $r$ and interpret it.

1. $S_{xx}=55-\frac{15^2}{5}=55-45=10$. $S_{yy}=145-\frac{25^2}{5}=145-125=20$. $S_{xy}=83-\frac{15\times 25}{5}=83-75=8$. (M1, A1, A1)
2. $r=\frac{8}{\sqrt{10\times 20}}=\frac{8}{\sqrt{200}}=\frac{8}{14.142}=0.566$ (to 3 d.p.). (M1, A1)
3. So $r\approx 0.57$: moderate positive linear correlation. (1 mark)

### Example 3: the effect of a curve or a subgroup (3 marks)

A company plots monthly advertising spend against sales for 12 months and finds $r=0.10$. The scatter shows sales flat for spend below £2000 and then rising steeply for spend above £2000. Explain why $r$ is close to zero.

1. The scatter is not linear: the shape is flat at first and then rises steeply, so a straight line does not describe the data. (1 mark)
2. $r$ measures only linear correlation, so a strong non-linear pattern can give an $r$ close to zero. (1 mark)
3. The company should look at the scatter diagram and fit a different model (e.g. two separate lines), not conclude that advertising has no effect. (1 mark)

### Example 4: effect of an outlier (2 marks)

A data set of 10 points has $r=0.35$. One point is removed as an outlier and the remaining 9 points give $r=0.88$. Explain what this suggests.

1. The single outlier was weakening the apparent linear relationship; without it the remaining points show strong positive linear correlation. (1 mark)
2. The outlier should be checked for being a recording error; if it is genuine it must be kept, and the strong correlation cannot be claimed without mentioning the outlier. (1 mark)

## Exam technique and mark-scheme wording

- "Interpret the value of $r$": two marks usually — one for the direction (sign) and one for the strength (magnitude). Add a context sentence: "as distance driven increases, the value of the car tends to decrease".
- "Calculate $r$": show $S_{xx}$, $S_{yy}$ and $S_{xy}$ (or $\sum x$, $\sum y$, etc.) before substituting. Give $r$ to 3 significant figures unless told otherwise.
- Never write "$r=0.85$, so there is a strong relationship" without direction: say "strong positive linear correlation".
- "Explain why the correlation coefficient may not be appropriate": say that the scatter is curved (non-linear), or that there are distinct subgroups, or that an outlier is distorting it.
- "Give a limitation of using $r$": $r$ measures only linear association; it is affected by outliers and subgroups; it does not prove causation.
- Do not accept "correlation is close" or "strong correlation" without the direction and the word "linear" when precision is expected.
- Recall that $r$ has no units and is unaffected by linear changes of scale (e.g. converting km to miles), so the same $r$ applies in either unit.

## Common examiner mistakes

1. Treating $r=-0.9$ as weak because it is negative. Correct: the sign gives direction and $|r|=0.9$ shows strong correlation.
2. Calling $r=0$ "no relationship". Correct: no **linear** relationship; the scatter may be strongly curved.
3. Missing the division by $n$ in $S_{xy}$ or $S_{xx}$. Correct: $S_{xy}=\sum xy-\frac{(\sum x)(\sum y)}{n}$.
4. Interpreting $r$ without saying which variable is on which axis. Correct: state the direction in terms of the named variables.
5. Ignoring an outlier that dominates $r$. Correct: identify it and comment on its effect on the value of $r$.
6. Reporting $r=56.6$ instead of $0.566$ because the product was not square-rooted correctly. Correct: $r$ must lie between $-1$ and $1$; check the sign and size.
7. Claiming that a strong $r$ proves a cause-and-effect link. Correct: correlation does not imply causation.
8. Writing "positive correlation" to mean "strong correlation". Correct: positive means the direction; strength is a separate word (weak, moderate, strong).

## Self-check quiz

1. State the range of possible values of $r$ and what $r=1$, $r=-1$ and $r=0$ each mean.
2. A data set gives $r=-0.72$. Describe the correlation in words.
3. Define the three quantities $S_{xx}$, $S_{yy}$ and $S_{xy}$.
4. For $n=4$: $\sum x=20$, $\sum y=30$, $\sum x^2=110$, $\sum y^2=250$, $\sum xy=163$. Calculate $r$.
5. Give one reason why $r=0$ does not mean the two variables are unrelated.
6. What happens to $r$ if every $x$ value is doubled? Give a reason.
7. A scatter diagram shows two separate clusters, each with no pattern inside, but the overall cloud of points slopes upwards. Explain why the overall $r$ may be large.
8. State one limitation of using only $r$ to describe a bivariate data set.

```youtube
id: diBQrQj5sqw
title: A-Level Maths: L2-05 [Scatter Graphs: ‘Guessing’ the PMCC]
channel: TLMaths
```

## Self-check answers

1. $-1\le r\le 1$; $r=1$ is perfect positive linear correlation (all points on a line of positive gradient); $r=-1$ is perfect negative linear correlation; $r=0$ is no linear correlation. (3 marks)
2. Moderate (to strong) negative linear correlation. (1 mark)
3. $S_{xx}=\sum x^2-\frac{(\sum x)^2}{n}$; $S_{yy}=\sum y^2-\frac{(\sum y)^2}{n}$; $S_{xy}=\sum xy-\frac{(\sum x)(\sum y)}{n}$. (3 marks)
4. $S_{xx}=110-\frac{400}{4}=10$; $S_{yy}=250-\frac{900}{4}=25$; $S_{xy}=163-\frac{600}{4}=13$; $r=\frac{13}{\sqrt{250}}=0.822$ (3 d.p.). (4 marks)
5. The variables may have a strong non-linear (curved) relationship; $r$ only measures linear correlation. (1 mark)
6. $r$ is unchanged, because $r$ is unaffected by a change of scale: the standardised measure has no units. (1 mark)
7. The clusters differ from each other (for example, two different groups with different means), so the overall trend comes from the gap between the groups, not from a link within either group; $r$ can then be large even though there is no pattern inside each subgroup. (2 marks)
8. $r$ ignores shape and subgroups, can be distorted by an outlier, and says nothing about causation. (1 mark)
