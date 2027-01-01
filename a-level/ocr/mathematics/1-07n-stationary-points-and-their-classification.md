**Specification:** OCR A Level Mathematics A H240 — 1.07n Stationary points and their classification (Differentiation).

## What you need to know

A stationary point is a point on a curve where the gradient is zero, so the tangent there is horizontal. Stationary points can be local maxima (a peak), local minima (a valley) or stationary points of inflection (a flat spot where the curve carries on in the same direction of rise or fall). You find them by solving $\frac{dy}{dx}=0$ and classify them using the second derivative or a sign check.

**Analogy:** walking over hills, a stationary point is where you stop climbing or descending for a moment. At the top of a hill (maximum) you are briefly level, then you go down; at the bottom of a valley (minimum) you are briefly level, then you go up; on a flat terrace halfway up a slope (point of inflection) you are briefly level and then continue up.

### 1. Finding stationary points

1. Differentiate the function to get $\frac{dy}{dx}$.
2. Solve $\frac{dy}{dx}=0$ for $x$. Show the factorised form.
3. Substitute each $x$ into the original equation to find the $y$-coordinate.
4. Write each stationary point as a coordinate pair $(x,y)$.

### 2. Classifying with the second derivative

The second derivative measures how the gradient is changing:

- If $\frac{d^2y}{dx^2}<0$ at the stationary point, the gradient is decreasing: the point is a local **maximum**.
- If $\frac{d^2y}{dx^2}>0$, the gradient is increasing: the point is a local **minimum**.
- If $\frac{d^2y}{dx^2}=0$, the test is inconclusive; you must look at the sign of $\frac{dy}{dx}$ just either side.

### 3. Classifying by sign change of the gradient

Make a sign table for $\frac{dy}{dx}$ around the stationary $x$-value:

- positive then negative: maximum;
- negative then positive: minimum;
- same sign both sides: stationary point of inflection.

For $y=x^3$, $\frac{dy}{dx}=3x^2$, which is positive (or zero) on both sides of $x=0$; so $x=0$ is a stationary point of inflection.

### 4. Example of each type

For $f(x)=x^3-3x$: $f'(x)=3x^2-3=3(x-1)(x+1)$, so stationary points at $x=\pm1$. The points are $(1,-2)$ and $(-1,2)$. $f''(x)=6x$: at $x=1$, $f''=6>0$ (minimum); at $x=-1$, $f''=-6<0$ (maximum).

### 5. Rules for a clean method

- Show the derivative before solving; OCR awards a method mark for a correct $\frac{dy}{dx}$.
- If the derivative is a quadratic, factorise or complete the square; the solutions are often exact fractions or surds.
- If the derivative contains $e^{x}$, factor it out and use the fact $e^{x}>0$ to discard impossible solutions.
- If the derivative involves a fraction, set the numerator to zero and check the denominator is not zero.
- State the nature of each point explicitly: "local minimum" or "maximum" or "point of inflection". "Turning point" alone may not be enough.

## Key terms

| Term | Meaning |
| --- | --- |
| Stationary point | Point where the gradient is zero, $\frac{dy}{dx}=0$ |
| Local maximum | A peak: gradient changes from positive to negative |
| Local minimum | A valley: gradient changes from negative to positive |
| Stationary point of inflection | Flat point where the curve carries on rising or falling |
| Second derivative test | Using $\frac{d^2y}{dx^2}$ to classify a stationary point |
| Convex | Curve bending upwards; second derivative positive |
| Concave | Curve bending downwards; second derivative negative |
| Turning point | A maximum or minimum, where the curve turns |
| Sign-change test | Checking the sign of $\frac{dy}{dx}$ either side of the point |
| Global (absolute) extreme | Overall highest or lowest value on a given interval |

## Worked examples

### Example 1: classify both stationary points (5 marks)

Find and classify the stationary points of $y=x^3-3x$.

1. $\frac{dy}{dx}=3x^2-3=3(x-1)(x+1)$ (M1, A1).
2. Setting $\frac{dy}{dx}=0$ gives $x=1$ and $x=-1$ (A1).
3. $y(1)=1-3=-2$ and $y(-1)=-1+3=2$: stationary points are $(1,-2)$ and $(-1,2)$ (A1).
4. $\frac{d^2y}{dx^2}=6x$: at $x=1$, $6>0$ so $(1,-2)$ is a minimum; at $x=-1$, $-6<0$ so $(-1,2)$ is a maximum (A1).

### Example 2: inconclusive second derivative (4 marks)

Show that $y=x^3$ has a stationary point of inflection at the origin.

1. $\frac{dy}{dx}=3x^2$, so $\frac{dy}{dx}=0$ only at $x=0$; point $(0,0)$ (M1, A1).
2. $\frac{d^2y}{dx^2}=6x=0$ at $x=0$, so the second derivative test is inconclusive (M1).
3. For $x<0$, $3x^2>0$; for $x>0$, $3x^2>0$: the gradient is positive on both sides, so it is a stationary point of inflection (A1).

### Example 3: exponential function (4 marks)

Find the value of $x$ at the minimum of $y=e^{2x}-8e^{x}$.

1. $\frac{dy}{dx}=2e^{2x}-8e^{x}=2e^{x}(e^{x}-4)$ (M1, A1).
2. $\frac{dy}{dx}=0$ gives $e^{x}=4$, so $x=\ln 4$ (A1).
3. $\frac{d^2y}{dx^2}=4e^{2x}-8e^{x}$; at $x=\ln 4$, $4(16)-8(4)=64-32=32>0$, so it is a minimum (A1).

## Exam technique and mark-scheme wording

- Always differentiate and show $\frac{dy}{dx}=0$ before solving; do not jump to the coordinates.
- Give both coordinates of every stationary point, not just the $x$-value.
- State the classification with the reason: "minimum because $\frac{d^2y}{dx^2}>0$". The reason earns the mark.
- If the second derivative is zero, say it is inconclusive and use the sign-change test; never conclude "point of inflection" from $\frac{d^2y}{dx^2}=0$ alone.
- Use the exact values for $x$ and $y$ (for example $x=\ln 4$ or $x=\sqrt 3$) unless a decimal accuracy is requested.
- If an interval is given (for example $0\le x\le 2\pi$), list all stationary points in the interval.
- For a "find the greatest/least value" question on a closed interval, also check the end values of the interval and compare.
- Answers should be clearly separated: coordinates, then classification with derivative values quoted.

## Common examiner mistakes

1. Setting $y=0$ instead of $\frac{dy}{dx}=0$ to find stationary points. Correct: solve the derivative equal to zero.
2. Giving only the $x$-values. Correct: give the full coordinates $(x,y)$.
3. Concluding "point of inflection" because $\frac{d^2y}{dx^2}=0$. Correct: the test is inconclusive; check the sign of $\frac{dy}{dx}$ either side.
4. Reversing the second-derivative rule: saying positive means maximum. Correct: $\frac{d^2y}{dx^2}>0$ is a minimum, $<0$ is a maximum.
5. Leaving out the reason for the classification. Correct: quote $\frac{d^2y}{dx^2}$ and its sign, or the sign change.
6. Forgetting that $e^{x}>0$ so $e^{x}=0$ has no solution. Correct: discard impossible factors.
7. Calling every stationary point a "turning point". Correct: a stationary point of inflection is not a turning point.
8. For an expression with a denominator, solving the denominator equal to zero instead of the numerator. Correct: $\frac{dy}{dx}=0$ requires the numerator to be zero, with the denominator non-zero.

## Self-check quiz

1. What equation must you solve to find a stationary point?
2. State the second-derivative test for a maximum and for a minimum.
3. Find and classify the stationary points of $y=x^2-6x+5$.
4. Show that $y=x^4$ has a minimum at $x=0$ using the second derivative.
5. For $y=x^3-3x^2$, find the stationary points and classify them.
6. What must you do if $\frac{d^2y}{dx^2}=0$ at a stationary point?
7. Find the minimum point of $y=e^{x}-e^{-x}$? (Hint: solve $e^{x}+e^{-x}=0$ and comment.)

```youtube
id: osOepf7K1gM
title: How to find stationary points and determine the nature (Example 2) : ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. $\frac{dy}{dx}=0$ (1 mark).
2. $\frac{d^2y}{dx^2}<0$ means a local maximum; $\frac{d^2y}{dx^2}>0$ means a local minimum (1 mark each).
3. $\frac{dy}{dx}=2x-6=0$ gives $x=3$; $y=9-18+5=-4$; point $(3,-4)$ (M1, A1). $\frac{d^2y}{dx^2}=2>0$, so it is a minimum (A1).
4. $\frac{dy}{dx}=4x^3=0$ gives $x=0$; $\frac{d^2y}{dx^2}=12x^2=0$ at $x=0$ — inconclusive by the second derivative, but $4x^3$ is negative for $x<0$ and positive for $x>0$, so $(0,0)$ is a minimum (M1, M1, A1).
5. $\frac{dy}{dx}=3x^2-6x=3x(x-2)$, so $x=0$ or $x=2$; points $(0,0)$ and $(2,-4)$ (M1, A1). $\frac{d^2y}{dx^2}=6x-6$: at $x=0$, $-6<0$ maximum; at $x=2$, $6>0$ minimum (A1, A1).
6. Use the sign-change test on $\frac{dy}{dx}$ either side of the point (1 mark).
7. $\frac{dy}{dx}=e^{x}+e^{-x}$ is always positive, so there is no stationary point and no minimum in the interior (M1, A1); the function increases for all $x$.
