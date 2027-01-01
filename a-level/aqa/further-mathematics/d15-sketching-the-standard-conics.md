**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, D15.

## What you need to know

**Analogy:** A conic is the outline you see when a plane slices a double cone: a circle if you cut straight across, an ellipse if you tilt the cut, and a parabola or a hyperbola if you cut more steeply. The four equations below are the standard coordinate ways to write those outlines, and a sketch is just a quick, labelled picture of one.

### 1. What a conic is and what a sketch must show

A **conic section** (conic) is a curve cut from a double cone by a plane. In AQA 7367 you meet four standard conics, all written with $x$ and $y$ and placed at the origin. To **sketch** one, show:

1. the correct shape (and every branch);
2. the intercepts with the coordinate axes, labelled;
3. the asymptotes, written as equations **and** drawn dashed;
4. the symmetry (in the $x$-axis, the $y$-axis, or both).

### 2. Parabola: $y^2=4ax$ with $a>0$

- **Vertex** at the origin $(0,0)$.
- **Axis** of symmetry is $y=0$ (the $x$-axis). The curve opens along the **positive** $x$-axis.
- **Symmetry:** in the $x$-axis, because $y$ appears as $y^2$. The single curve has an upper and a lower half through the vertex; it is not two curves.
- **Points to plot:** $(0,0)$, $(a,2a)$, $(a,-2a)$, $(4a,8a)$.
- **Focus** $(a,0)$, **directrix** $x=-a$, **eccentricity** $e=1$.
- **Parametric form:** a point on the curve is $(at^2,\,2at)$.

So $y^2=4ax$ is the standard parabola with focus distance $a$ from the vertex. If the equation is $y^2=-4ax$ the parabola opens to the left instead.

### 3. Ellipse: $\dfrac{x^2}{a^2}+\dfrac{y^2}{b^2}=1$ with $a>b>0$

- **Centre** at the origin; axes of symmetry $x=0$ and $y=0$.
- **Intercepts:** $(\pm a,0)$ on the $x$-axis and $(0,\pm b)$ on the $y$-axis, where $a$ is the semi-major axis (longer) and $b$ the semi-minor axis.
- **Shape:** a closed oval through those four points; **no asymptotes**. If $a=b$ it is a circle of radius $a$.
- **Eccentricity:** $e=\sqrt{1-\dfrac{b^2}{a^2}}$, so $0<e<1$; **foci** at $(\pm ae,0)$.
- **Parametric form:** $(a\cos t,\,b\sin t)$, since $\cos^2t+\sin^2t=1$.

Rewrite every ellipse in this standard form first by dividing by the constant.

### 4. Hyperbola: $\dfrac{x^2}{a^2}-\dfrac{y^2}{b^2}=1$ with $a,b>0$

- **Intercepts:** $(\pm a,0)$ only. Setting $x=0$ gives $y^2=-b^2$, which has no real solution, so the curve never crosses the $y$-axis.
- **Two branches:** one with $x\ge a$ and one with $x\le -a$; each is symmetric in the $x$-axis, and the pair is symmetric in the $y$-axis.
- **Asymptotes:** $y=\pm\dfrac{b}{a}x$. To see why, divide the equation by $x^2$: $\dfrac{1}{a^2}-\dfrac{y^2}{b^2x^2}=\dfrac{1}{x^2}\to0$ as $x\to\pm\infty$, so $y\to\pm\dfrac{b}{a}x$.
- **Eccentricity:** $e=\sqrt{1+\dfrac{b^2}{a^2}}>1$; **foci** at $(\pm ae,0)$.
- **Parametric form:** $(a\sec t,\,b\tan t)$, because $\sec^2t-\tan^2t=1$.

A hyperbola is drawn by drawing the asymptote cross first, then the two branches inside the wedge between the asymptotes.

### 5. Rectangular hyperbola: $xy=c^2$ with $c>0$

- **Asymptotes:** the coordinate axes, $x=0$ and $y=0$. There is no point on either axis because $xy=c^2\ne0$ on the curve.
- **Branches:** one in the first quadrant ($x>0$, $y>0$) and one in the third quadrant ($x<0$, $y<0$).
- **Shape:** a "rectangular" hyperbola because its asymptotes are perpendicular.
- **Points to plot:** $(c,c)$, $(2c,\tfrac{c}{2})$, $(\tfrac{c}{2},2c)$ and the negatives of these.
- **Parametric form:** $(ct,\,\tfrac{c}{t})$ for $t\ne0$.

### 6. Summary table

| Conic | Standard equation | Intercepts | Asymptotes | Eccentricity |
| --- | --- | --- | --- | --- |
| Parabola | $y^2=4ax$ | $(0,0)$ | none | $e=1$ |
| Ellipse | $\frac{x^2}{a^2}+\frac{y^2}{b^2}=1$ | $(\pm a,0)$, $(0,\pm b)$ | none | $e=\sqrt{1-b^2/a^2}$ |
| Hyperbola | $\frac{x^2}{a^2}-\frac{y^2}{b^2}=1$ | $(\pm a,0)$ | $y=\pm\frac{b}{a}x$ | $e=\sqrt{1+b^2/a^2}$ |
| Rectangular hyperbola | $xy=c^2$ | none | $x=0$, $y=0$ | not needed |

### 7. Numbered method for sketching a conic

1. Put the equation in a standard form from the table (divide by the constant if needed, so the right side is $1$ or $4ax$).
2. Read off the type and the values of $a$, $b$ or $c$.
3. Write down and draw the asymptotes (dashed) if the curve has any.
4. Mark the intercepts, or the vertex for a parabola.
5. Plot one or two extra points to fix the width or opening.
6. Draw every branch; keep symmetry about the stated axes.
7. Label the intercepts, asymptotes and origin.

### 8. Recognising which conic you have

- Both $x^2$ and $y^2$ positive with different denominators: **ellipse** (equal denominators: circle).
- Both $x^2$ and $y^2$ with a minus sign between them and right side $1$: **hyperbola**.
- One variable squared, the other not: **parabola**.
- $xy=k$: **rectangular hyperbola**.

## Key terms

| Term | Meaning |
| --- | --- |
| Conic section | A curve made by cutting a double cone with a plane |
| Vertex | The turning point of a parabola, here the origin |
| Axis of symmetry | The line the curve is reflected in to map onto itself |
| Ellipse | Closed oval $\frac{x^2}{a^2}+\frac{y^2}{b^2}=1$ with $a>b>0$ |
| Hyperbola | Two-branch curve $\frac{x^2}{a^2}-\frac{y^2}{b^2}=1$ with $a,b>0$ |
| Branch | One separate piece of a hyperbola |
| Asymptote | A straight line the curve approaches but never meets |
| Rectangular hyperbola | The curve $xy=c^2$ whose asymptotes are perpendicular |
| Focus | Point $(a,0)$ for $y^2=4ax$; $(\pm ae,0)$ for an ellipse or hyperbola |
| Directrix | Line $x=-a$ for $y^2=4ax$ |
| Eccentricity $e$ | Measure of shape: $e=1$ parabola, $e<1$ ellipse, $e>1$ hyperbola |
| Semi-major axis | The larger of $a$ and $b$ for an ellipse |
| Parameter $t$ | A third variable giving a point $(x(t),y(t))$ on the curve |
| Standard form | The equation written with $1$ (or $4ax$) alone on the right |

## Worked examples

### Example 1: parabola

Sketch $y^2=12x$ and state the focus, directrix and the point with parameter $t=\tfrac12$.

1. Compare with $y^2=4ax$: $4a=12$, so $a=3$. **(M1)**
2. Vertex $(0,0)$; focus $(a,0)=(3,0)$; directrix $x=-a=-3$. **(A1, A1)**
3. Parametric point $(at^2,2at)$ with $a=3$, $t=\tfrac12$: $x=3\left(\tfrac12\right)^2=\tfrac34$, $y=2(3)\left(\tfrac12\right)=3$. **(A1)**
4. Sketch: parabola opening right from the origin, symmetric about the $x$-axis, passing through $\left(\tfrac34,3\right)$ and $\left(\tfrac34,-3\right)$, with dashed line $x=-3$.

### Example 2: ellipse

Sketch $9x^2+25y^2=225$ and give the eccentricity and the foci.

1. Divide every term by $225$: $\dfrac{x^2}{25}+\dfrac{y^2}{9}=1$. **(M1)**
2. So $a=5$, $b=3$, centre $(0,0)$: intercepts $(\pm5,0)$ and $(0,\pm3)$. **(A1)**
3. $e=\sqrt{1-\dfrac{b^2}{a^2}}=\sqrt{1-\dfrac{9}{25}}=\sqrt{\dfrac{16}{25}}=\dfrac45$. **(M1, A1)**
4. Foci $(\pm ae,0)=(\pm4,0)$.
5. Sketch: oval wider than tall, through $(5,0)$, $(0,3)$, $(-5,0)$, $(0,-3)$.

### Example 3: hyperbola

Sketch $4x^2-9y^2=36$ and give the asymptotes, vertices and eccentricity.

1. Divide by $36$: $\dfrac{x^2}{9}-\dfrac{y^2}{4}=1$. **(M1)**
2. $a=3$, $b=2$: vertices $(\pm3,0)$, no $y$-intercepts. **(A1)**
3. Asymptotes $y=\pm\dfrac{b}{a}x=\pm\dfrac23x$. **(A1)**
4. $e=\sqrt{1+\dfrac{b^2}{a^2}}=\sqrt{1+\dfrac49}=\sqrt{\dfrac{13}{9}}=\dfrac{\sqrt{13}}{3}\approx1.20$. **(A1)**
5. Sketch: dashed lines $y=\tfrac23x$ and $y=-\tfrac23x$ through the origin; right branch starting at $(3,0)$ between them, left branch starting at $(-3,0)$.

### Example 4: rectangular hyperbola

Sketch $xy=8$ and give the coordinates where the curve is closest to the origin.

1. Compare with $xy=c^2$: $c^2=8$, so $c=2\sqrt2$. **(M1)**
2. Asymptotes $x=0$ and $y=0$; branches in quadrants 1 and 3. **(A1)**
3. Points: $t=\sqrt2$ gives $(ct,\tfrac{c}{t})=(4,2)$; $t=\tfrac{1}{\sqrt2}$ gives $(2,4)$; the negatives $(-4,-2)$ and $(-2,-4)$. **(A1)**
4. The curve is symmetric about the line $y=x$, so the closest point to the origin lies on that line: $x=y$ gives $x^2=8$, so $x=2\sqrt2$ (positive quadrant). The point is $(2\sqrt2,2\sqrt2)$, and its distance from the origin is $\sqrt{8+8}=\sqrt{16}=4$. **(M1, A1)**
5. Sketch: two smooth curves in the first and third quadrants, each bending towards the axes.

## Exam technique and mark-scheme wording

- **"Sketch"** means a clear shape with key features labelled; a plot from a calculator is not needed. Typical marks: B1 for the correct shape, M1/A1 for the intercepts or vertex, A1 for the asymptotes as equations.
- **"State"** the focus, directrix or eccentricity: quote $(a,0)$, $x=-a$ or the value of $e$ directly.
- Asymptotes must be written as **equations**. "Lines $y=\tfrac{b}{a}x$ and $y=-\tfrac{b}{a}x$" earns the mark; a sketched dashed line on its own does not always do so.
- Exact values are expected unless the question says otherwise: $\tfrac{\sqrt{13}}{3}$ not $1.20$.
- Show the division to put the equation in standard form; it usually earns the first method mark.
- Use "because $x^2$ and $y^2$ have opposite signs, the curve is a hyperbola" style reasoning when explaining (AO2).
- For a parabola, remember it has two halves through the vertex; drawing only the upper half loses the accuracy mark.

## Common examiner mistakes

1. Writing the hyperbola asymptotes as $y=\pm\tfrac{a}{b}x$. They are $y=\pm\tfrac{b}{a}x$.
2. Using $e=\sqrt{1-\tfrac{b^2}{a^2}}$ for a hyperbola. The hyperbola has $e=\sqrt{1+\tfrac{b^2}{a^2}}$.
3. Drawing an ellipse through $(a,0)$ and $(0,b)$ when $a<b$: check which denominator is larger; the longer axis is the major axis.
4. Sketching a hyperbola as one continuous curve through the origin. It has two branches and never crosses the $y$-axis.
5. Drawing $xy=c^2$ through the origin, or in all four quadrants. It lies only in quadrants 1 and 3 (for $c^2>0$).
6. Forgetting the vertex $(0,0)$ or the negative half of a parabola $y^2=4ax$.
7. Not dividing by the constant before reading off $a$ and $b$ (for example reading $a=9$ from $9x^2+25y^2=225$).
8. Giving the focus or directrix from a rough sketch when the question asks for them exactly.

## Self-check quiz

1. State the focus and directrix of $y^2=8x$.
2. Find the eccentricity and foci of $4x^2+9y^2=36$.
3. State the asymptotes and vertices of $\dfrac{x^2}{16}-\dfrac{y^2}{9}=1$.
4. Write $x^2+4y^2=16$ in standard form, name the curve and give its intercepts.
5. Give the coordinates of the point on $xy=16$ with parameter $t=2$.
6. Find the coordinates of the point with parameter $t=3$ on $y^2=16x$.
7. Find the eccentricity of $\dfrac{x^2}{49}+\dfrac{y^2}{16}=1$.
8. State the asymptotes and vertices of $25x^2-16y^2=400$.

```youtube
id: 20TCc6gInL8
title: AQA A-Level Further Maths D15-01 Conic Sections: Introducing Conic Sections
channel: TLMaths
```

```youtube
id: 4XjCGtlrdqg
title: AQA A-Level Further Maths D15-08 Conic Sections: Hyperbolas & Rectangular Hyperbolas
channel: TLMaths
```

## Self-check answers

1. $4a=8$ so $a=2$. Focus $(2,0)$, directrix $x=-2$. (A1, A1)
2. Divide by $36$: $\dfrac{x^2}{9}+\dfrac{y^2}{4}=1$, so $a=3$, $b=2$. $e=\sqrt{1-\tfrac49}=\dfrac{\sqrt5}{3}$. Foci $(\pm ae,0)=(\pm\sqrt5,\,0)$. (M1, A1, A1)
3. $a=4$, $b=3$: asymptotes $y=\pm\tfrac34x$; vertices $(\pm4,0)$. (A1, A1)
4. $\dfrac{x^2}{16}+\dfrac{y^2}{4}=1$: an ellipse, $a=4$, $b=2$; intercepts $(\pm4,0)$ and $(0,\pm2)$. (M1, A1, A1)
5. $c^2=16$ so $c=4$. $(ct,\tfrac{c}{t})=(8,2)$. Check: $8\times2=16$. (A1)
6. $4a=16$ so $a=4$. $(at^2,2at)=(4\cdot9,\,2\cdot4\cdot3)=(36,24)$. Check: $24^2=576=16\cdot36$. (A1)
7. $a=7$, $b=4$. $e=\sqrt{1-\tfrac{16}{49}}=\dfrac{\sqrt{33}}{7}\approx0.821$. (A1)
8. Divide by $400$: $\dfrac{x^2}{16}-\dfrac{y^2}{25}=1$, so $a=4$, $b=5$. Asymptotes $y=\pm\tfrac54x$; vertices $(\pm4,0)$. (M1, A1, A1)
