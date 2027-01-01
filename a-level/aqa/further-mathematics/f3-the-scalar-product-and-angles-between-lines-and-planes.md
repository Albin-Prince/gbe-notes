**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, F3.

## What you need to know

**Analogy:** the scalar product is a "how much do they point the same way?" score. Two arrows that match direction score high, arrows at right angles score zero, and arrows pointing against each other score negative. Every angle between lines and planes is worked out from that one score.

You need two facts from A-level Mathematics before we start.

1. A vector such as $\mathbf a=(2,-1,3)$ means $2\mathbf i-\mathbf j+3\mathbf k$. Its **magnitude** is the length of the arrow: $|\mathbf a|=\sqrt{2^2+(-1)^2+3^2}=\sqrt{14}$.
2. A line has a **direction vector** $\mathbf d$ (the arrow along it). A plane $n_1x+n_2y+n_3z=d$ has a **normal vector** $\mathbf n=(n_1,n_2,n_3)$, which is perpendicular to the plane.

### 1. The scalar product

The **scalar product** (or dot product) of $\mathbf a=(a_1,a_2,a_3)$ and $\mathbf b=(b_1,b_2,b_3)$ is a single number:

$$\mathbf a\cdot\mathbf b=a_1b_1+a_2b_2+a_3b_3.$$

Work out the products of matching components and add them. The answer is a scalar, not a vector.

**Geometric form.** For two non-zero vectors, with $\theta$ the angle between them ($0^\circ\le\theta\le180^\circ$):

$$\mathbf a\cdot\mathbf b=|\mathbf a||\mathbf b|\cos\theta.$$

Combining the two forms gives the key formula for every angle in this note:

$$\cos\theta=\frac{\mathbf a\cdot\mathbf b}{|\mathbf a||\mathbf b|}.$$

Read it as: cosine of the angle = dot product divided by the product of the lengths. So $\theta=\arccos\left(\dfrac{\mathbf a\cdot\mathbf b}{|\mathbf a||\mathbf b|}\right)$.

**Properties.** For all vectors $\mathbf a,\mathbf b,\mathbf c$ and scalar $k$:

- $\mathbf a\cdot\mathbf b=\mathbf b\cdot\mathbf a$ (order does not matter).
- $\mathbf a\cdot\mathbf a=|\mathbf a|^2$, so $|\mathbf a|=\sqrt{\mathbf a\cdot\mathbf a}$.
- $\mathbf a\cdot(\mathbf b+\mathbf c)=\mathbf a\cdot\mathbf b+\mathbf a\cdot\mathbf c$.
- $(k\mathbf a)\cdot\mathbf b=k(\mathbf a\cdot\mathbf b)$.
- $\mathbf a\cdot\mathbf b=0$ for non-zero vectors exactly when $\mathbf a$ and $\mathbf b$ are perpendicular ($\cos90^\circ=0$).
- $\mathbf a\cdot\mathbf b>0$ means $\theta$ is acute; $\mathbf a\cdot\mathbf b<0$ means $\theta$ is obtuse.

### 2. Angle between two vectors: numbered method

1. Write down the components of both vectors.
2. Compute $\mathbf a\cdot\mathbf b=a_1b_1+a_2b_2+a_3b_3$.
3. Compute $|\mathbf a|=\sqrt{a_1^2+a_2^2+a_3^2}$ and $|\mathbf b|=\sqrt{b_1^2+b_2^2+b_3^2}$.
4. Substitute in $\cos\theta=\dfrac{\mathbf a\cdot\mathbf b}{|\mathbf a||\mathbf b|}$.
5. Find $\theta=\arccos(\ldots)$ in degrees or radians as the question asks. Check the answer looks sensible: small dot product means close to $90^\circ$.

### 3. Angle between two lines

The angle between two lines depends **only on their direction vectors**, never on the points they pass through. If the lines have direction vectors $\mathbf d_1$ and $\mathbf d_2$, use $\cos\theta=\dfrac{\mathbf d_1\cdot\mathbf d_2}{|\mathbf d_1||\mathbf d_2|}$.

Lines have two angles between them, which add to $180^\circ$. By convention the "angle between the lines" is the **acute** angle, so take the modulus of the dot product:

$$\cos\theta=\frac{\lvert\mathbf d_1\cdot\mathbf d_2\rvert}{\lvert\mathbf d_1\rvert\lvert\mathbf d_2\rvert},\qquad 0^\circ\le\theta\le90^\circ.$$

### 4. Angle between two planes

The angle between two planes is the angle between their normal vectors $\mathbf n_1$ and $\mathbf n_2$ (or its supplement). Take the acute angle:

$$\cos\theta=\frac{\lvert\mathbf n_1\cdot\mathbf n_2\rvert}{\lvert\mathbf n_1\rvert\lvert\mathbf n_2\rvert}.$$

Read the normals straight from the Cartesian equations: $x+2y+2z=1$ has $\mathbf n=(1,2,2)$.

### 5. Angle between a line and a plane

A line meets a plane at an angle $\theta$. The direction vector $\mathbf d$ of the line makes a different angle, say $\phi$, with the normal $\mathbf n$. The angle between the line and the normal, and the angle between the line and the plane, add up to $90^\circ$ (the normal is at $90^\circ$ to the plane).

So $\theta=90^\circ-\phi$, and since $\cos\phi=\sin\theta$:

$$\sin\theta=\frac{\lvert\mathbf d\cdot\mathbf n\rvert}{\lvert\mathbf d\rvert\lvert\mathbf n\rvert},\qquad \theta=\arcsin\left(\frac{\lvert\mathbf d\cdot\mathbf n\rvert}{\lvert\mathbf d\rvert\lvert\mathbf n\rvert}\right),\quad 0^\circ\le\theta\le90^\circ.$$

Do **not** use $\cos$ with the line and plane vectors. If you find $\phi$ with $\cos$ between line and normal, remember to finish with $90^\circ-\phi$.

### 6. Shortest distance from a point to a plane

For the plane $\mathbf r\cdot\mathbf n=d$ and a point $P$ with position vector $\mathbf p$, the perpendicular distance is

$$\text{distance}=\frac{\lvert\mathbf p\cdot\mathbf n-d\rvert}{\lvert\mathbf n\rvert}.$$

The numerator measures how far the point is from the plane in the direction of $\mathbf n$; the denominator $\lvert\mathbf n\rvert$ converts that to true length. The absolute value is needed because distance is positive.

### 7. Summary table

| What you want | Vectors to use | Formula |
| --- | --- | --- |
| Angle between vectors | $\mathbf a,\mathbf b$ | $\cos\theta=\frac{\mathbf a\cdot\mathbf b}{\lvert\mathbf a\rvert\lvert\mathbf b\rvert}$ |
| Angle between lines | direction vectors $\mathbf d_1,\mathbf d_2$ | $\cos\theta=\frac{\lvert\mathbf d_1\cdot\mathbf d_2\rvert}{\lvert\mathbf d_1\rvert\lvert\mathbf d_2\rvert}$ |
| Angle between planes | normals $\mathbf n_1,\mathbf n_2$ | $\cos\theta=\frac{\lvert\mathbf n_1\cdot\mathbf n_2\rvert}{\lvert\mathbf n_1\rvert\lvert\mathbf n_2\rvert}$ |
| Angle between line and plane | $\mathbf d$ and normal $\mathbf n$ | $\sin\theta=\frac{\lvert\mathbf d\cdot\mathbf n\rvert}{\lvert\mathbf d\rvert\lvert\mathbf n\rvert}$ |
| Distance from point to plane | $\mathbf p,\mathbf n,d$ | $\frac{\lvert\mathbf p\cdot\mathbf n-d\rvert}{\lvert\mathbf n\rvert}$ |

## Key terms

| Term | Meaning |
| --- | --- |
| Vector | A quantity with magnitude and direction, written $\mathbf a$ or as a column |
| Component | One of the numbers in a vector: $a_1,a_2,a_3$ in $\mathbf a=(a_1,a_2,a_3)$ |
| Magnitude $|\mathbf a|$ | Length of the vector, $\sqrt{a_1^2+a_2^2+a_3^2}$ |
| Scalar product $\mathbf a\cdot\mathbf b$ | $a_1b_1+a_2b_2+a_3b_3=|\mathbf a||\mathbf b|\cos\theta$ |
| Scalar | A single number, with no direction |
| Direction vector | Vector along a line, e.g. $\mathbf d=(1,1,0)$ |
| Normal vector | Vector perpendicular to a plane, e.g. $\mathbf n=(1,2,2)$ for $x+2y+2z=1$ |
| Perpendicular | At $90^\circ$; for non-zero vectors $\mathbf a\cdot\mathbf b=0$ |
| Acute angle | Angle less than $90^\circ$; the convention for angles between lines and planes |
| Obtuse angle | Angle between $90^\circ$ and $180^\circ$; dot product negative |
| Position vector | Vector from the origin to a point, $\mathbf p$ for $P$ |
| Projection | The component of $\mathbf a$ in the direction of a unit vector $\hat{\mathbf b}$: $\mathbf a\cdot\hat{\mathbf b}$ |
| Angle between line and plane | Angle between the line and its projection on the plane; range $0^\circ$ to $90^\circ$ |
| $\arccos$, $\arcsin$ | Inverse cosine and sine functions; give the angle whose cosine or sine is the value |

## Worked examples

### Example 1: angle between two vectors (3 marks)

Find the angle between $\mathbf a=(2,-1,3)$ and $\mathbf b=(1,2,2)$. Give your answer in degrees to one decimal place.

1. $\mathbf a\cdot\mathbf b=(2)(1)+(-1)(2)+(3)(2)=2-2+6=6$. (M1)
2. $|\mathbf a|=\sqrt{2^2+(-1)^2+3^2}=\sqrt{14}$ and $|\mathbf b|=\sqrt{1^2+2^2+2^2}=\sqrt{9}=3$. (M1)
3. $\cos\theta=\dfrac{6}{3\sqrt{14}}=\dfrac{2}{\sqrt{14}}=0.5345$. (A1)
4. $\theta=\arccos(0.5345)=57.7^\circ$ (1 d.p.).

The dot product is positive, so the angle is acute, as the answer shows.

### Example 2: angle between two lines (3 marks)

The line $L_1$ has direction $\mathbf d_1=(1,1,0)$ and the line $L_2$ has direction $\mathbf d_2=(1,0,1)$. Find the acute angle between the lines.

1. $\mathbf d_1\cdot\mathbf d_2=(1)(1)+(1)(0)+(0)(1)=1$. (M1)
2. $|\mathbf d_1|=\sqrt{1^2+1^2+0^2}=\sqrt2$ and $|\mathbf d_2|=\sqrt{1^2+0^2+1^2}=\sqrt2$. (M1)
3. $\cos\theta=\dfrac{\lvert 1\rvert}{\sqrt2\sqrt2}=\dfrac12$, so $\theta=\arccos\frac12=60^\circ$. (A1)

The two other angles between the lines are $120^\circ$; the answer is the acute one, $60^\circ$.

### Example 3: angle between a line and a plane (4 marks)

The line $r=(1,2,3)+t(1,-1,2)$ meets the plane $2x+y+2z=5$ at a point. Find the angle between the line and the plane, to one decimal place.

1. Direction of the line $\mathbf d=(1,-1,2)$; normal of the plane $\mathbf n=(2,1,2)$. (B1)
2. $\mathbf d\cdot\mathbf n=(1)(2)+(-1)(1)+(2)(2)=2-1+4=5$. (M1)
3. $|\mathbf d|=\sqrt{1+1+4}=\sqrt6$ and $|\mathbf n|=\sqrt{4+1+4}=3$. (M1)
4. $\sin\theta=\dfrac{5}{3\sqrt6}=0.6804$, so $\theta=\arcsin(0.6804)=42.9^\circ$ (1 d.p.). (A1)

Check: the angle between the line and the normal is $90^\circ-42.9^\circ=47.1^\circ$, and $\cos47.1^\circ=0.680$, matching $\sin42.9^\circ$.

### Example 4: angle between two planes and a distance (5 marks)

(a) Find the acute angle between the planes $x+2y+2z=1$ and $2x-y+2z=3$. (b) Find the distance from $P(1,2,3)$ to the plane $2x-y+2z=4$.

(a)
1. Normals: $\mathbf n_1=(1,2,2)$ and $\mathbf n_2=(2,-1,2)$. (B1)
2. $\mathbf n_1\cdot\mathbf n_2=(1)(2)+(2)(-1)+(2)(2)=2-2+4=4$. $|\mathbf n_1|=3$ and $|\mathbf n_2|=\sqrt{4+1+4}=3$. (M1)
3. $\cos\theta=\dfrac{4}{3\times3}=\dfrac49=0.4444$, so $\theta=63.6^\circ$ (1 d.p.). (A1)

(b)
1. $\mathbf p=(1,2,3)$, $\mathbf n=(2,-1,2)$, $d=4$: $\mathbf p\cdot\mathbf n=(1)(2)+(2)(-1)+(3)(2)=2-2+6=6$ and $|\mathbf n|=3$. (M1)
2. Distance $=\dfrac{\lvert 6-4\rvert}{3}=\dfrac23$. (A1)

The distance is $\frac23\approx0.667$ units. The distance is positive, so keep the absolute value.

## Exam technique and mark-scheme wording

- **State the vectors you are using.** Write "direction vector $\mathbf d=(1,-1,2)$" or "normal $\mathbf n=(2,1,2)$" explicitly before substituting. This usually earns a mark and shows the examiner your choice.
- **Write the formula, then substitute.** $\cos\theta=\frac{\mathbf a\cdot\mathbf b}{|\mathbf a||\mathbf b|}$ followed by the numbers earns the method mark; a bare answer with no working often loses it.
- **Use sine for line and plane.** Questions on the angle between a line and a plane expect $\sin\theta=\frac{\lvert\mathbf d\cdot\mathbf n\rvert}{\lvert\mathbf d\rvert\lvert\mathbf n\rvert}$ or the equivalent $90^\circ-\arccos(\ldots)$. Do not hand in $\arccos$ of the line-and-normal expression as your final angle.
- **Take the acute angle.** For lines and planes, the mark scheme accepts the acute value only unless the question says otherwise. If your dot product is negative, either use its modulus or subtract your angle from $180^\circ$.
- **Units of angle.** "Give your answer in degrees" or "radians" is part of the accuracy mark. Check the degree/radian mode of your calculator. "Exact value" means a form such as $\arccos\frac49$ or $\frac{\pi}{3}$, not a decimal.
- **Accuracy.** Unless told otherwise, angles are given to 1 decimal place (degrees) or 3 significant figures. Give the full calculator value first, then round: e.g. $57.688\ldots^\circ\to57.7^\circ$.
- **Command words.** "Find" needs the calculation; "show that" needs every step justified; "hence" means use your previous part (for example the normal from part (a) in part (b)).
- **AO2/AO3 wording.** For a reasoning mark, add one sentence linking the vectors to the geometry: "the normal is perpendicular to the plane, so the angle between the line and the normal is $90^\circ-\theta$".

## Common examiner mistakes

1. **Using position vectors instead of direction vectors.** For lines, use the direction (the vector multiplying $t$), not the point the line passes through. For planes, use the normal.
2. **Using $\cos$ for a line and a plane.** Line-and-plane uses $\sin\theta=\frac{\lvert\mathbf d\cdot\mathbf n\rvert}{\lvert\mathbf d\rvert\lvert\mathbf n\rvert}$. Using $\cos$ gives the angle with the normal.
3. **Forgetting the modulus and reporting an obtuse angle.** The angle between lines or planes is the acute angle. Use $\lvert\mathbf a\cdot\mathbf b\rvert$ or take $180^\circ-\theta$.
4. **Reading the normal wrongly.** For $2x-y+2z=4$ the normal is $(2,-1,2)$; the constant $4$ is not part of it. For $x+2y+2z=1$ the normal is $(1,2,2)$ and $1$ is not a component.
5. **Leaving out square roots in magnitudes.** $|\mathbf a|$ for $(1,2,2)$ is $\sqrt9=3$, not $1+2+2=5$. Do not add the components.
6. **Rounding too early.** Rounding $\cos\theta$ to 2 decimal places before taking $\arccos$ can change the last digit. Keep the full value in the calculator and round the angle.
7. **Using the wrong plane normals for a distance.** In $\frac{\lvert\mathbf p\cdot\mathbf n-d\rvert}{\lvert\mathbf n\rvert}$, use the same normal $\mathbf n$ and the same constant $d$ from the plane equation.
8. **Mixing radians and degrees.** $\arccos\frac12=60^\circ$ but $\arccos\frac12=\frac{\pi}{3}$ radians. Set the calculator to match the question, and never write $60$ with no unit when radians are required.

## Self-check quiz

1. Find the angle between $\mathbf a=(1,2,2)$ and $\mathbf b=(3,0,4)$, to one decimal place.
2. Find the acute angle between two lines with direction vectors $(2,1,-2)$ and $(1,2,2)$.
3. The line $r=(0,1,2)+t(1,2,-2)$ and the plane $2x-y+2z=7$ meet. Find the angle between the line and the plane, to one decimal place.
4. Find the angle between the planes $x+y+z=1$ and $x-y=0$.
5. Find the acute angle between the planes $x+2y+2z=1$ and $2x+2y-z=3$, to one decimal place.
6. Find the value of $k$ for which the vectors $(k,2,-1)$ and $(2,-1,4)$ are perpendicular.
7. Find the distance from $P(2,-1,2)$ to the plane $x+2y+2z=9$.
8. Given $|\mathbf a|=4$, $|\mathbf b|=3$ and $\mathbf a\cdot\mathbf b=6$, find the angle between $\mathbf a$ and $\mathbf b$.

```youtube
id: Elel9zK1keM
title: A-Level Further Maths F3-05 Scalar Product: Finding the Angle between Two Lines
channel: TLMaths
```

```youtube
id: Eh6Lq1TDsk4
title: A-Level Further Maths F3-11 Scalar Product: Finding the Angle between a Line and a Plane
channel: TLMaths
```

## Self-check answers

1. $\mathbf a\cdot\mathbf b=3+0+8=11$; $|\mathbf a|=3$; $|\mathbf b|=5$; $\cos\theta=\frac{11}{15}=0.7333$; $\theta=42.8^\circ$. (M1 dot product, M1 magnitudes, A1)
2. $(2)(1)+(1)(2)+(-2)(2)=2+2-4=0$, so $\cos\theta=0$ and $\theta=90^\circ$. (The lines are perpendicular.) (M1 dot product, A1)
3. $\mathbf d=(1,2,-2)$, $\mathbf n=(2,-1,2)$: $\mathbf d\cdot\mathbf n=2-2-4=-4$; $|\mathbf d|=3$, $|\mathbf n|=3$; $\sin\theta=\frac{\lvert-4\rvert}{9}=\frac49=0.4444$; $\theta=26.4^\circ$. (M1 dot product, M1 magnitudes, M1 sine formula, A1)
4. Normals $(1,1,1)$ and $(1,-1,0)$: dot $=1-1+0=0$, so $\cos\theta=0$ and $\theta=90^\circ$. (M1, A1)
5. $\mathbf n_1=(1,2,2)$, $\mathbf n_2=(2,2,-1)$: dot $=2+4-2=4$; $|\mathbf n_1|=3$, $|\mathbf n_2|=3$; $\cos\theta=\frac49$; $\theta=63.6^\circ$. (M1, A1)
6. $(k)(2)+(2)(-1)+(-1)(4)=0$, so $2k-2-4=0$, $2k=6$, $k=3$. (M1, A1)
7. $\mathbf p\cdot\mathbf n=2-2+4=4$; $|\mathbf n|=3$; distance $=\frac{\lvert 4-9\rvert}{3}=\frac53$. (M1, A1)
8. $\cos\theta=\frac{\mathbf a\cdot\mathbf b}{|\mathbf a||\mathbf b|}=\frac{6}{4\times3}=\frac12$, so $\theta=60^\circ$. (M1, A1)
