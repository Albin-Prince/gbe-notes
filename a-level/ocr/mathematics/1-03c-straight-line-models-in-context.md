**Specification:** OCR A Level Mathematics A H240 — 1.03c Straight line models in context (Coordinate geometry in the x-y plane).

## What you need to know

A **linear model** uses the equation of a straight line, $y=mx+c$, to describe a real situation. The gradient $m$ is the **rate of change** of $y$ with respect to $x$ (with units), and the intercept $c$ is the **initial value** of $y$ when $x=0$. This note is about choosing the variables, writing the line, interpreting both numbers in context, using the model to predict, and judging how far the model can be trusted.

**Analogy:** a linear model is like a taxi meter: a fixed charge when you get in (the intercept) plus a steady rate per kilometre (the gradient). Reading the meter is easy; the model is only valid while the cab keeps charging at the same rate.

### 1. Building the model

1. Choose letters for the two variables and state what each means, with units.
2. Decide which variable is independent ($x$, usually time or amount) and which is dependent ($y$).
3. Find the gradient from two points: $m=\dfrac{y_2-y_1}{x_2-x_1}$, with its unit ($y$-unit per $x$-unit).
4. Find $c$ by substituting one point into $y=mx+c$.
5. Write the model equation and state the units of $m$ and $c$.

### 2. Interpreting the parameters

- **Gradient $m$:** the change in $y$ for each one-unit increase in $x$. Always give it a sentence and a unit. For example, in $C=35+12n$ the cost rises by £12 for each extra item.
- **Intercept $c$:** the value of $y$ when $x=0$. For example, £35 is the fixed cost before any items are made.
- **Rate of change** is another name for the gradient; for a distance–time graph it is the speed.

### 3. Using the model

1. To predict, substitute the given $x$ (or $y$) and solve.
2. Interpret the result in the context, with units and sensible rounding (for example money to the nearest penny or pound).
3. For the inverse question ("when does $y$ reach ..."), substitute $y$ and solve for $x$.
4. Check whether the answer lies inside the range of data used to build the model.

### 4. Limitations and assumptions

- A linear model assumes a **constant rate** of change. Many real quantities do not stay linear forever.
- **Interpolation** means predicting inside the range of the data, where the model is more trustworthy; **extrapolation** means predicting outside that range, where the model may fail.
- Models can only be valid over a sensible **domain**: negative times, negative amounts or values in the wrong direction must be rejected.
- State assumptions in words: for example "the rate per item stays the same whatever the number of items".
- A straight line through the origin means the intercept is zero; a positive intercept means a fixed start-up amount; a negative gradient means the quantity is decreasing (for example depreciation).

### 5. Judging a linear model

1. Plot the data and check whether the points lie close to a straight line.
2. Check that the intercept and gradient have sensible interpretations.
3. Check that predictions stay realistic over the domain used.
4. Say what could cause the model to break down (a change in the rate, a limit, a cost increase).

## Key terms

| Term | Meaning |
| --- | --- |
| Linear model | A real situation described by a straight-line equation $y=mx+c$ |
| Gradient | The rate of change of the dependent variable per unit of the independent variable |
| Intercept | The value of the dependent variable when the independent variable is zero |
| Rate of change | How fast one quantity changes with another; the gradient in a linear model |
| Domain | The sensible range of values of the independent variable for the model |
| Interpolation | Predicting within the range of the data used to build the model |
| Extrapolation | Predicting outside the range of the data, where the model is less reliable |
| Fixed cost | A one-off cost represented by the intercept of a cost model |
| Assumption | A statement taken as true when building the model, such as a constant rate |

## Worked examples

### Example 1: cost model (3 marks)

A model for the cost, in pounds, of making $n$ items is $C=35+12n$.

(a) State the fixed cost and the cost per item. (b) Find the cost of 20 items.

1. Fixed cost $=35$ (£35, the intercept) and cost per item $=£12$ (the gradient) (A1, A1).
2. $C=35+12(20)=35+240=275$, so £275 (M1, A1).

### Example 2: taxi fare model (3 marks)

A taxi charges a fixed £2.50 plus £1.80 per kilometre. Write a model for the fare $F$ in pounds for a journey of $d$ km, and find the fare for 8 km.

1. $F=2.50+1.80d$ (M1, A1).
2. $F=2.50+1.80(8)=2.50+14.40=16.90$, so £16.90 (A1).

### Example 3: inverse use and extrapolation (4 marks)

A cooling model is $T=95-4t$ where $T$ is in °C and $t$ is in minutes after $t=0$.

(a) Interpret the gradient and intercept. (b) Find $t$ when $T=20$.

1. Starting temperature $95$ °C (intercept) and it falls $4$ °C per minute (gradient) (A1, A1).
2. $20=95-4t$, so $4t=75$ and $t=18.75$ minutes (M1, A1).
3. Comment: the model predicts 20 °C after about 19 minutes but it may fail for long times, since the cooling rate would slow as it nears room temperature.

### Example 4: value model (3 marks)

A machine has value $V=18000-1200t$ pounds after $t$ years. Find when the model predicts zero value, and comment.

1. $18000-1200t=0$ gives $1200t=18000$, so $t=15$ years (M1, A1).
2. Comment: this is extrapolation beyond the data; the real machine may still have scrap value, and the value may not fall linearly for 15 years (A1).

## Exam technique and mark-scheme wording

- "Interpret the gradient" needs three things: the number with its unit, a sentence with the two variables, and the word "per" (for example "each additional item costs £12").
- "Interpret the intercept" means state the value of $y$ when $x=0$, in context.
- "Use the model to estimate" expects substitution and a clear answer with units; round money sensibly if required.
- "Comment on the validity" or "give a limitation" needs a sentence about the domain, the assumption of a constant rate, or extrapolation, not just "it might be wrong".
- Write the final model equation as a definition: state what each letter means and its unit.
- Do not accept a model answer that ignores the context, for example a cost without a currency or "negative items".

## Common examiner mistakes

1. Writing the gradient without units or without explaining what it means in the context.
2. Mixing up the gradient and the intercept: the intercept is the value at $x=0$, not the rate.
3. Using $x$ and $y$ without saying what they stand for.
4. Forgetting to reject a negative time or negative amount produced by extraploating.
5. Treating the model as exact: giving a long decimal answer to a money question.
6. Extrapolating far beyond the data without comment.
7. A sign error when solving $y=mx+c$ for $x$: subtract $c$ first, then divide by $m$.
8. Stating "the model is wrong" without naming the limitation or assumption.

## Self-check quiz

1. A model for the cost of a job is $C=40+15h$ pounds. State the fixed cost and the hourly rate.
2. For the model $C=40+15h$, find the cost of a 6-hour job.
3. A phone contract is $P=10+0.05m$ pounds for $m$ minutes. Find the charge for 200 minutes and interpret the gradient.
4. A car's value is modelled by $V=14000-1500t$ pounds after $t$ years. Interpret the intercept and the gradient.
5. For the model in question 4, find when the value reaches £6500.
6. A model gives $y=3x-6$. For which values of $x$ is the model sensible if $y$ measures a length in metres?
7. Explain the difference between interpolation and extrapolation.
8. Give one reason why a linear cost model might stop working for very large $n$.

```youtube
id: x6BQs7wD3p8
title: Real life Linear Graphs - Corbettmaths
channel: corbettmaths
```

## Self-check answers

1. Fixed cost £40; hourly rate £15 per hour (A1, A1).
2. $C=40+15(6)=40+90=130$, so £130 (M1, A1).
3. $P=10+0.05(200)=20$, so £20; the gradient £0.05 per minute is the cost of each extra minute (M1, A1, A1).
4. Intercept £14000 is the value at $t=0$ (new); gradient $-1500$ is a fall of £1500 per year (A1, A1).
5. $14000-1500t=6500$, so $1500t=7500$ and $t=5$ years (M1, A1).
6. $y=3x-6\ge0$ needs $x\ge2$; times before $x=2$ would give negative lengths, so the model is only sensible for $x\ge2$ (M1, A1).
7. Interpolation predicts within the range of the data; extrapolation predicts outside it and is less reliable (A1).
8. At large $n$ there may be bulk discounts or capacity limits, so the cost per item is no longer constant (A1).
