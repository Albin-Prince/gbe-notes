**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, C3.

## What you need to know

Some curves are easier to describe by giving $x$ and $y$ separately in terms of a third variable called a **parameter**, usually $t$ or $\theta$, rather than by one equation linking $x$ and $y$ directly. Parametric equations are a pair of equations:

$$x=f(t),\qquad y=g(t).$$

Each value of $t$ gives one point $(x,y)$ on the curve. The set of values the parameter is allowed to take decides which part of the curve is drawn.

**Analogy:** think of a path on a map. The Cartesian equation is the trail drawn on the paper. The parameter is the time on your watch: at each time $t$ you are at one point $(x,y)$, and the range of times you walk gives the part of the trail you actually cover.

### 1. Plotting from a parameter

Make a table of values of $t$, work out $x$ and $y$ for each, and plot the points. For $x=2t+1$, $y=t^2-3$:

| $t$ | $-2$ | $-1$ | $0$ | $1$ | $2$ |
| --- | --- | --- | --- | --- | --- |
| $x=2t+1$ | $-3$ | $-1$ | $1$ | $3$ | $5$ |
| $y=t^2-3$ | $1$ | $-2$ | $-3$ | $-2$ | $1$ |

The points lie on a parabola opening upwards. The curve is traced in the direction of increasing $t$.

### 2. Converting parametric equations to Cartesian form

To **eliminate the parameter** means to get one equation with only $x$ and $y$ in it.

**Method A: make $t$ the subject.**

1. Rearrange one equation to make $t$ the subject.
2. Substitute that expression into the other equation.
3. Simplify, and state any restriction on $x$ or $y$ that comes from the range of $t$.

**Method B: use an identity.**

If the equations involve $\sin\theta$ or $\cos\theta$, use $\sin^2\theta+\cos^2\theta=1$. Make $\sin\theta$ and $\cos\theta$ the subjects, square both equations, add, and simplify. For $x=a\cos\theta$, $y=a\sin\theta$, this gives $x^2+y^2=a^2$, a circle of radius $a$ centred at the origin. For $x=a\cos\theta$, $y=b\sin\theta$, it gives $\frac{x^2}{a^2}+\frac{y^2}{b^2}=1$, an ellipse.

For equations involving $\cos(2\theta)$ or $\sin(2\theta)$ you can use a double-angle identity, for example $\cos 2\theta=1-2\sin^2\theta$.

### 3. Domain and range: the parameter matters

The parameter range limits the curve:

- If $x=t^2$, then $x\ge0$ only. The Cartesian equation $y=x-1$ looks like a whole line, but the parametric curve with $t$ real is only the right-hand part where $x\ge0$.
- If $t\ge0$ in $x=t+1$, $y=t^2$, the curve is $y=(x-1)^2$ with $x\ge1$ only.
- If $0\le\theta<2\pi$ in $x=3\cos\theta$, $y=3\sin\theta$, the curve is the whole circle, traced once.
- If $0\le\theta\le\pi$ in the same pair, the curve is only the upper semicircle.

So when you sketch a parametric curve, mark the restricted part and label the start and end points. If the parameter is not restricted explicitly, state the natural restriction that comes from the equations.

### 4. Direction of tracing

Increasing $t$ gives the direction of motion along the curve. For $x=3\cos\theta$, $y=3\sin\theta$ with $\theta$ increasing from $0$, the point starts at $(3,0)$ and moves anticlockwise. For $x=3\sin\theta$, $y=3\cos\theta$, the point starts at $(0,3)$ and moves clockwise. Both satisfy $x^2+y^2=9$, but they trace the circle in different ways.

### 5. Points of interest

To find where a parametric curve meets an axis or another curve:

1. Put $y=0$ (for the $x$-axis) or $x=0$ (for the $y$-axis), or set the two $x$ and $y$ expressions equal.
2. Solve for $t$.
3. Substitute each value of $t$ back into BOTH equations to get the coordinates.
4. Discard any $t$ outside the allowed range.

## Key terms

| Term | Meaning |
| --- | --- |
| Parametric equations | A pair $x=f(t)$, $y=g(t)$ giving $x$ and $y$ in terms of a parameter |
| Parameter | The third variable, usually $t$ or $\theta$, that determines a point on a curve |
| Cartesian equation | An equation linking $x$ and $y$ directly, with no parameter |
| Eliminate the parameter | Convert to Cartesian form by removing $t$ |
| Trace | The curve drawn as the parameter varies |
| Direction of tracing | The way the point moves as the parameter increases |
| Range of the parameter | The allowed values of $t$, which restrict the curve |
| $\sin^2\theta+\cos^2\theta=1$ | Identity used to eliminate $\theta$ from trig parametric equations |
| Ellipse | Curve with equation $\frac{x^2}{a^2}+\frac{y^2}{b^2}=1$ |
| Axis intercept | Point where the curve meets the $x$- or $y$-axis |

## Worked examples

### Example 1: conversion by substitution (3 marks)

A curve has parametric equations $x=2t+1$, $y=t^2-3$. Find its Cartesian equation.

**Solution:**

1. Rearrange $x=2t+1$: $t=\frac{x-1}{2}$. (M1)
2. Substitute: $y=\left(\frac{x-1}{2}\right)^2-3$. (A1)
3. Simplify: $y=\frac{(x-1)^2}{4}-3$, or $y=\frac{x^2-2x+1}{4}-3$. (A1)

The parameter can take any real value, so $x$ can take any real value: the whole parabola.

### Example 2: trigonometric conversion (4 marks)

A curve has parametric equations $x=3\cos\theta$, $y=3\sin\theta$, with $0\le\theta<2\pi$. Show that the Cartesian equation is $x^2+y^2=9$ and describe the curve.

**Solution:**

1. Make $\cos\theta$ and $\sin\theta$ the subjects: $\cos\theta=\frac{x}{3}$, $\sin\theta=\frac{y}{3}$. (M1)
2. Square and add: $\frac{x^2}{9}+\frac{y^2}{9}=\cos^2\theta+\sin^2\theta=1$. (A1)
3. Multiply by $9$: $x^2+y^2=9$. (A1)
4. The range $0\le\theta<2\pi$ gives one complete revolution, so the curve is the full circle, centre $(0,0)$, radius $3$. (A1)

### Example 3: restriction from the parameter (4 marks)

A curve has parametric equations $x=t+1$, $y=t^2$, where $t\ge0$. Find its Cartesian equation and state the restriction on $x$.

**Solution:**

1. $t=x-1$. (M1)
2. $y=(x-1)^2$. (A1)
3. Since $t\ge0$, $x-1\ge0$, so $x\ge1$. (A1)
4. The curve is only the right-hand half of the parabola $y=(x-1)^2$, starting at $(1,0)$. (A1)

### Example 4: intersection with the $x$-axis (4 marks)

A curve has parametric equations $x=t^2$, $y=t^2-4t+3$. Find the coordinates of the points where the curve meets the $x$-axis.

**Solution:**

1. On the $x$-axis $y=0$: $t^2-4t+3=0$. (M1)
2. Factorise: $(t-1)(t-3)=0$, so $t=1$ or $t=3$. (A1)
3. $t=1$ gives $x=1^2=1$; $t=3$ gives $x=3^2=9$. (A1)
4. The points are $(1,0)$ and $(9,0)$. (A1)

Check: $t=1$: $x=1$, $y=1-4+3=0$. $t=3$: $x=9$, $y=9-12+3=0$. Correct.

## Exam technique and mark-scheme wording

- "Find the Cartesian equation" means an equation with only $x$ and $y$. Leaving $t$ in your answer loses the final accuracy mark.
- Method marks come from making $t$ the subject and substituting, or from squaring and adding to use $\sin^2\theta+\cos^2\theta=1$.
- If the question gives a range for the parameter, always translate it into a restriction on $x$ or $y$ and state it: "since $t\ge0$, $x\ge1$". This earns a mark that many students miss.
- When you square equations to eliminate $\theta$, say "squaring and adding" so the method is clear. Squaring can change domains, so the stated range matters.
- For "describe fully" questions on parametric curves, give the shape, centre or vertex, radius or scale factor, and the part traced (start and end points, direction).
- "Find the coordinates" means give both $x$ and $y$, and substitute $t$ back into both equations to find the point.
- For a trig parametric curve $x=a\cos\theta$, $y=b\sin\theta$, note the difference between $a=b$ (a circle) and $a\ne b$ (an ellipse).

## Common examiner mistakes

1. Leaving the parameter in the Cartesian equation, for example writing $y=t^2-3$ as the final answer.
2. Ignoring the parameter range, so the answer describes the whole circle or line when only an arc or half is traced.
3. Writing $x^2+y^2=9$ as the answer for $x=3\cos\theta$, $y=3\sin\theta$ but forgetting the range or centre description when asked to "describe fully".
4. Squaring selectively or forgetting the $9$: from $\cos\theta=\frac{x}{3}$, $\cos^2\theta=\frac{x^2}{9}$, not $x^2/3$.
5. Substituting a value of $t$ into only one equation when finding the coordinates of a point.
6. Using $y=0$ instead of $x=0$ for a $y$-axis intercept, or the reverse.
7. Assuming both $x=\cos\theta$, $y=\sin\theta$ and $x=\sin\theta$, $y=\cos\theta$ trace the circle in the same direction; they do not.
8. Leaving $t$ as the subject of one equation and calling $x=t$ a Cartesian equation when the question requires the relation between $x$ and $y$.

## Self-check quiz

1. A curve has $x=3t-1$, $y=t^2$. Find its Cartesian equation.
2. A curve has $x=2\cos\theta$, $y=2\sin\theta$ for $0\le\theta<2\pi$. Find its Cartesian equation.
3. A curve has $x=t^2+2$, $y=t^3$ for all real $t$. State the restriction on $x$.
4. A curve has $x=t+2$, $y=t^2-1$ for $t\ge0$. Find its Cartesian equation and state the restriction on $x$.
5. A curve has $x=4\sin\theta$, $y=4\cos\theta$. Find its Cartesian equation and the direction of tracing as $\theta$ increases from $0$.
6. A curve has $x=t^2$, $y=t-1$. Find where it meets the line $y=0$.
7. A curve has $x=2t+1$, $y=t^2-4$. Find the coordinates of the points where it meets the $x$-axis.
8. A curve has $x=5\cos\theta$, $y=3\sin\theta$. Show that $\frac{x^2}{25}+\frac{y^2}{9}=1$.

```youtube
id: Y0egyRdVWL8
title: A-Level Maths: C3-01 Parametric Equations: Introducing Parametric Equations
channel: TLMaths
```

```youtube
id: bIigy1O5euE
title: A-Level Maths: C3-07 Parametric Equations: Parametric to Cartesian
channel: TLMaths
```

## Self-check answers

1. $t=\frac{x+1}{3}$, so $y=\frac{(x+1)^2}{9}$. (2 marks)
2. $\cos^2\theta+\sin^2\theta=\frac{x^2}{4}+\frac{y^2}{4}=1$, so $x^2+y^2=4$. (2 marks)
3. $x=t^2+2\ge2$. (1 mark)
4. $t=x-2$, so $y=(x-2)^2-1$; since $t\ge0$, $x\ge2$. (3 marks)
5. $x^2+y^2=16$. At $\theta=0$, $(x,y)=(0,4)$; as $\theta$ increases the point moves clockwise, starting at the top of the circle. (3 marks)
6. $y=0$ gives $t=1$, so $x=1^2=1$: point $(1,0)$. (2 marks)
7. $y=0$ gives $t^2=4$, so $t=\pm2$. $t=2$ gives $x=5$; $t=-2$ gives $x=-3$. Points $(5,0)$ and $(-3,0)$. (3 marks)
8. $\cos\theta=\frac{x}{5}$ and $\sin\theta=\frac{y}{3}$, so $\frac{x^2}{25}+\frac{y^2}{9}=\cos^2\theta+\sin^2\theta=1$. (2 marks)
