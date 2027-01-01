**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, F1.

## What you need to know

**Analogy:** A line in space is a straight railway track. You fix one station on the track (the position vector $\mathbf{a}$) and one direction to walk along it (the direction vector $\mathbf{b}$). Each value of the "time" $t$ drops you at one point of the track, so the whole track is the set of all points $\mathbf{a}+t\mathbf{b}$.

### 1. Position and direction vectors

For a point $P(x,y,z)$ in three dimensions, the **position vector** of $P$ is the vector from the origin $O$ to $P$:
$$\overrightarrow{OP}=\mathbf{p}=(x,y,z)=x\mathbf{i}+y\mathbf{j}+z\mathbf{k}.$$
A **direction vector** $\mathbf{b}=(b_1,b_2,b_3)$ is any non-zero vector parallel to a line. It can be any non-zero multiple of another direction vector and still describes the same direction. The letters $x,y,z$ are coordinates; $a_1,a_2,a_3$ below are the coordinates of the point $A$ on the line; $b_1,b_2,b_3$ are the components of the direction vector $\mathbf{b}$.

### 2. The vector equation of a line

A line through the point $A$ with position vector $\mathbf{a}$ and direction $\mathbf{b}$ has **vector equation**
$$\mathbf{r}=\mathbf{a}+t\mathbf{b}, \qquad t\in\mathbb{R}.$$
Here $\mathbf{r}=(x,y,z)$ is the position vector of a general point on the line and $t$ is a **parameter** (a real number). In component form:
$$x=a_1+tb_1, \qquad y=a_2+tb_2, \qquad z=a_3+tb_3.$$
How to write it:

1. Write down the position vector $\mathbf{a}$ of any point on the line.
2. Write down a direction vector $\mathbf{b}$ parallel to the line.
3. Write $\mathbf{r}=\mathbf{a}+t\mathbf{b}$ with $t$ stated to be a real parameter.

If the line passes through two points $A$ and $B$, use $\mathbf{a}=\overrightarrow{OA}$ and
$$\mathbf{b}=\overrightarrow{AB}=\overrightarrow{OB}-\overrightarrow{OA}.$$

### 3. Converting to Cartesian form

From $x=a_1+tb_1$ we get $t=\dfrac{x-a_1}{b_1}$ when $b_1\ne0$, and similarly for $y$ and $z$. The same $t$ gives every coordinate, so eliminating $t$ gives the **Cartesian form**:
$$\frac{x-a_1}{b_1}=\frac{y-a_2}{b_2}=\frac{z-a_3}{b_3}.$$
Rules:

1. A point $(a_1,a_2,a_3)$ on the line comes from the numbers you subtract from $x,y,z$.
2. A direction vector $(b_1,b_2,b_3)$ comes from the denominators.
3. If a component of $\mathbf{b}$ is zero, do not divide by zero. Write that coordinate as a separate equation. For example, direction $(2,0,-1)$ through $(3,1,4)$ has $y=1$ and $\dfrac{x-3}{2}=\dfrac{z-4}{-1}$.
4. To go back from Cartesian to vector form, read off one point and one direction vector, then write $\mathbf{r}=\mathbf{a}+t\mathbf{b}$.

### 4. Testing whether a point lies on a line

1. Pick a component where the direction is non-zero and solve for $t$.
2. Substitute that $t$ into the other two component equations.
3. If both hold, the point is on the line. If either fails, it is not. You must check all components.

### 5. Parallel, intersecting and skew lines

Two lines with direction vectors $\mathbf{b}_1$ and $\mathbf{b}_2$ are **parallel** when $\mathbf{b}_1=k\mathbf{b}_2$ for some non-zero scalar $k$. Parallel lines are either the same line or never meet (check whether a point of one lies on the other).

For non-parallel lines $\mathbf{r}_1=\mathbf{a}_1+t\mathbf{b}_1$ and $\mathbf{r}_2=\mathbf{a}_2+s\mathbf{b}_2$:

1. Equate the $x$ and $y$ components (choose two components that give two independent equations).
2. Solve the two equations for $t$ and $s$.
3. Substitute into the third component. If it balances, the lines meet; the shared point is found by putting $t$ into $\mathbf{r}_1$.
4. If the third component does not balance, the lines are **skew**: not parallel and never meeting. In 3D, two lines that are not parallel can pass at different heights, so they need not cross.

## Key terms

| Term | Meaning |
| --- | --- |
| Position vector | The vector from the origin $O$ to a point $P$, written $\overrightarrow{OP}$; for $P(x,y,z)$ it is $(x,y,z)$. |
| Direction vector | Any non-zero vector parallel to a line; it fixes the line's slant in space. |
| Parameter | The real number $t$ in $\mathbf{r}=\mathbf{a}+t\mathbf{b}$; each value of $t$ gives one point. |
| Vector equation of a line | $\mathbf{r}=\mathbf{a}+t\mathbf{b}$, where $\mathbf{a}$ is the position vector of a point on the line and $\mathbf{b}$ is a direction vector. |
| Component form | The three scalar equations $x=a_1+tb_1$, $y=a_2+tb_2$, $z=a_3+tb_3$. |
| Cartesian equation of a line | $\dfrac{x-a_1}{b_1}=\dfrac{y-a_2}{b_2}=\dfrac{z-a_3}{b_3}$, with zero denominators handled by separate equations. |
| Parallel lines | Lines whose direction vectors are scalar multiples. |
| Intersecting lines | Lines that share a point; the parameters from two components satisfy the third. |
| Skew lines | Lines that are not parallel and never meet. |
| Collinear points | Three or more points that lie on one straight line. |
| Parameter substitution | Finding $t$ by putting a coordinate of a given point into its component equation. |

## Worked examples

### Example 1: line through two points (3 marks)

Find a vector equation and the Cartesian form of the line through $A(2,1,-3)$ and $B(4,-2,2)$.

1. Direction: $\mathbf{b}=\overrightarrow{AB}=\overrightarrow{OB}-\overrightarrow{OA}=(4,-2,2)-(2,1,-3)=(2,-3,5)$. (M1)
2. Vector equation: $\mathbf{r}=(2,1,-3)+t(2,-3,5)$. (A1)
3. Cartesian form: $\dfrac{x-2}{2}=\dfrac{y-1}{-3}=\dfrac{z+3}{5}$. (A1)

Check: at $t=1$, $\mathbf{r}=(4,-2,2)=B$.

### Example 2: Cartesian equations with a zero component (3 marks)

The Cartesian equations of a line are
$$x=-1, \qquad \frac{y+2}{4}=\frac{z-5}{3}.$$
Write down a vector equation of the line.

1. The fixed coordinate $x=-1$ means the direction has $x$-component $0$: the point $(-1,-2,5)$ lies on the line. (M1)
2. The denominators $4$ and $3$ give direction $(0,4,3)$: let $\dfrac{y+2}{4}=\dfrac{z-5}{3}=t$, so $y=-2+4t$ and $z=5+3t$. (M1)
3. Vector equation: $\mathbf{r}=(-1,-2,5)+t(0,4,3)$. (A1)

Check: $x=-1$ always; $y+2=4t$ and $z-5=3t$, so the two ratios both equal $t$.

### Example 3: point on a line and solving for a coordinate (4 marks)

The line $L$ has equation $\mathbf{r}=(2,1,-3)+t(2,-3,5)$. Show that $P(8,-8,12)$ lies on $L$, and find the point of $L$ with $x=5$.

1. For $P$: $2+2t=8$ gives $t=3$. (M1)
2. Check $y$: $1+3(-3)=-8$ ✓ and $z$: $-3+3(5)=12$ ✓, so $P$ lies on $L$. (A1)
3. For $x=5$: $2+2t=5$ gives $t=\dfrac{3}{2}$. (M1)
4. Then $y=1-\dfrac{9}{2}=-\dfrac{7}{2}$ and $z=-3+\dfrac{15}{2}=\dfrac{9}{2}$, so the point is $\left(5,-\dfrac{7}{2},\dfrac{9}{2}\right)$. (A1)

### Example 4: deciding whether two lines meet (5 marks)

Determine whether the lines
$$\mathbf{r}_1=(1,2,3)+t(2,-1,1), \qquad \mathbf{r}_2=(0,1,1)+s(1,1,2)$$
intersect. If they do, find the point of intersection.

1. The direction vectors $(2,-1,1)$ and $(1,1,2)$ are not scalar multiples, so the lines are not parallel.
2. $x$: $1+2t=s$. (M1)
3. $y$: $2-t=1+s$. Substituting $s=1+2t$: $2-t=1+1+2t$, so $t=0$ and $s=1$. (M1)
4. Check $z$: left $3+0=3$ and right $1+2(1)=3$ ✓. (M1)
5. The lines meet. Putting $t=0$ into $\mathbf{r}_1$ gives the point of intersection $(1,2,3)$. (A1)

(A further A1 is available for a fully clear conclusion that names the point.)

## Exam technique and mark-scheme wording

- "Find a vector equation of the line" means write $\mathbf{r}=\mathbf{a}+t\mathbf{b}$ with clear $\mathbf{a}$ and $\mathbf{b}$; use column vectors or $\mathbf{i},\mathbf{j},\mathbf{k}$ form, not both mixed. (M1 for the direction vector, A1 for the equation.)
- "Find the Cartesian form" means $\dfrac{x-a_1}{b_1}=\dfrac{y-a_2}{b_2}=\dfrac{z-a_3}{b_3}$ or the equivalent separate equations. AQA allows any non-zero multiple of the direction vector, so $\dfrac{x-2}{2}=\dfrac{y-1}{-3}=\dfrac{z+3}{5}$ and $\dfrac{x-2}{-2}=\dfrac{y-1}{3}=\dfrac{z+3}{-5}$ are both accepted: saying "do not accept" only applies if the direction and the point are mixed up.
- "Show that the point lies on the line" needs the parameter found from one component and a check of all three. Just substituting the point without finding $t$ earns no method mark.
- For "where does the line meet the plane" or "intersect another line" always check the remaining component. A mark scheme for skew lines expects the words "skew" or "do not intersect" with the inconsistent component shown.
- For a "given that $A$, $B$ and $C$ are collinear, find $k$" question, state $\overrightarrow{AB}=k\overrightarrow{BC}$ (or a scalar multiple) and compare components; M1 for the direction relation, A1 for $k$.
- AO2 questions combine F1 with the scalar product (F3) or planes (F2). State your direction vector explicitly before using it, so later marks can still be earned.

## Common examiner mistakes

1. Using the position vector of a point on the line as if it were the direction. Correct: $\mathbf{a}$ is a position vector and $\mathbf{b}$ is a direction vector; the line is $\mathbf{a}+t\mathbf{b}$.
2. Swapping the roles of $\mathbf{a}$ and $\mathbf{b}$ in $\mathbf{r}=\mathbf{a}+t\mathbf{b}$. Correct: $\mathbf{r}=t\mathbf{a}+\mathbf{b}$ is a different line; the parameter multiplies the direction.
3. Writing the Cartesian form with the point subtracted in the numerator but the wrong signs, for example $\dfrac{x-2}{2}=\dfrac{y+1}{-3}$ for $A(2,1,-3)$. Correct: $\dfrac{y-1}{-3}$ and $\dfrac{z+3}{5}$.
4. Dividing by a zero direction component, for example $\dfrac{x-3}{0}$. Correct: write $x=3$ separately and equate the other ratios.
5. Saying two non-parallel lines meet after checking only two components. Correct: check the third component too; if it fails they are skew.
6. Forgetting to state the range of $t$ as a real parameter, or treating $t$ as a fixed number. Correct: $t\in\mathbb{R}$ and every value gives a point of the line.
7. Finding $\overrightarrow{AB}$ as $A-B$ rather than $B-A$. Correct: $\overrightarrow{AB}=\overrightarrow{OB}-\overrightarrow{OA}$, so it points from $A$ to $B$.
8. Giving the direction vector as the difference of two points when the points are not both on the line. Correct: both points must lie on the line; for a given point and a direction use that direction directly.

## Self-check quiz

1. State a direction vector of the line $\mathbf{r}=(3,0,-2)+t(-1,4,2)$.
2. Find a vector equation of the line through $A(1,-1,4)$ and $B(3,2,-2)$.
3. Write $\dfrac{x+1}{3}=\dfrac{y-2}{5}=\dfrac{z+4}{-2}$ in vector form.
4. Does the point $(5,-3,13)$ lie on the line $\mathbf{r}=(2,3,1)+t(1,-2,4)$? Show your check.
5. Write down Cartesian equations for the line through $(4,1,-3)$ with direction $(0,2,-5)$.
6. Show that the lines $\mathbf{r}_1=(1,2,3)+t(2,-4,6)$ and $\mathbf{r}_2=(0,1,1)+s(-1,2,-3)$ are parallel.
7. Show that the lines $\mathbf{r}_1=(1,0,2)+t(3,1,-1)$ and $\mathbf{r}_2=(4,1,1)+s(1,2,1)$ intersect, and find the point of intersection.
8. Determine whether the lines $\mathbf{r}_1=(0,1,2)+t(1,1,1)$ and $\mathbf{r}_2=(4,1,1)+s(1,2,1)$ intersect. If not, state whether they are parallel or skew.

```youtube
id: pnRQWd5hHHg
title: A-Level Further Maths F1-01 Lines: Introducing the Vector Equation of a Line
channel: TLMaths
```

```youtube
id: BsQSbRkArVI
title: A-Level Further Maths F1-07 Lines: Converting between Vector & Cartesian Form
channel: TLMaths
```

## Self-check answers

1. $(-1,4,2)$; any non-zero multiple such as $(1,-4,-2)$ is allowed, because it describes the same direction. (A1)
2. $\overrightarrow{AB}=(3,2,-2)-(1,-1,4)=(2,3,-6)$, so $\mathbf{r}=(1,-1,4)+t(2,3,-6)$. (M1 for direction, A1)
3. Point $(-1,2,-4)$, direction $(3,5,-2)$: $\mathbf{r}=(-1,2,-4)+t(3,5,-2)$. (A1)
4. $2+t=5$ gives $t=3$; then $y=3-2(3)=-3$ ✓ and $z=1+3(4)=13$ ✓, so yes, the point lies on the line. (M1 for $t$, A1 for checking both other components and concluding)
5. $x=4$ and $\dfrac{y-1}{2}=\dfrac{z+3}{-5}$. (A1 for $x=4$, A1 for the other equation)
6. $(2,-4,6)=-2(-1,2,-3)$, so the direction vectors are scalar multiples and the lines are parallel. (M1 comparing the directions, A1 for the conclusion)
7. $y$: $t=1+2s$. $x$: $1+3t=4+s$, so $1+3(1+2s)=4+s$, giving $5s=0$, so $s=0$ and $t=1$. Check $z$: $2-1=1$ and $1+0=1$ ✓. The lines meet at $(4,1,1)$. (M1, M1, A1)
8. $y$: $1+t=1+2s$, so $t=2s$. $x$: $t=4+s$, so $2s=4+s$, giving $s=4$ and $t=8$. Then $z$: $2+8=10$ but $1+4=5$, which is inconsistent. The direction vectors $(1,1,1)$ and $(1,2,1)$ are not multiples, so the lines are skew. (M1, A1, A1)
