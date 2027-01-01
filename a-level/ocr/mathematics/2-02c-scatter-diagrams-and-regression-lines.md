**Specification:** OCR A Level Mathematics A H240 — 2.02c Scatter diagrams and regression lines (Data presentation and interpretation).

## What you need to know

Bivariate data is data on **two** variables measured on the same individual, for example height and shoe size. A scatter diagram plots one variable on each axis so you can see the relationship. A regression line is the straight line that best fits the points, and it lets you predict one variable from the other.

**Analogy:** a scatter diagram is like a crowd photographed from above. If the crowd forms a tight neat line, the link is strong; if it is a loose cloud, the link is weak. The regression line is the path drawn through the middle of the crowd, and predicting is like guessing where a new walker in the crowd would stand.

### 1. Explanatory and response variables

By convention, the **explanatory** (independent) variable is plotted on the horizontal axis and the **response** (dependent) variable on the vertical axis. The explanatory variable is the one we think explains or predicts the other, e.g. age explains height; height does not explain age.

### 2. Describing a scatter diagram

Always describe three features, then mention any outliers:

1. **Direction**: positive (as $x$ rises, $y$ tends to rise), negative (as $x$ rises, $y$ tends to fall) or no pattern.
2. **Strength**: strong, moderate or weak, based on how tightly the points lie to a straight line (we say strong linear correlation, moderate, weak).
3. **Form**: linear (straight-line pattern) or non-linear (a curve). If non-linear, say so: it may be quadratic, exponential, etc.
4. **Outliers**: points that lie far from the overall pattern; name them and note their effect.

### 3. The regression line of $y$ on $x$

The **least-squares regression line** of $y$ on $x$ is the line $y=a+bx$ that minimises the sum of the squared vertical distances from the points to the line. Its coefficients are:

$$b=\frac{S_{xy}}{S_{xx}}, \qquad a=\bar y-b\bar x$$

where $S_{xx}=\sum x^2-\frac{(\sum x)^2}{n}$, $S_{xy}=\sum xy-\frac{(\sum x)(\sum y)}{n}$, $\bar x=\frac{\sum x}{n}$ and $\bar y=\frac{\sum y}{n}$.

Properties every OCR answer should mention:

- The line always passes through the **mean point** $(\bar x,\bar y)$.
- The gradient $b$ is the predicted change in $y$ when $x$ increases by 1, in units.
- The intercept $a$ is the predicted $y$ when $x=0$; it is often only useful if $x=0$ is in or near the data range.
- The regression line of $y$ on $x$ is **not** the same as the regression line of $x$ on $y$ (which you get by swapping $x$ and $y$), except when the correlation is perfect ($r=\pm1$). Use the line of $y$ on $x$ only to predict $y$ from $x$.

### 4. Predicting: interpolation and extrapolation

- **Interpolation**: predicting within the range of the observed $x$ values. This is reasonable, but still uncertain unless the correlation is strong.
- **Extrapolation**: predicting outside the observed $x$ range. This is unsafe, because the pattern may change there (e.g. a child's height cannot keep rising after adulthood).

### 5. Reading a regression line carefully

1. Identify the equation or the coordinates of two points on the drawing line.
2. Substitute the given $x$ into the equation, or read up from $x$ and across to the line.
3. Give the answer with units and as a sentence in context.
4. Add a comment on reliability: strong correlation supports the prediction, weak correlation or extrapolation makes it unreliable.

### 6. Subgroups and caution in context

If the scatter has **distinct subgroups** (e.g. two different shops or two age groups), identify them. A strong overall relationship can be misleading when it comes only from differences between the subgroups (the link may not hold within each group). Two variables can also show a relationship that is caused by a third, hidden variable; correlation alone does not prove cause and effect.

## Key terms

| Term | Meaning |
| --- | --- |
| Bivariate data | Data on two variables measured on each individual |
| Explanatory variable | The variable placed on the $x$-axis, used to predict the other |
| Response variable | The variable placed on the $y$-axis, predicted from the other |
| Scatter diagram | Graph of one point per individual showing the relationship between two variables |
| Correlation | The strength and direction of a linear association between two variables |
| Regression line | The best-fitting straight line used to predict $y$ from $x$ |
| Least squares | A line chosen to minimise the sum of the squared vertical distances |
| $S_{xx}$, $S_{xy}$ | Sums of squares and cross products: $S_{xx}=\sum x^2-\frac{(\sum x)^2}{n}$, $S_{xy}=\sum xy-\frac{(\sum x)(\sum y)}{n}$ |
| Interpolation | Predicting within the observed data range |
| Extrapolation | Predicting outside the observed data range; unreliable |
| Mean point | $(\bar x,\bar y)$, which the regression line always passes through |
| Outlier | A point far from the overall pattern |
| Subgroup | A distinct group within the data with its own pattern |

## Worked examples

### Example 1: interpreting the line in context (3 marks)

A team of engineers collects data on the age of a machine (in years) and its annual repair cost (in hundreds of pounds). The least-squares regression line of repair cost on age is $y=12+8x$.

1. Interpret the gradient: for each extra year of age, the estimated annual repair cost increases by 8 hundreds of pounds (£800). (1 mark)
2. Interpret the intercept: the predicted annual repair cost for a brand-new machine is 12 hundreds of pounds (£1200). (1 mark)
3. Predict the cost for a 5-year-old machine: $y=12+8(5)=52$, i.e. £5200, provided 5 years is within the data range. (1 mark)

### Example 2: calculating the regression line (5 marks)

Data on 5 students give $\bar x=6$, $\bar y=70$, $S_{xx}=40$, $S_{xy}=96$. Find the regression line of $y$ on $x$ and predict $y$ when $x=9$.

1. $b=\frac{S_{xy}}{S_{xx}}=\frac{96}{40}=2.4$. (M1, A1)
2. $a=\bar y-b\bar x=70-2.4\times 6=70-14.4=55.6$. (M1, A1)
3. So $y=55.6+2.4x$. (A1)
4. Prediction: $y=55.6+2.4\times 9=55.6+21.6=77.2$. (1 mark) Comment: reliable only if $x=9$ is within the observed range of $x$ and the correlation is strong.

### Example 3: describing a scatter diagram (3 marks)

A scatter diagram of hours of revision against test score shows points rising from left to right, fairly tightly around a straight line, with one point at 2 hours and a score of 10 far below the rest.

1. The diagram shows strong positive linear correlation: higher revision time is associated with higher test scores, and the points lie close to a straight line. (2 marks)
2. There is one outlier at (2, 10): a student who revised 2 hours and scored much lower than the pattern suggests. (1 mark)

### Example 4: choosing between interpolation and extrapolation (2 marks)

A regression line is fitted to data for $x$ from 10 to 60. Explain the difference between predicting at $x=40$ and at $x=80$.

1. $x=40$ is interpolation (inside the data range), so the prediction is likely to be reasonably reliable. (1 mark)
2. $x=80$ is extrapolation (outside the data range); the pattern may not continue, so the prediction is unreliable. (1 mark)

## Exam technique and mark-scheme wording

- "Interpret the gradient in context": state the change in $y$ per unit of $x$, with units, and the direction (increase or decrease). "The gradient is 2.4" alone earns nothing.
- "Interpret the intercept": give the predicted $y$ when $x=0$, with units, and add a caveat if $x=0$ is not meaningful in context (e.g. a person of height 0 cm).
- "Use the regression line to predict...": show the substitution $y=a+bx$ with the number, give the answer to the required accuracy with units, then comment on reliability (inside the range, strong correlation).
- "State whether the prediction is reliable": say "interpolation" or "extrapolation" and justify with the range of the data and the strength of correlation.
- "Describe the correlation": use (i) direction, (ii) strength, (iii) form (linear) in one sentence.
- Do not accept "positive correlation" as a full description when the question asks to describe the relationship; include strength (strong/moderate/weak) and form.
- For AO3 questions, always link the numbers back to the context, e.g. "an older machine costs more to repair".

## Common examiner mistakes

1. Using the regression line of $x$ on $y$ to predict $y$. Correct: use the line with $y$ as the subject, $y=a+bx$, built from $x$ as the explanatory variable.
2. Saying "the gradient is 8" without context or units. Correct: "each extra year raises the predicted cost by £800".
3. Treating a prediction far outside the data range as reliable. Correct: call it extrapolation and explain why it is unreliable.
4. Forgetting that the line must pass through $(\bar x,\bar y)$. Correct: check that your equation satisfies $\bar y=a+b\bar x$.
5. Mixing up the direction: a negative gradient means as $x$ increases, $y$ decreases. Correct: read the equation carefully, and re-check the sign of $b$.
6. Describing a strong relationship as a "proof" that $x$ causes $y$. Correct: correlation does not prove causation; a third variable may explain it.
7. Ignoring groups in the scatter. Correct: point out distinct subgroups and say whether they explain the apparent relationship.
8. Calculating $S_{xx}$ or $S_{xy}$ with the wrong formula: $S_{xy}=\sum xy-\frac{(\sum x)(\sum y)}{n}$, not $\sum xy-\bar x\bar y$. Correct: use the formula with the division by $n$.

## Self-check quiz

1. Which variable is plotted on the $x$-axis in a scatter diagram, and why?
2. Describe the correlation shown by a scatter diagram where points fall closely on a straight line going down from left to right.
3. State the two formulae for $b$ and $a$ in the regression line $y=a+bx$.
4. A regression line is $y=20-3x$, where $y$ is the value of a car in thousands of pounds and $x$ is its age in years. Interpret the gradient.
5. Given $\bar x=10$, $\bar y=25$, $S_{xx}=50$, $S_{xy}=150$, find the regression line of $y$ on $x$.
6. What is interpolation, and why is it preferred to extrapolation?
7. Give one reason why a strong correlation between two variables might not mean that one causes the other.
8. A regression line predicts $y=42$ at $x=12$, but the data were collected for $x$ between 20 and 80. Comment on the prediction.

```youtube
id: bbiVbYGOsPo
title: A-Level Maths: L2-06 [Scatter Graphs: Introducing Regression Lines]
channel: TLMaths
```

## Self-check answers

1. The explanatory (independent) variable, because we use it to predict the response variable on the $y$-axis. (1 mark)
2. Strong negative linear correlation. (1 mark)
3. $b=\frac{S_{xy}}{S_{xx}}$ and $a=\bar y-b\bar x$. (2 marks)
4. For each extra year of age, the predicted value of the car falls by 3 thousand pounds (£3000). (1 mark)
5. $b=\frac{150}{50}=3$; $a=25-3(10)=-5$; so $y=-5+3x$. (3 marks)
6. Interpolation is predicting within the observed $x$ range; it is preferred because the observed pattern is assumed to continue inside the range, whereas outside it the pattern may change. (2 marks)
7. A third (lurking) variable may be driving both, or the relationship may be coincidental. (1 mark)
8. $x=12$ is outside the data range, so this is extrapolation and the prediction is unreliable. (1 mark)
