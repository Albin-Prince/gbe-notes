**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 1 – mechanics, ME3.

## What you need to know

**Analogy:** picture a flat cardboard cut-out balanced on the tip of your finger. That balance point is the centroid. Integration finds it by chopping the shape into very thin vertical strips: each strip is a tiny thin rectangle with its own balance point at its middle, and the whole shape balances where all those little moments cancel.

### 1. Centre of mass and centroid

A **lamina** is a flat plate of negligible thickness. If the lamina is **uniform** (same mass per unit area everywhere), its centre of mass depends only on the shape and is called the **centroid**. The mass per unit area $\sigma$ cancels out of every calculation, so the centre of mass also equals the centre of mass of the uniform plate.

The **moment of a mass** $m$ about an axis is $m$ times its distance from the axis. For several masses,
$$\text{total moment}=\sum m_i d_i=(\sum m_i)\bar d,\qquad \bar d=\frac{\sum m_i d_i}{\sum m_i},$$
so $\bar d$ is the distance of the centre of mass from the axis. Moments taken about the $y$-axis give $\bar x$; moments about the $x$-axis give $\bar y$.

In integration, a thin vertical strip is treated as a small mass (an "element") of area $y\,dx$ at distance $x$ from the $y$-axis and distance $\frac y2$ above the $x$-axis, because the strip is a thin rectangle whose centre is at its mid-height.

### 2. The formulas for a region under $y=f(x)$

Take the uniform lamina bounded by $y=f(x)$, the $x$-axis and the lines $x=a$, $x=b$, with $y\ge0$. Its area is
$$A=\int_a^b y\,dx.$$
Moments about the $y$-axis (the area element $y\,dx$ is at distance $x$):
$$\bar x=\frac{1}{A}\int_a^b x y\,dx.$$
Moments about the $x$-axis (the element is at height $\frac y2$):
$$\bar y=\frac{1}{A}\int_a^b \frac y2\cdot y\,dx=\frac{1}{2A}\int_a^b y^2\,dx.$$

### 3. Region between two curves

If the lamina lies between $y=y_L$ (lower curve) and $y=y_U$ (upper curve) for $a\le x\le b$, the strip has height $y_U-y_L$ and its centre is at $\frac{y_U+y_L}{2}$, so
$$A=\int_a^b (y_U-y_L)\,dx,\qquad \bar x=\frac{1}{A}\int_a^b x(y_U-y_L)\,dx,$$
$$\bar y=\frac{1}{A}\int_a^b \frac{y_U^2-y_L^2}{2}\,dx.$$
The second formula follows because $(y_U-y_L)\cdot\frac{y_U+y_L}{2}=\frac{y_U^2-y_L^2}{2}$.

### 4. Method (numbered)

1. Sketch the region. Mark any intersections to find the limits $a$ and $b$.
2. Use symmetry where possible: if the region is symmetric about the $y$-axis then $\bar x=0$; if symmetric about a horizontal line $y=c$ then $\bar y=c$.
3. Decide whether the region is "under a curve", "between a curve and the $y$-axis" (then integrate in $y$ with $x$ as the function), or "between two curves".
4. Compute the area $A$ first.
5. Compute the moment integral $\int x y\,dx$ (for $\bar x$) and $\frac12\int y^2\,dx$ (for $\bar y$). Show the antiderivative and the substitution of both limits.
6. Divide each moment by $A$. State $(\bar x,\bar y)$ with units (m, cm) and check it lies inside the region.

### 5. Standard results worth recognising

- Semicircle of radius $a$ (lamina): $\bar y=\frac{4a}{3\pi}$ along the axis of symmetry, with $\bar y$ measured from the diameter. Derivation: $y=\sqrt{a^2-x^2}$, $A=\frac{\pi a^2}{2}$, $\int_{-a}^a y^2\,dx=\int_{-a}^a(a^2-x^2)\,dx=\frac{4a^3}{3}$, so $\bar y=\frac{1}{2A}\cdot\frac{4a^3}{3}=\frac{4a}{3\pi}$.
- Triangle with vertices $(0,0)$, $(b,0)$, $(b,h)$: centroid at $\left(\frac{2b}{3},\frac h3\right)$, one third of the way up and two thirds of the way along.
- If the lamina lies below the $x$-axis, reflect it up, or note $y$ is negative and use $\lvert y\rvert$ carefully; the standard formulas assume $y\ge0$.

## Key terms

| Term | Meaning |
| --- | --- |
| Lamina | A flat plate of negligible thickness. |
| Uniform lamina | A lamina with constant mass per unit area, so mass is proportional to area. |
| Centroid | The centre of mass of a uniform lamina, depending only on its shape. |
| Centre of mass | The single point at which the whole mass may be taken to act for moments. |
| Moment of a mass about an axis | Mass times perpendicular distance from the axis, $md$. |
| Area element | A thin strip of area $y\,dx$, treated as a small mass at its centre. |
| First moment of area about the $y$-axis | $\int x y\,dx$; dividing by area gives $\bar x$. |
| First moment of area about the $x$-axis | $\frac12\int y^2\,dx$; dividing by area gives $\bar y$. |
| Symmetry | If a shape has a line of symmetry, the centroid lies on that line. |
| Standard centroid | A known result (triangle, semicircle, rectangle) used to check answers. |

## Worked examples

### Example 1: region under $y=x$ from $x=0$ to $x=2$ (4 marks)

Find the centroid of the uniform lamina bounded by $y=x$, the $x$-axis and $x=2$.

1. Area: $A=\int_0^2 x\,dx=\left[\frac{x^2}{2}\right]_0^2=2$. (M1 A1)
2. Moment about the $y$-axis: $\int_0^2 x\cdot x\,dx=\int_0^2 x^2\,dx=\left[\frac{x^3}{3}\right]_0^2=\frac83$, so $\bar x=\frac{8/3}{2}=\frac43$. (M1 A1)
3. Moment about the $x$-axis: $\frac12\int_0^2 x^2\,dx=\frac12\cdot\frac83=\frac43$, so $\bar y=\frac{4/3}{2}=\frac23$.
4. Check: the triangle has vertices $(0,0)$, $(2,0)$, $(2,2)$, so its centroid should be at $\left(\frac{2\cdot2}{3},\frac23\right)=\left(\frac43,\frac23\right)$. It lies on $y=\frac{x}{2}$. Answer: $\left(\frac43,\frac23\right)$.

### Example 2: region under $y=\sqrt{x}$ from $x=0$ to $x=4$ (6 marks)

1. Area: $A=\int_0^4 x^{1/2}\,dx=\left[\frac23 x^{3/2}\right]_0^4=\frac23\cdot8=\frac{16}{3}$. (M1 A1)
2. $\int_0^4 x y\,dx=\int_0^4 x^{3/2}\,dx=\left[\frac25 x^{5/2}\right]_0^4=\frac25\cdot32=\frac{64}{5}$. So $\bar x=\frac{64/5}{16/3}=\frac{64}{5}\cdot\frac{3}{16}=\frac{12}{5}$. (M1 A1)
3. $\frac12\int_0^4 y^2\,dx=\frac12\int_0^4 x\,dx=\frac12\cdot8=4$. So $\bar y=\frac{4}{16/3}=\frac{12}{16}=\frac34$. (M1 A1)
4. Answer: $\left(\frac{12}{5},\frac34\right)$; the point $(2.4,0.75)$ lies under $y=\sqrt{x}$.

### Example 3: region between $y=x^2$ and $y=2x$ (6 marks)

The curves meet where $x^2=2x$, so $x=0$ or $x=2$; between them $2x\ge x^2$.

1. Area: $A=\int_0^2(2x-x^2)\,dx=\left[x^2-\frac{x^3}{3}\right]_0^2=4-\frac83=\frac43$. (M1 A1)
2. $\int_0^2 x(2x-x^2)\,dx=\int_0^2(2x^2-x^3)\,dx=\left[\frac{2x^3}{3}-\frac{x^4}{4}\right]_0^2=\frac{16}{3}-4=\frac43$, so $\bar x=\frac{4/3}{4/3}=1$. (M1 A1)
3. $\frac12\int_0^2\big((2x)^2-(x^2)^2\big)\,dx=\frac12\int_0^2(4x^2-x^4)\,dx=\frac12\left[\frac{4x^3}{3}-\frac{x^5}{5}\right]_0^2=\frac12\left(\frac{32}{3}-\frac{32}{5}\right)=\frac{32}{15}$.
4. $\bar y=\frac{32/15}{4/3}=\frac{32}{15}\cdot\frac34=\frac85$. Answer: $\left(1,\frac85\right)$. (M1 A1)
5. Check: at $x=1$ the region runs from $y=1$ to $y=2$, and $\frac85=1.6$ lies between them.

### Example 4: semicircular lamina of radius $a$ (5 marks)

1. Take the semicircle $y=\sqrt{a^2-x^2}$ on $-a\le x\le a$. By symmetry $\bar x=0$. (B1)
2. Area: $A=\frac{\pi a^2}{2}$. (M1)
3. $\int_{-a}^a y^2\,dx=\int_{-a}^a(a^2-x^2)\,dx=\left[a^2x-\frac{x^3}{3}\right]_{-a}^a=2\left(a^3-\frac{a^3}{3}\right)=\frac{4a^3}{3}$. (M1 A1)
4. $\bar y=\frac{1}{2A}\cdot\frac{4a^3}{3}=\frac{1}{\pi a^2}\cdot\frac{4a^3}{3}=\frac{4a}{3\pi}$. Answer: $\left(0,\frac{4a}{3\pi}\right)$. (A1)

## Exam technique and mark-scheme wording

- "Find the centre of mass of the lamina" expects a coordinate pair, with $\bar x$ and $\bar y$ both justified. A sketch is not always marked, but it stops limit errors.
- Write the general formula first: "$\bar x=\frac{1}{A}\int x y\,dx$". This earns the method mark even if the arithmetic slips.
- Always compute the area as a separate stated quantity. It earns a mark and you need it for both coordinates.
- "Show that" questions give the answer, so quote it back and work towards it; if your $\bar y$ is given, check your $\int y^2\,dx$ against $2A\bar y$.
- If a question says "by integration", do not use a standard shape result without working; if it says "hence" after a previous part, use the integral found there.
- For regions between curves, show how the limits come from solving the two equations simultaneously.
- Accuracy: keep exact fractions (or $\pi$ where it appears) unless told otherwise. State units if axes have units, for example $(\bar x,\bar y)=(1,1.6)$ m.

## Common examiner mistakes

1. Using $\bar y=\frac{\int y\,dx}{A}$ instead of $\frac{\frac12\int y^2\,dx}{A}$; the strip element for $\bar y$ is $y^2\,dx/2$, not $y\,dx$.
2. Forgetting the factor $\frac12$ in $\bar y$; this doubles every $\bar y$ answer.
3. Using $\int x\,dx$ for the $\bar x$ moment instead of $\int x y\,dx$; the strip area is $y\,dx$.
4. Missing the curve-to-curve formula: using $y_U-y_L$ correctly for the area but forgetting to square in the $\bar y$ numerator.
5. Taking limits $0$ to $b$ without checking where the curves meet.
6. Dividing by the wrong quantity, for example dividing a moment by a length instead of by $A$.
7. Ignoring symmetry: doing long integrals for $\bar x$ when the region is symmetric about the $y$-axis and $\bar x=0$ at once.
8. Rounding early; keep fractions and only round the final coordinates.

## Self-check quiz

1. Find the centroid of the lamina bounded by $y=2x$, the $x$-axis and $x=3$.
2. Find the centroid of the region under $y=x^2$ from $x=0$ to $x=3$.
3. A lamina is the region between $y=x$ and $y=x^2$ for $0\le x\le1$. Find its centroid.
4. Write down the $\bar y$ coordinate of a semicircular lamina of radius $6$ cm.
5. A uniform lamina is bounded by $x=y^2$ and the line $x=4$ (a region symmetric about the $x$-axis). State $\bar y$ and explain.
6. Find $\bar x$ for the region under $y=x^{1/2}$ from $x=0$ to $x=9$.
7. A lamina consists of the region under $y=4-x^2$ from $x=-2$ to $x=2$. State $\bar x$ and find its area.
8. Explain why the formula $\bar y=\frac{1}{2A}\int y^2\,dx$ still gives a sensible answer when the region is symmetric between $y=y_L$ and $y=y_U$.

```youtube
id: FmtEX1lH-nM
title: Centres of Mass : Sectors and Semi-circles : ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. Area $=\int_0^3 2x\,dx=\left[x^2\right]_0^3=9$. $\int_0^3 x(2x)\,dx=\left[\frac{2x^3}{3}\right]_0^3=18$, so $\bar x=\frac{18}{9}=2$. $\frac12\int_0^3 4x^2\,dx=\frac12\cdot\left[\frac{4x^3}{3}\right]_0^3=18$, so $\bar y=\frac{18}{9}=2$. Centroid $(2,2)$, matching the triangle formula $\left(\frac23\cdot3,\frac13\cdot6\right)=(2,2)$. (M1 A1 for each coordinate)
2. $A=\int_0^3 x^2\,dx=9$. $\int_0^3 x^3\,dx=\frac{81}{4}$, so $\bar x=\frac{81/4}{9}=\frac94$. $\frac12\int_0^3 x^4\,dx=\frac12\cdot\frac{243}{5}=\frac{243}{10}$, so $\bar y=\frac{243/10}{9}=\frac{27}{10}$. Answer $\left(\frac94,\frac{27}{10}\right)$. (M1 A1 A1)
3. $A=\int_0^1(x-x^2)\,dx=\frac12-\frac13=\frac16$. $\int_0^1 x(x-x^2)\,dx=\frac13-\frac14=\frac1{12}$, so $\bar x=\frac{1/12}{1/6}=\frac12$. $\frac12\int_0^1(x^2-x^4)\,dx=\frac12\left(\frac13-\frac15\right)=\frac1{15}$, so $\bar y=\frac{1/15}{1/6}=\frac25$. Answer $\left(\frac12,\frac25\right)$. (M1 A1 A1)
4. $\bar y=\frac{4a}{3\pi}=\frac{24}{3\pi}=\frac{8}{\pi}$ cm $\approx2.55$ cm from the diameter. (B1)
5. $\bar y=0$ by symmetry about the $x$-axis: for every strip above the axis there is an equal strip below, and their $y$-moments cancel. (B1 B1)
6. $A=\int_0^9 x^{1/2}\,dx=\frac23\cdot27=18$. $\int_0^9 x^{3/2}\,dx=\frac25\cdot243=\frac{486}{5}$, so $\bar x=\frac{486/5}{18}=\frac{27}{5}$. (M1 A1 A1)
7. $\bar x=0$ by symmetry. Area $=\int_{-2}^2(4-x^2)\,dx=\left[4x-\frac{x^3}{3}\right]_{-2}^2=2\left(8-\frac83\right)=\frac{32}{3}$. (B1 M1 A1)
8. Writing $\frac12(y_U^2-y_L^2)=(y_U-y_L)\cdot\frac{y_U+y_L}{2}$ shows the formula multiplies each strip's area by the height of its own midpoint, $\frac{y_U+y_L}{2}$; so it takes moments about the $x$-axis correctly for any region between two curves. (B1 B1)
