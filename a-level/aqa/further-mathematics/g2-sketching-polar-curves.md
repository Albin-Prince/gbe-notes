**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, G2.

## What you need to know

**Analogy:** a garden sprinkler spins on the lawn. If you record how far the water reaches at each angle it points to, the end of the jet draws a polar curve. Sketching a polar curve means working out where the "water" reaches at each angle and joining the points smoothly.

In G1 you met polar coordinates: a point is written as $(r,\theta)$, where $r$ is the distance from the pole $O$ and $\theta$ is the angle in radians anticlockwise from the initial line. A polar curve is given by an equation such as $r=a(1+\cos\theta)$. Here $r$ depends on $\theta$: for each angle you calculate the distance, plot that point, and join the points.

### Step-by-step method: sketching $r=f(\theta)$

1. **Set the calculator to radians.** All angles are in radians unless the question says otherwise.
2. **Find the maximum and minimum of $r$.** For example $r=a(1+\cos\theta)$ has maximum $2a$ (when $\cos\theta=1$) and minimum $0$ (when $\cos\theta=-1$). This tells you how far the curve reaches and whether it touches the pole.
3. **Test for symmetry** (see below). If the curve is symmetric about the initial line, you only need to plot the top half ($0\le\theta\le\pi$) and reflect it.
4. **Make a table of values** of $\theta$ and $r$, using exact values where they exist. Good angles to try are $0,\ \frac{\pi}{6},\ \frac{\pi}{4},\ \frac{\pi}{3},\ \frac{\pi}{2},\ \frac{2\pi}{3},\ \frac{3\pi}{4},\ \frac{5\pi}{6},\ \pi$.
5. **Plot each point** $(r,\theta)$: turn through $\theta$ from the initial line, then move $r$ from the pole. If $r$ is negative, plot the point at distance $\lvert r\rvert$ in the direction $\theta+\pi$ (the opposite side of the pole).
6. **Note where $r=0$.** The curve passes through the pole at each angle where $r=0$. The line $\theta=\theta_0$ at that angle is a tangent to the curve at the pole.
7. **Join the points smoothly** and label the key points: maximum distances, points on the initial line, and the pole.

### Symmetry tests

For $r=f(\theta)$:

| Test | Condition | Symmetry |
| --- | --- | --- |
| About the initial line ($\theta=0$) | $r(-\theta)=r(\theta)$ | Mirror image in the initial line |
| About the line $\theta=\frac{\pi}{2}$ | $r(\pi-\theta)=r(\theta)$ | Mirror image in the vertical line through the pole |
| About the pole $O$ | $r(\theta+\pi)=r(\theta)$, or $r(\theta+\pi)=-r(\theta)$ | Same curve rotated through $\pi$ about $O$ |

For example, for $r=a(1+\cos\theta)$: $r(-\theta)=a(1+\cos(-\theta))=a(1+\cos\theta)$ because $\cos$ is even, so the curve is symmetric about the initial line. For $r=a\cos 2\theta$: $r(\pi-\theta)=a\cos(2\pi-2\theta)=a\cos 2\theta$, so it is symmetric about $\theta=\frac{\pi}{2}$ as well.

### Standard polar curves you should recognise

| Polar equation | Shape | Key features |
| --- | --- | --- |
| $r=a$, $a>0$ | Circle with centre the pole, radius $a$ | Constant distance $a$ at every angle |
| $r=2a\cos\theta$ | Circle through the pole, centre $(a,0)$, radius $a$ | Maximum $2a$ at $\theta=0$; $r=0$ at $\theta=\pm\frac{\pi}{2}$; traced once for $-\frac{\pi}{2}\le\theta\le\frac{\pi}{2}$ |
| $r=2a\sin\theta$ | Circle through the pole, centre $(0,a)$, radius $a$ | Maximum $2a$ at $\theta=\frac{\pi}{2}$; $r=0$ at $\theta=0$ and $\pi$; traced once for $0\le\theta\le\pi$ |
| $r=a(1+\cos\theta)$ | Cardioid (heart-shaped) | Maximum $2a$ at $\theta=0$; $r=0$ at $\theta=\pi$, where there is a cusp at the pole; symmetric about the initial line |
| $r=a(1-\cos\theta)$ | Cardioid facing the other way | Maximum $2a$ at $\theta=\pi$; cusp at the pole on $\theta=0$ |
| $r=a\sin n\theta$ | Rose curve, $n$ whole | $n$ petals if $n$ is odd, $2n$ petals if $n$ is even; each petal has length $\lvert a\rvert$; traced once for $0\le\theta<\pi$ (odd $n$) or $0\le\theta<2\pi$ (even $n$) |

### Counting petals and tracing intervals

For a rose $r=a\sin n\theta$ with $n$ a positive whole number:

- $r=0$ when $n\theta=k\pi$, that is $\theta=\frac{k\pi}{n}$. Each time the curve returns to the pole a petal starts or ends.
- If $n$ is **odd**, the curve is traced completely once as $\theta$ goes from $0$ to $\pi$, and it has $n$ petals. Angles $\theta$ and $\theta+\pi$ give $r$ values that cancel, so the second half-turn repeats the same petals.
- If $n$ is **even**, the curve is traced completely once as $\theta$ goes from $0$ to $2\pi$, and it has $2n$ petals, because $\sin n(\theta+\pi)=\sin n\theta$ but the direction $\theta+\pi$ is opposite, giving the other petals.

### Tangents at the pole

When $r=0$ the curve is at the pole. The ray $\theta=\theta_0$ for each such $\theta_0$ gives the direction in which the curve passes through the pole. For $r=a\sin 3\theta$, $r=0$ when $\sin 3\theta=0$, so $3\theta=0,\pi,2\pi,3\pi$, giving $\theta=0,\ \frac{\pi}{3},\ \frac{2\pi}{3},\ \pi$. The three distinct tangent lines at the pole are $\theta=0$, $\theta=\frac{\pi}{3}$ and $\theta=\frac{2\pi}{3}$, and the three petals lie between them.

## Key terms

| Term | Meaning |
| --- | --- |
| Polar curve | The graph of an equation $r=f(\theta)$ in polar coordinates |
| Cardioid | The heart-shaped curve $r=a(1\pm\cos\theta)$ or $r=a(1\pm\sin\theta)$ |
| Rose curve | A curve $r=a\sin n\theta$ or $r=a\cos n\theta$ with $n$ petals (odd $n$) or $2n$ petals (even $n$) |
| Petal | One loop of a rose curve between two consecutive angles where $r=0$ |
| Initial line | The ray $\theta=0$, drawn along the positive $x$-axis |
| Symmetry about the initial line | The curve is unchanged when $\theta$ is replaced by $-\theta$ |
| Symmetry about $\theta=\frac{\pi}{2}$ | The curve is unchanged when $\theta$ is replaced by $\pi-\theta$ |
| Cusp | A sharp point where the curve meets the pole, as on the cardioid at $\theta=\pi$ |
| Tangent at the pole | The line $\theta=\theta_0$ where $r=0$; the direction the curve passes through the pole |
| Tracing interval | The range of $\theta$ for which the whole curve is drawn once |
| Negative $r$ | Plotted at distance $\lvert r\rvert$ in the direction $\theta+\pi$ |
| Table of values | The list of $(\theta,r)$ pairs used to plot the curve |

## Worked examples

### Example 1: sketch a cardioid (4 marks)

Sketch the curve $r=2(1+\cos\theta)$ for $0\le\theta\le2\pi$.

**Solution.** Symmetry: $r(-\theta)=2(1+\cos\theta)=r(\theta)$, so the curve is symmetric about the initial line (B1). Maximum $r=4$ at $\theta=0$; $r=0$ at $\theta=\pi$ (B1). Table (half turn only):

| $\theta$ | $0$ | $\frac{\pi}{2}$ | $\frac{2\pi}{3}$ | $\pi$ |
| --- | --- | --- | --- | --- |
| $r$ | $4$ | $2$ | $1$ | $0$ |

Plot $(4,0)$, $(2,\frac{\pi}{2})$, $(1,\frac{2\pi}{3})$ and the pole $(0,\pi)$, join smoothly with a cusp at the pole, and reflect in the initial line (M1, A1).

### Example 2: rose with an odd $n$ (4 marks)

Sketch $r=2\sin 3\theta$ and state the number of petals and the tangents at the pole.

**Solution.** $n=3$ is odd, so there are $3$ petals and the curve is traced once for $0\le\theta<\pi$ (B1). $r=0$ when $\sin 3\theta=0$: $\theta=0,\ \frac{\pi}{3},\ \frac{2\pi}{3},\ \pi$ (M1). Each petal has maximum $2$ where $\sin 3\theta=\pm1$: at $\theta=\frac{\pi}{6}$ the maximum is $2$, at $\theta=\frac{\pi}{2}$ the value is $-2$ (plotted on the ray opposite $\frac{\pi}{2}$), and at $\theta=\frac{5\pi}{6}$ the maximum is $2$ (M1, A1). The tangent lines at the pole are $\theta=0$, $\theta=\frac{\pi}{3}$ and $\theta=\frac{2\pi}{3}$.

### Example 3: rose with an even $n$ (4 marks)

Sketch $r=3\cos 2\theta$ and give the tracing interval and number of petals.

**Solution.** $n=2$ is even, so there are $4$ petals and the curve is traced once for $0\le\theta<2\pi$ (B1). $r=0$ when $\cos 2\theta=0$, so $2\theta=\frac{\pi}{2},\frac{3\pi}{2},\frac{5\pi}{2},\frac{7\pi}{2}$, giving $\theta=\frac{\pi}{4},\frac{3\pi}{4},\frac{5\pi}{4},\frac{7\pi}{4}$ (M1). The maxima $\lvert r\rvert=3$ occur at $\theta=0,\ \frac{\pi}{2},\ \pi,\ \frac{3\pi}{2}$ (M1). Symmetry: $r(\pi-\theta)=3\cos(2\pi-2\theta)=3\cos2\theta$, so the sketch is also symmetric about $\theta=\frac{\pi}{2}$; sketch four equal petals of length $3$: two petals along the initial line and two along the line $\theta=\frac{\pi}{2}$ (A1).

### Example 4: circle through the pole and a tangent (3 marks)

Sketch $r=4\sin\theta$ for $0\le\theta\le\pi$ and identify the curve.

**Solution.** $r=0$ at $\theta=0$ and $\theta=\pi$; maximum $r=4$ at $\theta=\frac{\pi}{2}$ (B1). Multiply by $r$: $r^2=4r\sin\theta$, so $x^2+y^2=4y$ and $x^2+(y-2)^2=4$ (M1). It is a circle with centre $(0,2)$ and radius $2$, passing through the pole; the tangent at the pole is the initial line $\theta=0$ (A1).

## Exam technique and mark-scheme wording

- "Sketch" means show the shape and the key features: maxima and minima, where the curve meets the initial line or $\theta=\frac{\pi}{2}$, the pole, and any symmetry. A plot of points alone without the shape loses marks.
- Marks are usually given for: the correct general shape (B1), the correct position or orientation (M1), correct size or maximum value (A1). Showing your table of values helps the examiner award method marks.
- Always state the symmetry test you used: "Since $r(-\theta)=r(\theta)$, the curve is symmetric about the initial line." This earns a reasoning mark.
- State the tangent lines at the pole as angles: "The tangents at the pole are $\theta=0$ and $\theta=\frac{\pi}{2}$."
- For rose curves, give the number of petals with a reason: "Since $n=3$ is odd, there are $n=3$ petals." An unsupported number can lose the mark.
- Use radians. If the question asks for the number of petals in $0\le\theta\le2\pi$, a curve with even $n$ repeats in the second revolution; do not double count.
- AO2 questions ask you to relate the equation to the graph (for example "write down the equation of a curve from its sketch"): read the maximum $\lvert r\rvert$ and the angles where $r=0$ directly from the sketch.

## Common examiner mistakes

1. **Plotting a negative $r$ on the wrong ray.** For $r=2\sin3\theta$ at $\theta=\frac{\pi}{2}$, $r=-2$ is plotted at distance $2$ in the direction $\frac{\pi}{2}+\pi=\frac{3\pi}{2}$, not on the ray $\theta=\frac{\pi}{2}$. Correct version: use $(-r,\theta)= (r,\theta+\pi)$.
2. **Counting petals without checking the parity of $n$.** $r=2\sin2\theta$ has $4$ petals, not $2$; $r=2\sin3\theta$ has $3$ petals. Correct version: $n$ petals for odd $n$, $2n$ for even $n$.
3. **Forgetting the cusp on a cardioid.** On $r=a(1+\cos\theta)$ the curve meets the pole at $\theta=\pi$ with a sharp point; drawing a smooth rounded loop there is wrong.
4. **Symmetry test with the wrong substitution.** Symmetry about the initial line uses $\theta\to-\theta$, not $\theta\to\pi-\theta$. Correct version: about the initial line $r(-\theta)=r(\theta)$; about $\theta=\frac{\pi}{2}$, $r(\pi-\theta)=r(\theta)$.
5. **Using degrees in the table.** For example writing $\theta=90$ where $\frac{\pi}{2}$ is meant puts points in the wrong places. Correct version: keep radians throughout.
6. **Tracing the curve only over half the needed interval for even $n$.** For $r=a\cos2\theta$, the interval $0\le\theta<\pi$ gives only two of the four petals. Correct version: use $0\le\theta<2\pi$ for even $n$.
7. **Missing a tangent at the pole.** For $r=2\sin3\theta$ the angle $\theta=\pi$ gives the same line as $\theta=0$, but $\theta=\frac{\pi}{3}$ and $\frac{2\pi}{3}$ are different tangents. List the distinct lines.
8. **Not stating the maximum value.** On a $3$-mark sketch the scale mark is lost if you do not write down the maximum $\lvert r\rvert$ or show it on the diagram.

## Self-check quiz

1. State the maximum value of $r$ and the angle where it occurs for $r=3(1+\cos\theta)$.
2. How many petals does $r=4\sin3\theta$ have, and over what interval is it traced once?
3. How many petals does $r=4\cos2\theta$ have, and over what interval is it traced once?
4. Find the tangent lines at the pole for $r=5\sin2\theta$.
5. Test $r=2\cos3\theta$ for symmetry about the initial line.
6. Find the Cartesian equation of $r=6\sin\theta$ and name the curve.
7. Sketch the circle $r=8\cos\theta$: give the centre, the radius and the interval where it is traced once.
8. For $r=2\sin3\theta$, find the value of $r$ at $\theta=\frac{\pi}{2}$ and the ray on which that point is plotted.

```youtube
id: bM5sciVMejk
title: A-Level Further Maths G2-11 Polar Curves: Cardioid r=a(1+cosθ)
channel: TLMaths
```

```youtube
id: 6qTk5i8UUAc
title: A-Level Further Maths G2-01 Polar Curves: Plotting Points
channel: TLMaths
```

## Self-check answers

1. Maximum $r=6$ at $\theta=0$, where $\cos\theta=1$ (B1).
2. $n=3$ is odd, so $3$ petals; traced once for $0\le\theta<\pi$.
3. $n=2$ is even, so $4$ petals; traced once for $0\le\theta<2\pi$.
4. $r=0$ when $\sin2\theta=0$: $2\theta=0,\pi,2\pi$, so $\theta=0$, $\frac{\pi}{2}$ and $\pi$. Distinct tangent lines: $\theta=0$ and $\theta=\frac{\pi}{2}$ (M1, A1).
5. $r(-\theta)=2\cos(-3\theta)=2\cos3\theta=r(\theta)$ since $\cos$ is even, so the curve is symmetric about the initial line (B1).
6. Multiply by $r$: $r^2=6r\sin\theta$, so $x^2+y^2=6y$ and $x^2+(y-3)^2=9$: a circle with centre $(0,3)$, radius $3$, through the pole (M1, A1).
7. $r=8\cos\theta=2a\cos\theta$ with $a=4$: centre $(4,0)$, radius $4$ (B1, B1); traced once for $-\frac{\pi}{2}\le\theta\le\frac{\pi}{2}$ (B1).
8. $r=2\sin\frac{3\pi}{2}=-2$ (M1); a negative $r$ is plotted at distance $2$ in direction $\frac{\pi}{2}+\pi=\frac{3\pi}{2}$ (A1), that is the point $(2,\frac{3\pi}{2})$.
