**Specification:** AQA A-Level Mathematics 7357 — 3.12–3.16, 3.21 Statistics and use of data, L2.

## What you need to know

**Analogy:** a scatter diagram is a photograph of two measurements taken at the same time for each person or object. Each dot is one person. The regression line is the single straight ruler laid through the cloud of dots to answer "if I know $x$, what value of $y$ should I expect?"

### 1. Bivariate data and the scatter diagram

**Bivariate data** means two measurements taken on each item (for example, height and shoe size of each of 20 students). One variable is the **explanatory variable** (usually plotted on the horizontal axis, called $x$); the other is the **response variable** (on the vertical axis, called $y$). We ask whether the response tends to change when the explanatory variable changes.

A **scatter diagram** is a graph of the pairs $(x,y)$ as dots. Always label both axes with the variable name and its units, and choose sensible scales.

### 2. Describing association

Read a scatter diagram in this order:

1. **Direction:** as $x$ increases, does $y$ tend to increase (**positive correlation**) or decrease (**negative correlation**)?
2. **Form:** do the points lie near a straight line (**linear**) or a curve (**non-linear**)?
3. **Strength:** how tightly do the points hug that line (**strong**, **moderate**, **weak**)?
4. **Unusual features:** outliers, clusters, or clearly separate groups.

### 3. The correlation coefficient $r$

The **product–moment correlation coefficient** $r$ is a number between $-1$ and $1$ that measures the strength and direction of **linear** correlation.

- $r>0$: positive correlation; $r<0$: negative correlation.
- $\lvert r\rvert$ close to $1$: points lie close to a straight line (strong). $\lvert r\rvert$ close to $0$: little or no linear correlation (weak).
- A rough guide for describing strength: $\lvert r\rvert>0.9$ very strong, $0.7$ to $0.9$ strong/moderate, $0.4$ to $0.7$ moderate/weak, below $0.4$ weak.
- $r$ is unchanged if the variables are swapped or the units are changed. It does **not** depend on which variable is $x$.
- $r$ measures only straight-line association. A perfect curve (for example $y=x^2$ for $x>0$) can have $r=0.9$ while a symmetrical U-shape can have $r$ near $0$ even though $y$ depends on $x$ perfectly.

### 4. The regression line: gradient and intercept in context

The **regression line** (line of best fit) is the straight line that best predicts $y$ from $x$. In AQA 7357 questions you are **given** the equation, for example $y=a+bx$. You are not asked to calculate $a$ and $b$ yourself.

- The **gradient $b$** is the change in predicted $y$ when $x$ increases by $1$ unit. In context: "each extra hour of revision increases the predicted mark by $0.85$ marks".
- The **intercept $a$** is the predicted value of $y$ when $x=0$. It is only meaningful if $x=0$ is inside (or close to) the data range and makes sense in the context. For height against age of children, the intercept is the predicted height at age $0$.
- To **predict**, substitute the given $x$ into the equation and give units. Keep the same rounding as the data or sensible accuracy.

### 5. Interpolation and extrapolation

**Interpolation** is a prediction inside the range of the data. It is usually reliable, because the line was fitted using points in that region.

**Extrapolation** is a prediction outside the range of the data. It is unreliable because the relationship may change (growth slows, prices level off, a graph bends). If asked to comment, say: "extrapolation is risky because the value is outside the observed range of $x$ (from … to …); the trend may not continue".

### 6. Separate groups and strange points

If the data contain **two or more distinct groups**, the overall correlation can be misleading. A single regression line fitted to all points describes neither group well: the groups can pull the line one way even though within each group the pattern is different or absent. Always look at the scatter diagram, not just at $r$.

**Outliers** can also dominate a regression line, pulling it towards themselves, and inflate or reduce $r$.

### 7. Correlation is not causation

A correlation between $x$ and $y$ does not prove that $x$ causes $y$. Other explanations are:

1. **A lurking (third) variable** that causes both (for example, temperature causes both ice-cream sales and drowning deaths).
2. **Coincidence**, especially with small data sets.
3. **Reverse causation:** $y$ may cause $x$.

Notice that $r=0.9$ does not prove that $x$ causes $y$.

## Key terms

| Term | Meaning |
| --- | --- |
| Bivariate data | Data with two measurements recorded on each item |
| Explanatory variable | The variable $x$ chosen to explain or predict the other |
| Response variable | The variable $y$ being predicted or studied |
| Scatter diagram | A graph of bivariate pairs $(x,y)$ as dots |
| Positive correlation | As $x$ increases, $y$ tends to increase |
| Negative correlation | As $x$ increases, $y$ tends to decrease |
| Correlation coefficient $r$ | A number from $-1$ to $1$ measuring the strength and direction of linear correlation |
| Regression line | The straight line of best fit used to predict $y$ from $x$ |
| Gradient $b$ | Change in predicted $y$ for each $1$ unit increase in $x$ |
| Intercept $a$ | Predicted $y$ when $x=0$ |
| Interpolation | A prediction inside the range of the data |
| Extrapolation | A prediction outside the range of the data (unreliable) |
| Lurking variable | A third variable that causes both $x$ and $y$ |
| Causal relationship | A real cause-and-effect link; not proved by correlation |

## Worked examples

### Example 1: reading a regression line in context (4 marks)

A teacher records the hours of revision $x$ and the test mark $y$ for 20 students. The regression line is $y=2.4+0.85x$, for $0\le x\le 15$.

1. Interpret the gradient. (A1)
2. Interpret the intercept. (A1)
3. Predict the mark for a student who revises 12 hours. (M1)(A1)

**Solution:** 1. Each extra hour of revision increases the predicted mark by $0.85$ marks. (A1) 2. A student who does no revision is predicted to score $2.4$ marks. (A1) 3. $y=2.4+0.85(12)=2.4+10.2=12.6$ marks. (M1)(A1) 12 hours is inside the range $0$ to $15$, so this is interpolation.

### Example 2: interpretation and extrapolation (5 marks)

For girls aged 2 to 5 years, a regression line for height $h$ (cm) against age $a$ (years) is $h=70+8a$.

1. Interpret the gradient. (A1)
2. Explain whether the intercept has a sensible meaning. (A1)
3. Predict the height of a 10-year-old using this line. (M1)(A1)
4. Comment on the reliability of this prediction. (A1)

**Solution:** 1. Each extra year of age gives a predicted increase of $8$ cm in height. (A1) 2. The intercept $70$ cm is the predicted height at age $0$ (birth). Age $0$ is outside the data range $2$ to $5$, so it is not reliable, although $70$ cm is close to a real baby's length. (A1) 3. $h=70+8(10)=150$ cm. (M1)(A1) 4. Age $10$ is outside the observed range $2$ to $5$, so this is extrapolation: growth slows as children get older, so $150$ cm probably overestimates a 10-year-old. (A1)

### Example 3: two groups in one data set (5 marks)

A study records age $x$ (years) and weekly exercise $y$ (hours) for 60 adults. Overall $r=0.80$ and the regression line has positive gradient. However, the scatter diagram shows two separate clusters: one for adults under 30 and one for adults over 50. Within each cluster there is no correlation.

1. Explain why the overall regression line is misleading. (A1)(A1)
2. State what the separate clusters are doing to the overall correlation. (A1)
3. Suggest a better analysis. (A1)(A1)

**Solution:** 1. The positive overall correlation is caused by the two clusters lying in different positions: the younger group has low age and high exercise, the older group has high age and low exercise, so the overall line simply joins the clusters. Within each group age and exercise are unrelated, so the line does not describe either group. (A1)(A1) 2. The two clusters create a strong overall correlation even though there is no correlation inside each group. (A1) 3. Fit a separate regression line (or none) for each age group and report the correlation separately for each. (A1)(A1)

### Example 4: correlation and causation (4 marks)

For 12 coastal towns, the correlation between ice-cream sales and the number of drowning deaths is $0.91$.

1. Explain why this does not show that ice-cream sales cause drowning. (A1)
2. Suggest a lurking variable. (A1)
3. Suggest one other explanation for the correlation. (A1)
4. State what kind of evidence would be needed to support a causal claim. (A1)

**Solution:** 1. Correlation only shows that the two quantities tend to rise together; it does not show that a change in one causes a change in the other. (A1) 2. Hot summer weather: it raises both ice-cream sales and the number of people swimming, so drowning deaths rise too. (A1) 3. Coincidence, or reverse causation (more water activity leads to more ice-cream buying), or both variables rising with population size. (A1) 4. A controlled experiment or study in which other variables are held fixed, with a clear mechanism, and repeated in different places and years. (A1)

## Exam technique and mark-scheme wording

- **Always answer in context**, with the variable names and units: "an increase of $1$ in $x$ gives a predicted increase of … in $y$ (units)". A bare "gradient $0.85$" earns no mark.
- **Gradient:** say "predicted … increases by … for each extra unit of …". Do not say "the slope is steep".
- **Intercept:** say "predicted $y$ when $x=0$", then judge whether $x=0$ is meaningful. "The model predicts … when … is zero" is the safe wording.
- **Prediction marks** come from substituting the given $x$ into the given line and stating the answer with units and sensible accuracy.
- **Comment on extrapolation** needs both points: the value lies outside the observed range, and the trend may not continue. "It is unreliable" alone is not enough.
- **Correlation vs causation:** write the phrase "correlation does not imply causation" and then give a reason or a lurking variable.
- **"Do not accept"** examples: "the line is positively correlated" (a line is not correlated, the variables are); "as $x$ increases $y$ increases" without context for a context question; saying "it is accurate because $r$ is close to $1$" for an extrapolation.
- **$r$ descriptions** need direction and strength: "strong positive linear correlation". "Good correlation" is not precise enough for an AO1 mark.
- In AO2/AO3 evaluation questions, finish with a **conclusion**: state whether the model is suitable and for what range of values.

## Common examiner mistakes

1. **Interpreting a gradient without units or context:** "gradient is $0.85$" earns nothing. Correct: "each extra hour increases the predicted mark by $0.85$".
2. **Treating the intercept as always meaningful.** If $x=0$ is outside the data, say so. Correct: "the intercept is only a prediction at age $0$, which is outside the data range".
3. **Saying correlation proves causation.** Correct: "correlation does not imply causation; a lurking variable such as temperature may cause both".
4. **Trusting extrapolation.** Correct: a prediction outside the data range is unreliable because the trend may change.
5. **Using $r$ for a curved pattern.** Correct: $r$ measures straight-line correlation only; look at the scatter diagram.
6. **Confusing which variable is $x$.** The regression line is $y$ on $x$; use the stated explanatory variable for predictions.
7. **Giving too many decimal places.** Round the prediction to match the data (for example a whole number of marks).
8. **Ignoring the groups in the data.** Correct: groups with different behaviour should be analysed separately.

## Self-check quiz

1. A scatter diagram of data gives $r=-0.86$. Describe the correlation.
2. What does $r=0.15$ tell you?
3. A regression line is $y=15-0.4x$, where $x$ is the number of hours after medicine is taken ($0\le x\le 6$) and $y$ is the pain score. Interpret the gradient and the intercept in context.
4. Using question 3, predict the pain score after $4$ hours.
5. The data in question 3 only cover $0\le x\le 6$. Explain why predicting the score after $24$ hours is unreliable.
6. A regression line is $y=3+2.5x$ for $0\le x\le 10$. Predict $y$ when $x=8$.
7. The correlation between the number of police officers and the number of crimes in 20 towns is $0.92$. Does this show that more police cause more crime? Give a reason and a lurking variable.
8. For 50 students, the correlation between hours on social media and test score is $-0.72$. Describe the correlation and explain what it means in context.

```youtube
id: upseC-rZ5QI
title: Correlation and Regression Lines - Year 1 Statistics [A-level]
channel: 1st Class Maths
```

```youtube
id: bbiVbYGOsPo
title: A-Level Maths: L2-06 [Scatter Graphs: Introducing Regression Lines]
channel: TLMaths
```

## Self-check answers

1. Negative correlation, strong (fairly strong) linear correlation. (1 mark)
2. Very weak positive linear correlation (almost no linear relationship). (1 mark)
3. Gradient $-0.4$: the predicted pain score falls by $0.4$ for each extra hour after the medicine. Intercept $15$: predicted pain score at the time the medicine is taken ($x=0$) is $15$. (2 marks)
4. $y=15-0.4(4)=15-1.6=13.4$. (1 mark)
5. $24$ hours is far outside the data range $0$ to $6$: this is extrapolation, and pain may increase again or the medicine may wear off, so the linear trend may not continue. (1 mark)
6. $y=3+2.5(8)=3+20=23$. (1 mark)
7. No. Correlation does not imply causation; a lurking variable such as town population or deprivation might make both numbers larger, or crime could cause more police to be employed. (2 marks)
8. Strong negative linear correlation: students who spend more time on social media tend to have lower test scores. This is an association only, not evidence that social media causes lower scores. (2 marks)
