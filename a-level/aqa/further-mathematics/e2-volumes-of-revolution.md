**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, E2.

## What you need to know

A **solid of revolution** is the three-dimensional shape you get when a region under a curve is spun round an axis. This note teaches you how to find its volume with an integral, for curves given as $y=f(x)$, for curves given parametrically, and for regions with holes.

**Analogy:** imagine slicing a spinning-top shape into very thin coins, each standing on edge. Each coin is a flat cylinder of radius $y$ and thickness $dx$. Adding up the volumes of all the coins is exactly what the integral does.

Prerequisite: you can integrate powers of $x$ and evaluate definite integrals.

### Where the formula comes from

1. Take the curve $y=f(x)$ between $x=a$ and $x=b$, and cut the region under it into thin strips of width $\delta x$.
2. Rotating one strip about the $x$-axis gives a thin cylinder (a disc) of radius $y$ and thickness $\delta x$.
3. The volume of the disc is $\pi y^2\delta x$.
4. Adding all the discs and letting $\delta x\to0$ turns the sum into the integral:

$$V=\pi\int_a^b y^2\,dx.$$

Here $y$ is the height of the curve, $a$ and $b$ are the $x$-limits of the region, and $V$ is the volume. The limits are the $x$-values of the ends of the curve, **not** the $y$-values.

The formula is in the AQA formulae booklet, but you should know how to use it and how to modify it for the $y$-axis and for parametric curves.

### Rotation about the $x$-axis

1. Write $y$ as a function of $x$.
2. Square it: replace $y^2$ by $f(x)^2$. Square the **whole** expression; for example $(x+1)^2$, not $x^2+1$.
3. Multiply by $\pi$ and integrate between the given $x$-limits.
4. Put the limits into the antiderivative: $\pi\left[F(x)\right]_a^b$.
5. Check the result is positive. Because $y^2\ge0$, the volume is always positive, whatever the sign of $y$.

### Rotation about the $y$-axis

If the curve is $x=g(y)$ between $y=c$ and $y=d$, the discs lie along the $y$-axis with radius $x$ and thickness $dy$:

$$V=\pi\int_c^d x^2\,dy.$$

1. Rearrange $y=f(x)$ into $x=g(y)$, or use the given $x$ in terms of $y$.
2. Square $x$ and integrate with respect to $y$ between the $y$-limits.
3. For a curve such as $y=x^2$ with $0\le x\le2$, the $y$-limits are $0$ to $4$, and $x^2=y$.

### Parametric curves

If $x=f(t)$ and $y=g(t)$, substitute $dx=\frac{dx}{dt}\,dt$:

$$V=\pi\int_{t_1}^{t_2} y^2\frac{dx}{dt}\,dt,$$

where $t_1$ and $t_2$ are the $t$-values at the two ends of the curve. Steps:

1. Find $\frac{dx}{dt}$ and the $t$-limits that match the ends of the curve.
2. Substitute $y=g(t)$ and $\frac{dx}{dt}$ into the formula.
3. Integrate with respect to $t$.
4. Check the sign: $dx/dt$ may be negative if $x$ decreases. If so, reverse the $t$-limits (or note that the volume must be positive and take the modulus where needed).

### Regions with holes and combinations

1. If the region is bounded by an upper curve $y_1$ and a lower curve $y_2$, rotating about the $x$-axis makes a solid with a hole: the disc has outer radius $y_1$ and inner radius $y_2$. The area of the ring is $\pi(y_1^2-y_2^2)$.

$$V=\pi\int_a^b\left(y_{\text{outer}}^2-y_{\text{inner}}^2\right)dx.$$

2. "Outer" means the curve further from the axis: the larger radius.
3. If the two curves cross, split the integral at the crossing point, so that the outer curve stays outer on each piece.
4. If a solid is made of two separate parts, add the volumes. If a solid has a part removed, subtract.

### Standard result you should recognise

Rotating $y=\sqrt{r^2-x^2}$ (the upper half of a circle of radius $r$) about the $x$-axis from $-r$ to $r$ gives a sphere:

$$V=\pi\int_{-r}^{r}(r^2-x^2)\,dx=\pi\left[r^2x-\frac{x^3}{3}\right]_{-r}^{r}=\pi\left(\frac{2r^3}{3}+\frac{2r^3}{3}\right)=\frac43\pi r^3.$$

Rotating the line $y=\frac rh x$ from $x=0$ to $x=h$ about the $x$-axis gives a cone:

$$V=\pi\int_0^h\frac{r^2}{h^2}x^2\,dx=\pi\frac{r^2}{h^2}\cdot\frac{h^3}{3}=\frac13\pi r^2h.$$

## Key terms

| Term | Meaning |
| --- | --- |
| Solid of revolution | The 3D shape formed by rotating a region about a straight axis |
| Disc | One thin cylindrical slice of the solid, radius $y$, thickness $dx$ |
| Axis of rotation | The line the region is spun around ($x$-axis or $y$-axis) |
| $V=\pi\int_a^b y^2\,dx$ | Volume when $y=f(x)$ is rotated about the $x$-axis |
| $V=\pi\int_c^d x^2\,dy$ | Volume when $x=g(y)$ is rotated about the $y$-axis |
| Parametric volume | $V=\pi\int y^2\frac{dx}{dt}\,dt$ for $x=f(t)$, $y=g(t)$ |
| Inner and outer radius | Radii of the hole and of the outside of a ring-shaped slice |
| Hole | The empty part of a solid formed when a region not touching the axis is rotated |
| Limits of integration | The $x$- (or $y$- or $t$-) values at the ends of the curve |
| $\delta x$ | A small width, which becomes $dx$ in the limit |
| Sphere | Solid with volume $\frac43\pi r^3$ |
| Cone | Solid with volume $\frac13\pi r^2h$ |

## Worked examples

### Example 1 (3 marks)

The region under $y=\sqrt x$ from $x=0$ to $x=4$ is rotated about the $x$-axis. Find the volume of the solid formed.

**Solution**

1. The formula is $V=\pi\int_0^4 y^2\,dx$ with $y^2=x$ (M1).
2. $V=\pi\int_0^4 x\,dx=\pi\left[\frac{x^2}{2}\right]_0^4$ (A1).
3. $V=\pi\left(\frac{16}{2}-0\right)=8\pi$ cubic units (A1).

### Example 2 (4 marks)

The region under $y=x^2$ between $x=0$ and $x=2$ is rotated about the $x$-axis. Find the exact volume.

**Solution**

1. $V=\pi\int_0^2 (x^2)^2\,dx=\pi\int_0^2 x^4\,dx$ (M1).
2. Integrate: $\pi\left[\frac{x^5}{5}\right]_0^2$ (A1).
3. Substitute: $\pi\cdot\frac{32}{5}$ (A1).
4. Volume $=\frac{32\pi}{5}$ cubic units (A1).

### Example 3 (5 marks)

The region between $y=\sqrt x$ and $y=x^2$ for $0\le x\le1$ is rotated about the $x$-axis. Find the volume of the solid formed.

**Solution**

1. On $[0,1]$, $\sqrt x\ge x^2$, so the outer radius is $y_1=\sqrt x$ and the inner radius is $y_2=x^2$ (B1).
2. $V=\pi\int_0^1\left((\sqrt x)^2-(x^2)^2\right)dx=\pi\int_0^1\left(x-x^4\right)dx$ (M1, A1).
3. Integrate: $\pi\left[\frac{x^2}{2}-\frac{x^5}{5}\right]_0^1$ (M1).
4. $V=\pi\left(\frac12-\frac15\right)=\frac{3\pi}{10}$ cubic units (A1).

### Example 4 (4 marks)

The curve has parametric equations $x=t^3$, $y=t^2$ for $0\le t\le1$. Find the volume generated when it is rotated about the $x$-axis.

**Solution**

1. Limits: when $x=0$, $t=0$; when $x=1$, $t=1$. So $t$ goes from $0$ to $1$ (B1).
2. $\frac{dx}{dt}=3t^2$ and $y^2=t^4$ (M1).
3. $V=\pi\int_0^1 t^4\cdot3t^2\,dt=3\pi\int_0^1 t^6\,dt$ (M1).
4. $V=3\pi\left[\frac{t^7}{7}\right]_0^1=\frac{3\pi}{7}$ cubic units (A1).

## Exam technique and mark-scheme wording

- **State the formula.** The first method mark is usually for writing $V=\pi\int y^2\,dx$ with the correct limits and the correct substitution for $y^2$. Write the integral before you integrate.
- **Limits belong to the variable you integrate.** For a $y$-axis rotation, the limits are $y$-values. For a parametric curve, the limits are $t$-values. Getting the limits right is a separate accuracy mark on many mark schemes.
- **Holes.** Show that you have identified the outer and inner curves: write $y_{\text{outer}}^2-y_{\text{inner}}^2$. Do not compute two separate integrals unless you clearly subtract the smaller from the larger.
- **Command words.** "Find the exact volume" means leave $\pi$ in the answer as a fraction, for example $\frac{32\pi}{5}$. "Give your answer in terms of $\pi$" is the same. "Find the volume, giving 3 significant figures" means use $\pi\approx3.14159$ at the end.
- **Units.** Volumes are cubic units. If the curve is a real model with units (for example a vase with $x$ in cm), write "cm$^3$".
- **Deriving from first principles.** If asked to derive the formula, draw the disc of radius $y$ and thickness $\delta x$, write volume $\approx\pi y^2\delta x$, take the limit, and conclude $V=\pi\int y^2\,dx$. Each of those steps earns marks.
- **Formulae booklet.** $V=\pi\int y^2\,dx$ is given in the AQA booklet. The parametric form and the ring formula are not printed: you must adapt the standard formula yourself.
- **Check.** The answer must be positive. A negative result means the outer and inner curves are the wrong way round or the limits are reversed.
- **AO2 wording.** For a "show that" question, make each line an equation and finish with the required expression on its own line.

## Common examiner mistakes

1. **Squaring term by term.** Writing $y^2=x^2+1$ for $y=x+1$. Correct: $y^2=(x+1)^2=x^2+2x+1$.
2. **Forgetting $\pi$.** Computing $\int y^2\,dx$ and then omitting the factor $\pi$. Correct: multiply the integral by $\pi$.
3. **Using $\int y\,dx$ for volume.** $\int y\,dx$ is the area under the curve, not the volume. Volume uses $y^2$.
4. **Wrong limits for a $y$-axis rotation.** For $y=x^2$ with $0\le x\le2$ rotated about the $y$-axis, integrating from $0$ to $2$ in $y$ is wrong because $y$ runs from $0$ to $4$. Correct: $V=\pi\int_0^4 y\,dy=8\pi$.
5. **Wrong way round for a hole.** Computing $\pi\int(y_{\text{inner}}^2-y_{\text{outer}}^2)\,dx$ and giving a negative volume. Put the larger radius first.
6. **Forgetting $dx/dt$ in the parametric formula.** Writing $\pi\int y^2\,dt$ instead of $\pi\int y^2\frac{dx}{dt}\,dt$. Correct: include $\frac{dx}{dt}$.
7. **Using $x$-limits as $t$-limits.** In parametric questions, find the $t$-values at each end of the curve; the given $x$-values are not the $t$-limits.
8. **Dropping units.** Writing $8\pi$ rather than $8\pi$ cubic units (or cm$^3$) when units are given in the question.

## Self-check quiz

1. The region under $y=x$ from $x=0$ to $x=3$ is rotated about the $x$-axis. Find the volume.
2. Find the volume when $y=x^3$ for $1\le x\le2$ is rotated about the $x$-axis.
3. Find the volume when $y=\sqrt{4-x}$ for $0\le x\le4$ is rotated about the $x$-axis.
4. Find the volume when $y=\frac1x$ for $1\le x\le2$ is rotated about the $x$-axis.
5. Use the formula $V=\pi\int_{-r}^{r}y^2\,dx$ with $y=\sqrt{9-x^2}$ to find the volume of a sphere of radius $3$.
6. The curve $x=t^2$, $y=3t$ for $0\le t\le2$ is rotated about the $x$-axis. Find the volume.
7. The region between $y=x$ and $y=x^2$ for $0\le x\le1$ is rotated about the $x$-axis. Find the volume.
8. The line $y=\frac{3}{4}x$ for $0\le x\le4$ is rotated about the $x$-axis. Show that the volume is $\frac13\pi r^2h$ with $r=3$ and $h=4$, and state its value.

```youtube
id: vb9UNJM3VkE
title: A-Level Further Maths E2-01 Volumes of Revolution: Introduction
channel: TLMaths
```

## Self-check answers

1. $V=\pi\int_0^3 x^2\,dx=\pi\left[\frac{x^3}{3}\right]_0^3=9\pi$ cubic units (M1, A1).
2. $V=\pi\int_1^2 x^6\,dx=\pi\left[\frac{x^7}{7}\right]_1^2=\pi\frac{128-1}{7}=\frac{127\pi}{7}$ cubic units (M1, A1).
3. $V=\pi\int_0^4(4-x)\,dx=\pi\left[4x-\frac{x^2}{2}\right]_0^4=\pi(16-8)=8\pi$ cubic units (M1, A1).
4. $V=\pi\int_1^2 x^{-2}\,dx=\pi\left[-\frac1x\right]_1^2=\pi\left(-\frac12+1\right)=\frac{\pi}{2}$ cubic units (M1, A1).
5. $V=\pi\int_{-3}^{3}(9-x^2)\,dx=\pi\left[9x-\frac{x^3}{3}\right]_{-3}^{3}$ (M1). At $3$: $27-9=18$; at $-3$: $-27+9=-18$; difference $36$, so $V=36\pi$ cubic units (A1). This matches $\frac43\pi(3)^3=36\pi$ (A1).
6. Limits $t=0$ to $t=2$; $y^2=9t^2$, $\frac{dx}{dt}=2t$ (M1). $V=\pi\int_0^2 18t^3\,dt=18\pi\left[\frac{t^4}{4}\right]_0^2=18\pi\cdot4=72\pi$ cubic units (A1).
7. On $[0,1]$, $x\ge x^2$, so outer radius is $x$: $V=\pi\int_0^1(x^2-x^4)\,dx=\pi\left[\frac{x^3}{3}-\frac{x^5}{5}\right]_0^1=\pi\left(\frac13-\frac15\right)=\frac{2\pi}{15}$ cubic units (M1, A1).
8. $y=\frac34 x$, so $y^2=\frac{9}{16}x^2$ and $V=\pi\int_0^4\frac{9}{16}x^2\,dx=\frac{9\pi}{16}\left[\frac{x^3}{3}\right]_0^4=\frac{9\pi}{16}\cdot\frac{64}{3}=12\pi$ (M1, A1). Since $r=3$, $h=4$: $\frac13\pi(3)^2(4)=12\pi$ cubic units (A1).
