**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, J3.

## What you need to know

Euler's method moves along the solution of $\dfrac{dy}{dx}=f(x,y)$ by using the gradient at the start of each step. That gradient is only correct at the start: by the end of the step the true slope has usually changed. The improved Euler method fixes this: it predicts where the step would end, takes the gradient there too, and uses the average of the two gradients.

**Analogy:** counting the rise of a hill path in one stride. Euler uses only the slope where you start. Improved Euler also checks the slope where you would land and uses the average of the two, which is far closer to the real climb when the path curves.

### 1. Recall: Euler's method and its weakness

Euler's method with step length $h$ is
$$x_{r+1}=x_r+h,\qquad y_{r+1}=y_r+h\,f(x_r,y_r).$$
It uses one gradient, $f(x_r,y_r)$, at the left-hand end of the step. On a curving solution this is like approximating the area under a curve by one rectangle: the error per step is proportional to $h^2$, and over a whole interval the error is proportional to $h$. Halving $h$ roughly halves the total error.

### 2. The idea behind the improved Euler method

The exact change in $y$ across one step is
$$y(x_{r+1})-y(x_r)=\int_{x_r}^{x_{r+1}}f(x,y)\,dx.$$
Using the trapezium rule on this integral, with the gradient at both ends of the step, gives
$$y_{r+1}\approx y_r+\frac{h}{2}\Big[f(x_r,y_r)+f(x_{r+1},y_{r+1})\Big].$$
The trouble is that $y_{r+1}$ appears on both sides: we do not yet know it. So we first **predict** an end value with a quick Euler step, and then **correct** the answer using the average of the gradients. The predicted value is often written $y^*$.

### 3. The improved Euler formula

With step length $h$ and starting point $(x_r,y_r)$:

1. **Predictor step** (a plain Euler step):
$$y^*=y_r+h\,f(x_r,y_r).$$
2. **Corrector step** (average the two gradients):
$$x_{r+1}=x_r+h,\qquad y_{r+1}=y_r+\frac{h}{2}\Big[f(x_r,y_r)+f\big(x_{r+1},y^*\big)\Big].$$

Read the formula in words: the new $y$ is the old $y$ plus $h$ times the mean of the gradient at the start and the gradient at the predicted end point. Some books call this Heun's method or the trapezoidal predictor–corrector method.

### 4. The table method

1. Write $x_0$ and $y_0$ from the initial condition.
2. Make a table with columns: $r$, $x_r$, $y_r$, $k_1=f(x_r,y_r)$, $y^*=y_r+h k_1$, $x_{r+1}=x_r+h$, $k_2=f(x_{r+1},y^*)$, then $y_{r+1}=y_r+\dfrac{h}{2}(k_1+k_2)$.
3. Evaluate $k_1$ at the old point and $k_2$ at the predicted point. Do not use $k_1$ twice.
4. Add $\dfrac{h}{2}(k_1+k_2)$ to $y_r$ to get the next $y$.
5. Repeat until you reach the required $x$. Keep at least 5 decimal places in the intermediate values, because two gradients are used per step.

### 5. Accuracy compared with Euler

- The improved Euler method is still a single-step method, but it uses two slope evaluations per step and the local error is proportional to $h^3$. Over an interval the total error is proportional to $h^2$, so **halving $h$ reduces the error by roughly a factor of $4$**.
- Because it uses the average of the slopes at the two ends, it behaves like the trapezium rule; on a convex solution curve (like $e^x$) the tangent at the start lies below the curve, but the average slope comes much closer, and the estimate is usually slightly below the true value.
- The extra work per step is small: one extra evaluation of $f$. For the same step length the improved method is much more accurate than Euler.

| Method | Formula for one step | Slopes used per step | Total error |
| --- | --- | --- | --- |
| Euler | $y_{r+1}=y_r+h f(x_r,y_r)$ | 1 | proportional to $h$ |
| Improved Euler | $y^*=y_r+h f(x_r,y_r)$, then $y_{r+1}=y_r+\frac h2\left[f(x_r,y_r)+f(x_{r+1},y^*)\right]$ | 2 | proportional to $h^2$ |

### 6. When the exam says "improved Euler method"

Unless the question says otherwise, use exactly the predictor–corrector rule above. Do not use any other "improved" variant. If the question gives a formula, use their formula. If it asks for "two steps", the step length is $h=\dfrac{\text{end }x-\text{start }x}{2}$. If it gives $h$, the number of steps is $\dfrac{\text{end }x-\text{start }x}{h}$.

## Key terms

| Term | Meaning |
| --- | --- |
| Improved Euler method | Predictor–corrector method using the mean of the slopes at both ends of a step |
| Predictor | The Euler step $y^*=y_r+h f(x_r,y_r)$ |
| Predicted value $y^*$ | The approximate end value used to estimate the end gradient |
| Corrector | The formula $y_{r+1}=y_r+\frac h2\left[f(x_r,y_r)+f(x_{r+1},y^*)\right]$ |
| Slope $k_1$ | The gradient at the start of the step, $f(x_r,y_r)$ |
| Slope $k_2$ | The gradient at the predicted end point, $f(x_{r+1},y^*)$ |
| Local error | Error in a single step, proportional to $h^3$ here |
| Total error | Error over the whole interval, proportional to $h^2$ here |
| Predictor–corrector | A method that estimates a value, then refines it using the estimate |
| Trapezium rule link | The average-of-slopes formula comes from the trapezium rule for $\int f\,dx$ |
| Single-step method | The next value depends only on the current point and step |
| Step length $h$ | The fixed increase in $x$ at each step |

## Worked examples

### Example 1: $\frac{dy}{dx}=y$, $y(0)=1$, two steps (6 marks)

Use the improved Euler method with $h=0.1$ to estimate $y(0.2)$.

1. Step 1: $k_1=f(0,1)=1$. Predict $y^*=1+0.1(1)=1.1$ (M1).
2. Step 1: $k_2=f(0.1,1.1)=1.1$. Then $y_1=1+\dfrac{0.1}{2}(1+1.1)=1+0.05(2.1)=1.105$ (M1, A1).
3. Step 2: $k_1=f(0.1,1.105)=1.105$. Predict $y^*=1.105+0.1(1.105)=1.2155$.
4. Step 2: $k_2=f(0.2,1.2155)=1.2155$. Then $y_2=1.105+\dfrac{0.1}{2}(1.105+1.2155)=1.105+0.05(2.3205)=1.105+0.116025=1.221025$. So $y(0.2)\approx1.2210$ to 4 decimal places (M1, A1).
5. Compare: the exact value is $e^{0.2}=1.221403$. Euler's method with the same step gives $1.21$; the improved value is much closer (B1).

### Example 2: $\frac{dy}{dx}=x+y$, $y(0)=1$, two steps (5 marks)

Use the improved Euler method with $h=0.1$ to estimate $y(0.2)$.

1. Step 1: $k_1=f(0,1)=0+1=1$. $y^*=1+0.1(1)=1.1$ (B1).
2. $k_2=f(0.1,1.1)=0.1+1.1=1.2$. $y_1=1+0.05(1+1.2)=1+0.11=1.11$ (M1, A1).
3. Step 2: $k_1=f(0.1,1.11)=0.1+1.11=1.21$. $y^*=1.11+0.1(1.21)=1.11+0.121=1.231$ (M1).
4. $k_2=f(0.2,1.231)=0.2+1.231=1.431$. $y_2=1.11+0.05(1.21+1.431)=1.11+0.05(2.641)=1.11+0.13205=1.24205$. So $y(0.2)\approx1.2421$ to 4 decimal places (A1).
5. Check: the exact solution is $y=2e^x-x-1$, giving $y(0.2)=2(1.221403)-0.2-1=1.242806$. The improved Euler answer is within $0.0008$; plain Euler gave $1.22$.

### Example 3: one step compared with Euler (4 marks)

For $\dfrac{dy}{dx}=2x+y$ with $y(0)=1$ and $h=0.1$, estimate $y(0.1)$ by the improved Euler method and compare with Euler's method.

1. At $(0,1)$: $k_1=2(0)+1=1$. Euler gives $y(0.1)\approx1+0.1(1)=1.1$ (B1).
2. Predict $y^*=1+0.1(1)=1.1$. At $(0.1,1.1)$: $k_2=2(0.1)+1.1=1.3$ (M1).
3. Improved Euler: $y_1=1+\dfrac{0.1}{2}(1+1.3)=1+0.05(2.3)=1+0.115=1.115$ (A1).
4. The exact solution is $y=3e^x-2x-2$ (check: $y'=3e^x-2$ and $2x+y=3e^x-2$, yes), so $y(0.1)=3(1.105171)-0.2-2=1.115513$. Euler error $=0.0155$; improved Euler error $=0.0005$: the improved method is about 30 times closer (A1).

### Example 4: cooling model, two steps (6 marks)

A body cools according to $\dfrac{dT}{dt}=-0.2(T-20)$, where $T$ is the temperature in degrees Celsius and $t$ is in minutes. Given $T(0)=80$, use the improved Euler method with $h=1$ to estimate $T(2)$.

1. Step 1: $k_1=-0.2(80-20)=-12$. Predict $T^*=80+1(-12)=68$ (M1).
2. $k_2=-0.2(68-20)=-9.6$. $T(1)=80+\dfrac{1}{2}(-12-9.6)=80-10.8=69.2$ (M1, A1).
3. Step 2: $k_1=-0.2(69.2-20)=-0.2(49.2)=-9.84$. Predict $T^*=69.2-9.84=59.36$.
4. $k_2=-0.2(59.36-20)=-0.2(39.36)=-7.872$. $T(2)=69.2+\dfrac{1}{2}(-9.84-7.872)=69.2-8.856=60.344$ (M1, A1).
5. So $T(2)\approx60.3$ degrees Celsius. The exact solution is $T=20+60e^{-0.2t}$, giving $60.219$ at $t=2$; the estimate is only $0.12$ degrees out (A1).

## Exam technique and mark-scheme wording

- **Show both slopes and the predictor.** Most of the method marks are for $k_1$, $y^*$ and $k_2$. Write them out explicitly in a table so the examiner can follow each step.
- **Write the formula.** Beginning with $y_{r+1}=y_r+\dfrac{h}{2}\big[f(x_r,y_r)+f(x_{r+1},y^*)\big]$ shows the method even if the arithmetic slips, and often earns the method mark.
- **The predicted value is only used for $k_2$.** Do not add $h k_2$ to $y_r$: the corrector uses the **average** $\dfrac{k_1+k_2}{2}$, multiplied by $h$. A common wrong answer comes from adding $h k_2$ instead of $\dfrac h2(k_1+k_2)$.
- **Do not use $y^*$ as the answer.** $y^*$ is a prediction made only to estimate the end slope; the reported value at $x_{r+1}$ is $y_{r+1}$.
- **Keep 5 decimal places.** The predictor and corrector use several multiplications; rounding $k_2$ or $y^*$ to 2 decimal places can move the final value.
- **When comparing methods**, quote both values and the exact value if given, and state the difference: "improved Euler gives 1.115, closer to the exact 1.1155 than Euler's 1.1".
- **"Explain why the improved Euler method is more accurate"** expects: it uses the average of the gradients at the start and predicted end of each step (the trapezium-rule idea), so its error is proportional to $h^2$ rather than $h$.
- **AQA wording.** "Use the improved Euler method with step length $h=\ldots$" fixes the rule and $h$. "Estimate" means give a numerical value; "give your answer to 4 decimal places" refers to the final answer only.

## Common examiner mistakes

1. **Using $k_2$ as the whole change.** The new value is $y_r+\dfrac h2(k_1+k_2)$, not $y_r+h k_2$ and not $y_r+h k_1$.
2. **Forgetting to halve.** The factor is $\dfrac h2$, not $h$, on the sum of the two slopes.
3. **Using the old $y$ instead of the predicted $y^*$ to find $k_2$.** $k_2=f(x_{r+1},y^*)$. Evaluating $f(x_{r+1},y_r)$ gives the wrong gradient.
4. **Reporting $y^*$ as the estimate.** The prediction is only a stepping stone; the estimate at $x_{r+1}$ is $y_{r+1}$.
5. **Not updating $x$ before $k_2$.** The end gradient uses $x_{r+1}=x_r+h$, not $x_r$.
6. **Rounding numbers too early.** Keep 5 decimal places in $y^*$ and $k_2$. Round only the final answer.
7. **Computing the wrong number of steps.** For $x=0$ to $x=0.2$ with $h=0.1$ there are 2 steps; each step needs its own predictor and corrector.
8. **Mixing this up with Euler's method.** If the question asks for Euler, use $y_{r+1}=y_r+h f(x_r,y_r)$; if it asks for the improved Euler method, use the predictor–corrector rule.

## Self-check quiz

1. For $\dfrac{dy}{dx}=y$ with $y(0)=1$ and $h=0.1$, use one step of the improved Euler method to estimate $y(0.1)$.
2. Continue the same question with a second step to estimate $y(0.2)$.
3. For $\dfrac{dy}{dx}=x+y$ with $y(0)=1$ and $h=0.1$, use one step of the improved Euler method to estimate $y(0.1)$.
4. Write down the predictor formula and the corrector formula of the improved Euler method.
5. For $\dfrac{dy}{dx}=y-x$ with $y(0)=1$ and $h=0.2$, use one step of the improved Euler method to estimate $y(0.2)$.
6. Explain why the improved Euler method is more accurate than Euler's method.
7. For $\dfrac{dy}{dx}=y$ with $y(0)=2$ and $h=0.1$, use the improved Euler method to estimate $y(0.2)$.
8. For $\dfrac{dy}{dx}=y$ with $y(0)=1$ and $h=0.1$, compare Euler's estimate and the improved Euler estimate at $x=0.1$ with the exact value $e^{0.1}=1.10517$.

```youtube
id: ZTBaOKQ9tdQ
title: AQA A-Level Further Maths J3-01 Numerical Methods: Euler’s Improved Step by Step Method Part 1
channel: TLMaths
```

## Self-check answers

1. $k_1=f(0,1)=1$, $y^*=1+0.1(1)=1.1$, $k_2=f(0.1,1.1)=1.1$. $y_1=1+\dfrac{0.1}{2}(1+1.1)=1+0.05(2.1)=1.105$. (M1, A1)
2. $k_1=f(0.1,1.105)=1.105$, $y^*=1.105+0.1(1.105)=1.2155$, $k_2=f(0.2,1.2155)=1.2155$. $y_2=1.105+\dfrac{0.1}{2}(1.105+1.2155)=1.105+0.05(2.3205)=1.221025\approx1.2210$. (M1, A1)
3. $k_1=f(0,1)=1$. $y^*=1+0.1(1)=1.1$. $k_2=f(0.1,1.1)=1.2$. $y_1=1+\dfrac{0.1}{2}(1+1.2)=1+0.05(2.3)=1+0.115=1.115$. (M1, A1)
4. Predictor: $y^*=y_r+h f(x_r,y_r)$. Corrector: $x_{r+1}=x_r+h$ and $y_{r+1}=y_r+\dfrac h2\left[f(x_r,y_r)+f(x_{r+1},y^*)\right]$. (B1, B1)
5. $k_1=f(0,1)=1-0=1$. $y^*=1+0.2(1)=1.2$. $k_2=f(0.2,1.2)=1.2-0.2=1.0$. $y(0.2)=1+\dfrac{0.2}{2}(1+1.0)=1+0.1(2)=1.2$. (The exact solution is $y=x+1$, so $y(0.2)=1.2$.) (M1, A1)
6. It uses the average of the gradients at both ends of each step (the trapezium-rule idea), not just the start gradient. Its total error is proportional to $h^2$, while Euler's is proportional to $h$, so it is far more accurate for the same step length. (B1, B1)
7. Step 1: $k_1=2$, $y^*=2+0.1(2)=2.2$, $k_2=2.2$, $y_1=2+0.05(2+2.2)=2+0.21=2.21$. Step 2: $k_1=2.21$, $y^*=2.21+0.1(2.21)=2.431$, $k_2=2.431$, $y_2=2.21+0.05(2.21+2.431)=2.21+0.23205=2.44205\approx2.4421$. (M1, A1)
8. Euler: $y(0.1)\approx1+0.1(1)=1.1$. Improved Euler: $y(0.1)\approx1.105$ (from the predictor–corrector steps). Exact: $1.10517$. Euler error $=0.00517$; improved Euler error $=0.00017$, about 30 times smaller. (M1, A1, B1)
