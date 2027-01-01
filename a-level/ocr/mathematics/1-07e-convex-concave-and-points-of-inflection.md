**Specification:** OCR A Level Mathematics A H240 — 1.07e Convex, concave and points of inflection (Differentiation).

## What you need to know

The second derivative tells you how a curve bends. A curve that bends upwards like the inside of a cup is **convex**; a curve that bends downwards like the outside of a dome is **concave**. A point where the curve changes from one to the other is a **point of inflection**.

**Analogy:** a rollercoaster track. At the bottom of a dip the track curves up on both sides (convex). At the top of a hill it curves down on both sides (concave). The point where a dip joins a hill — where the curve stops bending one way and starts bending the other — is a point of inflection, like the "S" bend in a road.

### 1. Definitions using the second derivative

On an interval:

- if $f''(x)>0$, the curve is **convex** (bends upwards; lies above its tangents near the point);
- if $f''(x)<0$, the curve is **concave** (bends downwards; lies below its tangents near the point).

Equivalently, convex means the gradient $f'(x)$ is increasing, and concave means the gradient is decreasing.

The names are about the shape of the region above the curve:

| Sign of $f''$ | Name | Shape | Gradient |
| --- | --- | --- | --- |
| $f''(x)>0$ | convex | cup-shaped, opens upwards | increasing |
| $f''(x)<0$ | concave | dome-shaped, opens downwards | decreasing |

### 2. Points of inflection

A **point of inflection** is a point on a curve where the curve changes from convex to concave or from concave to convex.

Necessary condition: at a point of inflection where $f''$ exists, $f''(x)=0$. But $f''(x)=0$ is **not sufficient**: the sign of $f''$ must actually change across the point.

Steps to test a candidate point:

1. Differentiate twice to find $f''(x)$.
2. Solve $f''(x)=0$ to find candidate $x$-values.
3. Check the sign of $f''$ just to the left and just to the right of each candidate.
4. If the sign changes, the point is a point of inflection; if the sign is the same on both sides, it is not.
5. Find the $y$-coordinate by substituting into the original equation.

A point of inflection may be stationary (gradient zero, for example $y=x^3$ at the origin) or non-stationary (gradient not zero, for example $y=x^3-3x$ at the origin).

### 3. Example: $y=x^3$

1. $y'=3x^2$ and $y''=6x$.
2. $y''=0$ at $x=0$.
3. For $x<0$, $y''<0$: concave. For $x>0$, $y''>0$: convex.
4. The sign of $y''$ changes at $x=0$, so $(0,0)$ is a point of inflection.
5. Note $y'(0)=0$, so this is a stationary point of inflection.

### 4. Why $f''(x)=0$ alone is not enough

Consider $y=x^4$:

1. $y'=4x^3$ and $y''=12x^2$.
2. $y''=0$ at $x=0$.
3. But $12x^2\ge 0$ for every $x$ and is positive on both sides of $x=0$.
4. So the curve is convex on both sides of $x=0$; $(0,0)$ is a minimum, not a point of inflection.

So always check the sign of $f''$ on both sides.

### 5. Example with a non-stationary inflection

For $y=x^3-6x^2+5$:

1. $y'=3x^2-12x$ and $y''=6x-12$.
2. $y''=0$ at $x=2$.
3. For $x<2$, $y''<0$ (concave); for $x>2$, $y''>0$ (convex): the curve changes from concave to convex.
4. At $x=2$: $y=8-24+5=-11$, so the point of inflection is $(2,-11)$.
5. Here $y'(2)=12-24=-12\ne 0$, so it is a non-stationary point of inflection.

### 6. Solving for unknown constants

If a question says a curve has a point of inflection at a given point, use $f''(x)=0$ at that $x$ to form an equation, then check the sign change to confirm.

## Key terms

| Term | Meaning |
| --- | --- |
| Convex | Curve with $f''(x)>0$ on an interval; bends upwards |
| Concave | Curve with $f''(x)<0$ on an interval; bends downwards |
| Point of inflection | Point where the curve changes from convex to concave or vice versa |
| Stationary point of inflection | Point of inflection where $f'(x)=0$ (for example $y=x^3$ at the origin) |
| Non-stationary point of inflection | Point of inflection where $f'(x)\ne 0$ |
| Candidate point | A solution of $f''(x)=0$ that still needs a sign check |
| Sign change | The second derivative taking opposite signs on the two sides of a point |
| Second derivative | The derivative of the gradient; decides convex or concave |
| Curve of $x^4$ | Example where $f''(0)=0$ but the point is a minimum, not an inflection |
| Concavity | The property of being convex or concave |

## Worked examples

### Example 1: cubic (4 marks)

Find the point of inflection of $y=x^3-6x^2+4$ and state where the curve is convex and where it is concave.

1. $y'=3x^2-12x$, $y''=6x-12$ (M1).
2. $y''=0$ gives $x=2$ (A1).
3. For $x<2$, $y''<0$ (concave); for $x>2$, $y''>0$ (convex), so the concavity changes at $x=2$ (M1).
4. $y(2)=8-24+4=-12$, so the point of inflection is $(2,-12)$; concave for $x<2$, convex for $x>2$ (A1).

### Example 2: stationary point of inflection (3 marks)

Show that $y=x^3+3x^2+3x$ has a stationary point of inflection at $(-1,-1)$.

1. $y'=3x^2+6x+3=3(x+1)^2$, so $y'(-1)=0$: the point is stationary (M1).
2. $y''=6x+6=6(x+1)$; $y''(-1)=0$, and for $x<-1$, $y''<0$ while for $x>-1$, $y''>0$ (M1).
3. The second derivative changes sign at $x=-1$, so the curve changes from concave to convex; the point is a stationary point of inflection. At $x=-1$, $y=-1+3-3=-1$, so $(-1,-1)$ (A1).

### Example 3: not an inflection (2 marks)

Show that $y=x^4$ does not have a point of inflection at the origin even though $y''(0)=0$.

1. $y''=12x^2$, so $y''(0)=0$ (M1).
2. $12x^2\ge 0$ for all $x$, so the curve is convex on both sides of $x=0$; no sign change, so no inflection (A1).

### Example 4: unknown constant (3 marks)

The curve $y=x^3+ax^2+b$ has a point of inflection at $x=1$. Find $a$.

1. $y'=3x^2+2ax$, $y''=6x+2a$ (M1).
2. At a point of inflection $y''=0$: $6(1)+2a=0$ gives $a=-3$ (A1).
3. Check: $y''=6x-6$ changes sign at $x=1$, so $x=1$ is indeed an inflection point (A1).

## Exam technique and mark-scheme wording

- "State where the curve is convex" means solve $f''(x)>0$; "concave" means $f''(x)<0$. Give inequalities for $x$.
- "Find the point of inflection" requires both the $x$- and $y$-coordinates; a point needs two coordinates.
- "Show that the curve has a point of inflection" needs $f''(x)=0$ **and** a sign change of $f''$. Answers that give only $f''=0$ may lose the final mark.
- If a question says "point of inflection at $x=\ldots$", form the equation $f''(x)=0$ then confirm the sign change.
- Do not confuse convex ($f''>0$) with concave ($f''<0$): one easy check is that $y=x^2$ has $y''=2>0$ and is cup-shaped, so positive means convex.
- Accept words or inequalities: "concave for $x<2$, convex for $x>2$".
- "Give your answer in exact form" is common for the coordinates of an inflection point.

## Common examiner mistakes

1. Claiming every solution of $f''(x)=0$ is a point of inflection: the sign of $f''$ must change (compare $y=x^4$).
2. Reversing the names: convex is $f''>0$, concave is $f''<0$.
3. Giving only the $x$-coordinate of an inflection point: give both coordinates.
4. Not checking the sign change when a constant is found from $f''=0$: check it to earn the final mark.
5. Assuming a point of inflection must be stationary: for example $y=x^3-6x^2+5$ has an inflection at $x=2$ where the gradient is not zero.
6. Confusing stationary point with inflection: a stationary point can be a maximum, a minimum or an inflection.
7. Differentiating once instead of twice and testing $f'(x)=0$ for convex or concave regions.
8. Using the wrong sign when solving an inequality for $x$, so the intervals are swapped.

## Self-check quiz

1. State the sign of $f''(x)$ for a convex curve.
2. For $y=x^3-6x^2$, find the point of inflection.
3. For $y=x^4$, explain why $x=0$ is not a point of inflection.
4. For $y=x^3+3x^2+3x$, show that there is a point of inflection at $(-1,-1)$ and say whether it is stationary.
5. Find the values of $x$ for which $y=x^3-3x^2+1$ is concave.
6. A curve has $f''(x)=(x-1)(x-4)$. For which $x$ is the curve convex?
7. Explain the difference between a stationary point and a point of inflection.
8. The curve $y=x^3+px$ has a point of inflection at $x=0$. Find $p$. (Hint: consider what $y''=0$ requires, and check the sign change.)

```youtube
id: x5YidHm2uEU
title: A-Level Maths: G1-20 Differentiation: Convex & Concave / Concave Up & Concave Down
channel: TLMaths
```

## Self-check answers

1. $f''(x)>0$ (1 mark).
2. $y'=3x^2-12x$, $y''=6x-12=0$ at $x=2$; $y(2)=8-24=-16$, so $(2,-16)$ (2 marks).
3. $y''=12x^2$ is zero at $x=0$ but positive on both sides, so the curve is convex on both sides and the sign does not change (1 mark).
4. $y'=3(x+1)^2$, $y''=6(x+1)$; both are zero at $x=-1$ and $y''$ changes sign, so $(-1,-1)$ is a stationary point of inflection (2 marks).
5. $y'=3x^2-6x$, $y''=6x-6<0$ for $x<1$: concave for $x<1$ (1 mark).
6. Convex when $f''>0$: $(x-1)(x-4)>0$, so $x<1$ or $x>4$ (1 mark).
7. A stationary point has $f'(x)=0$ (horizontal tangent); a point of inflection is where concavity changes. A stationary point may or may not be a point of inflection, and a point of inflection may or may not be stationary (1 mark).
8. $y'=3x^2+p$, $y''=6x$; $y''=0$ at $x=0$ and changes sign there for every $p$, so any value of $p$ gives a point of inflection at $x=0$ (1 mark).
