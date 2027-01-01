**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, C3.

## What you need to know

A **linear transformation** of the plane moves every point $(x,y)$ so that the origin stays fixed and straight lines through the origin stay straight. Every such transformation can be written with a matrix. A $2\times2$ matrix $M$ acts on a position vector $\mathbf{x}=\begin{pmatrix}x\\y\end{pmatrix}$ and produces the image point $M\mathbf{x}$.

**Analogy:** a matrix is a set of two "delivery instructions". The first column tells you where $(1,0)$ goes, and the second column tells you where $(0,1)$ goes. Once you know those two deliveries, you know where every point goes.

### 1. Reading a matrix from the unit square

Let $\mathbf{e}_1=\begin{pmatrix}1\\0\end{pmatrix}$ and $\mathbf{e}_2=\begin{pmatrix}0\\1\end{pmatrix}$.

1. $M\mathbf{e}_1$ is the **first column** of $M$: this is the image of $(1,0)$.
2. $M\mathbf{e}_2$ is the **second column** of $M$: this is the image of $(0,1)$.
3. The unit square with corners $(0,0),(1,0),(1,1),(0,1)$ maps to the parallelogram with corners $\mathbf{0}$, $M\mathbf{e}_1$, $M\mathbf{e}_1+M\mathbf{e}_2$, $M\mathbf{e}_2$.
4. Any point $x\mathbf{e}_1+y\mathbf{e}_2$ maps to $xM\mathbf{e}_1+yM\mathbf{e}_2$, so the two images give the whole picture.

To find a matrix from a description, write down where $(1,0)$ and $(0,1)$ go and put those two vectors in the columns.

### 2. Standard matrices in 2D

Let $\theta$ be an angle, measured anticlockwise.

| Transformation | Matrix | Image of $(x,y)$ |
| --- | --- | --- |
| Rotation anticlockwise about the origin by $\theta$ | $\begin{pmatrix}\cos\theta&-\sin\theta\\sin\theta&\cos\theta\end{pmatrix}$ | $(x\cos\theta-y\sin\theta,\ x\sin\theta+y\cos\theta)$ |
| Reflection in the $x$-axis | $\begin{pmatrix}1&0\\0&-1\end{pmatrix}$ | $(x,-y)$ |
| Reflection in the $y$-axis | $\begin{pmatrix}-1&0\\0&1\end{pmatrix}$ | $(-x,y)$ |
| Reflection in the line $y=x$ | $\begin{pmatrix}0&1\\1&0\end{pmatrix}$ | $(y,x)$ |
| Reflection in the line $y=-x$ | $\begin{pmatrix}0&-1\\-1&0\end{pmatrix}$ | $(-y,-x)$ |
| Enlargement, centre the origin, scale factor $k$ | $\begin{pmatrix}k&0\\0&k\end{pmatrix}$ | $(kx,ky)$ |
| Stretch, factor $a$ parallel to the $x$-axis | $\begin{pmatrix}a&0\\0&1\end{pmatrix}$ | $(ax,y)$ |
| Stretch, factor $b$ parallel to the $y$-axis | $\begin{pmatrix}1&0\\0&b\end{pmatrix}$ | $(x,by)$ |
| Shear parallel to the $x$-axis, factor $k$ | $\begin{pmatrix}1&k\\0&1\end{pmatrix}$ | $(x+ky,y)$ |
| Shear parallel to the $y$-axis, factor $k$ | $\begin{pmatrix}1&0\\k&1\end{pmatrix}$ | $(x,y+kx)$ |

### 3. Where the rotation matrix comes from

1. $(1,0)$ rotates anticlockwise to $(\cos\theta,\sin\theta)$, so column 1 is $\begin{pmatrix}\cos\theta\\sin\theta\end{pmatrix}$.
2. $(0,1)$ rotates anticlockwise to $(-\sin\theta,\cos\theta)$, so column 2 is $\begin{pmatrix}-\sin\theta\\cos\theta\end{pmatrix}$.
3. Putting the columns side by side gives the rotation matrix in the table.

A rotation by $90^\circ$ anticlockwise has $\cos90^\circ=0$, $\sin90^\circ=1$, so $R=\begin{pmatrix}0&-1\\1&0\end{pmatrix}$ and $(x,y)\mapsto(-y,x)$.

### 4. Successive transformations: reverse the order

Suppose transformation $A$ acts first and transformation $B$ acts second. The combined image of $\mathbf{x}$ is $B(A\mathbf{x})=(BA)\mathbf{x}$, so the combined matrix is $BA$. **The matrix nearest the vector acts first.**

1. Write each transformation as a matrix.
2. Put them in the reverse order to the words: "do $A$, then $B$" gives $BA$.
3. Multiply the matrices.
4. Apply the combined matrix to the point.

### 5. Determinant, area and inverse

For $M=\begin{pmatrix}a&b\\c&d\end{pmatrix}$, the determinant is $\det M=ad-bc$.

1. $\lvert \det M\rvert$ is the **area scale factor**: the unit square maps to a parallelogram with area $\lvert \det M\rvert$.
2. A negative determinant means the orientation is reversed (a reflection is one example).
3. If $\det M\ne0$, $M$ is **non-singular**: it has an inverse $M^{-1}=\frac{1}{ad-bc}\begin{pmatrix}d&-b\\-c&a\end{pmatrix}$, and $M^{-1}$ reverses the transformation.
4. If $\det M=0$, $M$ is **singular**: it squashes the plane onto a line, and no inverse exists.

### 6. Transformations in 3D

A $3\times3$ matrix $M$ acts on $\mathbf{x}=\begin{pmatrix}x\\y\\z\end{pmatrix}$. For 7367 you must know reflections in the coordinate planes and rotations about the coordinate axes.

| Transformation | Matrix |
| --- | --- |
| Reflection in the plane $x=0$ | $\begin{pmatrix}-1&0&0\\0&1&0\\0&0&1\end{pmatrix}$ |
| Reflection in the plane $y=0$ | $\begin{pmatrix}1&0&0\\0&-1&0\\0&0&1\end{pmatrix}$ |
| Reflection in the plane $z=0$ | $\begin{pmatrix}1&0&0\\0&1&0\\0&0&-1\end{pmatrix}$ |
| Rotation by $\theta$ about the $z$-axis | $\begin{pmatrix}\cos\theta&-\sin\theta&0\\sin\theta&\cos\theta&0\\0&0&1\end{pmatrix}$ |
| Rotation by $\theta$ about the $x$-axis | $\begin{pmatrix}1&0&0\\0&\cos\theta&-\sin\theta\\0&\sin\theta&\cos\theta\end{pmatrix}$ |
| Rotation by $\theta$ about the $y$-axis | $\begin{pmatrix}\cos\theta&0&\sin\theta\\0&1&0\\-\sin\theta&0&\cos\theta\end{pmatrix}$ |

Read a rotation about an axis from the row and column of the $1$: the axis length is unchanged, and the other two coordinates rotate in the standard $2\times2$ way. The $y$-axis matrix has its signs placed so that the rotation is anticlockwise when viewed from the positive axis towards the origin.

In 3D the $j$th column of $M$ is still the image of the unit vector along the $j$th axis, and $\lvert \det M\rvert$ is the **volume scale factor**.

## Key terms

| Term | Meaning |
| --- | --- |
| Linear transformation | A mapping of points with the origin fixed and straight lines through the origin mapped to straight lines through the origin |
| Position vector | The column vector $\begin{pmatrix}x\\y\end{pmatrix}$ pointing from the origin to the point $(x,y)$ |
| Image | The point $M\mathbf{x}$ that a point $\mathbf{x}$ is moved to |
| Unit square | The square with corners $(0,0),(1,0),(1,1),(0,1)$ |
| Rotation matrix | The matrix $\begin{pmatrix}\cos\theta&-\sin\theta\\sin\theta&\cos\theta\end{pmatrix}$ for an anticlockwise rotation about the origin |
| Reflection | A transformation that turns the plane over, reversing orientation; its determinant is $-1$ |
| Shear | A transformation that slides points parallel to a line by an amount proportional to their distance from that line |
| Stretch | A transformation that multiplies one coordinate by a factor while leaving the other unchanged |
| Enlargement | Multiplication of both coordinates by the same scale factor $k$ about the origin |
| Composite transformation | The single transformation produced by applying two or more transformations in turn |
| Determinant | The number $ad-bc$ for a $2\times2$ matrix; its size gives the area scale factor and its sign gives orientation |
| Singular matrix | A matrix with determinant zero; it has no inverse and collapses the plane onto a line |
| Inverse transformation | The transformation that undoes $M$; its matrix is $M^{-1}$ when $\det M\ne0$ |
| Volume scale factor | $\lvert \det M\rvert$ for a $3\times3$ matrix, the factor by which volumes are multiplied |

## Worked examples

### Example 1 (3 marks)

Find the matrix $F$ for reflection in the line $y=x$, and find the image of the point $(3,-2)$ under $F$.

**Solution**

1. Find the image of $(1,0)$: reflection in $y=x$ swaps coordinates, so $(1,0)\mapsto(0,1)$. This is column 1: $\begin{pmatrix}0\\1\end{pmatrix}$ (M1).
2. Find the image of $(0,1)$: $(0,1)\mapsto(1,0)$. This is column 2: $\begin{pmatrix}1\\0\end{pmatrix}$.
3. So $F=\begin{pmatrix}0&1\\1&0\end{pmatrix}$ (A1).
4. Apply $F$ to $(3,-2)$: $F\begin{pmatrix}3\\-2\end{pmatrix}=\begin{pmatrix}0\cdot3+1\cdot(-2)\\1\cdot3+0\cdot(-2)\end{pmatrix}=\begin{pmatrix}-2\\3\end{pmatrix}$ (A1).

Image is $(-2,3)$. Check: $\det F=0\cdot0-1\cdot1=-1$, orientation reversed, as a reflection should be.

### Example 2 (4 marks)

Transformation $A$ is a rotation by $90^\circ$ anticlockwise about the origin. Transformation $B$ is a reflection in the $x$-axis. Find the matrix for "do $A$, then $B$" and apply it to the point $(2,1)$.

**Solution**

1. Rotation: $A=\begin{pmatrix}0&-1\\1&0\end{pmatrix}$; reflection: $B=\begin{pmatrix}1&0\\0&-1\end{pmatrix}$ (B1).
2. $A$ is applied first, so the composite is $BA$ (M1):
   $$BA=\begin{pmatrix}1&0\\0&-1\end{pmatrix}\begin{pmatrix}0&-1\\1&0\end{pmatrix}=\begin{pmatrix}0&-1\\-1&0\end{pmatrix}.$$
   Row by column: top-left $1\cdot0+0\cdot1=0$, top-right $1\cdot(-1)+0\cdot0=-1$, bottom-left $0\cdot0+(-1)\cdot1=-1$, bottom-right $0\cdot(-1)+(-1)\cdot0=0$ (A1).
3. Apply to $(2,1)$: $\begin{pmatrix}0&-1\\-1&0\end{pmatrix}\begin{pmatrix}2\\1\end{pmatrix}=\begin{pmatrix}-1\\-2\end{pmatrix}$ (A1).

Check in words: $(2,1)$ rotates $90^\circ$ anticlockwise to $(-1,2)$, then reflects in the $x$-axis to $(-1,-2)$.

### Example 3 (4 marks)

A matrix is $S=\begin{pmatrix}1&2\\0&1\end{pmatrix}$. Describe the transformation, find the image of $(3,-1)$, and state the area scale factor and whether $S$ has an inverse.

**Solution**

1. $S$ leaves the first coordinate alone and changes $y$ by nothing in $x$: $S\begin{pmatrix}x\\y\end{pmatrix}=\begin{pmatrix}x+2y\\y\end{pmatrix}$. This is a shear parallel to the $x$-axis with factor $2$ (B1).
2. Image of $(3,-1)$: $\begin{pmatrix}3+2(-1)\\-1\end{pmatrix}=\begin{pmatrix}1\\-1\end{pmatrix}$ (M1, A1).
3. $\det S=1\cdot1-2\cdot0=1$, so the area scale factor is $1$ and $S$ is non-singular, so $S$ has an inverse (A1).

### Example 4 (4 marks)

In 3D, $R$ is a rotation by $90^\circ$ about the $x$-axis. Write down $R$, find the image of $(1,2,3)$ under $R$, and find the image of $(1,2,3)$ under reflection in the plane $z=0$.

**Solution**

1. About the $x$-axis, $\theta=90^\circ$: $\cos\theta=0$, $\sin\theta=1$, so
   $$R=\begin{pmatrix}1&0&0\\0&0&-1\\0&1&0\end{pmatrix}$$
   (B1).
2. $R\begin{pmatrix}1\\2\\3\end{pmatrix}=\begin{pmatrix}1\\0\cdot2-1\cdot3\\1\cdot2+0\cdot3\end{pmatrix}=\begin{pmatrix}1\\-3\\2\end{pmatrix}$ (M1, A1).
3. Reflection in $z=0$ sends $(x,y,z)$ to $(x,y,-z)$, so $(1,2,3)\mapsto(1,2,-3)$ (A1).

Check: the $x$-coordinate stays $1$ under a rotation about the $x$-axis; $\det R=1$, so volume is unchanged.

## Exam technique and mark-scheme wording

- "**Write down** the matrix" or "**State** the matrix": no method marks, you must quote the correct matrix. Learn every matrix in the tables above.
- "**Find** the matrix which represents..." — show where the images of $(1,0)$ and $(0,1)$ go. That earns M1; putting them in the right columns earns A1.
- For two transformations, write the word order and the matrix product: "do $A$ then $B$ gives $BA$". Reversing the order is the most common error, so make the order explicit to earn the method mark.
- "**Describe fully** the transformation" (often on Paper 1 or 2): give the type, the centre, the angle and the direction (e.g. "rotation by $90^\circ$ anticlockwise about the origin"), or the type, axis and factor (e.g. "stretch parallel to the $x$-axis with scale factor $3$"). A description missing the direction or the centre loses a mark.
- Use "determinant" for the signed number and "area scale factor" for $\lvert\det\rvert$. If a question asks for the area of an image, multiply the original area by $\lvert\det M\rvert$; negative area is never accepted.
- In 3D, state the axis or plane explicitly: "rotation by $90^\circ$ about the $x$-axis" or "reflection in the plane $y=0$".
- For inverse questions, quote $M^{-1}=\frac{1}{ad-bc}\begin{pmatrix}d&-b\\-c&a\end{pmatrix}$ and show $\det M$ first (M1), then the inverse (A1).

## Common examiner mistakes

1. **Multiplying in the word order.** "Do $A$, then $B$" gives $BA$, not $AB$. Matrices do not commute in general; reverse the word order.
2. **Reading the matrix by rows instead of columns.** The image of $(1,0)$ is the first column, so $M=\begin{pmatrix}0&1\\1&0\end{pmatrix}$ maps $(1,0)$ to $(0,1)$, not to $(0,1)$ by row reading. Always check with $(1,0)$.
3. **Using the wrong sign for the rotation matrix.** Anticlockwise by $\theta$ is $\begin{pmatrix}\cos\theta&-\sin\theta\\sin\theta&\cos\theta\end{pmatrix}$; a clockwise rotation by $\theta$ is the same matrix with $\sin\theta$ replaced by $-\sin\theta$.
4. **Giving a negative area scale factor.** The area scale factor is $\lvert\det M\rvert$; the sign only tells you orientation is reversed.
5. **Treating a singular matrix as invertible.** If $\det M=0$, no inverse exists and the transformation collapses the plane onto a line.
6. **Forgetting the origin or the direction in a description.** "Rotation by $90^\circ$" is incomplete: say "anticlockwise about the origin". "Reflection" is incomplete: name the line or plane.
7. **Using the wrong axis matrix in 3D.** For a rotation about the $y$-axis, the $1$ sits in the middle of the diagonal and the signs on the $\sin\theta$ terms are the other way round from the $z$-axis case. Check by testing one unit vector.
8. **Mixing up stretch and shear.** A stretch parallel to the $x$-axis multiplies $x$ by a factor; a shear parallel to the $x$-axis adds a multiple of $y$ to $x$ and leaves the area unchanged ($\det=1$).

## Self-check quiz

1. Write down the matrix for reflection in the line $y=-x$.
2. Find the image of $(3,2)$ under a rotation by $90^\circ$ clockwise about the origin.
3. The matrix $\begin{pmatrix}-\frac12&-\frac{\sqrt3}{2}\\frac{\sqrt3}{2}&-\frac12\end{pmatrix}$ represents a rotation about the origin. State the angle and direction.
4. A shear parallel to the $x$-axis maps $(1,0)\mapsto(1,0)$ and $(0,1)\mapsto(3,1)$. Find its matrix and its determinant.
5. Find the area scale factor and the determinant of $M=\begin{pmatrix}2&1\\4&3\end{pmatrix}$.
6. In 3D, write down the matrix for a rotation by $90^\circ$ anticlockwise about the $z$-axis and use it to find the image of $(2,-1,5)$.
7. Do this pair of transformations: reflect in the $x$-axis first, then rotate by $90^\circ$ anticlockwise about the origin. Find the single matrix and the image of $(4,1)$.
8. Explain why $N=\begin{pmatrix}2&4\\1&2\end{pmatrix}$ has no inverse and describe what it does to the plane.

```youtube
id: 7JO1aM4LQ8Y
title: A-Level Further Maths: C3-01 Matrices: Introducing Matrices as Transformations
channel: TLMaths
```

## Self-check answers

1. $(1,0)\mapsto(0,-1)$ and $(0,1)\mapsto(-1,0)$, so the matrix is $\begin{pmatrix}0&-1\\-1&0\end{pmatrix}$ (B1).
2. Clockwise $90^\circ$: $(x,y)\mapsto(y,-x)$, matrix $\begin{pmatrix}0&1\\-1&0\end{pmatrix}$. Image: $\begin{pmatrix}2\\-3\end{pmatrix}$ (A1).
3. Compare with $\begin{pmatrix}\cos\theta&-\sin\theta\\sin\theta&\cos\theta\end{pmatrix}$: $\cos\theta=-\frac12$, $\sin\theta=\frac{\sqrt3}{2}$, so $\theta=120^\circ$, anticlockwise (A1).
4. First column is $\begin{pmatrix}1\\0\end{pmatrix}$, second column is $\begin{pmatrix}3\\1\end{pmatrix}$, so $S=\begin{pmatrix}1&3\\0&1\end{pmatrix}$ and $\det S=1\cdot1-3\cdot0=1$ (M1, A1).
5. $\det=\lvert(2)(3)-(1)(4)\rvert=6-4=2$. Determinant $=2$ and area scale factor $=2$ (M1, A1).
6. $R=\begin{pmatrix}0&-1&0\\1&0&0\\0&0&1\end{pmatrix}$; $R\begin{pmatrix}2\\-1\\5\end{pmatrix}=\begin{pmatrix}1\\2\\5\end{pmatrix}$ (B1, A1).
7. Reflect first: $F=\begin{pmatrix}1&0\\0&-1\end{pmatrix}$; rotation second: $R=\begin{pmatrix}0&-1\\1&0\end{pmatrix}$. Composite $RF=\begin{pmatrix}0&1\\1&0\end{pmatrix}$. Image: $\begin{pmatrix}0&1\\1&0\end{pmatrix}\begin{pmatrix}4\\1\end{pmatrix}=\begin{pmatrix}1\\4\end{pmatrix}$ (M1, A1, A1). Check: $(4,1)\mapsto(4,-1)\mapsto(1,4)$.
8. $\det N=2\cdot2-4\cdot1=0$, so $N$ is singular and has no inverse (M1). Columns are $\begin{pmatrix}2\\1\end{pmatrix}$ and $\begin{pmatrix}4\\2\end{pmatrix}=2\begin{pmatrix}2\\1\end{pmatrix}$, which are parallel, so the unit square maps to a line segment and the whole plane maps onto the line through the origin with direction $\begin{pmatrix}2\\1\end{pmatrix}$ (A1, A1).
