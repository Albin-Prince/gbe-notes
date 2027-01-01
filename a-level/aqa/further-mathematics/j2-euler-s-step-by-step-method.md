**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, J2.

## What you need to know

Many differential equations cannot be solved exactly. A differential equation such as $\dfrac{dy}{dx}=x+y$ with the starting value $y(0)=1$ tells you the slope of a curve at every point, and nothing more. Euler's method builds an approximate solution curve point by point, starting from the known point and using the slope there.

**Analogy:** you are walking along a hillside in fog with a fixed stride length. At each step you feel the slope under your feet and walk straight ahead in that direction for one stride. Each stride is a straight line, so the real curved path drifts away slowly, but you still know roughly where you are.

### 1. The differential equation and its starting value

A first-order differential equation has the form
$$\frac{dy}{dx}=f(x,y),$$
meaning the gradient of the solution curve at the point $(x,y)$ is the number $f(x,y)$. An initial condition $y(x_0)=y_0$ fixes the one point the curve must pass through. A particular solution is the curve through that point; a numerical method gives a table of approximate $(x,y)$ values along it.

### 2. The step rule

Choose a step length $h$ (also called the step size). Starting from $(x_r,y_r)$,
$$x_{r+1}=x_r+h,\qquad y_{r+1}=y_r+h\,f(x_r,y_r).$$
Read it in words: advance $x$ by $h$, and advance $y$ by $h$ times the gradient at the point you are standing on.

**Where the rule comes from.** The tangent line to the solution at $(x_r,y_r)$ has gradient $f(x_r,y_r)$ and equation $y=y_r+(x-x_r)f(x_r,y_r)$. Moving along that line from $x_r$ to $x_r+h$ changes $y$ by $h\,f(x_r,y_r)$. For a small step, the tangent line stays close to the true solution curve.

### 3. The table method

1. Write $x_0$ and $y_0$ from the initial condition.
2. Make a table with columns for $r$, $x_r$, $y_r$, the gradient $f(x_r,y_r)$, the change $h f(x_r,y_r)$, and the new value $y_{r+1}$.
3. Evaluate $f$ at the current point using the values in the row. Do not use the new $y$ value in the same row.
4. Add $h$ to $x$ and $h f(x_r,y_r)$ to $y$.
5. Repeat until you reach the required $x$ value. Keep at least 4 decimal places at each stage.

### 4. Accuracy and error

- **Smaller $h$** gives more steps and usually a more accurate answer: the total error of Euler's method is proportional to $h$. Halving $h$ roughly halves the error.
- **Too small $h$** means many steps and more opportunity for rounding errors to build up; use a calculator and keep enough decimal places.
- **Over- or under-estimate.** For a solution curve that is convex (curving upwards, like $e^x$), every tangent line lies below the curve, so Euler's method underestimates the true value. For a concave solution it overestimates. A point of inflection can switch this within the same problem.
- **Step length must be uniform** within a question unless the question tells you otherwise, and the number of steps is $\dfrac{\text{end }x-\text{start }x}{h}$.

### 5. Where Euler's method is used in applied questions

In modelling papers the differential equation may describe a real quantity, for example a temperature $\theta$ cooling with $\dfrac{d\theta}{dt}=-k(\theta-20)$, or a population $P$ with $\dfrac{dP}{dt}=P(1-P/500)$. Use the same rule with $x$ replaced by $t$ or $P$: the gradient is still a number you evaluate at the current point, and the step adds $h\times$ that gradient to the quantity.

## Key terms

| Term | Meaning |
| --- | --- |
| Differential equation | An equation relating a derivative to $x$ and $y$ |
| Initial condition | The known point $y(x_0)=y_0$ that the solution must pass through |
| Step length $h$ | The fixed increase in $x$ at each step |
| Euler's method | The iteration $x_{r+1}=x_r+h$, $y_{r+1}=y_r+h\,f(x_r,y_r)$ |
| Gradient $f(x_r,y_r)$ | The slope of the solution curve at the current point |
| Iteration | Repeating one rule to get a sequence of values |
| Numerical solution | A table of approximate values, not a formula |
| Tangent approximation | Replacing the curve by its tangent line over one step |
| Convex | Curving upwards, so tangents lie below the curve |
| Underestimate | An approximate value smaller than the exact value |
| Rounding error | Error built up from rounding intermediate values |
| Uniform step | Every step has the same length $h$ |

## Worked examples

### Example 1: $\frac{dy}{dx}=y$ with $y(0)=1$ (5 marks)

Use Euler's method with $h=0.1$ to estimate $y(0.3)$.

1. Here $f(x,y)=y$, so the gradient at a point is just its $y$ value. Start at $x_0=0$, $y_0=1$ (B1).
2. First step: gradient $=1$, change $=0.1\times1=0.1$, so $y_1=1+0.1=1.1$ at $x=0.1$ (M1).
3. Second step: gradient $=1.1$, change $=0.1\times1.1=0.11$, so $y_2=1.1+0.11=1.21$ at $x=0.2$ (M1).
4. Third step: gradient $=1.21$, change $=0.1\times1.21=0.121$, so $y_3=1.21+0.121=1.331$ at $x=0.3$ (A1).
5. Table:

| $r$ | $x_r$ | $y_r$ | $f(x_r,y_r)=y_r$ | $h f$ | $y_{r+1}$ |
| --- | --- | --- | --- | --- | --- |
| 0 | 0 | 1 | 1 | 0.1 | 1.1 |
| 1 | 0.1 | 1.1 | 1.1 | 0.11 | 1.21 |
| 2 | 0.2 | 1.21 | 1.21 | 0.121 | 1.331 |

6. The exact solution is $e^x$, so $y(0.3)=e^{0.3}=1.3499$. Euler gives $1.331$, an underestimate because $e^x$ is convex (A1).

### Example 2: $\frac{dy}{dx}=x+y$ with $y(0)=1$ (5 marks)

Use Euler's method with $h=0.1$ to estimate $y(0.3)$.

1. $f(x,y)=x+y$. At $x=0$, $y=1$: gradient $=0+1=1$ (B1).
2. At $x=0.1$: $y_1=1+0.1(1)=1.1$. Gradient $=0.1+1.1=1.2$ (M1).
3. At $x=0.2$: $y_2=1.1+0.1(1.2)=1.22$. Gradient $=0.2+1.22=1.42$ (M1).
4. At $x=0.3$: $y_3=1.22+0.1(1.42)=1.362$ (A1).
5. Check: the exact solution is $y=2e^x-x-1$, giving $y(0.3)=2(1.349859)-0.3-1=1.3997$. The Euler estimate $1.362$ is too small (underestimate), as expected for this convex solution curve (A1).

### Example 3: $\frac{dy}{dx}=xy$ with $y(0)=1$ and larger steps (4 marks)

Use Euler's method with $h=0.2$ to estimate $y(0.4)$.

1. Start $x=0$, $y=1$. Gradient $=0\times1=0$, so $y(0.2)=1+0.2(0)=1$ (M1).
2. At $x=0.2$: gradient $=0.2\times1=0.2$, so $y(0.4)=1+0.2(0.2)=1.04$ (A1).
3. The exact solution is $y=e^{x^2/2}$, so $y(0.4)=e^{0.08}=1.0833$. The estimate $1.04$ is low by about $0.043$, because the gradient at the start of each step is used over the whole step and the slope is increasing (A1).
4. Reducing $h$ (for example to $h=0.1$) would give a value closer to $1.0833$ (B1).

### Example 4: number of steps and one step of a model (3 marks)

A quantity $P$ satisfies $\dfrac{dP}{dt}=0.1P\left(1-\dfrac{P}{500}\right)$, with $P(0)=100$. Use Euler's method with $h=1$ to estimate $P(2)$.

1. At $t=0$, $P=100$: gradient $=0.1(100)\left(1-\dfrac{100}{500}\right)=10\times0.8=8$. So $P(1)=100+1(8)=108$ (M1).
2. At $t=1$, $P=108$: gradient $=0.1(108)\left(1-\dfrac{108}{500}\right)=10.8\times0.784=8.4672$. So $P(2)=108+8.4672=116.4672$ (A1).
3. The steps are from $t=0$ to $t=1$ and $t=1$ to $t=2$, two steps of length $1$, giving roughly $P(2)=116.5$ to 1 decimal place (A1).

## Exam technique and mark-scheme wording

- **Always draw the table.** AQA method marks are for correct use of the formula at each step. A clear table with $x_r$, $y_r$, $f(x_r,y_r)$, $h f(x_r,y_r)$ shows every step and makes it easy to award marks even after an arithmetic slip.
- **Use the gradient at the start of the step.** The value $f(x_r,y_r)$ must use the old $y$ value, not the new one. If you accidentally use the new $y$ you are using a different (implicit) method and lose the method mark.
- **The step count.** To go from $x=0$ to $x=0.3$ with $h=0.1$ needs 3 steps (and 4 rows including the start). Count the intervals, not the points.
- **Accuracy.** Unless told otherwise, work to 4 decimal places or more in intermediate values and round the final answer as asked. If the question says "give your answer to 4 decimal places", the final value must be rounded to 4 decimal places.
- **"Use the Euler method with two steps"** means $h=\dfrac{\text{end }x-\text{start }x}{2}$. "With $h=0.1$" means the number of steps is $\dfrac{\text{end }x-\text{start }x}{0.1}$.
- **Explanation marks (AO2).** Be ready to say why the method underestimates or overestimates: "the tangent to a convex curve lies below the curve, so each step is below the true solution". You can also be asked why a smaller $h$ is better: "the tangent line stays closer to the curve over shorter steps, so the error per step falls".
- **Comparison questions.** When asked to compare with the exact solution or with the improved Euler method, quote both values and state the size and sign of the difference.
- **AQA wording.** "Estimate" and "use Euler's method" mean numerical values, not an analytical solution. "Show that $y(0.2)\approx\ldots$" needs the intermediate step shown.

## Common examiner mistakes

1. **Using the new $y$ in the gradient.** $y_{r+1}=y_r+h f(x_r,y_r)$ uses the old point only. Using $y_{r+1}$ inside $f$ is not Euler's method.
2. **Not updating $x$.** The next gradient needs the new $x$ value, $x_{r+1}=x_r+h$; leaving $x$ fixed gives the wrong sequence.
3. **Forgetting the $h$ multiplier.** The change is $h f(x_r,y_r)$, not $f(x_r,y_r)$. With $h=0.1$ the change is a tenth of the gradient.
4. **Writing the gradient as the new $y$ value.** For $\frac{dy}{dx}=x+y$, the gradient at $(0.1,1.1)$ is $1.2$, not $1.1$. Add $x$ and $y$ correctly.
5. **Rounding too early.** Rounding $y_1=1.104$ to $1.1$ before the next step can move the final answer outside the accepted range. Keep 4 to 5 decimal places.
6. **Wrong number of steps.** From $x=0$ to $x=0.4$ with $h=0.1$ is 4 steps, not 5; count intervals, not table rows.
7. **Claiming Euler's method is always an underestimate.** It is an underestimate for a convex solution curve (do not generalise to every problem): a concave solution gives an overestimate.
8. **Mixing up the sign of $h$** when going backwards, for example finding $y$ at a smaller $x$: $h$ is then negative, and $x_{r+1}=x_r+h$ still applies.

## Self-check quiz

1. For $\dfrac{dy}{dx}=2x+y$ with $y(0)=1$ and $h=0.1$, find the Euler estimate of $y(0.1)$.
2. Continue the same question to find the Euler estimate of $y(0.2)$.
3. For $\dfrac{dy}{dx}=y$ with $y(0)=2$ and $h=0.1$, find the Euler estimate of $y(0.2)$.
4. For $\dfrac{dy}{dx}=xy$ with $y(0)=1$ and $h=0.2$, find the Euler estimate of $y(0.4)$.
5. The exact solution of $\frac{dy}{dx}=y$, $y(0)=1$ is convex. Explain why Euler's method gives an underestimate at $x=0.1$.
6. How many steps does Euler's method take to go from $x=0$ to $x=1$ with $h=0.25$?
7. For $\dfrac{dy}{dx}=x^2+y$ with $y(0)=0$ and $h=0.1$, find $y(0.1)$ and $y(0.2)$ by Euler's method.
8. What happens to the error of Euler's method, roughly, when $h$ is halved?

```youtube
id: U6tXfNevFt8
title: AQA A-Level Further Maths J2-01 Numerical Methods: Euler’s Step by Step Method Introduction
channel: TLMaths
```

## Self-check answers

1. Gradient at $(0,1)$ is $2(0)+1=1$. $y(0.1)=1+0.1(1)=1.1$. (M1, A1)
2. Gradient at $(0.1,1.1)$ is $2(0.1)+1.1=0.2+1.1=1.3$. $y(0.2)=1.1+0.1(1.3)=1.1+0.13=1.23$. (M1, A1)
3. Step 1: $y(0.1)=2+0.1(2)=2.2$. Step 2: $y(0.2)=2.2+0.1(2.2)=2.42$. (The exact value is $2e^{0.2}=2.4428$.) (M1, A1)
4. At $(0,1)$ the gradient is $0\times1=0$, so $y(0.2)=1$. At $(0.2,1)$ the gradient is $0.2\times1=0.2$, so $y(0.4)=1+0.2(0.2)=1.04$. (M1, A1)
5. The tangent line at $(0,1)$ has equation $y=1+x$, giving $1+0.1=1.1$ at $x=0.1$. Because the curve $y=e^x$ is convex, its tangent lies below the curve, and the true value is $e^{0.1}=1.1052>1.1$. (B1, B1)
6. Number of steps $=\dfrac{1-0}{0.25}=4$. (B1)
7. At $(0,0)$: gradient $=0^2+0=0$, so $y(0.1)=0$. At $(0.1,0)$: gradient $=0.01+0=0.01$, so $y(0.2)=0+0.1(0.01)=0.001$. (M1, A1)
8. The error roughly halves, because Euler's method has total error proportional to $h$ (first order): more, shorter steps follow the curve more closely. (B1)
