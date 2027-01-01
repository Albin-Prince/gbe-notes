**Specification:** OCR A Level Mathematics A H240 — 1.07p Points of inflection (Differentiation).

## What you need to know

A **point of inflection** is a point on a curve where the curve changes from being **convex** to **concave**, or from concave to convex. Convex and concave describe which way a curve bends. The mathematical test for the bend is the sign of the second derivative.

**Analogy:** think of walking along a winding road. While the road bends to the left the wheel is turned left (one sign of curvature); while it bends to the right the wheel is turned right (the other sign). A point of inflection is the moment on the road where the bend swaps sides — even if the road happens to be straight for that one instant.

### 1. Convex and concave

- A curve is **convex** on an interval where $f''(x) > 0$. It bends upwards, like the bottom of a cup, and any tangent lies below the curve.
- A curve is **concave** on an interval where $f''(x) < 0$. It bends downwards, like the top of a hill, and any tangent lies above the curve.
- A **point of inflection** is where the concavity changes, so the sign of $f''(x)$ changes as $x$ passes through the point.

### 2. Necessary condition: $f''(x) = 0$

At a point of inflection the curve momentarily stops bending one way, so $f''(x) = 0$ there. But $f''(x) = 0$ alone is **not enough**:

- $y = x^4$ has $y'' = 12x^2$, which is $0$ at $x = 0$, but $y'' \ge 0$ on both sides, so the curve is convex on both sides and $(0,0)$ is a minimum, not an inflection.
- $y = x^3$ has $y'' = 6x$, which is negative for $x < 0$ and positive for $x > 0$, so $(0,0)$ is a point of inflection.

So the test for an inflection is: **$f''(x) = 0$ AND $f''(x)$ changes sign across $x$**.

### 3. Stationary and non-stationary points of inflection

At an inflection you also check the first derivative $f'(x)$:

1. If $f'(x) = 0$ at the point, the tangent is horizontal: it is a **stationary point of inflection**. The curve flattens, then carries on in the same direction (for example $y = x^3$ at $(0,0)$).
2. If $f'(x) \ne 0$, the tangent is sloping: it is a **non-stationary point of inflection** (for example $y = x^3 + x$ at $x = 0$, where $y' = 1$).

At a stationary point of inflection the second-derivative test fails, because $f'' = 0$. You then decide between maximum, minimum and stationary inflection by checking the **sign of $f'(x)$ on each side**: if $f'$ changes from $+$ to $-$ it is a maximum, from $-$ to $+$ a minimum, and if $f'$ has the same sign on both sides it is a stationary point of inflection.

### 4. Method for finding points of inflection

1. Differentiate once to get $f'(x)$.
2. Differentiate again to get $f''(x)$.
3. Solve $f''(x) = 0$ for $x$.
4. Test the sign of $f''(x)$ just to the left and just to the right of each solution (a small table of signs is enough). A sign change confirms an inflection; no sign change means it is not one.
5. Evaluate $f(x)$ at the point to give the full coordinates $(x, f(x))$.
6. If the question asks, evaluate $f'(x)$ there to say whether it is stationary or non-stationary.

### 5. Using the second derivative to describe a curve

- Where $f''(x) > 0$ for a whole interval, the curve is convex there; where $f''(x) < 0$, it is concave.
- The curve can change from convex to concave only where $f''(x)$ changes sign, so the $x$-values where $f''(x) = 0$ and changes sign are exactly the points of inflection.
- Trigonometric functions are differentiated in **radians** only; all calculus of $\sin$, $\cos$ and $\tan$ in this course uses radians.

## Key terms

| Term | Meaning |
| --- | --- |
| Convex | Curve bends upwards; $f''(x) > 0$ on the interval |
| Concave | Curve bends downwards; $f''(x) < 0$ on the interval |
| Concavity | Which way a curve bends: convex or concave |
| Point of inflection | Point where concavity changes from convex to concave or the reverse |
| Stationary point of inflection | Point of inflection where $f'(x) = 0$ (horizontal tangent) |
| Non-stationary point of inflection | Point of inflection where $f'(x) \ne 0$ (sloping tangent) |
| Second derivative | $f''(x)$, the derivative of the gradient; measures how the gradient changes |
| Sign-change test | Checking that $f''(x)$ has opposite signs on the two sides of the point |
| Second-derivative test | $f'' < 0$ gives a maximum, $f'' > 0$ gives a minimum; $f'' = 0$ is inconclusive |
| Tangent | Straight line touching the curve with gradient $f'(x)$ |

## Worked examples

### Example 1: finding a point of inflection (3 marks)

Find the coordinates of the point of inflection of $y = x^3 - 3x^2 + 4$, and say whether it is stationary.

1. $y' = 3x^2 - 6x$ (M1).
2. $y'' = 6x - 6$; setting $y'' = 0$ gives $x = 1$ (M1).
3. For $x < 1$, $y'' < 0$; for $x > 1$, $y'' > 0$: the sign changes, so there is a point of inflection at $x = 1$ (A1).
4. $y(1) = 1 - 3 + 4 = 2$, so the point is $(1, 2)$. Also $y'(1) = 3 - 6 = -3 \ne 0$, so it is non-stationary.

### Example 2: showing that a point is not an inflection (2 marks)

Show that $y = x^4$ does not have a point of inflection at $x = 0$.

1. $y'' = 12x^2$, so $y'' = 0$ when $x = 0$ (M1).
2. But $12x^2 > 0$ for every $x \ne 0$, so $y''$ does not change sign; the curve is convex on both sides and $(0,0)$ is a minimum (A1).

### Example 3: finding a stationary point of inflection (4 marks)

Find the stationary point of inflection of $y = x^3 - 3x^2 + 3x - 1$ and verify its type.

1. $y' = 3x^2 - 6x + 3 = 3(x-1)^2$, so $y' = 0$ at $x = 1$ (M1).
2. $y'' = 6x - 6 = 0$ at $x = 1$; $y'' < 0$ for $x < 1$ and $y'' > 0$ for $x > 1$, so the concavity changes: $(1, 0)$ is a point of inflection (M1, A1).
3. $y' = 3(x-1)^2 > 0$ on both sides of $x = 1$, so the curve keeps increasing; the point is a **stationary point of inflection** (A1). Check: $y(1) = 1 - 3 + 3 - 1 = 0$.

### Example 4: a curve with both types of inflection (3 marks)

For $y = x^3$, find the point of inflection and state where the curve is convex.

1. $y' = 3x^2$, $y'' = 6x$, so $y'' = 0$ at $x = 0$ (M1).
2. $y'' < 0$ for $x < 0$ and $y'' > 0$ for $x > 0$, so $(0,0)$ is a point of inflection (A1). Since $y'(0) = 0$, it is a stationary point of inflection.
3. $y'' > 0$ for $x > 0$, so the curve is convex for $x > 0$ (A1).

## Exam technique and mark-scheme wording

- "Find the point(s) of inflection" needs three things for full marks: $f''(x)$, the solution of $f''(x) = 0$, and evidence that $f''$ changes sign. A bare $f''(x) = 0$ usually earns the method mark only.
- "Show that the curve has a point of inflection at …" — write the sign test explicitly, for example $f''(1.1) > 0$ and $f''(0.9) < 0$, or "negative for $x < 1$, positive for $x > 1$".
- "Determine the nature of the stationary point" — if $f'' \ne 0$, use the second-derivative test and state maximum or minimum. If $f'' = 0$, say the test is inconclusive and use a sign-change table for $f'(x)$; allow "stationary point of inflection" only when $f'$ has the same sign on both sides.
- "Give the coordinates" — always find $y$ as well as $x$; an $x$-value alone often loses the accuracy mark.
- Allow "concave" and "convex" the other way round only where a question defines its convention; in this course $f'' > 0$ is convex.
- AO2 reasoning marks come from interpreting the sign of $f''$ or $f'$ in words, not from the algebra alone.

## Common examiner mistakes

1. Claiming that $f''(x) = 0$ guarantees a point of inflection. Correct: the sign of $f''$ must also change (compare $y = x^4$).
2. Calling every point of inflection "stationary". Correct: check whether $f'(x) = 0$ as well; $y = x^3 + x$ has a non-stationary inflection at $x = 0$.
3. Forgetting to test the sign of $f''$ on each side. Correct: show negative on one side and positive on the other.
4. Using $f''(x) = 0$ to call a point a maximum or minimum. Correct: $f'' = 0$ is inconclusive; use a sign test on $f'(x)$.
5. Differentiating poorly: sign slips or missing the power reduction in $f''$. Correct: differentiate twice with care, and check by differentiating again.
6. Giving only the $x$-value when the question asks for the point. Correct: give $(x, f(x))$.
7. Using degrees in a trigonometric example. Correct: calculus with $\sin$, $\cos$ and $\tan$ requires radians.

## Self-check quiz

1. State the sign of $f''(x)$ on an interval where the curve is (a) convex and (b) concave.
2. Find the point of inflection of $y = x^3 - 6x^2 + 10$ and say whether it is stationary.
3. Is $x = 0$ a point of inflection of $y = x^4$? Give a reason.
4. For $y = x^3 + 3x$, find $y''$ and classify the point where $y'' = 0$.
5. Find the point of inflection of $y = x^3 - 3x$ and state whether it is stationary.
6. For $y = 2x^3 + 6x^2 + 5$, find the $x$-value of the point of inflection.
7. A curve has $f'(2) = 0$ and $f''(2) = 0$. What else must you check to classify the point?

```youtube
id: eLtmyCOEzsU
title: A-Level Maths: G3-19 Gradients: Finding Non-Stationary Points of Inflection Example 1
channel: TLMaths
```

## Self-check answers

1. (a) $f''(x) > 0$; (b) $f''(x) < 0$ (2 marks).
2. $y' = 3x^2 - 12x$, $y'' = 6x - 12 = 0$ gives $x = 2$; $y''$ changes sign and $y(2) = 8 - 24 + 10 = -6$, so $(2, -6)$ is a point of inflection (1 mark). $y'(2) = 12 - 24 = -12 \ne 0$, so it is non-stationary (1 mark).
3. No. $y'' = 12x^2 = 0$ at $x = 0$ but $y'' > 0$ on both sides, so concavity does not change; it is a minimum (1 mark).
4. $y' = 3x^2 + 3$, $y'' = 6x$, so $y'' = 0$ at $x = 0$; $y''$ changes sign, so $(0,0)$ is a point of inflection. Since $y'(0) = 3 \ne 0$ it is a non-stationary point of inflection (2 marks).
5. $y' = 3x^2 - 3$, $y'' = 6x = 0$ gives $x = 0$; $y''$ changes sign, so $(0, 0)$ is a point of inflection. $y'(0) = -3 \ne 0$, so non-stationary (2 marks).
6. $y' = 6x^2 + 12x$, $y'' = 12x + 12 = 0$ gives $x = -1$; $y''$ changes sign there, so the point of inflection is at $x = -1$ (1 mark).
7. The sign of $f'(x)$ on each side of $x = 2$: $+$ to $-$ gives a maximum, $-$ to $+$ a minimum, same sign on both sides gives a stationary point of inflection (1 mark).
