**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 1 – mechanics, ME4.

## What you need to know

**Analogy:** slicing a turned wooden bowl into thin coins and asking where the stack balances along its axis. Each coin is a thin disc at a known position on the axis; the balance point is the centre of mass of the solid.

### 1. What a solid of revolution is

A **solid of revolution** is the solid made by rotating a region about a line (here the $x$-axis). For the region under $y=f(x)$ between $x=a$ and $x=b$, rotated about the $x$-axis, each cross-section is a circle of radius $y$.

### 2. Derivation of the centre of mass

Divide the solid into thin discs. The disc at position $x$ and thickness $dx$ is a cylinder of radius $y$ and volume
$$dV=\pi y^2\,dx.$$
For a uniform solid of density $\rho$, the mass of the disc is $\rho\,\pi y^2\,dx$. The solid is symmetric about the $x$-axis, so the centre of mass lies on the $x$-axis and $\bar y=0$.

Take moments about the plane through the origin perpendicular to the axis ($x=0$): the disc at distance $x$ has moment $x\cdot\rho\pi y^2\,dx$. Then
$$\bar x=\frac{\int_a^b x\rho\pi y^2\,dx}{\int_a^b \rho\pi y^2\,dx}=\frac{\int_a^b x y^2\,dx}{\int_a^b y^2\,dx}.$$
The constants $\rho$ and $\pi$ cancel, exactly as the mass per unit area cancelled for a lamina. The mass is $m=\rho V$, with
$$V=\pi\int_a^b y^2\,dx.$$
Note that $\int_a^b y^2\,dx$ is not the volume; it differs by the factor $\pi$. The factor cancels in $\bar x$.

### 3. Rotating about the $y$-axis

If a solid is formed by rotating a region about the $y$-axis, the roles of $x$ and $y$ swap: the centre of mass lies on the $y$-axis, the volume is $\pi\int x^2\,dy$, and
$$\bar y=\frac{\int y x^2\,dy}{\int x^2\,dy}.$$
This form is used when the boundary is given as $x=g(y)$.

### 4. Solids with a hole (washer method)

If the region between $y=y_U$ (outer) and $y=y_L$ (inner) is rotated about the $x$-axis, each disc is a washer with area $\pi(y_U^2-y_L^2)$, so
$$V=\pi\int_a^b (y_U^2-y_L^2)\,dx,\qquad \bar x=\frac{\int_a^b x(y_U^2-y_L^2)\,dx}{\int_a^b (y_U^2-y_L^2)\,dx}.$$
The same rule works when a hole is removed from one end of a solid.

### 5. Method (numbered)

1. Sketch the region and the solid; identify the axis of revolution.
2. Write $y^2$ in terms of $x$ (or $x^2$ in terms of $y$) and the limits $a$ and $b$.
3. Compute the denominator $I_0=\int_a^b y^2\,dx$ (proportional to volume).
4. Compute the numerator $I_1=\int_a^b x y^2\,dx$. Show the antiderivative and both limit substitutions.
5. Divide: $\bar x=I_1/I_0$.
6. Check the answer lies between $a$ and $b$, and matches a known case: a cone has its centre of mass $\frac34$ of the way from the vertex to the base.

### 6. Standard results

- Cone (solid) of height $h$, apex at the origin: from $y=\frac{r}{h}x$, $0\le x\le h$, $\bar x=\frac{3h}{4}$ from the apex.
- Hemisphere of radius $a$: from $y=\sqrt{a^2-x^2}$, $0\le x\le a$, $\bar x=\frac{3a}{8}$ from the flat face.
- Solid of revolution uniform density: the centre of mass depends only on the shape, not on $\rho$.

## Key terms

| Term | Meaning |
| --- | --- |
| Solid of revolution | The 3D solid made by rotating a plane region about a line. |
| Disc element | A thin cylinder of volume $\pi y^2\,dx$ at position $x$. |
| Washer | A disc with a hole, area $\pi(y_U^2-y_L^2)$. |
| Uniform solid | Constant density, so mass is proportional to volume. |
| Axis of symmetry | The axis of revolution; the centre of mass lies on it. |
| Moment about the origin plane | $\int x\,dV$, proportional to $\int x y^2\,dx$. |
| Volume | $V=\pi\int_a^b y^2\,dx$; the factor $\pi$ cancels in $\bar x$. |
| Cone result | $\bar x=\frac{3h}{4}$ from the apex, $\frac{h}{4}$ from the base. |
| Hemisphere result | $\bar x=\frac{3a}{8}$ from the flat face. |
| Density $\rho$ | Mass per unit volume; divides out of the centre of mass. |

## Worked examples

### Example 1: a cone from $y=x$ on $0\le x\le h$ (4 marks)

The region under $y=x$ for $0\le x\le h$ is rotated about the $x$-axis.

1. $y^2=x^2$. Denominator: $\int_0^h x^2\,dx=\left[\frac{x^3}{3}\right]_0^h=\frac{h^3}{3}$. (M1 A1)
2. Numerator: $\int_0^h x\cdot x^2\,dx=\int_0^h x^3\,dx=\frac{h^4}{4}$. (M1)
3. $\bar x=\frac{h^4/4}{h^3/3}=\frac{3h}{4}$. (A1)
4. The volume is $\pi\cdot\frac{h^3}{3}$, so the centre of mass is $\frac34$ of the way from the apex to the base, that is $\frac h4$ from the base.

### Example 2: a hemisphere of radius $a$ (5 marks)

Rotate $y=\sqrt{a^2-x^2}$ for $0\le x\le a$ about the $x$-axis.

1. $y^2=a^2-x^2$. Denominator: $\int_0^a(a^2-x^2)\,dx=\left[a^2x-\frac{x^3}{3}\right]_0^a=a^3-\frac{a^3}{3}=\frac{2a^3}{3}$. (M1 A1)
2. Numerator: $\int_0^a x(a^2-x^2)\,dx=\left[\frac{a^2x^2}{2}-\frac{x^4}{4}\right]_0^a=\frac{a^4}{2}-\frac{a^4}{4}=\frac{a^4}{4}$. (M1)
3. $\bar x=\frac{a^4/4}{2a^3/3}=\frac{a^4}{4}\cdot\frac{3}{2a^3}=\frac{3a}{8}$. (A1 A1)
4. Check: the volume is $\pi\cdot\frac{2a^3}{3}=\frac{2}{3}\pi a^3$, half a sphere; $0<\frac{3a}{8}<a$.

### Example 3: volume and centre of mass of $y=\sqrt{x}$ on $0\le x\le4$ (5 marks)

1. $y^2=x$. Volume $=\pi\int_0^4 x\,dx=\pi\left[\frac{x^2}{2}\right]_0^4=8\pi$. (M1 A1)
2. Denominator for $\bar x$: $\int_0^4 x\,dx=8$. (B1)
3. Numerator: $\int_0^4 x\cdot x\,dx=\int_0^4 x^2\,dx=\frac{64}{3}$. (M1)
4. $\bar x=\frac{64/3}{8}=\frac83$. Answer: $\bar x=\frac83$, on the axis of revolution. (A1)

### Example 4: a solid with a hole (6 marks)

The region between $y=2$ and $y=x^2$ for $0\le x\le\sqrt2$ is rotated about the $x$-axis. Find $\bar x$.

1. Outer radius $2$, inner radius $x^2$, so $y_U^2-y_L^2=4-x^4$. The curves meet where $x^2=2$, so the upper limit is $x=\sqrt2$. (B1)
2. Denominator: $\int_0^{\sqrt2}(4-x^4)\,dx=\left[4x-\frac{x^5}{5}\right]_0^{\sqrt2}=4\sqrt2-\frac{4\sqrt2}{5}=\frac{16\sqrt2}{5}$. (M1 A1)
3. Numerator: $\int_0^{\sqrt2}x(4-x^4)\,dx=\int_0^{\sqrt2}(4x-x^5)\,dx=\left[2x^2-\frac{x^6}{6}\right]_0^{\sqrt2}=4-\frac{8}{6}=\frac83$. (M1)
4. $\bar x=\frac{8/3}{16\sqrt2/5}=\frac{8}{3}\cdot\frac{5}{16\sqrt2}=\frac{5}{6\sqrt2}=\frac{5\sqrt2}{12}\approx0.589$. (A1 A1)
5. Check: $0<0.589<\sqrt2\approx1.414$, so the answer is inside the solid.

## Exam technique and mark-scheme wording

- Quote the formula "$\bar x=\frac{\int xy^2\,dx}{\int y^2\,dx}$" before substituting; this is the main method mark.
- Do not confuse $\int y^2\,dx$ with the volume. If a question asks for the volume, remember the factor $\pi$; if it only asks for $\bar x$, $\pi$ cancels.
- "The solid is formed by rotating the region ... about the $x$-axis. Find the distance of the centre of mass from the origin." Distance means $\bar x$ (positive); state it with units.
- Show that $\bar y=0$ briefly by symmetry; examiners award a mark for recognising the axis of symmetry.
- For a hole or a solid between two curves, subtract before integrating: $y_U^2-y_L^2$, not $(y_U-y_L)^2$.
- When the solid is rotated about the $y$-axis, integrate in $y$ and find $\bar y$: state the axis clearly.
- Check against known results for a cone ($\frac{h}{4}$ from the base) or hemisphere ($\frac{3a}{8}$ from the flat face).

## Common examiner mistakes

1. Writing $\bar x=\frac{\int xy\,dx}{\int y\,dx}$ (the lamina formula) instead of the $y^2$ form for a solid.
2. Including $\pi$ in both numerator and denominator and then cancelling it incorrectly, or forgetting it in the volume.
3. Using $y_U-y_L$ instead of $y_U^2-y_L^2$ for a washer.
4. Forgetting to find the limits by solving where the two curves meet.
5. Taking $\bar x$ from the $y$-axis in the wrong direction; state the origin and axis so the distance is unambiguous.
6. Integrating with respect to the wrong variable when the solid is rotated about the $y$-axis.
7. Simplying $\frac{y_U^2-y_L^2}{2}$ incorrectly; for a washer, the whole area $\pi(y_U^2-y_L^2)$ is at distance $x$ from the origin plane, so no factor $\frac12$ appears in $\bar x$.
8. Rounding too early; keep surds and fractions exact, then give a decimal check.

## Self-check quiz

1. The region $y=x$ for $0\le x\le 3$ is rotated about the $x$-axis. Find $\bar x$.
2. Rotate $y=\sqrt{x}$ for $0\le x\le 9$ about the $x$-axis. Find $\bar x$.
3. A hemisphere of radius $5$ cm is rotated from $y=\sqrt{25-x^2}$, $0\le x\le5$. Write down $\bar x$ from the flat face.
4. Rotate $y=\frac1x$ for $1\le x\le 2$ about the $x$-axis. Find $\bar x$ in exact form.
5. Find the volume of the solid formed by rotating $y=x^2$ for $0\le x\le 3$ about the $x$-axis.
6. A solid of revolution has $\bar x=2.5$, $\int y^2\,dx=12$. Find $\int xy^2\,dx$.
7. A solid cone has height 12 cm. State the distance of its centre of mass from its base.
8. Why is $\bar y=0$ for every solid of revolution about the $x$-axis?

## Self-check answers

1. Denominator $\int_0^3 x^2\,dx=9$; numerator $\int_0^3 x^3\,dx=\frac{81}{4}$; $\bar x=\frac{81/4}{9}=\frac94=2.25$. Equals $\frac{3h}{4}=\frac94$. (M1 A1)
2. Denominator $\int_0^9 x\,dx=\frac{81}{2}$; numerator $\int_0^9 x^2\,dx=243$; $\bar x=\frac{243}{81/2}=\frac{486}{81}=6$. (M1 A1)
3. $\bar x=\frac{3a}{8}=\frac{15}{8}=1.875$ cm from the flat face. (B1)
4. Denominator $\int_1^2 x^{-2}\,dx=\left[-\frac1x\right]_1^2=\frac12$; numerator $\int_1^2 x^{-1}\,dx=\ln2$; $\bar x=\frac{\ln2}{1/2}=2\ln2\approx1.386$. (M1 A1 A1)
5. $V=\pi\int_0^3 x^4\,dx=\pi\left[\frac{x^5}{5}\right]_0^3=\frac{243\pi}{5}\approx152.7$. (M1 A1)
6. $\bar x=\frac{\int xy^2\,dx}{\int y^2\,dx}$, so $\int xy^2\,dx=2.5\times12=30$. (B1)
7. $\frac h4=3$ cm from the base (equivalently $9$ cm from the apex). (B1)
8. The solid is symmetric about the $x$-axis: each disc is a circle centred on the axis, so every element has its own centre on the axis and the $y$-moments cancel. (B1)
