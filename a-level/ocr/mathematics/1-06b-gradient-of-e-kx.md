**Specification:** OCR A Level Mathematics A H240 — 1.06b Gradient of e^{kx} (Exponentials and logarithms).

## What you need to know

This note explains how to differentiate exponentials. The key result is that the gradient of $y=e^{kx}$ is $k$ times the value of $y$ itself, so the gradient is always proportional to the height of the curve.

**Analogy:** a savings account that earns interest every instant is like $y=e^{kx}$: the bigger the balance, the faster it grows, and the slope of the graph is always the same fraction $k$ of the balance. The height and the steepness are tied together.

### 1. What a gradient means here

The **gradient** of a curve at a point is the steepness of the curve there, which equals the gradient of the tangent at that point. The **derivative** $\frac{dy}{dx}$ is the function that gives the gradient at every point. It is the rate at which $y$ changes as $x$ increases. For example, if $y$ is a distance in metres and $x$ is time in seconds, $\frac{dy}{dx}$ is the speed in m/s.

### 2. The basic result: $\frac{d}{dx}(e^x)=e^x$

For $y=e^x$, the gradient at every point equals the value of the function at that point. So at $(0,1)$ the gradient is 1, at $(1,e)$ the gradient is $e\approx2.718$, and at $(2,e^2)$ the gradient is $e^2\approx7.389$. This is what makes $e$ the natural base for exponential growth and decay: the rate of change is proportional to the amount present.

### 3. The result for $e^{kx}$

Let $y=e^{kx}$ where $k$ is a constant. Use the chain rule, with $u=kx$ so $y=e^u$:

1. Differentiate the outer function: $\frac{dy}{du}=e^u$.
2. Differentiate the inner function: $\frac{du}{dx}=k$.
3. Multiply: $\frac{dy}{dx}=e^u\times k=ke^{kx}$.

$$\frac{d}{dx}(e^{kx})=ke^{kx}$$

If the power is a function of $x$, say $u(x)$, then

$$\frac{d}{dx}\left(e^{u}\right)=e^{u}\,\frac{du}{dx}$$

So the derivative is the original exponential multiplied by the derivative of the power. For example, $\frac{d}{dx}(e^{x^2})=2xe^{x^2}$.

### 4. Other exponentials: base $a$

Write $a^{kx}=e^{(k\ln a)x}$. Then

$$\frac{d}{dx}(a^{kx})=k(\ln a)\,a^{kx}$$

For $y=2^x$ this gives $\frac{dy}{dx}=(\ln2)\,2^x$: the gradient is $\ln2\approx0.693$ times the value. If you forget the $\ln a$ factor you lose the accuracy mark.

### 5. Method: differentiate an exponential

1. Write the exponential in the form $e^{kx}$ if needed, using $a=e^{\ln a}$.
2. Keep the exponential factor the same.
3. Multiply by the derivative of the power ($k$ for $kx$).
4. Simplify, and give exact values (with $e$) unless a decimal accuracy is asked for.

### 6. Tangents, normals and stationary points

- The gradient at $x=a$ is found by substituting $x=a$ into $\frac{dy}{dx}$.
- The **tangent** at a point has gradient $m=\frac{dy}{dx}$ there, and equation $y-y_1=m(x-x_1)$.
- The **normal** is perpendicular to the tangent, so its gradient is $-\frac{1}{m}$.
- At a **stationary point** $\frac{dy}{dx}=0$. For exponentials this usually reduces to an equation in $e^{x}$, solved by taking logs. The second derivative $\frac{d^2y}{dx^2}$ decides whether it is a maximum or a minimum.

Because $e^{x}>0$ for every real $x$, an exponential factor can never be zero. So a stationary point of $y=e^{2x}-4e^x$ comes from the bracket being zero, not from the exponential.

### 7. Why this matters

Exponential models $y=Ae^{kt}$ describe population growth, radioactive decay, cooling and charging. The derivative $kAe^{kt}=ky$ says that the rate of change is $k$ times the current amount, which is the defining property of an exponential model.

## Key terms

| Term | Meaning |
| --- | --- |
| Gradient | The steepness of a curve at a point; the gradient of its tangent |
| Derivative | The function $\frac{dy}{dx}$ giving the gradient at every point |
| Rate of change | How fast $y$ changes as $x$ increases |
| Chain rule | $\frac{dy}{dx}=\frac{dy}{du}\frac{du}{dx}$, used to differentiate a function of a function |
| Natural exponential | $y=e^x$, with $\frac{d}{dx}(e^x)=e^x$ |
| Growth/decay constant | The constant $k$ in $e^{kx}$; $k>0$ grows, $k<0$ decays |
| Tangent | The straight line touching a curve with the same gradient as the curve there |
| Normal | The line through a point on a curve, perpendicular to the tangent there |
| Stationary point | A point where $\frac{dy}{dx}=0$ |
| Second derivative | $\frac{d^2y}{dx^2}$, the rate of change of the gradient; classifies stationary points |
| Proportional | Changing by the same constant factor; here the gradient is $k$ times the value |

## Worked examples

### Example 1: differentiate and find a tangent (3 marks)

Find $\frac{dy}{dx}$ for $y=e^{3x}$, and find the equation of the tangent at the point where $x=0$.

1. $\frac{dy}{dx}=3e^{3x}$ (M1, A1).
2. At $x=0$, $y=e^0=1$ and gradient $=3e^0=3$ (M1).
3. Tangent: $y-1=3(x-0)$, so $y=3x+1$ (A1).

### Example 2: decay and the normal (3 marks)

The curve $y=e^{-2x}$ is drawn. Show that it is always decreasing, and find the equation of the normal at $(0,1)$.

1. $\frac{dy}{dx}=-2e^{-2x}$ (M1). Since $e^{-2x}>0$, $\frac{dy}{dx}<0$ for all $x$, so the curve is always decreasing (A1).
2. Gradient of tangent at $x=0$ is $-2$, so gradient of normal is $\frac12$.
3. Normal: $y-1=\frac12 x$, so $y=\frac12 x+1$ (A1).

### Example 3: stationary point (4 marks)

The curve has equation $y=e^{2x}-4e^{x}$. Find the coordinates of its stationary point and determine its nature.

1. $\frac{dy}{dx}=2e^{2x}-4e^{x}$ (M1, A1).
2. Set $\frac{dy}{dx}=0$: $2e^{x}(e^{x}-2)=0$. Since $e^{x}\neq0$, $e^{x}=2$, so $x=\ln2$ (M1).
3. $y=e^{2\ln2}-4e^{\ln2}=2^2-4(2)=4-8=-4$. Stationary point $(\ln2,-4)$ (A1).
4. $\frac{d^2y}{dx^2}=4e^{2x}-4e^{x}$. At $x=\ln2$: $4(4)-4(2)=8>0$, so it is a minimum (1 mark).

### Example 4: base 2 (2 marks)

Find the gradient of $y=2^{x}$ at the point where $x=3$.

1. $\frac{dy}{dx}=(\ln2)2^{x}$ (M1).
2. At $x=3$: gradient $=(\ln2)\times8=8\ln2\approx5.55$ (A1).

## Exam technique and mark-scheme wording

- "Differentiate" and "find the gradient" both need the derivative written first; the M1 is for the correct rule ($ke^{kx}$ or the chain rule product), the A1 for the exact answer.
- In exact answers keep $e$ and $\ln$: write $8\ln2$, not $5.55$, unless the question asks for a decimal or a given accuracy.
- For "show that it is increasing/decreasing", write the derivative and state that $e^{x}>0$ (or the sign of the constant factor), so the sign of the derivative is fixed. Just saying "the graph goes up" does not earn the reasoning mark.
- At a stationary point of an exponential curve, factor out the exponential factor and say it cannot be zero. Never divide both sides by $e^x$ without saying that $e^x\neq0$.
- For a second-derivative test, write the sign of $\frac{d^2y}{dx^2}$ at the point and the conclusion (minimum or maximum). For a maximum the second derivative is negative.
- In modelling questions, interpret $k$ with units: "the rate of change is $k$ multiplied by the current value, per hour" earns the explanation mark.

## Common examiner mistakes

1. Writing $\frac{d}{dx}(e^{3x})=e^{3x}$ or $3e^{x}$. Correct: $3e^{3x}$; the factor is the derivative of the power.
2. Differentiating $2^x$ as $x2^{x-1}$ (treating it as a power function). Correct: $(\ln2)2^x$.
3. Converting $e^{3x}$ wrongly to $3e^x$. Correct: $e^{3x}$ cannot be simplified to a multiple of $e^x$; $e^{3x}=(e^x)^3$.
4. Dividing by $e^x$ at a stationary point and losing solutions or not justifying it. Correct: factorise and state $e^x\neq0$.
5. Using the tangent gradient for the normal. Correct: the normal gradient is the negative reciprocal, $-\frac1m$.
6. Giving the second-derivative test backwards: a negative second derivative means a maximum, not a minimum.
7. Using degrees in a calculus question involving trig functions mixed with exponentials. Correct: all calculus is in radians.
8. Forgetting the minus sign when differentiating $e^{-kx}$: $\frac{d}{dx}(e^{-kx})=-ke^{-kx}$.

## Self-check quiz

1. Differentiate $y=e^{5x}$.
2. Differentiate $y=e^{-x}$.
3. Find the gradient of $y=e^{2x}$ at the point where $x=1$, in exact form.
4. Differentiate $y=2e^{3x}+e^{-x}$.
5. Find the equation of the tangent to $y=e^{x}$ at $(0,1)$.
6. Find $\frac{dy}{dx}$ for $y=e^{x^2}$.
7. The curve $y=e^{2x}-3e^{x}$ has a stationary point. Find its $x$-coordinate in exact form.
8. Differentiate $y=3^{x}$.

```youtube
id: 5JNBFgIE4CA
title: A-Level Maths: G2-06 Differentiation: Differentiating e^(kx)
channel: TLMaths
```

## Self-check answers

1. $\frac{dy}{dx}=5e^{5x}$ (1 mark).
2. $\frac{dy}{dx}=-e^{-x}$ (1 mark).
3. $\frac{dy}{dx}=2e^{2x}$ (M1); at $x=1$ the gradient is $2e^2$ (A1).
4. $\frac{dy}{dx}=6e^{3x}-e^{-x}$ (M1, A1).
5. Gradient at $x=0$ is $1$ (1 mark); tangent $y-1=1(x-0)$, so $y=x+1$ (A1).
6. $\frac{dy}{dx}=2xe^{x^2}$ (M1 for $e^{x^2}\times2x$, A1).
7. $\frac{dy}{dx}=2e^{2x}-3e^{x}=e^{x}(2e^{x}-3)=0$ (M1); $e^{x}=\frac32$ (A1); $x=\ln\frac32$ (A1).
8. $\frac{dy}{dx}=(\ln3)3^{x}$ (1 mark).
