**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, F6.

## What you need to know

**Analogy:** picture two straight wires stretched through a room. They may cross at one point, run side by side, or pass over and under each other without ever touching (skew). The methods below tell you which case you have and how far apart the wires are.

### 1. Lines and planes in vector form

A line is $\mathbf r=\mathbf a+t\mathbf b$: point $A$ (position vector $\mathbf a$) and direction vector $\mathbf b$. A plane is $\mathbf r\cdot\mathbf n=d$: $\mathbf n$ is a **normal** (perpendicular) vector and $d$ is a number. A plane can also be written $n_1x+n_2y+n_3z=d$ with $\mathbf n=(n_1,n_2,n_3)$. The cross product (F5) gives a normal: if a plane contains directions $\mathbf u$ and $\mathbf v$, take $\mathbf n=\mathbf u\times\mathbf v$.

### 2. Intersecting two lines

Let $\mathbf r=\mathbf a_1+t\mathbf b_1$ and $\mathbf r=\mathbf a_2+s\mathbf b_2$. Numbered method:

1. Equate the $x$-, $y$- and $z$-components separately. This gives three scalar equations in the two unknowns $t$ and $s$.
2. Solve any two of the equations for $t$ and $s$ (M1).
3. Substitute into the **third** equation and check it (A1).
4. If the third equation holds, the lines **intersect** at the point given by either line with its $t$ or $s$.
5. If the third equation fails and the direction vectors are not parallel, the lines are **skew** (they do not meet and are not parallel).
6. If $\mathbf b_1$ and $\mathbf b_2$ are parallel, the lines are parallel; they are the same line only if one starting point lies on the other line.

| Outcome | Direction vectors | $t,s$ from two components |
| --- | --- | --- |
| Unique point of intersection | not parallel | third component agrees |
| Skew lines | not parallel | third component disagrees |
| Parallel distinct lines | parallel, no shared point | no consistent solution |
| Same line | parallel, shared point | infinitely many solutions |

### 3. Intersecting a line and a plane

Substitute the line $\mathbf r=\mathbf a+t\mathbf b$ into the plane $\mathbf r\cdot\mathbf n=d$:

$$(\mathbf a+t\mathbf b)\cdot\mathbf n=d\quad\Rightarrow\quad \mathbf a\cdot\mathbf n+t\,\mathbf b\cdot\mathbf n=d\quad\Rightarrow\quad t=\frac{d-\mathbf a\cdot\mathbf n}{\mathbf b\cdot\mathbf n}.$$

- If $\mathbf b\cdot\mathbf n\ne0$ there is exactly one value of $t$: one point of intersection, $\mathbf r=\mathbf a+t\mathbf b$.
- If $\mathbf b\cdot\mathbf n=0$ the line is **parallel** to the plane. If also $\mathbf a\cdot\mathbf n=d$, the line lies in the plane; otherwise it never meets the plane.

### 4. Perpendicular distances

**Point $P$ (position vector $\mathbf p$) to the plane $\mathbf r\cdot\mathbf n=d$:**

$$\text{distance}=\frac{|\mathbf p\cdot\mathbf n-d|}{|\mathbf n|}.$$

The numerator is in units of "dot product", so dividing by $|\mathbf n|$ turns it into a true length. The absolute value removes the sign.

**Point $P$ to the line through $A$ with direction $\mathbf b$:** the area of the parallelogram spanned by $\overrightarrow{AP}$ and $\mathbf b$ is $|\overrightarrow{AP}\times\mathbf b|$, and it also equals base $\times$ height $=|\mathbf b|\times$ distance. Therefore

$$\text{distance}=\frac{|(\mathbf p-\mathbf a)\times\mathbf b|}{|\mathbf b|}.$$

A second method finds the **foot** $F$ of the perpendicular: $F=\mathbf a+t\mathbf b$ with $t=\frac{(\mathbf p-\mathbf a)\cdot\mathbf b}{\mathbf b\cdot\mathbf b}$, then distance $=|\overrightarrow{PF}|$.

**Skew lines** with directions $\mathbf b_1$, $\mathbf b_2$ and points $A_1,A_2$: the shortest segment joins them at right angles to both directions, so it is parallel to the common normal $\mathbf n=\mathbf b_1\times\mathbf b_2$. Its length is the projection of $\overrightarrow{A_1A_2}$ onto $\mathbf n$:

$$\text{distance}=\frac{|(\mathbf a_2-\mathbf a_1)\cdot\mathbf n|}{|\mathbf n|},\qquad \mathbf n=\mathbf b_1\times\mathbf b_2.$$

For **parallel lines**, take a point on one line and use the point-to-line formula with the shared direction.

**Two parallel planes** $\mathbf r\cdot\mathbf n=d_1$ and $\mathbf r\cdot\mathbf n=d_2$: distance $=\frac{|d_1-d_2|}{|\mathbf n|}$.

### 5. Method: line–plane intersection (numbered)

1. Write down $\mathbf a,\mathbf b,\mathbf n,d$.
2. Compute $\mathbf b\cdot\mathbf n$. If it is $0$, test $\mathbf a\cdot\mathbf n$ to decide "lies in" or "parallel".
3. Otherwise compute $t=\frac{d-\mathbf a\cdot\mathbf n}{\mathbf b\cdot\mathbf n}$.
4. Substitute $t$ into $\mathbf r=\mathbf a+t\mathbf b$ and state the coordinates.
5. Check by putting the coordinates back into the plane equation.

## Key terms

| Term | Meaning |
| --- | --- |
| Normal vector | A vector $\mathbf n$ perpendicular to a plane; the plane is $\mathbf r\cdot\mathbf n=d$ |
| Position vector | Vector $\mathbf a=\overrightarrow{OA}$ from the origin to the point $A$ |
| Parameter | The scalar $t$ (or $s$) in $\mathbf r=\mathbf a+t\mathbf b$ |
| Intersecting lines | Two lines that meet at one point; third component agrees |
| Skew lines | Non-parallel lines in 3D that never meet |
| Parallel lines | Direction vectors are multiples of each other |
| Coincident lines | Parallel lines with a common point (the same line) |
| Foot of the perpendicular | The point $F$ on a line or plane closest to $P$; $PF$ is perpendicular to it |
| Perpendicular distance | Shortest distance from a point to a line or plane |
| Common normal | $\mathbf b_1\times\mathbf b_2$, perpendicular to two skew lines |
| Scalar projection | $\frac{\mathbf v\cdot\mathbf n}{|\mathbf n|}$, the signed length of $\mathbf v$ along $\mathbf n$ |
| Absolute value | Removes the sign so a distance is never negative |
| Parallel plane | Plane with the same normal as another plane |

## Worked examples

### Example 1: do two lines intersect? (5 marks)

$L_1:\ \mathbf r=(1,0,2)+t(1,2,-1)$ and $L_2:\ \mathbf r=(3,4,0)+s(-1,1,2)$. Find their intersection, or show they are skew.

1. Equate components (M1):
   $x:\ 1+t=3-s$, $y:\ 2t=4+s$, $z:\ 2-t=2s$.
2. From $y$: $s=2t-4$. Substitute in $x$: $1+t=3-(2t-4)=7-2t$, so $3t=6$, giving $t=2$ and $s=0$ (M1, A1).
3. Third component check: $z$ on $L_1$ is $2-2=0$; on $L_2$ it is $2(0)=0$. They agree (A1).
4. The lines intersect. On $L_1$ with $t=2$: $\mathbf r=(1,0,2)+(2,4,-2)=(3,4,0)$. On $L_2$ with $s=0$: $(3,4,0)$. So the intersection is $(3,4,0)$ (A1).

### Example 2: line meets plane (4 marks)

Find where $\mathbf r=(1,1,0)+t(2,-1,3)$ meets the plane $\mathbf r\cdot(1,2,2)=6$.

1. Compute $\mathbf a\cdot\mathbf n=(1,1,0)\cdot(1,2,2)=1+2+0=3$ and $\mathbf b\cdot\mathbf n=(2,-1,3)\cdot(1,2,2)=2-2+6=6$ (M1).
2. $t=\frac{d-\mathbf a\cdot\mathbf n}{\mathbf b\cdot\mathbf n}=\frac{6-3}{6}=\frac12$ (M1, A1).
3. Point: $(1,1,0)+\tfrac12(2,-1,3)=\left(2,\tfrac12,\tfrac32\right)$ (A1).
4. Check: $2+2\cdot\tfrac12+2\cdot\tfrac32=2+1+3=6$.

### Example 3: point to plane (3 marks)

Find the distance from $P(1,2,3)$ to the plane $2x-y+2z=4$.

1. $\mathbf p\cdot\mathbf n=(1)(2)+(2)(-1)+(3)(2)=2-2+6=6$ and $d=4$ (M1).
2. $|\mathbf n|=\sqrt{2^2+(-1)^2+2^2}=\sqrt9=3$ (A1).
3. Distance $=\frac{|6-4|}{3}=\frac23\approx0.667$ units (A1).

### Example 4: point to line (4 marks)

Find the distance from $P(1,2,3)$ to the line through $A(0,1,0)$ with direction $\mathbf b=(1,1,1)$.

1. $\overrightarrow{AP}=(1,1,3)$ and $\overrightarrow{AP}\times\mathbf b=\big((1)(1)-(3)(1),\;(3)(1)-(1)(1),\;(1)(1)-(1)(1)\big)=(-2,2,0)$ (M1).
2. $|\overrightarrow{AP}\times\mathbf b|=\sqrt{4+4+0}=2\sqrt2$ and $|\mathbf b|=\sqrt3$ (A1).
3. Distance $=\frac{2\sqrt2}{\sqrt3}=\frac{2\sqrt6}{3}\approx1.63$ units (M1, A1).
4. Check by the foot method: $t=\frac{(1,1,3)\cdot(1,1,1)}{3}=\frac53$, $F=\left(\tfrac53,\tfrac83,\tfrac53\right)$, $|\overrightarrow{PF}|=\left|\left(-\tfrac23,-\tfrac23,\tfrac43\right)\right|=\frac{\sqrt{24}}{3}=\frac{2\sqrt6}{3}$.

### Example 5: shortest distance between skew lines (5 marks)

$L_1:\ \mathbf r=(1,0,0)+t(1,1,0)$ and $L_2:\ \mathbf r=(0,1,3)+s(0,1,1)$. Show that the lines are skew and find the shortest distance between them.

1. $\mathbf n=\mathbf b_1\times\mathbf b_2=\big((1)(1)-(0)(1),\;(0)(0)-(1)(1),\;(1)(1)-(1)(0)\big)=(1,-1,1)$ (M1).
2. $|\mathbf n|=\sqrt{1+1+1}=\sqrt3$ (A1).
3. $\mathbf a_2-\mathbf a_1=(0,1,3)-(1,0,0)=(-1,1,3)$, so $(\mathbf a_2-\mathbf a_1)\cdot\mathbf n=(-1)(1)+(1)(-1)+(3)(1)=1$ (M1, A1).
4. Distance $=\frac{|1|}{\sqrt3}=\frac{\sqrt3}{3}\approx0.577$ units (A1).
5. (Skew check: equating gives $t=-1$, $s=-3$ from $x$ and $z$, but $y$ gives $t=-1$ and $1+s=-2$, a contradiction, so the lines do not meet.)

## Exam technique and mark-scheme wording

- For line–line problems: **M1** for equating components, **A1** for a correct pair of parameter values, **A1** for the third-component check and a clear conclusion ("the lines intersect at ..." or "the lines are skew because ...").
- "Show that the lines are skew" needs both facts: they are not parallel (directions are not multiples) and they do not intersect (third component contradicts). Write both.
- For distances, **M1** for the correct formula with the correct vectors substituted, **A1** for the magnitude or norm, **A1** for the final distance. Leave answers exact (for example $\frac{2\sqrt6}{3}$) unless told to round; distances are never negative, so keep the modulus signs until the end.
- When asked to justify a distance, write the geometric reason: "the shortest line is perpendicular to both directions, so it is parallel to $\mathbf b_1\times\mathbf b_2$" (AO2).
- If a line is parallel to a plane, the mark-scheme wording is: "$\mathbf b\cdot\mathbf n=0$, and $\mathbf a\cdot\mathbf n\ne d$, so the line is parallel to the plane and does not meet it".
- Give coordinates as a column or row tuple consistently; a point is not a vector equation.
- Where a question gives a plane in Cartesian form, state the normal $\mathbf n=(n_1,n_2,n_3)$ explicitly before substituting.

## Common examiner mistakes

1. **Solving two components and forgetting to check the third.** Correct version: always substitute $t$ and $s$ into all three component equations before deciding.
2. **Calling non-intersecting lines "parallel".** If the directions are not multiples and the lines do not meet, they are **skew**.
3. **Using the wrong vector in a distance formula**, for example the line direction instead of the plane normal. Correct version: point–plane uses $\mathbf n$; point–line uses $\mathbf b$; skew lines use $\mathbf b_1\times\mathbf b_2$.
4. **Dropping the absolute value** and giving a negative distance. Correct version: distance $=\frac{|\mathbf p\cdot\mathbf n-d|}{|\mathbf n|}\ge0$.
5. **Forgetting to divide by $|\mathbf b|$** in the point-to-line formula: $|(\mathbf p-\mathbf a)\times\mathbf b|$ alone is an area, not a length.
6. **Using $\frac{d-\mathbf a\cdot\mathbf n}{\mathbf b\cdot\mathbf n}$ when $\mathbf b\cdot\mathbf n=0$.** Correct version: recognise the line is parallel to the plane, then test whether it lies in it.
7. **Mixing up the parameters** $t$ and $s$ when substituting back to find the intersection point. Use one line consistently.
8. **Writing a distance between skew lines with $\mathbf b_1\times\mathbf b_2$ replaced by a single direction vector.** The common normal is essential.

## Self-check quiz

1. $L_1:\ \mathbf r=(2,1,0)+t(1,-1,2)$ and $L_2:\ \mathbf r=(0,3,4)+s(2,1,0)$. Do they intersect, or are they skew?
2. Find the point where the line $\mathbf r=(2,0,1)+t(1,4,-2)$ meets the plane $\mathbf r\cdot(2,-1,3)=5$.
3. Find the distance from the origin to the plane $3x-4y+12z=39$.
4. Find the distance from $P(2,-1,3)$ to the line through $A(1,0,1)$ with direction $(1,2,2)$.
5. Find the shortest distance between $L_1:\ \mathbf r=(0,0,0)+t(1,0,0)$ and $L_2:\ \mathbf r=(0,1,2)+s(0,1,1)$.
6. Find the foot of the perpendicular from $P(4,0,-1)$ to the plane $2x-y+2z=4$, and state the distance from $P$ to the plane.
7. Find the distance between the parallel lines through $A(1,2,3)$ and $B(2,0,1)$, both with direction $(1,1,1)$.
8. Show that the line $\mathbf r=(1,0,0)+t(1,1,-1)$ is parallel to the plane $\mathbf r\cdot(1,-1,0)=0$, and find the distance from the line to the plane.

```youtube
id: VYhvQKrmDcw
title: A-Level Further Maths F5-03 Intersections: Finding the Intersection of a Line and a Plane
channel: TLMaths
```

```youtube
id: o2GFAqPAiKg
title: A-Level Further Maths F5-05 Intersections: Finding the Shortest Distance between two Skew Lines
channel: TLMaths
```

## Self-check answers

1. Components: $x:\ 2+t=2s$; $y:\ 1-t=3+s$; $z:\ 2t=4$. From $z$, $t=2$; then $x$ gives $2+2=2s$, $s=2$; then $y$ gives $1-2=-1$ on the left and $3+2=5$ on the right. $-1\ne5$, and the directions $(1,-1,2)$ and $(2,1,0)$ are not multiples, so the lines are **skew**. (M1, A1, A1)
2. $\mathbf a\cdot\mathbf n=(2)(2)+(0)(-1)+(1)(3)=4+3=7$; $\mathbf b\cdot\mathbf n=(1)(2)+(4)(-1)+(-2)(3)=2-4-6=-8$; $t=\frac{5-7}{-8}=\frac14$. Point: $(2,0,1)+\tfrac14(1,4,-2)=\left(\tfrac94,1,\tfrac12\right)$. Check: $2\cdot\tfrac94-1+3\cdot\tfrac12=\tfrac92-1+\tfrac32=5$. (M1, A1, A1)
3. $\mathbf p=\mathbf 0$, so $|\mathbf p\cdot\mathbf n-d|=|0-39|=39$; $|\mathbf n|=\sqrt{9+16+144}=\sqrt{169}=13$. Distance $=\frac{39}{13}=3$ units. (M1, A1, A1)
4. $\overrightarrow{AP}=(1,-1,2)$; $\overrightarrow{AP}\times\mathbf b=\big((-1)(2)-(2)(2),\;(2)(1)-(1)(2),\;(1)(2)-(-1)(1)\big)=(-6,0,3)$. Magnitude $\sqrt{36+0+9}=\sqrt{45}=3\sqrt5$; $|\mathbf b|=\sqrt{1+4+4}=3$. Distance $=\frac{3\sqrt5}{3}=\sqrt5\approx2.24$ units. (M1, A1, A1)
5. $\mathbf n=(1,0,0)\times(0,1,1)=\big((0)(1)-(0)(1),\;(0)(0)-(1)(1),\;(1)(1)-(0)(0)\big)=(0,-1,1)$; $|\mathbf n|=\sqrt2$. $\mathbf a_2-\mathbf a_1=(0,1,2)$; $(\mathbf a_2-\mathbf a_1)\cdot\mathbf n=0-1+2=1$. Distance $=\frac{1}{\sqrt2}=\frac{\sqrt2}{2}\approx0.707$ units. (M1, A1, A1)
6. $\mathbf p\cdot\mathbf n=8+0-2=6$; $\mathbf p\cdot\mathbf n-d=6-4=2$; $|\mathbf n|=3$; distance $=\frac{2}{3}$. Foot: $F=\mathbf p-\frac{\mathbf p\cdot\mathbf n-d}{|\mathbf n|^2}\mathbf n=(4,0,-1)-\frac{2}{9}(2,-1,2)=\left(\tfrac{32}{9},\tfrac29,-\tfrac{13}{9}\right)$. Check in the plane: $\frac{64}{9}-\frac29-\frac{26}{9}=\frac{36}{9}=4$. (M1, A1, A1, A1)
7. Take point $B(2,0,1)$ relative to the line through $A(1,2,3)$: $\overrightarrow{AB}=(1,-2,-2)$; $\overrightarrow{AB}\times\mathbf b=\big((-2)(1)-(-2)(1),\;(-2)(1)-(1)(1),\;(1)(1)-(-2)(1)\big)=(0,-3,3)$, magnitude $3\sqrt2$; $|\mathbf b|=\sqrt3$. Distance $=\frac{3\sqrt2}{\sqrt3}=\sqrt6\approx2.45$ units. (M1, A1, A1)
8. $\mathbf b\cdot\mathbf n=(1,1,-1)\cdot(1,-1,0)=1-1+0=0$, so the line is parallel to the plane. $\mathbf a\cdot\mathbf n=(1,0,0)\cdot(1,-1,0)=1\ne0$, so the line does not lie in the plane. Distance $=\frac{|\mathbf a\cdot\mathbf n-d|}{|\mathbf n|}=\frac{|1-0|}{\sqrt2}=\frac{\sqrt2}{2}\approx0.707$ units. (M1, A1, A1)
