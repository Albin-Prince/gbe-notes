**Specification:** OCR A Level Mathematics A H240 — 1.07f Second derivative test for stationary points (Differentiation).

## What you need to know

A **stationary point** is a point where the gradient of a curve is zero, so the tangent is horizontal. It can be a local **maximum** (top of a hill), a local **minimum** (bottom of a valley) or a point of inflection with a horizontal tangent. The first derivative finds the stationary points; the **second derivative test** usually decides which type each one is.

**Analogy:** standing on a path on a hillside. Where the path is level (gradient zero) you could be at the top of a hill, the bottom of a dip, or on a flat terrace halfway up. The way the ground bends either side tells you which: curling down at the sides means a hilltop, curling up means a dip, and bending from one to the other means a terrace.

### 1. Stationary points

Stationary points occur where

$$f'(x)=0.$$

Solve this equation for $x$, then substitute back into $y=f(x)$ to get the $y$-coordinate. Each stationary point is a candidate for a maximum, a minimum or a horizontal point of inflection.

### 2. The second derivative test

At a stationary point $x=a$ (so $f'(a)=0$):

- if $f''(a)>0$, the gradient is increasing through zero, so the curve is convex there and the point is a **local minimum**;
- if $f''(a)<0$, the gradient is decreasing through zero, so the curve is concave there and the point is a **local maximum**;
- if $f''(a)=0$, the test is **inconclusive**: the point could be a maximum, a minimum or an inflection. Use the first derivative sign test instead.

| $f'(a)$ | $f''(a)$ | Conclusion |
| --- | --- | --- |
| $0$ | $>0$ | local minimum |
| $0$ | $<0$ | local maximum |
| $0$ | $=0$ | inconclusive: look at the sign of $f'$ either side |

### 3. The first derivative sign test (for the inconclusive case)

Check how the sign of $f'(x)$ changes as $x$ passes through $a$:

- $f'$ changes from negative to positive: local minimum;
- $f'$ changes from positive to negative: local maximum;
- $f'$ does not change sign: horizontal point of inflection.

For example, for $y=x^4$ at $x=0$: $f'(x)=4x^3$, so $f'$ changes from negative to positive, giving a minimum even though $f''(0)=0$.

### 4. Method: finding and classifying stationary points

1. Differentiate to find $f'(x)$.
2. Solve $f'(x)=0$ to find the $x$-values of the stationary points.
3. Differentiate again to find $f''(x)$.
4. Substitute each stationary $x$-value into $f''(x)$.
5. Classify: positive second derivative gives a minimum, negative gives a maximum.
6. If $f''(x)=0$, test the sign of $f'(x)$ just on each side.
7. Find the $y$-coordinate of each stationary point by substituting into the original equation.
8. State the answer as coordinates with the type: "local minimum at $(a,b)$".

### 5. Example: $y=x^3-3x$

1. $y'=3x^2-3=3(x-1)(x+1)$.
2. $y'=0$ at $x=1$ and $x=-1$.
3. $y''=6x$.
4. At $x=1$: $y''=6>0$, local minimum. $y(1)=1-3=-2$, so $(1,-2)$.
5. At $x=-1$: $y''=-6<0$, local maximum. $y(-1)=-1+3=2$, so $(-1,2)$.

### 6. Global maximum and minimum on a closed interval

The second derivative test only classifies local behaviour. On a closed interval $[a,b]$:

1. Find all stationary points inside the interval and evaluate $y$ at each.
2. Evaluate $y$ at both end points.
3. The largest value is the **global maximum** and the smallest is the **global minimum** on that interval.
4. Compare the values carefully; the global extreme may occur at an end point, not at a stationary point.

### 7. Why the test works

The second derivative is the rate of change of the gradient. At a minimum the gradient is changing from negative to positive as $x$ increases, so it is increasing and $f''>0$. At a maximum the gradient is changing from positive to negative, so it is decreasing and $f''<0$. When $f''=0$, the gradient is momentarily not changing, which can happen at any of the three types of stationary point.

## Key terms

| Term | Meaning |
| --- | --- |
| Stationary point | Point where $f'(x)=0$; tangent is horizontal |
| Local maximum | Point higher than all nearby points; $f''<0$ at a stationary point |
| Local minimum | Point lower than all nearby points; $f''>0$ at a stationary point |
| Second derivative test | Using the sign of $f''(a)$ at a stationary point to classify it |
| Inconclusive | $f''(a)=0$, so the second derivative test gives no answer |
| First derivative sign test | Checking the sign change of $f'$ either side of a point |
| Horizontal point of inflection | Stationary point where the curve changes from concave to convex or vice versa |
| Global maximum or minimum | The largest or smallest value on a given interval |
| Closed interval | A range $a\le x\le b$ including both end points |
| Candidate value | An $x$-value from $f'(x)=0$ to be tested |

## Worked examples

### Example 1: cubic (4 marks)

Find and classify the stationary points of $y=x^3-3x$.

1. $\frac{dy}{dx}=3x^2-3=3(x-1)(x+1)$ (M1).
2. $3x^2-3=0$ gives $x=\pm 1$ (A1).
3. $\frac{d^2y}{dx^2}=6x$. At $x=1$: $6>0$, so local minimum; at $x=-1$: $-6<0$, so local maximum (M1).
4. $y(1)=1-3=-2$ and $y(-1)=-1+3=2$: local minimum at $(1,-2)$, local maximum at $(-1,2)$ (A1).

### Example 2: quartic (4 marks)

Find and classify the stationary points of $y=x^4-8x^2$.

1. $y'=4x^3-16x=4x(x-2)(x+2)$ (M1).
2. Stationary points at $x=-2$, $x=0$, $x=2$ (A1).
3. $y''=12x^2-16$. At $x=0$: $-16<0$, local maximum; at $x=\pm 2$: $48-16=32>0$, local minima (M1).
4. $y(0)=0$; $y(\pm 2)=16-32=-16$. Maximum at $(0,0)$; minima at $(2,-16)$ and $(-2,-16)$ (A1).

### Example 3: inconclusive case (4 marks)

Find and classify the stationary point of $y=x^4$.

1. $y'=4x^3=0$ gives $x=0$ (B1).
2. $y''=12x^2$, so $y''(0)=0$: the second derivative test is inconclusive (M1).
3. Test the sign of $y'$: for $x<0$, $4x^3<0$; for $x>0$, $4x^3>0$ (M1).
4. The gradient changes from negative to positive, so $(0,0)$ is a local minimum (A1).

### Example 4: global extreme on an interval (3 marks)

For $y=x^3-3x$ on the interval $-2\le x\le 3$, find the global maximum and minimum values.

1. Stationary values: $y(-1)=2$ and $y(1)=-2$ (B1).
2. End values: $y(-2)=-8+6=-2$ and $y(3)=27-9=18$ (M1).
3. The largest value is 18 at $x=3$; the smallest is $-2$, at $x=1$ and at $x=-2$ (A1).

## Exam technique and mark-scheme wording

- Show $f'(x)=0$ and solve it; the stationary points must be found before classifying.
- Use the correct phrase for each point: "local minimum at $(1,-2)$". An answer that gives only $x=1$ misses the coordinate and may lose accuracy marks.
- If $f''=0$, write "the second derivative test is inconclusive" and then show the sign change of $f'$; do not just claim a maximum or minimum.
- For "global" or "greatest value on the interval", check the end points as well as the stationary points.
- "Find the coordinates and state the nature" means give both $x$ and $y$ and the word maximum, minimum or inflection.
- Do not accept $f''(a)=0$ as evidence of a maximum or minimum by itself.
- In a modelling question, link the stationary point to the context: for example "minimum cost occurs at $x=4$".

## Common examiner mistakes

1. Classifying a stationary point using $f''(a)=0$ alone: it is inconclusive; check the sign change of $f'$.
2. Reversing the test: $f''>0$ means a minimum, $f''<0$ means a maximum.
3. Forgetting to find the $y$-coordinate: state the point as a coordinate pair.
4. Solving $f'(x)=0$ and calling the solutions maximum or minimum without testing.
5. Missing a stationary point because the derivative was not factorised fully.
6. Mixing local and global: on a closed interval, compare with the end-point values.
7. Treating a point of inflection as a maximum or minimum: it is neither.
8. Using the second derivative test on a point that is not stationary: $f''(a)$ alone does not classify a point where $f'(a)\ne 0$.

## Self-check quiz

1. State the condition for a stationary point.
2. What does $f''(a)<0$ tell you at a stationary point $x=a$?
3. Find the stationary point of $y=x^2-4x$ and state its nature.
4. Find and classify the stationary points of $y=x^3-12x$.
5. Find the stationary point of $y=x^3+3x^2+3x$ and state its nature.
6. For $y=x^4$, what happens at $x=0$? Which test do you need?
7. Find the global maximum of $y=2x^3-6x$ on the interval $-2\le x\le 2$.
8. A curve has $f'(2)=0$ and $f''(2)=0$, and $f'(x)$ is positive on both sides of $x=2$. What type of point is $x=2$?

```youtube
id: MIH6dB7e1Pw
title: A-Level Maths: G3-11 [Gradients: The Second Derivative Test Part 1]
channel: TLMaths
```

## Self-check answers

1. $f'(x)=0$ (1 mark).
2. The point is a local maximum (1 mark).
3. $y'=2x-4=0$ gives $x=2$; $y''=2>0$, so local minimum at $(2,-4)$ (2 marks).
4. $y'=3x^2-12=0$ gives $x=\pm 2$. $y''=6x$: at $x=2$, $12>0$ minimum, $y=8-24=-16$, so $(2,-16)$; at $x=-2$, $-12<0$ maximum, $y=-8+24=16$, so $(-2,16)$ (3 marks).
5. $y'=3x^2+6x+3=3(x+1)^2=0$ gives $x=-1$. $y''=6x+6=0$ at $x=-1$, and $y'$ does not change sign (it is positive both sides), so it is a horizontal point of inflection at $(-1,-1)$ (3 marks).
6. $y'=4x^3=0$ at $x=0$ and $y''=12x^2=0$: inconclusive, so use the sign of $y'$, which changes from negative to positive: local minimum (2 marks).
7. $y'=6x^2-6=0$ gives $x=\pm 1$. Values: $y(1)=-4$, $y(-1)=4$; end values $y(-2)=-16+12=-4$, $y(2)=16-12=4$. Global maximum is 4, at $x=-1$ and $x=2$ (3 marks).
8. A horizontal point of inflection (the gradient does not change sign, so it is not an extremum) (1 mark).
