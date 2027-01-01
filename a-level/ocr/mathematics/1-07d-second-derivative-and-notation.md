**Specification:** OCR A Level Mathematics A H240 — 1.07d Second derivative and notation (Differentiation).

## What you need to know

The derivative $\frac{dy}{dx}$ tells you the gradient of a curve at each point. Differentiate a second time and you get the **second derivative**: the rate at which the gradient itself is changing. It tells you how the curve bends, and in mechanics it is acceleration.

**Analogy:** driving a car. The speedometer shows your speed (first derivative of position). The rate at which the speed itself is changing is your acceleration (second derivative). If the speed is increasing, a graph of speed against time slopes upwards; the second derivative of position measures that slope.

### 1. Definition and meaning

If $y=f(x)$, then the **first derivative** is $f'(x)=\frac{dy}{dx}$. Differentiate that again to get the **second derivative**:

$$f''(x) = \frac{d}{dx}\left(\frac{dy}{dx}\right) = \frac{d^2y}{dx^2}.$$

Meaning: the rate of change of the gradient with respect to $x$.

- Positive second derivative: the gradient is increasing as $x$ increases (the curve bends upwards, like the bottom of a valley). The curve is **convex**.
- Negative second derivative: the gradient is decreasing (the curve bends downwards, like the top of a hill). The curve is **concave**.
- Zero second derivative: the gradient is momentarily unchanging; the curve may change the way it bends (see the points of inflection note).

### 2. Notation

| First derivative | Second derivative | Read as |
| --- | --- | --- |
| $y'$ | $y''$ | "y dash", "y double dash" |
| $f'(x)$ | $f''(x)$ | "f dash of x", "f double dash of x" |
| $\dfrac{dy}{dx}$ | $\dfrac{d^2y}{dx^2}$ | "dee y by dee x", "dee squared y by dee x squared" |
| $\dfrac{d}{dx}[\ldots]$ | $\dfrac{d^2}{dx^2}[\ldots]$ | the operator applied twice |

The 2 in $\frac{d^2y}{dx^2}$ sits on the $d$ in the numerator and on the $x$ in the denominator. It marks that the operation is done twice, not that anything is squared. The second derivative is **not** $\left(\frac{dy}{dx}\right)^2$.

To evaluate a second derivative at a point, differentiate twice first and then substitute, writing for example $f''(2)$ or $\left.\frac{d^2y}{dx^2}\right|_{x=2}$.

### 3. Calculating second derivatives: numbered steps

1. Write the function in a form you can differentiate term by term (remove brackets, write roots as powers, split fractions).
2. Differentiate once to get $f'(x)$.
3. Differentiate $f'(x)$ again with the same rules to get $f''(x)$.
4. Simplify: collect like terms, write fractions and roots tidily.
5. Substitute the given value of $x$ to evaluate the second derivative at a point.

For example, for $y=x^4$:

1. $\frac{dy}{dx}=4x^3$.
2. Differentiate again: $\frac{d^2y}{dx^2}=12x^2$.
3. At $x=2$: $\frac{d^2y}{dx^2}=12(4)=48$.

### 4. Standard second derivatives

| $f(x)$ | $f'(x)$ | $f''(x)$ |
| --- | --- | --- |
| $x^n$ | $nx^{n-1}$ | $n(n-1)x^{n-2}$ |
| $e^{kx}$ | $ke^{kx}$ | $k^2e^{kx}$ |
| $\sin kx$ | $k\cos kx$ | $-k^2\sin kx$ |
| $\cos kx$ | $-k\sin kx$ | $-k^2\cos kx$ |
| $\ln x$ | $\dfrac{1}{x}$ | $-\dfrac{1}{x^2}$ |

Trigonometric derivatives use radians.

### 5. Second derivative in mechanics

If a particle has displacement $s(t)$, then:

- velocity $v=\frac{ds}{dt}$ is the first derivative of displacement;
- acceleration $a=\frac{dv}{dt}=\frac{d^2s}{dt^2}$ is the second derivative of displacement.

Units: if $s$ is in metres and $t$ in seconds, $\frac{d^2s}{dt^2}$ is in m/s$^2$. A negative acceleration means the velocity is decreasing (deceleration if the velocity is positive).

### 6. What the second derivative tells you to do next

- Its sign classifies stationary points: $f''>0$ at a stationary point gives a local minimum, $f''<0$ gives a local maximum.
- Its sign across an interval tells you whether the curve is convex ($f''>0$) or concave ($f''<0$).
- A change of sign in $f''$ marks a point of inflection; $f''=0$ alone is not enough.

## Key terms

| Term | Meaning |
| --- | --- |
| Second derivative | The derivative of the first derivative; rate of change of the gradient |
| $f''(x)$ | Second derivative of $f$ at $x$ |
| $\dfrac{d^2y}{dx^2}$ | Notation for the second derivative of $y$ with respect to $x$ |
| Gradient of the gradient | Interpretation of the second derivative at a point |
| Convex | Curve with $f''(x)>0$ on an interval (bends upwards) |
| Concave | Curve with $f''(x)<0$ on an interval (bends downwards) |
| Acceleration | Second derivative of displacement with respect to time |
| Differentiation twice | Process of finding a second derivative |
| Evaluation at a point | Substituting $x=a$ into $f''(x)$ after differentiating twice |
| Stationary point test | Using the sign of $f''$ to classify a maximum or minimum |

## Worked examples

### Example 1: polynomial (4 marks)

For $y=3x^5-2x^3+x$, find $\frac{dy}{dx}$ and $\frac{d^2y}{dx^2}$, and evaluate the second derivative at $x=1$.

1. $\frac{dy}{dx}=15x^4-6x^2+1$ (M1).
2. $\frac{d^2y}{dx^2}=60x^3-12x$ (M1, A1).
3. At $x=1$: $60-12=48$ (A1).

### Example 2: kinematics (4 marks)

A particle moves along a straight line so that its displacement from a point is $s=2t^3-5t^2+4t$ metres after $t$ seconds. Find its velocity and acceleration at $t=2$ s.

1. $v=\frac{ds}{dt}=6t^2-10t+4$ (M1); at $t=2$: $24-20+4=8$ m/s (A1).
2. $a=\frac{d^2s}{dt^2}=12t-10$ (M1); at $t=2$: $14$ m/s$^2$ (A1).

### Example 3: exponential (2 marks)

Show that $y=e^{2x}$ satisfies $\frac{d^2y}{dx^2}=4y$.

1. $\frac{dy}{dx}=2e^{2x}$ (M1).
2. $\frac{d^2y}{dx^2}=4e^{2x}=4y$ (A1).

### Example 4: sign and shape (2 marks)

For $f(x)=x+\frac{1}{x}$ with $x>0$, show that the curve is convex.

1. $f'(x)=1-\frac{1}{x^2}$ (M1).
2. $f''(x)=\frac{2}{x^3}$; for $x>0$ this is positive, so the curve is convex (A1).

## Exam technique and mark-scheme wording

- "Find the second derivative" means differentiate twice and show both derivatives; the first derivative alone earns only partial credit.
- "Find $\frac{d^2y}{dx^2}$ at $x=\ldots$" means differentiate twice first, then substitute; do not substitute into $\frac{dy}{dx}$.
- In mechanics questions, name the quantities: "$a=\frac{d^2s}{dt^2}=$ … m/s$^2$". Units are part of the answer.
- "Show that the curve is convex" needs $f''(x)>0$ for the stated domain, with a reason.
- Do not write $(f'(x))^2$ for $f''(x)$: the second derivative is a derivative of the derivative.
- For trig functions, work in radians and state that you are doing so if the question does not.
- Accept equivalent notation: $y''$, $\frac{d^2y}{dx^2}$ and $f''(x)$ all mean the second derivative.

## Common examiner mistakes

1. Writing $(f'(x))^2$ as the second derivative: correct is $\frac{d}{dx}\big(f'(x)\big)$.
2. Squaring the first derivative instead of differentiating it (for example for $y=x^3$ giving $(3x)^2$ rather than $6x$).
3. Forgetting the inner factor when differentiating $e^{kx}$ or $\sin kx$ twice: the factor appears twice, giving $k^2$.
4. Dropping the minus sign in the second derivative of $\sin kx$: correct is $-k^2\sin kx$.
5. Substituting the point into the first derivative and calling it the second derivative.
6. Leaving out units for acceleration: correct is m/s$^2$.
7. Mixing degrees and radians in trigonometric derivatives: use radians.
8. Writing $\frac{d^2y}{dx^2}$ with the 2 in only one place, such as $\frac{dy^2}{d^2x}$: the correct notation is $\frac{d^2y}{dx^2}$.

## Self-check quiz

1. State what the second derivative measures.
2. For $y=x^6$, find $\frac{d^2y}{dx^2}$.
3. For $f(x)=4x^3-2x$, find $f''(2)$.
4. For $y=e^{3x}$, find $\frac{d^2y}{dx^2}$ in terms of $y$.
5. For $s=t^4-2t^2$ metres, find the acceleration at $t=1$ s.
6. Write $\frac{d^2}{dx^2}$ in words and say what it means.
7. For $y=\sin 2x$, find $\frac{d^2y}{dx^2}$.
8. Is $\left(\frac{dy}{dx}\right)^2$ the same as $\frac{d^2y}{dx^2}$? Explain in one sentence.

```youtube
id: 9zYN1fUt2CM
title: Second Order Derivatives
channel: corbettmaths
```

## Self-check answers

1. The rate of change of the gradient, i.e. how the gradient itself changes with $x$ (1 mark).
2. $\frac{dy}{dx}=6x^5$, so $\frac{d^2y}{dx^2}=30x^4$ (1 mark).
3. $f'(x)=12x^2-2$, $f''(x)=24x$, so $f''(2)=48$ (2 marks).
4. $\frac{dy}{dx}=3e^{3x}$, $\frac{d^2y}{dx^2}=9e^{3x}=9y$ (1 mark).
5. $\frac{ds}{dt}=4t^3-4t$, $\frac{d^2s}{dt^2}=12t^2-4$; at $t=1$, $8$ m/s$^2$ (2 marks).
6. "Differentiate twice with respect to $x$": apply the operator $\frac{d}{dx}$ to a function two times (1 mark).
7. $\frac{dy}{dx}=2\cos 2x$, $\frac{d^2y}{dx^2}=-4\sin 2x$ (2 marks).
8. No: $\left(\frac{dy}{dx}\right)^2$ squares the gradient, whereas $\frac{d^2y}{dx^2}$ differentiates the gradient (1 mark).
