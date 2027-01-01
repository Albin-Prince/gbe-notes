**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, C4.

## What you need to know

A transformation matrix $M$ moves points in the plane. Some points or lines are left in place, and AQA asks you to find them.

- An **invariant point** (also called a **fixed point**) is a point that does not move: $M\mathbf{x}=\mathbf{x}$, where $\mathbf{x}=\begin{pmatrix}x\\y\end{pmatrix}$ is the position vector.
- An **invariant line** is a line that maps onto itself as a whole: every point on the line is sent to another point on the same line. The points of the line are not usually fixed one by one.

**Analogy:** a spinning globe is a rotation. The North and South poles are invariant points (they never move). The equator is an invariant line: points on it stay on the equator, but each one travels round it. A line through both poles is also invariant as a set when the spin axis is that line, and every point on that axis is fixed.

### 1. Finding invariant (fixed) points

1. Write $M\mathbf{x}=\mathbf{x}$ as $(M-I)\mathbf{x}=\mathbf{0}$, where $I=\begin{pmatrix}1&0\\0&1\end{pmatrix}$ is the identity matrix.
2. Compute $M-I$ by subtracting $1$ from each diagonal entry.
3. If $\det(M-I)\ne0$, the only solution is $\mathbf{x}=\mathbf{0}$: the only invariant point is the origin.
4. If $\det(M-I)=0$, solve the two equations of $(M-I)\mathbf{x}=\mathbf{0}$. This normally gives a line of fixed points through the origin, written as $y=mx$ or $ax+by=0$.
5. Special case: if $M=I$, every point of the plane is fixed.

For example, with $M=\begin{pmatrix}2&0\\0&1\end{pmatrix}$, $M-I=\begin{pmatrix}1&0\\0&0\end{pmatrix}$, so $x=0$ and the whole $y$-axis consists of fixed points.

### 2. Testing a line for invariance

To test a line, take a **general point** on it, apply $M$, and check whether the image always lies on the same line.

**Case A: a line through the origin, $y=mx$** (or a vertical line $x=0$).

A point on the line is $\mathbf{x}=t\begin{pmatrix}1\\m\end{pmatrix}$, where $t$ is any real number. The direction vector is $\mathbf{d}=\begin{pmatrix}1\\m\end{pmatrix}$. Then
$$M(t\mathbf{d})=t(M\mathbf{d}).$$
So the line is invariant exactly when $M\mathbf{d}=\lambda\mathbf{d}$ for some real number $\lambda$: that is, when $\mathbf{d}$ is an **eigenvector** of $M$ with a real **eigenvalue** $\lambda$. If $\lambda=1$, every point of the line is fixed; if $\lambda\ne1$, points move along the line by a factor $\lambda$.

For a line through the origin with equation $y=mx$:
1. Write $\mathbf{d}=\begin{pmatrix}1\\m\end{pmatrix}$ and compute $M\mathbf{d}$.
2. Require $M\mathbf{d}=\lambda\mathbf{d}$, which means the two components of $M\mathbf{d}$ have ratio $m$.
3. Equivalently solve $\det(M-\lambda I)=0$ for the real eigenvalues $\lambda$; each real $\lambda$ gives a direction $\mathbf{d}$ from $(M-\lambda I)\mathbf{d}=\mathbf{0}$.
4. If neither eigenvalue is real (a rotation without a stretch), no line through the origin is invariant.

**Case B: a general line $y=mx+c$ with $c\ne0$.**

1. Take a general point $(x,\ mx+c)$ on the line and apply $M$ to get an image point $(X,Y)$.
2. Require the image to satisfy the **same** equation: $Y=mX+c$, for **every** $x$.
3. Simplify to a polynomial in $x$ equal to zero for all $x$. All coefficients must be zero: this gives equations for $m$ and $c$.
4. Accept $(m,c)$ only if the equations are consistent for every $x$.
5. Remember to check vertical lines $x=a$ separately: applying $M$ to $(a,\ y)$ must give an image with first coordinate $a$ for every $y$. Usually a vertical line is invariant only for particular transformations (for example reflection in a horizontal line, or a stretch parallel to the $y$-axis).

### 3. Standard results worth knowing

1. **Rotation** about the origin by $\theta$ with $0<\theta<2\pi$, $\theta\ne\pi$: only the origin is fixed, and there are no invariant lines (the eigenvalues $\cos\theta\pm i\sin\theta$ are not real). For $\theta=\pi$, only the origin is fixed, and every line through the origin is invariant (a half-turn sends each line to itself).
2. **Reflection** in a line $L$ through the origin: every point of $L$ is fixed (eigenvalue $1$), and every line perpendicular to $L$ is invariant as a set (eigenvalue $-1$, points are reflected across $L$ within that perpendicular line).
3. **Enlargement** with scale factor $k\ne0$, $k\ne1$: only the origin is fixed, and every line through the origin is invariant (eigenvalue $k$).
4. **Stretch** parallel to the $x$-axis, factor $a$ with $a\ne1$: matrix $\begin{pmatrix}a&0\\0&1\end{pmatrix}$. The $y$-axis is fixed point by point, and every horizontal line $y=c$ is invariant as a set.
5. **Shear** parallel to the $x$-axis, factor $k\ne0$: matrix $\begin{pmatrix}1&k\\0&1\end{pmatrix}$. The $x$-axis is fixed point by point, and every horizontal line $y=c$ is invariant as a set. There are no other invariant lines.
6. **Invariant lines through the origin and eigenvalues:** the invariant directions are exactly the eigenvectors for real eigenvalues (C10 covers eigenvalues in detail).

## Key terms

| Term | Meaning |
| --- | --- |
| Invariant point (fixed point) | A point that maps to itself: $M\mathbf{x}=\mathbf{x}$ |
| Invariant line | A line that maps onto itself as a whole: every image point of the line lies on the same line |
| Pointwise invariant line | An invariant line on which every point is fixed: $M\mathbf{x}=\mathbf{x}$ for every point on the line |
| Identity matrix $I$ | The matrix $\begin{pmatrix}1&0\\0&1\end{pmatrix}$, which leaves every point unchanged |
| Matrix $M-I$ | The matrix used to find fixed points: its diagonal entries are each reduced by $1$ |
| Eigenvector | A non-zero direction $\mathbf{d}$ with $M\mathbf{d}=\lambda\mathbf{d}$ for some number $\lambda$ |
| Eigenvalue | The number $\lambda$ in $M\mathbf{d}=\lambda\mathbf{d}$; real eigenvalues give invariant lines through the origin |
| General point | A point written with a parameter, such as $(x,\ mx+c)$, that stands for every point on a line |
| Setwise invariance | The line as a set is preserved even though individual points move along it |
| Orientation | Whether a transformation preserves ($\det>0$) or reverses ($\det<0$) the direction round a shape |
| Singular matrix | A matrix with determinant $0$; here it produces a line of fixed points when $\det(M-I)=0$ |
| Half-turn | A rotation by $180^\circ$ about the origin, with matrix $\begin{pmatrix}-1&0\\0&-1\end{pmatrix}$ |

## Worked examples

### Example 1 (4 marks)

$M=\begin{pmatrix}3&1\\0&1\end{pmatrix}$.

(a) Find the invariant points. (b) Find all the invariant lines through the origin, and state which of them are pointwise invariant.

**Solution**

(a)
1. $M-I=\begin{pmatrix}2&1\\0&0\end{pmatrix}$, so $(M-I)\mathbf{x}=\mathbf{0}$ gives $2x+y=0$ and no further equation (M1).
2. $\det(M-I)=2\cdot0-1\cdot0=0$, so there are infinitely many fixed points: the line $y=-2x$ (A1).

(b)
1. Solve $\det(M-\lambda I)=0$: $\begin{vmatrix}3-\lambda&1\\0&1-\lambda\end{vmatrix}=(3-\lambda)(1-\lambda)=0$, so $\lambda=3$ or $\lambda=1$ (M1).
2. For $\lambda=3$: $\begin{pmatrix}0&1\\0&-2\end{pmatrix}\mathbf{d}=\mathbf{0}$ gives $d_y=0$, so $\mathbf{d}=\begin{pmatrix}1\\0\end{pmatrix}$: the line $y=0$ (the $x$-axis). Here $\lambda\ne1$, so points move along the line, not fixed.
3. For $\lambda=1$: $\begin{pmatrix}2&1\\0&0\end{pmatrix}\mathbf{d}=\mathbf{0}$ gives $2d_x+d_y=0$, so $\mathbf{d}=\begin{pmatrix}1\\-2\end{pmatrix}$: the line $y=-2x$, the same line as in (a), fixed point by point (A1).

### Example 2 (4 marks)

For the shear $S=\begin{pmatrix}1&2\\0&1\end{pmatrix}$, find the invariant points and all invariant lines of the form $y=mx+c$.

**Solution**

1. $S-I=\begin{pmatrix}0&2\\0&0\end{pmatrix}$, so $2y=0$, giving the fixed line $y=0$, the $x$-axis (M1, A1).
2. Apply $S$ to a general point $(x,\ mx+c)$ on $y=mx+c$:
   $$S\begin{pmatrix}x\\mx+c\end{pmatrix}=\begin{pmatrix}x+2(mx+c)\\mx+c\end{pmatrix}.$$
   So $X=x+2mx+2c$ and $Y=mx+c$ (M1).
3. Require $Y=mX+c$:
   $$mx+c=m(x+2mx+2c)+c=mx+2m^2x+2mc+c.$$
4. Cancel $mx+c$ from both sides: $2m^2x+2mc=0$ for all $x$. So $2m^2=0$, giving $m=0$, and then $2mc=0$ is satisfied for every $c$ (A1).
5. So the invariant lines are $y=c$ for every constant $c$: all horizontal lines. The $x$-axis ($c=0$) is fixed point by point; the other horizontal lines are invariant as sets, with points sliding along them.

### Example 3 (5 marks)

$F=\begin{pmatrix}0&1\\1&0\end{pmatrix}$ is reflection in the line $y=x$. Find its invariant points and all its invariant lines.

**Solution**

1. Fixed points: $F-I=\begin{pmatrix}-1&1\\1&-1\end{pmatrix}$, so $-x+y=0$ and $x-y=0$, both giving $y=x$. The mirror line $y=x$ is fixed point by point (M1, A1).
2. Lines of the form $y=mx+c$: image of $(x,\ mx+c)$ is $(X,Y)=(mx+c,\ x)$ (M1).
3. Require $Y=mX+c$: $x=m(mx+c)+c=m^2x+mc+c$.
4. Compare coefficients: $m^2=1$ and $mc+c=0$, that is $c(m+1)=0$ (M1).
5. If $m=1$: $2c=0$, so $c=0$, giving $y=x$ (already found).
6. If $m=-1$: $c\cdot0=0$ for every $c$, giving $y=-x+c$ for every $c$. These are the lines perpendicular to the mirror line, each mapped onto itself with the two sides swapped (A1).
7. Vertical lines $x=a$: $F\begin{pmatrix}a\\y\end{pmatrix}=\begin{pmatrix}y\\a\end{pmatrix}$ has first coordinate $y$, not $a$ for every $y$, so no vertical line is invariant.

### Example 4 (5 marks)

$R=\begin{pmatrix}0&-1\\1&0\end{pmatrix}$ is a rotation by $90^\circ$ about the origin. Show that the only invariant point is the origin and that there are no invariant lines.

**Solution**

1. $R-I=\begin{pmatrix}-1&-1\\1&-1\end{pmatrix}$; $\det(R-I)=(-1)(-1)-(-1)(1)=1+1=2\ne0$, so $(R-I)\mathbf{x}=\mathbf{0}$ has only $\mathbf{x}=\mathbf{0}$ (M1, A1).
2. For an invariant line through the origin, the direction $\mathbf{d}$ needs $R\mathbf{d}=\lambda\mathbf{d}$, so $\det(R-\lambda I)=0$. Here $\det(R-\lambda I)=\begin{vmatrix}-\lambda&-1\\1&-\lambda\end{vmatrix}=\lambda^2+1$, which gives $\lambda^2=-1$: the roots are $i$ and $-i$, not real, so there is no real invariant direction (M1, A1).
3. Since every point except the origin moves to a point on a line at $90^\circ$ to it, no line is mapped onto itself (A1).

## Exam technique and mark-scheme wording

- "**Find the invariant points**": state $(M-I)\mathbf{x}=\mathbf{0}$ or write $M\mathbf{x}=\mathbf{x}$ (M1), then either quote det$(M-I)\ne0$ so "origin only" or solve and give the line equation (A1). Never just write the answer without the matrix equation.
- "**Find the invariant lines**": a line through the origin can be found from eigenvectors, or by writing $\mathbf{d}=\begin{pmatrix}1\\m\end{pmatrix}$, computing $M\mathbf{d}$ and comparing ratios. A general line needs the general-point substitution and "for all $x$", then equating coefficients. The phrase "for all $x$" earns the reasoning mark.
- "**Show that $L$ is invariant**": substitute a general point of $L$, apply $M$, and show the image satisfies the equation of $L$. Show the algebra, not just an example point.
- "**Describe all invariant lines**": include every family (for example $y=-x+c$ for all $c$, not one line), and state separately any vertical invariant lines.
- "**State** which points are fixed" vs "**invariant as a set**": if the question says pointwise, you need $M\mathbf{x}=\mathbf{x}$; if it says invariant line, $M\mathbf{x}$ must lie on the line but need not equal $\mathbf{x}$.
- AO2 marks often ask you to link invariance to eigenvalues: "the line is invariant because $\begin{pmatrix}1\\-2\end{pmatrix}$ is an eigenvector with eigenvalue $1$". That wording scores the reasoning mark.

## Common examiner mistakes

1. **Assuming an invariant line is pointwise fixed.** An invariant line maps onto itself as a set; a rotation maps the whole plane and has invariant lines only in special cases. Only eigenvalue $1$ gives pointwise fixed points.
2. **Solving $M\mathbf{x}=\mathbf{0}$ instead of $(M-I)\mathbf{x}=\mathbf{0}$.** The fixed-point equation is $M\mathbf{x}=\mathbf{x}$, that is $(M-I)\mathbf{x}=\mathbf{0}$. Remember to subtract $1$ from each diagonal entry.
3. **Concluding "only the origin" without checking $\det(M-I)$.** If $\det(M-I)=0$ there is a whole line of fixed points, so you lose the accuracy mark.
4. **Testing one example point instead of a general point.** One point staying on the line does not prove invariance; substitute $(x,\ mx+c)$ and require the equation to hold for all $x$.
5. **Forgetting vertical lines.** The form $y=mx+c$ misses lines $x=a$; test them separately when the question asks for all invariant lines.
6. **Missing the whole family $y=mx+c$.** For a reflection, every line perpendicular to the mirror line is invariant, with any value of $c$. Give the family, not one member.
7. **Using non-real eigenvalues.** If $\det(M-\lambda I)=0$ has only complex roots (as for a rotation), say so and conclude that there are no invariant lines through the origin.
8. **Mixing up "the line through the origin with direction $\mathbf{d}$" and "the point $\mathbf{d}$".** Eigenvectors give directions, so the invariant set is the whole line $t\mathbf{d}$, not a single point.

## Self-check quiz

1. Find the invariant points of $M=\begin{pmatrix}5&0\\0&-1\end{pmatrix}$.
2. For $S=\begin{pmatrix}1&3\\0&1\end{pmatrix}$, state the invariant line that is fixed point by point.
3. $M=\begin{pmatrix}2&0\\0&1\end{pmatrix}$ is a stretch parallel to the $x$-axis. Find (a) the invariant points and (b) all invariant lines of the form $y=mx+c$. Is there also an invariant vertical line?
4. $F=\begin{pmatrix}0&-1\\-1&0\end{pmatrix}$ is reflection in the line $y=-x$. State the pointwise invariant line and one line that is invariant as a set but not pointwise fixed.
5. Show that the line $y=x/2$ is invariant under $M=\begin{pmatrix}4&2\\1&3\end{pmatrix}$ by using a general point on the line.
6. $R$ is a rotation about the origin by $60^\circ$. State its invariant points and its invariant lines.
7. A matrix maps $(x,\ -x+4)$ to $(-x+4,\ x)$. Show that the line $y=-x+4$ is invariant, and state the transformation.
8. Find the invariant points and all invariant lines of $F=\begin{pmatrix}1&0\\0&-1\end{pmatrix}$ (reflection in the $x$-axis). Include any vertical invariant lines.

```youtube
id: d5UOeBHG7-I
title: A-Level Further Maths: C4-01 Invariance: Invariant Points and Invariant Lines
channel: TLMaths
```

## Self-check answers

1. $M-I=\begin{pmatrix}4&0\\0&-2\end{pmatrix}$, $\det(M-I)=-8\ne0$, so the only invariant point is the origin $(0,0)$ (M1, A1).
2. $S-I=\begin{pmatrix}0&3\\0&0\end{pmatrix}$ gives $3y=0$, so $y=0$, the $x$-axis, is fixed point by point (A1).
3. (a) $M-I=\begin{pmatrix}1&0\\0&0\end{pmatrix}$ gives $x=0$: every point of the $y$-axis is fixed. (b) General point $(x,\ mx+c)\mapsto(2x,\ mx+c)$; require $mx+c=m(2x)+c$, so $mx=2mx$ for all $x$, giving $m=0$. Invariant lines are $y=c$ (all horizontal lines). (c) Vertical line $x=a$: $(a,\ y)\mapsto(2a,\ y)$, which lies on $x=a$ only if $2a=a$, so $a=0$: the $y$-axis is the only invariant vertical line and it is fixed point by point (M1, A1, A1).
4. Fixed points: $F-I=\begin{pmatrix}-1&-1\\-1&-1\end{pmatrix}$ gives $x+y=0$, the line $y=-x$, which is pointwise fixed. $F$ is reflection in $y=-x$, so lines perpendicular to it, that is $y=x+c$ for every $c$, are invariant as sets (A1, A1). (One such line, e.g. $y=x$, is enough for the second mark.)
5. General point on the line: $(x,\ x/2)$ (M1). Image: $\begin{pmatrix}4&2\\1&3\end{pmatrix}\begin{pmatrix}x\\x/2\end{pmatrix}=\begin{pmatrix}4x+x\\x+\frac32x\end{pmatrix}=\begin{pmatrix}5x\\frac52x\end{pmatrix}$ (M1). Here $Y=\frac52x=\frac12(5x)=\frac12X$, so the image lies on $y=x/2$ for every $x$ (A1). So the line is invariant (its points move along it with factor $5$, a real eigenvalue).
6. Only the origin is fixed: $\det(R-I)=(\cos60^\circ-1)^2+\sin^260^\circ=\left(-\frac12\right)^2+\left(\frac{\sqrt3}{2}\right)^2=\frac14+\frac34=1\ne0$. Eigenvalues $\cos\theta\pm i\sin\theta=\frac12\pm\frac{\sqrt3}{2}i$ are not real, so there are no invariant lines (M1, A1, A1).
7. Image of $(x,\ -x+4)$ is $(X,Y)=(-x+4,\ x)$ (M1). Check $Y=-X+4$: $-(-x+4)+4=x-4+4=x=Y$, true for every $x$, so the line is invariant (A1). The swap $(x,y)\mapsto(y,x)$ is reflection in the line $y=x$; the line $y=-x+4$ is perpendicular to the mirror line, so it is invariant as a set (A1).
8. Fixed points: $F-I=\begin{pmatrix}0&0\\0&-2\end{pmatrix}$ gives $y=0$: the $x$-axis is fixed point by point (A1). Lines $y=mx+c$: $(x,\ mx+c)\mapsto(x,\ -mx-c)$; require $-mx-c=mx+c$, so $-2mx-2c=0$ for all $x$, giving $m=0$, $c=0$: only $y=0$. Vertical lines $x=a$: $(a,\ y)\mapsto(a,\ -y)$, first coordinate stays $a$, so every vertical line $x=a$ is invariant as a set (each point reflects to another point of the same vertical line) (M1, A1, A1).
