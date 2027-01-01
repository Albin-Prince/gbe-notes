**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, G1.

## What you need to know

**Analogy:** the gradient of a straight road is one number, but a winding hill road gets steeper and flatter as you go. A car's speedometer does the same job for distance: it does not average your whole trip, it tells you how fast you are moving at one instant. The derivative is the instantaneous gradient of a curve.

### 1. From chord to tangent

On a straight line $y=mx+c$ the gradient $m=\frac{\text{change in }y}{\text{change in }x}$ is the same everywhere. A curve does not have one gradient: its steepness changes from point to point.

To measure steepness at a single point $P(x,f(x))$:

1. Pick a second point $Q$ on the curve a small horizontal distance $h$ to the right: $Q$ is $(x+h,\ f(x+h))$.
2. The line through $P$ and $Q$ is a **chord**. Its gradient is $\frac{f(x+h)-f(x)}{h}$.
3. As $h$ gets smaller, $Q$ slides towards $P$ and the chord gets closer to the **tangent**, the straight line that just touches the curve at $P$.
4. The limit as $h\to 0$ of the chord gradients is the gradient of the tangent.

The **derivative** of $f$ at $x$ is that limit:

$$f'(x)=\lim_{h\to 0}\frac{f(x+h)-f(x)}{h}.$$

This definition is printed in the AQA formulae booklet under "Differentiation from first principles". The notation $f'(x)$ ("f prime of x") and $\frac{dy}{dx}$ ("dee y by dee x", when $y=f(x)$) both mean the derivative. The process of finding it is called **differentiation**.

### 2. Differentiation from first principles: the method

1. Write down $f(x)$ and $f(x+h)$; expand the brackets fully.
2. Subtract $f(x)$, so the $h$-free terms cancel.
3. Divide every term by $h$ (each term must contain a factor $h$).
4. Let $h\to 0$: every term still containing $h$ vanishes. What is left is $f'(x)$.

For $f(x)=x^2$: $\frac{(x+h)^2-x^2}{h}=\frac{2xh+h^2}{h}=2x+h$, and as $h\to0$ this tends to $2x$. So $\frac{d}{dx}(x^2)=2x$.

For $f(x)=\frac1x$: $\frac{\frac{1}{x+h}-\frac1x}{h}=\frac{x-(x+h)}{hx(x+h)}=\frac{-1}{x(x+h)}$, which tends to $-\frac{1}{x^2}$. So $\frac{d}{dx}\left(\frac1x\right)=-\frac{1}{x^2}$.

### 3. What the derivative means

- **Gradient:** $f'(a)$ is the gradient of the tangent to $y=f(x)$ at $x=a$.
- **Rate of change:** $f'(x)$ is how fast $f(x)$ changes as $x$ changes. If $s(t)$ is the displacement of a particle in metres after $t$ seconds, then $v=\frac{ds}{dt}$ is its velocity in m s$^{-1}$.
- **Units:** the units of $\frac{dy}{dx}$ are "units of $y$ per unit of $x$".
- **Sign:** $f'(x)>0$ means the curve is going up (function increasing there); $f'(x)<0$ means going down (decreasing); $f'(x)=0$ means the tangent is horizontal.
- **Linear vs direct:** the derivative is a function in its own right. "Differentiate" means find $f'(x)$ for all $x$ in the domain; "evaluate" means find its number value at one point.

### 4. The second derivative

The **second derivative** is the derivative of the derivative, written $f''(x)$ or $\frac{d^2y}{dx^2}$. It measures how fast the gradient is changing, and it tells you the **curvature** (concavity) of the curve:

- $f''(x)>0$: the gradient is increasing, so the curve bends upwards (**convex** or **concave up**), like the bottom of a bowl.
- $f''(x)<0$: the gradient is decreasing, so the curve bends downwards (**concave down**), like the top of a hill.
- $f''(x)=0$: possible point of **inflection**. A point of inflection is where the concavity changes (from up to down or down to up). $f''(x)=0$ alone does not prove it: $f''(x)$ must change sign, or equivalently the gradient has a local maximum or minimum there.

### 5. Link to stationary points

A **stationary point** is a point where $f'(x)=0$ (horizontal tangent). The second derivative sorts them: $f''(x)<0$ gives a local maximum; $f''(x)>0$ gives a local minimum; if $f''(x)=0$ the test fails and you must check the sign of $f'(x)$ or $f''(x)$ on both sides. This is developed in note G3. Also, a stationary point of inflection has $f'(x)=0$ and $f''(x)=0$ with a sign change in $f''$.

## Key terms

| Term | Meaning |
| --- | --- |
| Chord | Straight line segment joining two points on a curve |
| Tangent | Straight line that touches the curve at a point with the same gradient as the curve there |
| Derivative | Function $f'(x)$ giving the gradient of $y=f(x)$ at each point |
| Differentiation | Process of finding the derivative |
| First principles | Finding the derivative directly from the limit definition |
| $\frac{dy}{dx}$ | Alternative notation for the derivative; "gradient of $y$ with respect to $x$" |
| Limit | Value the expression approaches as $h$ becomes very small; written $h\to0$ |
| Second derivative | $f''(x)$ or $\frac{d^2y}{dx^2}$; derivative of the gradient |
| Convex (concave up) | Curve with $f''(x)>0$; bends upwards |
| Concave down | Curve with $f''(x)<0$; bends downwards |
| Point of inflection | Point where the concavity changes sign |
| Stationary point | Point where $f'(x)=0$ |
| Instantaneous rate of change | Value of the derivative at one instant |
| Local maximum | Point where the function is higher than nearby points |

## Worked examples

### Example 1 (5 marks)

Differentiate $f(x)=x^2-3x$ from first principles.

$f(x+h)=(x+h)^2-3(x+h)=x^2+2xh+h^2-3x-3h$ (M1 substituting $x+h$).
Subtracting $f(x)$: $f(x+h)-f(x)=2xh+h^2-3h$ (A1 for cancellation).
Dividing by $h$: $\frac{2xh+h^2-3h}{h}=2x+h-3$ (M1).
Letting $h\to0$: $f'(x)=2x-3$ (A1). This is the gradient at any point $x$ (A1). **(5 marks)**

### Example 2 (4 marks)

Find $\frac{d}{dx}\left(\frac1x\right)$ from first principles, $x\ne0$.

$f(x+h)-f(x)=\frac{1}{x+h}-\frac1x=\frac{x-(x+h)}{x(x+h)}=\frac{-h}{x(x+h)}$ (M1). This used a common denominator (M1).
So $\frac{f(x+h)-f(x)}{h}=\frac{-h}{h\,x(x+h)}=\frac{-1}{x(x+h)}$ (A1).
As $h\to0$, $x+h\to x$, so $\frac{d}{dx}\left(\frac1x\right)=-\frac{1}{x^2}$ (A1). **(4 marks)**

### Example 3 (5 marks)

For $f(x)=x^3-6x^2$ find $f'(x)$ from first principles, then find $f''(x)$ and state where the curve is convex and where it is concave down.

Expand: $(x+h)^3=x^3+3x^2h+3xh^2+h^3$ (M1).
$f(x+h)-f(x)=3x^2h+3xh^2+h^3-12xh-6h^2$ (A1).
Dividing by $h$: $3x^2+3xh+h^2-12x-6h$ (M1). Let $h\to0$: $f'(x)=3x^2-12x$ (A1).
Differentiating again: $f''(x)=6x-12$ (A1).
$f''(x)=0$ when $x=2$. For $x<2$, $f''(x)<0$ (concave down); for $x>2$, $f''(x)>0$ (convex). So $x=2$ is a point of inflection. **(5 marks)**

### Example 4 (4 marks)

The curve $y=x^4$ has $\frac{d^2y}{dx^2}=12x^2$. Show that $x=0$ is a point of inflection or explain why it is not.

$\frac{dy}{dx}=4x^3$ and $\frac{d^2y}{dx^2}=12x^2$ (M1, A1). At $x=0$, $\frac{d^2y}{dx^2}=0$ (A1). But for every $x\ne0$, $12x^2>0$, so the curve is convex on both sides of $x=0$ and the concavity does not change. So $x=0$ is not a point of inflection (it is a local minimum) (A1). **(4 marks)**

## Exam technique and mark-scheme wording

- "Differentiate from first principles" means you must show the limit definition in use. Listing a standard derivative with no $h$-working earns no method marks. Start with the fraction $\frac{f(x+h)-f(x)}{h}$ written out.
- Method marks (M1) go to: substituting $x+h$ correctly into $f$, dividing by $h$, and taking the limit. Accuracy marks (A1) go to the expanded and simplified limit value.
- Always finish the limit with the notation: write "as $h\to0$, $2x+h-3\to2x-3$" rather than only the final answer. A common A1 is for the correct derivative; an independent A1 may be for the notation or for writing $f'(x)$.
- "Find the rate of change of $y$ with respect to $x$ when $x=3$" means differentiate first, then substitute $x=3$ into the derivative. Do not substitute first.
- Explain marks (E1/AO2) come from saying what $f''(x)$ tells you: name the sign, say "increasing gradient" or "convex", and link it to the curve.
- "Show that" questions from first principles: start from the given expression, work forward, and write a short concluding sentence.
- For $\frac{d^2y}{dx^2}=0$, do not accept "point of inflection" unless a sign change (or gradient local extremum) is stated.

## Common examiner mistakes

1. Writing $f(x+h)=f(x)+h$ instead of substituting $x+h$ properly into the function. Correct: replace every $x$ by $(x+h)$ and expand.
2. Forgetting to subtract $f(x)$ before dividing by $h$. Correct: the numerator is $f(x+h)-f(x)$ as a whole.
3. Dividing one term by $h$ but not the others. Correct: divide the whole numerator by $h$.
4. Leaving $h$ in the answer instead of taking the limit. Correct: state the limit $h\to0$ and drop terms containing $h$.
5. Confusing $f''(x)$ with $(f'(x))^2$. Correct: $f''(x)$ is the derivative of $f'(x)$; it is not a square.
6. Claiming $f''(x)=0$ always means a point of inflection. Correct: the concavity must change sign (for example $y=x^4$).
7. Mixing up $f'(x)$ and the value $f'(a)$: a "rate of change at $x=2$" is a number, not the whole derivative function.
8. Ignoring the sign of the derivative when asked "increasing or decreasing": say "$f'(x)>0$, so the function is increasing".

## Self-check quiz

1. State the limit definition of the derivative $f'(x)$.
2. Differentiate $f(x)=x^2+5x$ from first principles.
3. Use first principles to show that $\frac{d}{dx}\left(\frac{1}{x^2}\right)=-\frac{2}{x^3}$.
4. If $s=3t^2+2t$ (metres, seconds), what is the velocity at $t=4$ s?
5. What does $f''(x)>0$ tell you about the shape of the curve?
6. Find $\frac{d^2y}{dx^2}$ for $y=2x^5-x^2$.
7. Is $x=0$ a point of inflection of $y=x^3$? Explain briefly.
8. A curve has $f''(x)=6x$. For what values of $x$ is the curve concave down?

```youtube
id: nvDCkvc9Ldc
title: A-Level Maths: G1-11 [Differentiation: Differentiation From First Principles]
channel: TLMaths
```

```youtube
id: 5hPbSPtKrhs
title: A-Level Maths: G1-06 [Differentiation: Second Derivatives]
channel: TLMaths
```

## Self-check answers

1. $f'(x)=\lim_{h\to0}\frac{f(x+h)-f(x)}{h}$. (1 mark)
2. $f(x+h)-f(x)=2xh+h^2+5h$; divide by $h$: $2x+h+5$; let $h\to0$: $f'(x)=2x+5$. (3 marks)
3. $\frac{1}{(x+h)^2}-\frac{1}{x^2}=\frac{x^2-(x+h)^2}{x^2(x+h)^2}=\frac{-2xh-h^2}{x^2(x+h)^2}$; dividing by $h$ gives $\frac{-2x-h}{x^2(x+h)^2}\to-\frac{2}{x^3}$. (3 marks)
4. $\frac{ds}{dt}=6t+2$, so at $t=4$: $v=26$ m s$^{-1}$. (2 marks)
5. The gradient is increasing, so the curve is convex (concave up; bends upwards). (1 mark)
6. $\frac{dy}{dx}=10x^4-2x$, so $\frac{d^2y}{dx^2}=40x^3-2$. (2 marks)
7. Yes. $\frac{dy}{dx}=3x^2$ and $\frac{d^2y}{dx^2}=6x$; $f''(x)<0$ for $x<0$ and $f''(x)>0$ for $x>0$, so the concavity changes at $x=0$. (2 marks)
8. Concave down means $f''(x)<0$, so $6x<0$, that is $x<0$. (1 mark)
