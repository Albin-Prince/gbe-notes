**Specification:** OCR A Level Mathematics A H240 — 1.08k Differential equations with separable variables (Integration).

## What you need to know

A **differential equation** is an equation that contains a derivative, such as $\frac{dy}{dx}=3xy$ or $\frac{dy}{dt}=-ky$. Solving it means finding the relationship between $y$ and $x$ (or $y$ and $t$) that makes the equation true.

A **separable** differential equation is one that can be rearranged so all the $y$ terms are on one side with $dy$, and all the $x$ terms are on the other side with $dx$:

$$\frac{dy}{dx}=f(x)\,g(y) \qquad \text{can be written} \qquad \frac{1}{g(y)}\,dy=f(x)\,dx$$

**Analogy:** a separable differential equation is like a two-shop exchange. You take all the items from shop $Y$ to the $y$-side and all the items from shop $X$ to the $x$-side, until each side is in one currency. Then you add up each side separately, and link them with a single constant (the exchange rate).

### Why separating works

Write the derivative as a ratio of small changes: $\frac{dy}{dx}$ is the rate at which $y$ changes with $x$. Multiplying both sides by $dx$ and dividing by $g(y)$ gathers $y$ on the left and $x$ on the right. Integrating both sides then gives

$$\int \frac{1}{g(y)}\,dy=\int f(x)\,dx$$

### Steps to solve a separable differential equation

1. Rearrange to make $\frac{dy}{dx}$ the subject, then factor the right-hand side into a function of $x$ times a function of $y$.
2. Separate the variables: divide by $g(y)$ and multiply by $dx$.
3. Integrate both sides. Write one constant $c$ on the $x$-side.
4. If the question gives an **initial condition** (a point $y=y_0$ when $x=x_0$), substitute it now to find $c$.
5. Rearrange to make $y$ the subject if that is tidy; otherwise leave an implicit equation.
6. State any restrictions on the solution (domain or sign of $y$), for example from dividing by $y$ or from a logarithm.

### The general exponential model

The most important separable equation is

$$\frac{dy}{dt}=ky$$

Separating: $\frac1y\,dy=k\,dt$, so $\ln|y|=kt+c$ and $y=Ae^{kt}$ (where $A=e^c$).

- If $k>0$: **exponential growth**, increasing faster and faster.
- If $k<0$: **exponential decay**, decreasing towards zero but never reaching it.
- $A=y(0)$ is the value at $t=0$.
- The **half-life** is the time for $y$ to halve: $e^{k t_{1/2}}=\frac12$, so $t_{1/2}=\frac{\ln 2}{-k}$ for decay.
- The **doubling time** for growth is $\frac{\ln 2}{k}$.

### Interpreting solutions

- Translate the maths back into the context: "the number of bacteria at time $t$", "the temperature excess after $t$ minutes".
- Check the model's restrictions (e.g. $t\ge0$, $y>0$); exponential growth cannot go on forever for a real quantity.
- Dividing by $g(y)$ assumes $g(y)\ne0$; if $g(y)=0$ at some value, the constant $y=$ that value is also a solution and should be noted.

## Key terms

| Term | Meaning |
| --- | --- |
| Differential equation | An equation involving a derivative |
| Separable | Can be written $\frac{dy}{dx}=f(x)g(y)$ and split |
| Separation of variables | Rewriting as $\int\frac{dy}{g(y)}=\int f(x)\,dx$ |
| General solution | A family of solutions containing the constant $c$ (or $A$) |
| Particular solution | The solution with $c$ found from an initial condition |
| Initial condition | A known value that fixes the constant |
| Exponential model | $y=Ae^{kt}$ from $\frac{dy}{dt}=ky$ |
| Growth/decay | $k>0$ increases without limit; $k<0$ falls towards zero |
| Half-life | Time for the quantity to halve, $\frac{\ln2}{-k}$ |
| Doubling time | Time for the quantity to double, $\frac{\ln2}{k}$ |
| Implicit solution | An equation linking $x$ and $y$ not solved for $y$ |
| Domain | The allowed range of $x$ or $t$ for the model |

## Worked examples

### Example 1: growth with an initial condition (5 marks)

Solve $\dfrac{dy}{dx}=2xy$ given $y=3$ when $x=0$.

1. Separate: $\dfrac1y\,dy=2x\,dx$ (M1).
2. Integrate both sides: $\ln|y|=x^2+c$ (M1, A1).
3. Make $y$ the subject: $y=Ae^{x^2}$ where $A=e^c$ (M1).
4. Substitute $x=0$, $y=3$: $3=Ae^0$, so $A=3$ (M1).
5. Solution: $y=3e^{x^2}$ (A1).

### Example 2: decay and half-life (4 marks)

A radioactive substance satisfies $\dfrac{dm}{dt}=-0.05m$ with $m$ in grams and $t$ in years, and $m=80$ g when $t=0$. Find $m$ after 20 years and the half-life.

1. General solution: $m=Ae^{-0.05t}$ (M1).
2. $t=0$ gives $A=80$, so $m=80e^{-0.05t}$ (M1).
3. At $t=20$: $m=80e^{-1}=29.4$ g (to 3 s.f.) (A1).
4. Half-life: $e^{-0.05t_{1/2}}=\frac12$ gives $t_{1/2}=\frac{\ln2}{0.05}=13.9$ years (A1).

### Example 3: a variable separable equation with a power (4 marks)

Solve $\dfrac{dy}{dx}=\dfrac{2y}{x}$ for $x>0$, $y>0$, given $y=3$ when $x=1$.

1. Separate: $\dfrac1y\,dy=\dfrac2x\,dx$ (M1).
2. Integrate: $\ln y=2\ln x+c$ (M1).
3. So $y=Ax^2$ (M1).
4. $y(1)=3$ gives $A=3$: $y=3x^2$ (A1).

### Example 4: cooling context (4 marks)

A body cools according to $\dfrac{d\theta}{dt}=-k\theta$, where $\theta$ is the temperature above the room. Initially $\theta=40$ °C and after 10 minutes $\theta=20$ °C. Find $\theta$ in terms of $t$ and the value of $k$.

1. Separate and integrate: $\ln\theta=-kt+c$, so $\theta=Ae^{-kt}$ (M1).
2. $t=0$, $\theta=40$ gives $A=40$ (M1).
3. $t=10$, $\theta=20$: $20=40e^{-10k}$, so $e^{-10k}=\frac12$ and $k=\frac{\ln2}{10}\approx0.0693$ per minute (M1).
4. $\theta=40e^{-0.0693t}$ (A1); the half-life of the temperature excess is 10 minutes.

## Exam technique and mark-scheme wording

- Begin with "Separate the variables" and show $\int \frac{dy}{g(y)}=\int f(x)\,dx$. The first method mark is for a correct separation with $dy$ and $dx$ on the correct sides.
- Include the constant of integration immediately after integrating, then find it from the initial condition. Substituting the given point before finding the constant loses the chance of the second mark.
- Write the constant as one letter ($c$ or $A$). If you use $A=e^c$, say so.
- Keep exact values (e.g. $k=\frac{\ln2}{10}$) unless a decimal is asked for; if a decimal answer is needed, give 3 significant figures.
- "**Show that** $\theta=40e^{-0.0693t}$" means all steps up to the given result must be shown: the constant $A$ and the value of $k$.
- Interpret the answer in the context: state the units (g, years, minutes, °C) and what the letters mean.
- State restrictions: for a cooling model $t\ge0$; for $\frac{dy}{dx}=\frac{2y}{x}$ note $x\ne0$, $y>0$ if the logarithm was used.
- If a context asks "does the model predict…", substitute the value and comment on whether the answer is realistic.

## Common examiner mistakes

1. Treating $\frac{dy}{dx}$ as an ordinary fraction before separating, e.g. writing $\frac{dx}{dy}=2xy$ wrongly. Correct: factor $f(x)g(y)$ and separate first.
2. Forgetting the constant of integration. Correct: $\ln|y|=x^2+c$.
3. Adding $+c$ to both sides after integrating. Correct: one constant is enough (two constants combine into one).
4. Solving for $y$ without the modulus or sign restriction, e.g. losing $A$ or writing $y=\pm e^{x^2+c}$ without discussing signs. Correct: $y=Ae^{x^2}$ with $A$ from the initial condition.
5. Dividing by $y$ without noting that $y=0$ is a constant solution (when $y>0$ is not given).
6. Finding $c$ after rearranging wrongly, or substituting the initial condition into the un-integrated equation.
7. Forgetting the units or the meaning of the letters in a context answer.
8. Choosing the wrong sign in a decay model: $\frac{dm}{dt}=-km$ gives $e^{-kt}$, not $e^{+kt}$; $k$ is then the positive decay constant.

## Self-check quiz

1. Solve $\dfrac{dy}{dx}=3y$ given $y=2$ when $x=0$.
2. Solve $\dfrac{dy}{dx}=4xy$ given $y=1$ when $x=0$.
3. Solve $\dfrac{dy}{dx}=\dfrac{y}{x}$ for $x>0$, $y>0$, given $y=5$ when $x=2$.
4. A quantity $N$ satisfies $\frac{dN}{dt}=0.2N$ with $N(0)=50$. Find $N$ after 5 hours and the doubling time.
5. Solve $\dfrac{dy}{dx}=\dfrac{x}{y}$ given $y=3$ when $x=0$ (take $y>0$).
6. A liquid cools so that $\frac{dT}{dt}=-0.1(T-20)$, where $T$ is its temperature in °C and $t$ is in minutes, with $T=80$ when $t=0$. Find $T$ in terms of $t$.
7. Explain why the constant solution $y=0$ is lost when you divide by $y$ in $\frac{dy}{dx}=ky$.

```youtube
id: nlvr3UyMiQ4
title: Solving a Differential Equation by separating the variables (1) : ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. $\frac1y dy=3dx$, $\ln|y|=3x+c$, $y=Ae^{3x}$; $y(0)=2$ gives $A=2$: $y=2e^{3x}$.

2. $\ln|y|=2x^2+c$, $y=Ae^{2x^2}$; $y(0)=1$ gives $A=1$: $y=e^{2x^2}$.

3. $\frac1y dy=\frac1x dx$, $\ln y=\ln x+c$, $y=Ax$; $y(2)=5$ gives $A=2.5$: $y=2.5x$.

4. $N=50e^{0.2t}$; at $t=5$: $50e^1\approx136$ (3 s.f.); doubling time $\frac{\ln2}{0.2}\approx3.47$ hours.

5. $y\,dy=x\,dx$, $\frac{y^2}{2}=\frac{x^2}{2}+c$, so $y^2=x^2+K$; $y(0)=3$ gives $K=9$: $y=\sqrt{x^2+9}$ (positive root).

6. $\ln(T-20)=-0.1t+c$, $T-20=Ae^{-0.1t}$; $T=80$ at $t=0$ gives $A=60$: $T=20+60e^{-0.1t}$.

7. Dividing by $y$ assumes $y\ne0$. The function $y=0$ does satisfy $\frac{dy}{dx}=ky$ (both sides zero), but it cannot be reached from the separated equation because $\ln|0|$ is undefined; it is a separate constant solution.
