**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, F2.

## What you need to know

**Analogy:** A plane is the flat top of a table. To describe it you do not need to list every direction in the table top. You only need one point on the table and the direction straight up out of the table top (the normal vector); the plane is the set of all points you reach from that point by moving in a direction that is at right angles to the normal.

### 1. What a plane is, and its normal

A **plane** is a flat surface that extends without limit in every direction. Its **normal vector** $\mathbf{n}=(n_1,n_2,n_3)$ is a non-zero vector at right angles (perpendicular) to every direction lying in the plane.

The key fact is dot products. If a direction $\mathbf{u}$ lies in the plane, then $\mathbf{n}\cdot\mathbf{u}=0$.

Let a point $A$ on the plane have position vector $\mathbf{a}$, and let $\mathbf{r}=(x,y,z)$ be the position vector of any point on the plane. The vector $\mathbf{r}-\mathbf{a}$ lies in the plane, so it is perpendicular to $\mathbf{n}$:
$$(\mathbf{r}-\mathbf{a})\cdot\mathbf{n}=0 \quad\Longleftrightarrow\quad \mathbf{r}\cdot\mathbf{n}=\mathbf{a}\cdot\mathbf{n}.$$
Write $d=\mathbf{a}\cdot\mathbf{n}$. Then the **vector (normal) equation** of the plane is
$$\mathbf{r}\cdot\mathbf{n}=d.$$

### 2. Cartesian form of a plane

With $\mathbf{n}=(n_1,n_2,n_3)$ and $\mathbf{r}=(x,y,z)$, the dot product $\mathbf{r}\cdot\mathbf{n}=d$ becomes the **Cartesian equation**
$$n_1x+n_2y+n_3z=d.$$
So the coefficients of $x$, $y$ and $z$ are the components of the normal vector. For example, the plane $2x-y+3z=6$ has normal $\mathbf{n}=(2,-1,3)$. A plane through the origin $O$ has $d=0$, so the equation is $\mathbf{r}\cdot\mathbf{n}=0$.

### 3. Finding a plane from a point and a normal (numbered method)

1. Write down the normal $\mathbf{n}=(n_1,n_2,n_3)$.
2. Write down the position vector $\mathbf{a}=(a_1,a_2,a_3)$ of a point on the plane.
3. Compute $d=\mathbf{a}\cdot\mathbf{n}=n_1a_1+n_2a_2+n_3a_3$.
4. Write $\mathbf{r}\cdot\mathbf{n}=d$, or $n_1x+n_2y+n_3z=d$.
5. Check: substituting $\mathbf{a}$ must give $d$.

### 4. Finding a plane through three points

Three non-collinear points $P$, $Q$, $R$ fix a plane. The method is:

1. Find two directions that lie in the plane: $\mathbf{u}=\overrightarrow{PQ}$ and $\mathbf{v}=\overrightarrow{PR}$.
2. Find a non-zero normal $\mathbf{n}$ perpendicular to both: solve the two equations $\mathbf{n}\cdot\mathbf{u}=0$ and $\mathbf{n}\cdot\mathbf{v}=0$. Two equations in three unknowns give one free choice of scale, so choose a convenient value for one component.
3. Check that $\mathbf{n}\cdot\mathbf{u}=0$ and $\mathbf{n}\cdot\mathbf{v}=0$.
4. Compute $d=\mathbf{a}\cdot\mathbf{n}$ using one of the points and write the equation.
5. Check that all three points satisfy the equation.

In F5 the vector product gives a quicker route: $\mathbf{n}=\mathbf{u}\times\mathbf{v}$. For F2 the simultaneous-equations method above works without it.

### 5. Other forms of a plane's equation

- **Vector (normal) form:** $\mathbf{r}\cdot\mathbf{n}=d$. This is the form to quote when a question asks for a "vector equation of the plane".
- **Cartesian form:** $n_1x+n_2y+n_3z=d$.
- **Parametric (direction) form:** $\mathbf{r}=\mathbf{a}+s\mathbf{u}+t\mathbf{v}$, where $\mathbf{u}$ and $\mathbf{v}$ are two non-parallel direction vectors in the plane and $s,t\in\mathbb{R}$. To use it, pick two directions satisfying $\mathbf{n}\cdot\mathbf{u}=\mathbf{n}\cdot\mathbf{v}=0$. Warning: this is the form of a plane, not a line; the two parameters $s$ and $t$ matter.
- **Checking a point on a plane:** substitute the coordinates of the point into the equation. The equation must balance.
- **Parallel planes:** two planes are parallel when their normal vectors are scalar multiples. They are the same plane if their equations are multiples of each other (scale the normal and $d$ together).

## Key terms

| Term | Meaning |
| --- | --- |
| Plane | A flat surface with no thickness that extends without limit in all directions. |
| Normal vector | A non-zero vector $\mathbf{n}$ at right angles to every direction lying in the plane. |
| Perpendicular | At right angles; two vectors are perpendicular when their scalar product is $0$. |
| Vector equation of a plane | $\mathbf{r}\cdot\mathbf{n}=d$, where $d=\mathbf{a}\cdot\mathbf{n}$ for a point $A$ on the plane. |
| Cartesian equation of a plane | $n_1x+n_2y+n_3z=d$; the coefficients $n_1,n_2,n_3$ form the normal. |
| Direction vector in a plane | A vector $\mathbf{u}$ parallel to the plane; it satisfies $\mathbf{n}\cdot\mathbf{u}=0$. |
| Parametric form | $\mathbf{r}=\mathbf{a}+s\mathbf{u}+t\mathbf{v}$ with two independent directions $\mathbf{u}$, $\mathbf{v}$ in the plane. |
| Scalar product | $\mathbf{a}\cdot\mathbf{b}=a_1b_1+a_2b_2+a_3b_3$; it is $0$ exactly when the vectors are perpendicular. |
| Parallel planes | Planes whose normals are scalar multiples; they never meet. |
| Coincident planes | Two equations for the same plane; one equation is a non-zero multiple of the other. |
| Collinear points | Points on one straight line; three collinear points do not determine a plane. |
| Intersection of two planes | When the planes are not parallel they meet in a straight line. |

## Worked examples

### Example 1: plane from a point and a normal (3 marks)

Find the Cartesian equation of the plane through $A(2,1,3)$ with normal $\mathbf{n}=(1,-1,2)$.

1. $d=\mathbf{a}\cdot\mathbf{n}=(2)(1)+(1)(-1)+(3)(2)=2-1+6=7$. (M1)
2. The equation is $x-y+2z=7$, or $\mathbf{r}\cdot(1,-1,2)=7$. (A1)
3. Check: $2-1+2(3)=7$ ✓. (A1)

### Example 2: plane through three points (5 marks)

Find an equation of the plane through $P(1,2,3)$, $Q(2,4,1)$ and $R(3,1,2)$.

1. $\mathbf{u}=\overrightarrow{PQ}=(2,4,1)-(1,2,3)=(1,2,-2)$ and $\mathbf{v}=\overrightarrow{PR}=(3,1,2)-(1,2,3)=(2,-1,-1)$. (M1)
2. Let $\mathbf{n}=(n_1,n_2,n_3)$. The normal is perpendicular to both directions:
$$n_1+2n_2-2n_3=0, \qquad 2n_1-n_2-n_3=0.$$
3. From the first equation $n_1=-2n_2+2n_3$. Substituting into the second: $2(-2n_2+2n_3)-n_2-n_3=0$, so $-5n_2+3n_3=0$, giving $3n_3=5n_2$. Choose $n_2=3$ and $n_3=5$; then $n_1=-6+10=4$. So $\mathbf{n}=(4,3,5)$. (M1)
4. Check: $\mathbf{n}\cdot\mathbf{u}=4+6-10=0$ ✓ and $\mathbf{n}\cdot\mathbf{v}=8-3-5=0$ ✓. (M1)
5. $d=\mathbf{n}\cdot\overrightarrow{OP}=4(1)+3(2)+5(3)=4+6+15=25$. The plane is $4x+3y+5z=25$. (A1)
6. Check with $Q$: $8+12+5=25$ ✓, and with $R$: $12+3+10=25$ ✓.

### Example 3: converting between forms (4 marks)

The plane $\Pi$ has equation $2x-y+3z=6$. Write it in the forms (a) $\mathbf{r}\cdot\mathbf{n}=d$ and (b) $\mathbf{r}=\mathbf{a}+s\mathbf{u}+t\mathbf{v}$.

1. Read the normal directly from the coefficients: $\mathbf{n}=(2,-1,3)$ and $d=6$, so $\mathbf{r}\cdot(2,-1,3)=6$. (A1)
2. Find one point on $\Pi$ by choosing two coordinates and solving for the third: put $y=z=0$, then $2x=6$, so $x=3$. The point is $A(3,0,0)$. (M1)
3. Find two directions in the plane: solve $2u_1-u_2+3u_3=0$. With $u_3=0$ and $u_1=1$: $2-u_2=0$, so $\mathbf{u}=(1,2,0)$. With $u_1=0$ and $u_3=1$: $-u_2+3=0$, so $\mathbf{v}=(0,3,1)$. (M1)
4. The parametric form is $\mathbf{r}=(3,0,0)+s(1,2,0)+t(0,3,1)$ with $s,t\in\mathbb{R}$. (A1)

Check: $\mathbf{n}\cdot\mathbf{u}=2-2+0=0$ and $\mathbf{n}\cdot\mathbf{v}=0-3+3=0$ ✓; at $s=t=0$ the point is $(3,0,0)$, and $2(3)-0+0=6$ ✓.

### Example 4: finding an unknown coordinate on a plane (3 marks)

The point $(2,k,-1)$ lies on the plane $2x-y+3z=6$. Find $k$.

1. Substitute: $2(2)-k+3(-1)=6$. (M1)
2. $4-k-3=6$, so $1-k=6$. (M1)
3. $k=-5$. (A1)

Check: $2(2)-(-5)+3(-1)=4+5-3=6$ ✓.

## Exam technique and mark-scheme wording

- "Find an equation of the plane" accepts $\mathbf{r}\cdot\mathbf{n}=d$ and $ax+by+cz=d$, and any non-zero multiple of the whole equation: $4x+3y+5z=25$ and $8x+6y+10z=50$ are both accepted. It does not accept a scaling of the normal without also scaling $d$.
- "Show that the plane has equation ..." is a proof question: you must derive a normal and $d$ and then substitute a point to show the equation balances. Start from two direction vectors in the plane if three points or two directions and a point are given (M1), find a normal (M1), compute $d$ (M1), state the equation (A1).
- Any non-zero normal is allowed; the mark scheme says "a normal vector is perpendicular to the plane", so $(4,3,5)$ or $(-4,-3,-5)$ both earn the mark.
- "Where a plane meets the axes" or "write down a point on the plane": the wording "a point" allows any valid point; showing one coordinate choice earns the method mark.
- Use "$\mathbf{n}=$" explicitly. A common mark-scheme note is "accept $\mathbf{r}\cdot(2,-1,3)=6$ or $2x-y+3z=6$ equivalent"; "do not accept" an equation with a direction vector of a line in the plane used as the normal.
- Questions on the angle between planes or between a line and a plane belong to F3/F4: state the normal vector first, then use the scalar product formula $\cos\theta=\dfrac{\mathbf{n}_1\cdot\mathbf{n}_2}{\lvert\mathbf{n}_1\rvert\lvert\mathbf{n}_2\rvert}$.
- For AO2 questions, a plane is often given as a plane through three points and asked in vector form; state $\mathbf{n}$ explicitly and then quote $\mathbf{r}\cdot\mathbf{n}=\mathbf{a}\cdot\mathbf{n}$ to keep the logic visible.

## Common examiner mistakes

1. Using a direction vector in the plane as the normal. Correct: the normal must be perpendicular to every direction in the plane; test $\mathbf{n}\cdot\mathbf{u}=0$.
2. Using a point as if it were a vector normal, for example writing $\mathbf{r}\cdot(1,2,3)=d$ for the plane through $(1,2,3)$. Correct: the normal comes from the geometry, for example from the cross product of two directions.
3. Computing $d$ wrongly, for example taking $d$ to be the sum of the coordinates of the point rather than $\mathbf{a}\cdot\mathbf{n}$. Correct: $d=n_1a_1+n_2a_2+n_3a_3$.
4. Sign errors when reading the normal from $n_1x+n_2y+n_3z=d$: for $x+2y-2z=9$ the normal is $(1,2,-2)$, not $(1,2,2)$. Correct: keep the sign with the coefficient.
5. Treating the parametric form $\mathbf{r}=\mathbf{a}+s\mathbf{u}+t\mathbf{v}$ as a line. Correct: a line has one parameter; a plane has two independent directions and two parameters.
6. Choosing the same direction twice for $\mathbf{u}$ and $\mathbf{v}$ (for example using $(1,2,0)$ and $(2,4,0)$). Correct: $\mathbf{u}$ and $\mathbf{v}$ must not be parallel; otherwise the set is only a line.
7. Using three collinear points to find a plane. Correct: if $\mathbf{u}$ and $\mathbf{v}$ are parallel there is no unique plane; check that they are not multiples of each other.
8. In $\mathbf{r}\cdot\mathbf{n}=d$, writing the position vector of the general point as a direction vector before finding $\mathbf{n}$. Correct: find $\mathbf{n}$ first from the geometry, then fix $d$ with a single point of the plane.

## Self-check quiz

1. Find the Cartesian equation of the plane through $(1,2,3)$ with normal $(2,-1,4)$.
2. The plane $\Pi$ has equation $\mathbf{r}\cdot(3,1,-2)=5$. Write down one point on $\Pi$.
3. For the plane $x+2y-2z=9$, state a normal vector and one point on the plane.
4. Show that the point $(1,3,2)$ lies on the plane $4x-y+3z=7$.
5. Find an equation of the plane through $A(1,0,2)$, $B(2,1,0)$ and $C(0,3,1)$.
6. The point $(k,2,-1)$ lies on the plane $3x+y-2z=8$. Find $k$.
7. Write the plane $5x-2y+z=10$ in the form $\mathbf{r}\cdot\mathbf{n}=d$, and say whether $(2,0,0)$ lies on it.
8. The planes $\Pi_1$ and $\Pi_2$ have equations $x+2y+2z=3$ and $2x+2y-z=5$. State a normal vector for each plane and decide whether the planes are parallel.

```youtube
id: 12GTZ05RxoU
title: A-Level Further Maths F2-01 Planes: Introducing the Vector Equation of a Plane
channel: TLMaths
```

```youtube
id: 0lPKQQ5xfMM
title: A-Level Further Maths F2-03 Planes: Converting a Vector Equation to Cartesian Form
channel: TLMaths
```

## Self-check answers

1. $d=(1)(2)+(2)(-1)+(3)(4)=2-2+12=12$, so $2x-y+4z=12$. (M1 for $d$, A1 for the equation)
2. Try $(1,2,0)$: $3(1)+1(2)-2(0)=5$ ✓, so $(1,2,0)$ is on $\Pi$ (any point satisfying the equation is accepted). (A1)
3. Normal $(1,2,-2)$; for example $(9,0,0)$ since $9+0-0=9$ ✓. (A1, A1)
4. $4(1)-3+3(2)=4-3+6=7$ ✓, so the point lies on the plane. (M1 for substituting, A1 for the conclusion)
5. $\mathbf{u}=\overrightarrow{AB}=(1,1,-2)$ and $\mathbf{v}=\overrightarrow{AC}=(-1,3,-1)$. Solve $n_1+n_2-2n_3=0$ and $-n_1+3n_2-n_3=0$. Adding: $4n_2-3n_3=0$; choose $n_2=3$, $n_3=4$, then $n_1=2n_3-n_2=5$. So $\mathbf{n}=(5,3,4)$ and $d=5(1)+3(0)+4(2)=13$, giving $5x+3y+4z=13$. Check $B$: $10+3+0=13$ ✓; $C$: $0+9+4=13$ ✓. (M1 for directions, M1 for normal, M1 for $d$, A1)
6. $3k+2-2(-1)=8$, so $3k+4=8$ and $k=\dfrac{4}{3}$. (M1, A1)
7. $\mathbf{r}\cdot(5,-2,1)=10$; $(2,0,0)$ gives $10-0+0=10$ ✓, so yes, it lies on the plane. (A1, A1)
8. $\mathbf{n}_1=(1,2,2)$ and $\mathbf{n}_2=(2,2,-1)$. These are not scalar multiples (the ratios $1:2$, $2:2$ and $2:{-1}$ differ), so the planes are not parallel; they meet in a line. (A1, A1)
