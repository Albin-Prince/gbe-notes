**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, F2.

## What you need to know

**Analogy:** imagine a bank account that pays interest continuously. The bigger the balance, the more interest it earns in the next instant, so the growth rate is proportional to the balance itself. That is exactly what the gradient of $e^{kx}$ describes.

### 1. The gradient of $e^{kx}$

For any constant $k$:

$$\frac{d}{dx}\left(e^{kx}\right)=ke^{kx}.$$

This follows from the chain rule with $u=kx$: $\dfrac{d}{dx}(e^{u})=e^{u}\times\dfrac{du}{dx}=e^{kx}\times k$.

The result has two important readings:

- At any value of $x$, the **gradient equals $k$ times the value** of the function.
- The **rate of change is proportional to the current amount**, with constant of proportionality $k$.

For $k>0$ the function grows and the gradient is positive. For $k<0$ the function decays and the gradient is negative.

### 2. Why exponential models suit many situations

Many quantities change at a rate that depends on how much there is at that moment:

- the more bacteria in a dish, the more new bacteria appear each hour;
- the more radioactive atoms remain, the more decays happen each second;
- the bigger the population, the more births per year;
- a hot object cools faster when the temperature difference is larger.

If the rate of change is proportional to the amount $y$, then $\dfrac{dy}{dt}=ky$. The solutions of this equation all have the form:

$$y=Ae^{kt},$$

where $A$ is the **initial value** (the value at $t=0$) and $k$ is the **continuous rate constant**. This is why $Ae^{kt}$ is used as a model for growth ($k>0$) and decay ($k<0$).

Notes:

- $a^x$ can also be written as $e^{kx}$, where $a=e^k$. The two forms describe the same kind of growth.
- $k$ is the proportional rate per unit of $t$; it has units of "per unit time".
- Doubling time and half-life: the time for a quantity to double or halve does not depend on the starting value.

### 3. Sketching and interpreting $y=Ae^{kx}$

| Feature | Growth, $k>0$ | Decay, $k<0$ |
| --- | --- | --- |
| $y$-intercept | $(0,A)$ | $(0,A)$ |
| Shape | increasing, bending upwards | decreasing, flattening towards $0$ |
| Gradient | $kAe^{kt}$, always positive and increasing | $kAe^{kt}$, always negative and shrinking to $0$ |
| Asymptote | none (grows without bound) | $y=0$ |

The curve has no stationary points: $Ae^{kt}$ is never zero. The second derivative is $k^2Ae^{kt}$, which is positive, so the graph bends upwards (convex) for both signs of $k$.

### 4. Tangent, normal and gradient questions

To find the gradient at a particular value of $t$ (or $x$): differentiate to get $kAe^{kt}$, substitute the value, and evaluate. The **tangent** at that point has gradient $ke^{kx}$; the **normal** has gradient $-\dfrac{1}{ke^{kx}}$.

### 5. Limitations of exponential models

Exponential models only fit while the rate of change stays proportional to the amount. Real populations run out of space or food; a sickness cannot grow past the whole population; radioactive decay is a good fit; cooling only fits for a limited temperature range. Always state one assumption and one limitation in modelling questions.

## Key terms

| Term | Meaning |
| --- | --- |
| Gradient | The slope of the graph at a point; the rate of change of $y$ with respect to $x$ |
| Derivative | A function giving the gradient at each point |
| Chain rule | $\dfrac{d}{dx}F(u)=\dfrac{dF}{du}\cdot\dfrac{du}{dx}$ |
| Proportional | Changing by a constant factor; rate $\propto$ amount means rate $=k\times$ amount |
| Rate of change | How fast a quantity changes per unit time (or per unit of $x$) |
| Exponential growth | Increase modelled by $Ae^{kt}$ with $k>0$ |
| Exponential decay | Decrease modelled by $Ae^{kt}$ with $k<0$ |
| Rate constant $k$ | The constant of proportionality in $\frac{dy}{dt}=ky$ |
| Initial value $A$ | The value of $y$ when $t=0$ |
| Half-life | Time taken for a decaying amount to halve |
| Doubling time | Time taken for a growing amount to double |
| Tangent | A straight line touching the curve with the same gradient at that point |

## Worked examples

### Example 1 (4 marks)

The temperature excess of a cooling body is modelled by $\theta=60e^{-0.2t}$, where $t$ is in minutes.

1. Differentiate to find $\dfrac{d\theta}{dt}$ (M1): $\dfrac{d\theta}{dt}=60\times(-0.2)e^{-0.2t}=-12e^{-0.2t}$.
2. Find the rate of change at $t=5$ and interpret it (M1 A1): $\dfrac{d\theta}{dt}=-12e^{-1}=-12\times0.36788=-4.41$ per minute (3 s.f.). The temperature excess is falling at about $4.4$ units per minute at that moment.
3. State the initial temperature excess (A1): at $t=0$, $\theta=60e^0=60$.

### Example 2 (5 marks)

The curve $y=Ae^{kx}$ passes through $(0,3)$ and has gradient $6$ at $x=0$. Find $A$, $k$ and the equation of the curve.

1. At $x=0$, $y=Ae^0=A=3$ (M1).
2. Differentiate: $\dfrac{dy}{dx}=kAe^{kx}$ (M1).
3. At $x=0$, the gradient is $kAe^0=kA=3k$ (A1).
4. Set $3k=6$, so $k=2$ (A1).
5. The curve is $y=3e^{2x}$ (A1). Check: at $x=0$, $y=3$ and $\dfrac{dy}{dx}=6e^0=6$.

### Example 3 (5 marks)

A radioactive substance has mass $M=80e^{-0.05t}$ grams after $t$ years.

1. State the initial mass (M1): $M=80e^0=80\text{ g}$.
2. Find the rate of decay at $t=0$ (M1 A1): $\dfrac{dM}{dt}=-0.05\times80e^{-0.05t}=-4e^{-0.05t}$, so at $t=0$ it is $-4\text{ g per year}$.
3. Find the mass and the rate of decay at $t=10$ (M1 A1): $M=80e^{-0.5}=80\times0.60653=48.5\text{ g}$ (3 s.f.) and $\dfrac{dM}{dt}=-4e^{-0.5}=-2.43\text{ g per year}$ (3 s.f.).
4. Explain why the model suits radioactive decay (already shown: the rate is proportional to the mass, since $\frac{dM}{dt}=-0.05M$).

### Example 4 (4 marks)

Find the equation of the tangent to $y=e^{3x}$ at the point where $x=0$, and show that the curve has no stationary points.

1. Gradient: $\dfrac{dy}{dx}=3e^{3x}$ (M1). At $x=0$, gradient $=3e^0=3$ (A1). The point is $(0,e^0)=(0,1)$, so the tangent is $y=3x+1$ (A1).
2. Since $3e^{3x}>0$ for every $x$, the gradient is never zero; the curve is always increasing and has no stationary points (A1).

## Exam technique and mark-scheme wording

- Quote the rule: "$\frac{d}{dx}(e^{kx})=ke^{kx}$". The method mark is for multiplying by $k$.
- When a question says "interpret", give the rate with units and the direction ("decreasing at ... per year"), not just the number.
- In modelling questions, state $A$ as the value when $t=0$ and $k$ as the rate constant; "rate of change is proportional to the amount" earns a reasoning mark.
- To find unknown constants $A$ and $k$, substitute the point for $A$, then substitute a gradient for $k$. Show both equations before solving them.
- For a tangent or normal, find the point first (substitute $x$), then the gradient, then use $y-y_1=m(x-x_1)$.
- If an answer needs "to 3 s.f.", keep full accuracy in intermediate steps and round only the final value.

## Common examiner mistakes

1. Forgetting the factor $k$: writing $\frac{d}{dx}(e^{kx})=e^{kx}$. Correct: $ke^{kx}$.
2. Wrong sign for decay: taking $k=0.05$ when the model is $e^{-0.05t}$. Correct: $k=-0.05$, so the gradient is negative.
3. Writing $\frac{d}{dx}(e^{kx})=kxe^{kx}$. Correct: the chain rule gives $k\cdot e^{kx}$, not $kx$ times it.
4. Treating $e^{kx}$ as a power function and using the power rule $nx^{n-1}$. Correct: the variable is in the exponent.
5. Saying the gradient is constant. Correct: it changes with $x$; it is the ratio gradient/value that is constant and equals $k$.
6. Using the model outside its range, or claiming exponential growth forever. Correct: state a limitation such as finite resources or a limited temperature range.
7. Confusing $A$ and $k$: $A$ is the value at $t=0$, $k$ controls how fast the graph rises or falls.
8. Rounding early and then giving a rate with the wrong sign or too few significant figures. Correct: keep the exponential form until the end.

## Self-check quiz

1. Differentiate $y=e^{7x}$.
2. Find the gradient of $y=e^{-3x}$ at $x=0$.
3. Find $\dfrac{dy}{dx}$ for $y=2e^{0.5x}$ at $x=0$.
4. A quantity $Q$ satisfies $\dfrac{dQ}{dt}=0.08Q$. Write a formula for $Q$ in terms of the initial value $A$.
5. The gradient of $y=e^{kx}$ at $x=0$ is $3$. Find $k$.
6. Show that $y=5e^{-2x}$ satisfies $\dfrac{dy}{dx}=-2y$.
7. A population is modelled by $P=1200e^{0.03t}$, where $t$ is years. Find the rate of growth at $t=0$ and the population after 10 years (3 s.f.).
8. Give one reason why an exponential model suits population growth and one reason it may fail.

```youtube
id: AHI4PY2mf8s
title: A-Level Maths: F2-02 [Exponential Model: The Gradient of e^(kx)]
channel: TLMaths
```

## Self-check answers

1. $\dfrac{dy}{dx}=7e^{7x}$. (1 mark)
2. $\dfrac{dy}{dx}=-3e^{-3x}$, so at $x=0$ the gradient is $-3e^0=-3$. (1 mark)
3. $\dfrac{dy}{dx}=2\times0.5e^{0.5x}=e^{0.5x}$, so at $x=0$ it equals $1$. (1 mark)
4. $Q=Ae^{0.08t}$. (1 mark)
5. $\dfrac{dy}{dx}=ke^{kx}$, so the gradient at $x=0$ is $k$. Hence $k=3$. (1 mark)
6. $\dfrac{dy}{dx}=5\times(-2)e^{-2x}=-10e^{-2x}=-2(5e^{-2x})=-2y$. (1 mark)
7. $\dfrac{dP}{dt}=0.03P$, so at $t=0$ the rate is $0.03\times1200=36$ per year. At $t=10$, $P=1200e^{0.3}=1200\times1.34986=1620$ (3 s.f.). (2 marks)
8. Suitable: the rate of growth is roughly proportional to the current population (more people, more births). May fail: food, space and disease limit growth, so the population eventually slows; the model predicts unlimited growth. (2 marks)
