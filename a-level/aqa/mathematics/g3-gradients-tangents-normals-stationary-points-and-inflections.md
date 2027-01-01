**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, G3.

## What you need to know

**Analogy:** the derivative is a slope-measuring instrument. Once you can read the slope at every point, three jobs become routine: draw the straight line that just touches the curve (the tangent), draw the line at right angles to it (the normal), and find the hilltops and valley floors where the slope reads zero (stationary points). The second derivative tells you whether a flat spot is a top or a bottom.

### 1. Gradients of curves

For a curve $y=f(x)$, the gradient at the point where $x=a$ is $f'(a)$. To find it:

1. Differentiate to get $\frac{dy}{dx}$.
2. Substitute the $x$-value of the point into $\frac{dy}{dx}$.
3. Give a number (with units if $x$ and $y$ have units).

### 2. Tangents

The **tangent** at a point is the straight line with the same gradient as the curve there. For the point $(a,f(a))$ with $m=f'(a)$:

$$y-f(a)=m(x-a).$$

Expand or rearrange into $y=mx+c$ if the question asks. Check that the point satisfies the equation.

### 3. Normals

The **normal** at a point is the line through that point that is perpendicular to the tangent. Two lines are perpendicular when the product of their gradients is $-1$:

$$m_1m_2=-1,\qquad m_{\text{normal}}=-\frac{1}{m_{\text{tangent}}}\quad(m\ne0).$$

So if the tangent gradient is $\frac23$, the normal gradient is $-\frac32$. If the tangent is horizontal ($m=0$), the normal is vertical ($x=a$); if the tangent is vertical, the normal is horizontal ($y=f(a)$). Use the same point $(a,f(a))$ in the straight-line formula.

### 4. Stationary points

A **stationary point** is a point where the gradient is zero: solve $f'(x)=0$ for $x$, then find $y=f(x)$. Three types:

1. **Local maximum:** a hilltop. $f'(x)>0$ just left, $f'(x)<0$ just right; $f''(x)<0$ at the point.
2. **Local minimum:** a valley bottom. $f'(x)<0$ just left, $f'(x)>0$ just right; $f''(x)>0$ at the point.
3. **Stationary point of inflection:** flat but neither top nor bottom (a "shelf"); $f'(x)$ has the same sign on both sides, and $f''(x)=0$ with sign change.

Two tests to classify:

- **Second derivative test:** if $f''(a)>0$ it is a local minimum; if $f''(a)<0$ a local maximum; if $f''(a)=0$ the test gives no information.
- **Sign table (first derivative test):** evaluate the sign of $f'(x)$ just to the left and right of $a$. $+$ then $-$ is a maximum, $-$ then $+$ is a minimum, same sign both sides is a stationary point of inflection.

### 5. Increasing and decreasing functions

On an interval:

- $f'(x)>0$ for all $x$ in the interval: $f$ is **increasing** there.
- $f'(x)<0$ for all $x$ in the interval: $f$ is **decreasing** there.

Solve $f'(x)=0$, split the number line at the roots, and check the sign of $f'(x)$ on each piece.

### 6. Points of inflection

A **point of inflection** is a point where the curve changes from convex to concave down, or the reverse: $f''(x)$ changes sign across it. It usually has $f''(x)=0$ there, but $f''(x)=0$ alone is not enough ($y=x^4$ at the origin has $f''=0$ and is a minimum). A point of inflection is **not** necessarily stationary: on $y=x^3$ at $x=0$ the tangent is horizontal, but on $y=\sin x$ the inflection at $x=\pi$ has gradient $-1$. To verify an inflection: solve $f''(x)=0$, then check the sign of $f''$ on both sides.

### 7. Sketching curves

Information from calculus helps a sketch: where the curve crosses the axes, the stationary points and their nature, where it is increasing or decreasing, points of inflection, and any asymptotes (note B7). Mark the coordinates of turning points on the sketch.

## Key terms

| Term | Meaning |
| --- | --- |
| Tangent | Straight line touching the curve with the same gradient there |
| Normal | Line through the point perpendicular to the tangent |
| $y-y_1=m(x-x_1)$ | Equation of a line through $(x_1,y_1)$ with gradient $m$ |
| Perpendicular gradients | Multiply to $-1$; $m_2=-1/m_1$ |
| Stationary point | Point where $\frac{dy}{dx}=0$ |
| Local maximum | Point higher than all nearby points; gradient changes $+$ to $-$ |
| Local minimum | Point lower than all nearby points; gradient changes $-$ to $+$ |
| Second derivative test | $f''>0$ minimum, $f''<0$ maximum, $f''=0$ inconclusive |
| Sign table | Table of signs of $f'(x)$ on either side of a stationary point |
| Increasing | $f'(x)>0$ on the interval |
| Decreasing | $f'(x)<0$ on the interval |
| Point of inflection | Concavity changes sign there; $f''$ changes sign |
| Stationary point of inflection | Flat shelf: $f'=0$ and $f''=0$ with $f''$ changing sign |
| Convex | $f''(x)>0$, bends upwards |

## Worked examples

### Example 1 (5 marks)

Find the equation of the tangent and the normal to $y=x^3-4x+1$ at the point where $x=2$.

$y=8-8+1=1$, so the point is $(2,1)$ (B1).
$\frac{dy}{dx}=3x^2-4$, so at $x=2$: $m=12-4=8$ (M1, A1).
Tangent: $y-1=8(x-2)$, that is $y=8x-15$ (A1).
Normal gradient $=-\frac18$, so normal: $y-1=-\frac18(x-2)$, that is $y=-\frac18x+\frac54$. (A1) **(5 marks)**

### Example 2 (5 marks)

Find and classify all stationary points of $y=x^3-3x^2+4$.

$\frac{dy}{dx}=3x^2-6x=3x(x-2)$, so $x=0$ or $x=2$ (M1, A1).
$y$-values: at $x=0$, $y=4$; at $x=2$, $y=8-12+4=0$ (A1).
$\frac{d^2y}{dx^2}=6x-6$. At $x=0$: $-6<0$, so $(0,4)$ is a local maximum (M1). At $x=2$: $6>0$, so $(2,0)$ is a local minimum (A1). **(5 marks)**

### Example 3 (5 marks)

Find the stationary points of $y=x^4-2x^2$ and classify them. How many points of inflection does the curve have?

$\frac{dy}{dx}=4x^3-4x=4x(x-1)(x+1)$, so $x=0,1,-1$ (M1, A1). Values: $(0,0)$, $(1,-1)$, $(-1,-1)$ (A1).
$\frac{d^2y}{dx^2}=12x^2-4$: at $x=0$, $-4<0$ maximum; at $x=\pm1$, $8>0$ minimum (M1).
Inflections: $12x^2-4=0$ gives $x=\pm\frac{1}{\sqrt3}$; $f''$ changes sign at both (positive outside, negative between), so there are two points of inflection (A1). **(5 marks)**

### Example 4 (4 marks)

Find the values of $x$ for which $f(x)=x^3-3x^2-9x+5$ is decreasing.

$f'(x)=3x^2-6x-9=3(x-3)(x+1)$ (M1, A1).
This is a positive-coefficient quadratic, so $f'(x)<0$ between the roots: $-1<x<3$ (A1).
So $f$ is decreasing for $-1<x<3$ (A1). **(4 marks)**

## Exam technique and mark-scheme wording

- "Find the equation of the tangent" usually earns: M1 for differentiating, A1 for the gradient value, A1 for a fully correct equation in any valid form. Leave the answer as $y=mx+c$ or $ax+by+c=0$ unless told otherwise.
- "Find the normal" is a separate mark: the examiner looks for the negative reciprocal; do not simply reuse the tangent gradient.
- "Find and classify" means both the coordinates of each stationary point and the reason for the type. Write "$\frac{d^2y}{dx^2}=-6<0$, so local maximum"; the sign and the conclusion are both needed.
- "Show that the curve has a stationary point at $x=2$" needs $\frac{dy}{dx}=0$ at $x=2$ shown by substitution, not just solving.
- "Increasing/decreasing" answers need an interval of $x$-values, with strict inequalities normally accepted as $\le$ only where the question allows.
- For points of inflection, an answer "$x=\dots$" needs the sign-change check stated for full marks. Do not accept "$f''(x)=0$" alone.
- Exact values: if the point is given in terms of $\pi$ or $e$, give the tangent equation exact, not rounded, unless asked for decimals.
- Explain marks (AO2) come from linking sign of $f'$ or $f''$ to the shape word ("maximum", "convex", "decreasing").

## Common examiner mistakes

1. Using the tangent gradient for the normal, or forgetting the minus sign: the normal gradient is $-\frac1m$ (for example $-\frac18$, not $\frac18$ or $-8$).
2. Substituting the $x$-value into $y$ instead of $\frac{dy}{dx}$ to find the gradient.
3. Saying "local maximum" without checking: at a stationary point, compute $f''$ or test the sign of $f'$ on both sides.
4. Claiming $f''(a)=0$ proves a point of inflection. Correct: check that $f''$ changes sign (for example $y=x^4$ at $x=0$ is a minimum).
5. Calling a point of inflection a stationary point always. Correct: an inflection need not have $f'(x)=0$ (e.g. $y=\sin x$ at $x=\pi$).
6. Forgetting to find the $y$-coordinate of a stationary point when asked for "the coordinates" or "the point".
7. Solving $f'(x)=0$ and leaving out the sign analysis for increasing/decreasing; the answer must be an interval, not just the roots.
8. Denominators in the normal gradient: $-\frac{1}{m}$ where $m$ is a fraction needs flipping, e.g. $m=\frac{2}{3}\Rightarrow m_{\text{normal}}=-\frac32$.

## Self-check quiz

1. State the rule linking the gradients of perpendicular lines.
2. Find the gradient of $y=x^2+3x$ at $x=1$.
3. Find the equation of the tangent to $y=x^3-x$ at $(1,0)$.
4. Find the equation of the normal to $y=x^2$ at $(3,9)$.
5. Find and classify the stationary points of $y=x^3-12x$.
6. For what $x$ is $y=x^2-4x+1$ decreasing?
7. Show that $y=x^5$ has a point of inflection at $x=0$ only if $f''$ changes sign — decide whether it does.
8. The curve $y=ax^2+bx$ has a stationary point at $(1,-3)$. Find $a$ and $b$.

```youtube
id: 7D8f4ACZLmY
title: Differentiation (Gradients, Tangents and Normals)
channel: 1st Class Maths
```

```youtube
id: 0u3ZEutUbe8
title: A-Level Maths: G3-07 [Gradients: Introducing Stationary Points]
channel: TLMaths
```

## Self-check answers

1. $m_1m_2=-1$: the gradients multiply to $-1$; each is the negative reciprocal of the other. (1 mark)
2. $\frac{dy}{dx}=2x+3$; at $x=1$: $5$. (1 mark)
3. $\frac{dy}{dx}=3x^2-1$; at $x=1$: $m=2$. Tangent: $y-0=2(x-1)$, so $y=2x-2$. (2 marks)
4. $\frac{dy}{dx}=2x$; at $x=3$: $m=6$. Normal gradient $-\frac16$. $y-9=-\frac16(x-3)$, so $y=-\frac16x+\frac{19}{2}$. (3 marks)
5. $\frac{dy}{dx}=3x^2-12=3(x-2)(x+2)$; $x=\pm2$. $y=x^3-12x$ gives $(-2,16)$ and $(2,-16)$. $\frac{d^2y}{dx^2}=6x$: at $-2$, negative so local maximum at $(-2,16)$; at $2$, positive so local minimum at $(2,-16)$. (4 marks)
6. $\frac{dy}{dx}=2x-4<0$ when $x<2$, so $y$ is decreasing for $x<2$. (1 mark)
7. $\frac{dy}{dx}=5x^4$, $\frac{d^2y}{dx^2}=20x^3$. $f''>0$ for $x>0$ and $f''<0$ for $x<0$, so the concavity changes at $x=0$: yes, it is a point of inflection. (2 marks)
8. $\frac{dy}{dx}=2ax+b=0$ at $x=1$: $2a+b=0$. The point gives $a+b=-3$. Subtract: $a=3$, $b=-6$. (3 marks)
