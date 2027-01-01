**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, C8.

## What you need to know

**Analogy:** each linear equation is a flat card fixed in space. Three cards can be pinned together at one corner point, can all share one hinge line like pages of a book, or can miss one another completely. Finding the solutions of the system means finding the points common to all three cards.

### 1. Each equation is a plane

An equation $ax+by+cz=d$ (with $a,b,c$ not all zero) describes a flat plane in three-dimensional space. The vector $\mathbf{n}=\begin{pmatrix}a \cr b \cr c\end{pmatrix}$ is its **normal**, a vector at right angles to the plane. The solutions of a 3-equation system are the points $(x,y,z)$ that lie on all three planes at once. Write the system as $A\mathbf{x}=\mathbf{b}$, where row $i$ of $A$ gives the normal of plane $i$.

### 2. The determinant decides the number of common points

The determinant of $A$ is the scalar triple product of the three normal vectors: $\det A=\mathbf{n}_1\cdot(\mathbf{n}_2\times\mathbf{n}_3)$. So:

- $\det A\ne0$: the three normals are not coplanar (they are independent). The three planes meet at exactly **one point**, and $\mathbf{x}=A^{-1}\mathbf{b}$.
- $\det A=0$: the normals are dependent (one normal is a combination of the others). There is **no unique point**. Either there is no common point, or there are infinitely many common points.

### 3. The five geometric cases

| Case | $\det A$ | Consistent? | Geometry | Solutions |
| --- | --- | --- | --- | --- |
| Unique point | $\ne0$ | yes | three planes meet at one point | one solution |
| Common line (sheaf) | $0$ | yes | three planes share a line, like pages of a book | infinite, one parameter |
| Same plane | $0$ | yes | all three equations describe one plane | infinite, two parameters |
| Parallel planes | $0$ | no | at least two planes are parallel and distinct | none |
| Triangular prism | $0$ | no | each pair meets in a line, but the three lines are parallel | none |

In the prism case every pair of planes does meet, yet there is no point on all three. The three lines of intersection are parallel, like the three edges where the faces of a triangular prism meet a cross-section.

### 4. Testing whether the system is consistent

When $\det A=0$, reduce the equations by elimination:

1. Subtract multiples of one equation from the others to remove one unknown, then reduce the two remaining equations to one unknown.
2. If you reach a false statement such as $0=c$ with $c\ne0$, the system is **inconsistent**: no solution.
3. If you reach $0=0$, the equations are dependent and the system is **consistent**: infinitely many solutions.
4. If consistent, set one unknown equal to a parameter $t$ (or another letter), solve for the others in terms of $t$, and state that $t$ is any real number.
5. State the geometry in words and check the parameter solution in all three original equations.

### 5. Parallel and identical planes

Compare the normal vectors. If $\mathbf{n}_2=\lambda\mathbf{n}_1$ for some $\lambda\ne0$:

- $d_2=\lambda d_1$: the two planes are the **same plane**.
- $d_2\ne\lambda d_1$: the planes are **parallel and distinct**, so there is no common point with the third plane.

For example $x+y+z=1$ and $2x+2y+2z=3$ have normals $\mathbf{n}$ and $2\mathbf{n}$, but $3\ne2(1)$, so they are parallel and distinct.

### 6. Rank summary

Rank means the number of independent equations. The system is consistent only if $\operatorname{rank}A=\operatorname{rank}(A\mid\mathbf{b})$, where $(A\mid\mathbf{b})$ is the augmented matrix. If consistent, the number of free parameters is $3-\operatorname{rank}A$: rank 3 gives a point, rank 2 gives a line, rank 1 gives a plane.

### 7. Method for a "describe the geometry" question

1. Form $A$ and compute $\det A$.
2. If $\det A\ne0$, the planes meet at one point; find it and say so.
3. If $\det A=0$, eliminate to test consistency.
4. Inconsistent: check whether planes are parallel or the planes form a prism, then state "no common point".
5. Consistent: give the general solution with a parameter, then name the geometry: common line if one parameter, same plane if two parameters.

## Key terms

| Term | Meaning |
| --- | --- |
| Plane | Set of points $(x,y,z)$ satisfying $ax+by+cz=d$ |
| Normal vector | $\mathbf{n}=(a,b,c)$ at right angles to the plane $ax+by+cz=d$ |
| Augmented matrix | $(A\mid\mathbf{b})$: the coefficient matrix with the constants column attached |
| Consistent | The system has at least one solution |
| Inconsistent | The system has no solution |
| Dependent normals | One normal is a linear combination of the others; $\det A=0$ |
| Sheaf | Three planes that share one common line |
| Triangular prism | Three planes whose pairwise intersections are three parallel lines |
| Parameter | A letter such as $t$ standing for any real number in a general solution |
| General solution | The set of all solutions written in terms of a parameter |
| Rank | Number of independent rows of a matrix |
| Free parameter | An unknown left free; the number is $3-\operatorname{rank}A$ when consistent |
| Parallel planes | Same normal, different constants; they never meet |
| Coincident planes | Same plane written twice with proportional equations |

## Worked examples

### Example 1 (5 marks)

Describe the intersection of $x+y+z=6$, $2x-y+z=3$ and $x+2y-z=2$, and solve the system.

1. Compute the determinant (M1):
$$\det A=1(1-2)-1(-2-1)+1(4+1)=-1+3+5=7\ne0.$$
The normals are independent, so the three planes meet at exactly one point (A1).
2. Eliminate: equation 2 minus $2\times$ equation 1 gives $-3y-z=-9$, that is $3y+z=9$. Equation 3 minus equation 1 gives $y-2z=-4$ (M1).
3. From $y=2z-4$, substitute: $3(2z-4)+z=9$, so $7z=21$, $z=3$ and $y=2$ (M1).
4. Then $x=6-y-z=6-2-3=1$. The planes meet at the single point $(1,2,3)$ (A1). Check: $1+2+3=6$, $2-2+3=3$, $1+4-3=2$.

### Example 2 (5 marks)

Solve $x+y+z=3$, $x-y+z=1$, $2x+2z=4$ and describe the geometry.

1. $\det A=1(-2-0)-1(2-2)+1(0+2)=0$. The normals are dependent, so there is no unique point (M1).
2. Subtracting equation 2 from equation 1 gives $2y=2$, so $y=1$. Either equation then gives $x+z=2$. Equation 3 is $2(x+z)=4$, which is the same statement, so there is no contradiction (M1).
3. Set $z=t$. Then $x=2-t$ and $y=1$, so the general solution is $x=2-t$, $y=1$, $z=t$ for $t\in\mathbb{R}$ (A1, A1).
4. The three planes all contain the line $y=1$, $x+z=2$. They share a common line (a sheaf of planes) (A1). Check with $t=0$: $2+1+0=3$, $2-1+0=1$, $2(2)=4$.

### Example 3 (5 marks)

Show that $x+y+z=1$, $x-y+z=2$, $x+3y+z=1$ has no solution and describe the three planes.

1. The third row is $2\times$ row 1 minus row 2: $2(1,1,1)-(1,-1,1)=(1,3,1)$. So $\det A=0$; the normals are dependent (M1).
2. Equation 1 minus equation 2 gives $2y=-1$, so $y=-\tfrac12$. Equation 3 minus equation 1 gives $2y=0$, so $y=0$. These contradict each other, so the system is inconsistent (M1, A1).
3. Every pair of planes still meets in a line. The direction of the intersection of planes 1 and 2 is $\mathbf{n}_1\times\mathbf{n}_2=(2,0,-2)$, and because $\mathbf{n}_3=2\mathbf{n}_1-\mathbf{n}_2$ the other two intersection directions are multiples of the same vector (M1).
4. The three lines are parallel, so the planes form a triangular prism and have no common point (A1).

### Example 4 (6 marks)

For the system $x+y+z=2$, $x+2y+3z=5$, $2x+3y+kz=7$, find the value of $k$ for which there is no unique solution, and describe the geometry for that value.

1. Expand the determinant along row 1 (M1):
$$\det A=1(2k-9)-1(k-6)+1(3-4)=2k-9-k+6-1=k-4.$$
2. There is no unique solution when $\det A=0$, so $k=4$ (A1).
3. With $k=4$, equation 2 minus equation 1 gives $y+2z=3$. Equation 3 minus $2\times$ equation 1 gives $y+2z=3$, the same equation, so the equations are consistent and dependent (M1).
4. Set $z=t$. Then $y=3-2t$ and $x=2-y-z=2-(3-2t)-t=t-1$. The general solution is $x=t-1$, $y=3-2t$, $z=t$ (A1, A1).
5. One parameter means the three planes share a common line. Note $\mathbf{n}_3=\mathbf{n}_1+\mathbf{n}_2$ and $2+5=7$, confirming the line (A1). Check with $t=1$: $0+1+1=2$, $0+2+3=5$, $0+3+4=7$.

## Exam technique and mark-scheme wording

- Start by writing "The equations represent three planes" and form the coefficient matrix. State "$\det A=7\ne0$, so the three planes meet at a unique point" before solving. The determinant and its interpretation usually carry the first marks.
- When $\det A=0$, write "the system has no unique solution" and then test consistency by elimination. Do not write "no solution" until you have shown a contradiction.
- Common mark-scheme wording that earns credit: "the planes are parallel and distinct, so there is no common point"; "the three planes meet in a common line"; "each pair of planes meets in a line, and the lines are parallel, forming a triangular prism"; "all three planes are the same plane".
- Give the general solution in full: $x=\ldots$, $y=\ldots$, $z=t$, $t\in\mathbb{R}$. Write "where $t$ is a parameter" or "for $t\in\mathbb{R}$". Any equivalent parameterisation is allowed, so you may choose $y$ or $x$ as the parameter instead.
- A parameter solution earns the method mark; the correct number of parameters earns accuracy. One parameter means a line, two parameters mean a plane.
- Check the parameter solution by substituting one simple value of $t$ into all three equations; this check is often worth a mark and catches errors.
- For "find the value of $k$" questions show the determinant in terms of $k$ (M1), solve $\det A=0$ (A1), then substitute back to classify the geometry for that value (M1, A1).
- AO2/AO3 wording: "because the normals are linearly dependent", "so the third equation carries no new information", "so the equations are inconsistent".

## Common examiner mistakes

1. **Assuming $\det A=0$ means no solution.** A singular system can be consistent (a common line or the same plane). Always test consistency before judging.
2. **Stopping at "infinitely many solutions".** The question usually also wants the general solution in parameter form and the geometric description.
3. **Using only one parameter when there are two free unknowns.** If all three planes are the same plane, two unknowns are free.
4. **Writing a single point as the "answer" for a dependent system.** A unique point requires $\det A\ne0$; do not quote one solution of an infinite set as the solution.
5. **Missing the parallel-plane case.** If two equations have proportional normals but constants that are not in the same proportion, the planes are parallel and distinct, so there is no solution even if a third plane cuts both.
6. **Calling every inconsistent dependent system a prism.** Check the geometry: three parallel planes, two parallel planes plus a third, or three pairwise-intersecting planes with parallel lines of intersection (prism).
7. **Arithmetic slips in the determinant or elimination.** A wrong determinant leads to the wrong classification; check by expanding along a different row or column.
8. **Forgetting to state that the parameter is real.** Write $t\in\mathbb{R}$ (or say "$t$ is any real number") and give units only if the variables have units.

## Self-check quiz

1. State what $\det A\ne0$ tells you about the three planes of a system $A\mathbf{x}=\mathbf{b}$.
2. Describe and classify $x+y+z=1$, $2x+2y+2z=3$, $x-y=0$.
3. Solve $x+y+z=1$, $x-y+z=1$, $2x+2z=2$ and describe the geometry.
4. Show that $x+2y=1$, $y+z=2$, $x+3y+z=4$ is inconsistent and describe the planes.
5. A row $(0\ 0\ 0 \mid 5)$ appears during elimination. What does this tell you?
6. Find the value of $k$ for which $x+y+z=3$, $2x+3y+4z=8$, $x+2y+kz=4$ has no unique solution, and say whether it is consistent.
7. The system has infinitely many solutions with two free parameters. What is the geometry of the three planes?
8. Describe the intersection of the planes $x=1$, $y=2$ and $z=3$.

```youtube
id: WeeP_uMzZN4
title: A-Level Further Maths: C8-04 Geometrical Interpretation: Three Planes
channel: TLMaths
```

## Self-check answers

1. The normals are independent (not coplanar), so the three planes meet at exactly one point, with solution $\mathbf{x}=A^{-1}\mathbf{b}$.
2. Normals $(1,1,1)$ and $(2,2,2)$ are parallel, and $3\ne2(1)$, so the first two planes are parallel and distinct. The third plane $x=y$ cuts both, but there is no point on all three. No solution (planes: two parallel planes cut by a third).
3. $\det A=0$. Equation 1 minus equation 2 gives $2y=0$, so $y=0$. Then $x+z=1$; equation 3 is $2(x+z)=2$, the same statement. Set $z=t$: $x=1-t$, $y=0$, $z=t$, $t\in\mathbb{R}$. The planes share the common line $y=0$, $x+z=1$ (a sheaf).
4. Row 3 equals row 1 plus row 2, so $\det A=0$. From equations 1 and 2, the right-hand sides would give $1+2=3$, but the right-hand side of equation 3 is $4\ne3$, so the system is inconsistent. Each pair of planes meets in a line, and those lines are parallel (direction $(1,2,0)\times(0,1,1)=(2,-1,1)$), so the planes form a triangular prism.
5. The left-hand side is $0$ while the right-hand side is $5\ne0$, so the system is inconsistent and has no solution. Geometrically, the planes have no common point (parallel planes or a prism).
6. $\det A=1(3k-8)-1(2k-4)+1(4-3)=k-3$, so $\det A=0$ when $k=3$. At $k=3$, row 3 equals row 2 minus row 1, so the left-hand sides are dependent; the right-hand sides give $8-3=5\ne4$, so the system is inconsistent.
7. $\operatorname{rank}A=1$: all three equations represent the same plane, so the common points form that whole plane.
8. The three planes are mutually perpendicular and meet at the single point $(1,2,3)$. Here $\det A=1\ne0$.
