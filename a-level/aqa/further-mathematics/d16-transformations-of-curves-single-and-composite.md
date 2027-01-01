**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, D16.

## What you need to know

**Analogy:** A transformation is a recipe that moves a whole drawn curve in one go, like sliding tracing paper (translation), squashing it (stretch), flipping it (reflection) or turning it (rotation and enlargement). To find the new equation or graph, track a few key points and every asymptote through the recipe.

### 1. What a transformation of a curve is

A curve has the equation $y=f(x)$. A **transformation** maps every point $(x,y)$ on the curve to a new point. Three things decide the answer:

1. what the transformation changes in the **formula** (inside or outside the function);
2. the **order** when two or more transformations are applied in turn (a **composite** transformation);
3. what happens to the **key points**: turning points, intercepts and asymptotes.

### 2. Single transformations: the six basic rules

| New equation | Transformation of the graph of $y=f(x)$ |
| --- | --- |
| $y=f(x+a)$ | Translation by $\begin{pmatrix}-a\cr 0\end{pmatrix}$ (left by $a$) |
| $y=f(x)+a$ | Translation by $\begin{pmatrix}0\cr a\end{pmatrix}$ (up by $a$) |
| $y=af(x)$ | Vertical stretch, factor $a$, about the $x$-axis |
| $y=f(ax)$ | Horizontal stretch, factor $\dfrac{1}{a}$, about the $y$-axis |
| $y=-f(x)$ | Reflection in the $x$-axis |
| $y=f(-x)$ | Reflection in the $y$-axis |

Remember: **inside the bracket** acts on $x$ and does the **opposite** of what you expect (left is plus, stretch factor is $1/a$); **outside** acts on $y$ and does what it says.

### 3. Two more single transformations

- **Reflection in the line $y=x$** swaps coordinates: $(x,y)\to(y,x)$. The curve $y=f(x)$ becomes $x=f(y)$, which, when the curve is one-to-one, is the inverse $y=f^{-1}(x)$. A domain restriction on $f$ becomes a range restriction on the image.
- **Reflection in the line $y=-x$** maps $(x,y)\to(-y,-x)$, so $y=f(x)$ becomes $-x=f(-y)$.

### 4. Method: find the new equation step by step

1. Write the new equation with the original formula visible: for example $y=\dfrac{1}{x-3}+2$ is $y=f(x-3)+2$ with $f(x)=\dfrac1x$.
2. Apply the transformations from the functions inside out:
   - start with the basic curve;
   - replace $x$ by $x+a$, $ax$ or $-x$ (the horizontal changes);
   - multiply or add to $y$ (the vertical changes).
3. Track each **key point** $(x,y)$ through the same steps in the same order.
4. Track each **asymptote**: vertical $x=k$ and horizontal $y=k$ lines move with the points on them.
5. Sketch, labelling the new key points and asymptotes.

**Order of composition matters.** For example, mapping $y=f(x)$ to $y=2f(3x-6)+1$:

1. factorise inside: $f(3x-6)=f(3(x-2))$;
2. horizontal stretch, factor $\frac13$, about the $y$-axis: $y=f(3x)$;
3. translate right by $2$: replace $x$ by $x-2$, giving $y=f(3x-6)$;
4. vertical stretch, factor $2$: $y=2f(3x-6)$;
5. translate up by $1$: $y=2f(3x-6)+1$.

The reverse order gives a different curve. To describe a transformation fully, give the type, the factor or vector, and the direction (and for a rotation or enlargement, the angle or scale factor and the centre).

### 5. Shifts of conics as an example

The conic $\dfrac{x^2}{a^2}+\dfrac{y^2}{b^2}=1$ has its centre at the origin. Replacing $x$ by $x-h$ and $y$ by $y-k$ translates it to centre $(h,k)$. The same trick moves the vertex of $y^2=4ax$, the branches of a hyperbola and its asymptotes.

### 6. Matrix transformations

A rotation, enlargement, stretch or shear about the origin can be written as a matrix $M$. To find the image of a curve, find the image of its key points (or invert): if $\begin{pmatrix}X\cr Y\end{pmatrix}=M\begin{pmatrix}x\cr y\end{pmatrix}$, then $\begin{pmatrix}x\cr y\end{pmatrix}=M^{-1}\begin{pmatrix}X\cr Y\end{pmatrix}$; substitute these into the original equation.

For example, rotation by $90^\circ$ anticlockwise about the origin is $M=\begin{pmatrix}0&-1\cr 1&0\end{pmatrix}$: $(X,Y)=(-y,x)$.

## Key terms

| Term | Meaning |
| --- | --- |
| Transformation | A rule moving every point of a curve to a new point |
| Translation | A slide by a vector |
| Stretch | One-direction scale, factor given; centre usually the axis |
| Reflection | Flip in a line |
| Rotation | Turn about a centre, here usually the origin |
| Enlargement | Scale about a centre with a scale factor |
| Composite transformation | Two or more transformations applied in order |
| Image | The resulting curve, points or line after transforming |
| Key point | Turning point, intercept or other point used to fix the new curve |
| Asymptote | Line the curve approaches; move it with the curve |
| Reflection in $y=x$ | Map $(x,y)\to(y,x)$, giving the inverse relation |
| Domain restriction | Set of allowed $x$; after reflection in $y=x$ it becomes a range |
| $f(ax+b)$ | Horizontal transform: stretch factor $1/a$, then translate |
| Matrix transformation | Transformation with $(X,Y)$ from $M(x,y)$ |

## Worked examples

### Example 1: identify and track key points

The curve $y=f(x)$ has a maximum at $(1,4)$ and an asymptote $y=2$. Find the maximum and the asymptote of the image under $y=f(2x-4)+1$.

1. Write $2x-4=2(x-2)$: horizontal stretch, factor $\frac12$, then translate right $2$, then translate up $1$. **(M1)**
2. Maximum $(1,4)$: stretch sends $x$ to $\frac{x}{2}=\frac12$; translate right $2$ gives $2\frac12$; add $1$ to $y$ gives $5$. New maximum $\left(\frac52,5\right)$. **(M1, A1)**
3. Check directly: the maximum is where $2x-4=1$, so $x=\frac52$, and $y=4+1=5$. **(A1)**
4. Asymptote $y=2$ is unchanged by the horizontal stretch and right shift; the $+1$ moves it to $y=3$. **(A1)**

### Example 2: describe the sequence

Describe a sequence of transformations taking $y=\frac1x$ to $y=\frac{2}{x-3}+1$.

1. Write the equation as $y=2f(x-3)+1$ with $f(x)=\frac1x$. **(M1)**
2. Inside the bracket: translate right $3$. Then vertical stretch, factor $2$. Then translate up $1$. **(A1, A1)**
3. Image of the point $(1,1)$ on $y=\frac1x$: right $3$ gives $(4,1)$; stretch by $2$ gives $(4,2)$; up $1$ gives $(4,3)$. Check: $\frac{2}{4-3}+1=3$. **(A1)**
4. Asymptotes: $x=0$ moves to $x=3$ (translation right $3$); $y=0$ moves to $y=1$ (vertical stretch leaves it at $0$; the $+1$ moves it to $1$). **(A1)**
5. Sketch: the graph is a standard $1/x$ shape with branches in the top right and bottom left of the line pair $x=3$, $y=1$.

### Example 3: reflection in $y=x$

The curve $y=(x-1)^2$ is drawn for $x\ge1$. Find the equation of its image under reflection in $y=x$, and state its domain.

1. Reflection in $y=x$ replaces $(x,y)$ by $(y,x)$: $x=(y-1)^2$. **(M1)**
2. Square root: $y-1=\pm\sqrt{x}$, so $y=1\pm\sqrt{x}$. **(A1)**
3. The domain $x\ge1$ of the original curve becomes $y\ge1$ for the image, so take the $+$ sign: $y=1+\sqrt{x}$, with domain $x\ge0$. **(M1, A1)**
4. Check a point: $(2,1)$ on the original maps to $(1,2)$, and $1+\sqrt1=2$. **(A1)**

### Example 4: rotation with a matrix

Find the image of $y=x^2$ under rotation by $90^\circ$ anticlockwise about the origin.

1. Matrix $M=\begin{pmatrix}0&-1\cr 1&0\end{pmatrix}$ gives $X=-y$, $Y=x$. **(M1)**
2. Invert: $x=Y$, $y=-X$. **(M1)**
3. Substitute in $y=x^2$: $-X=Y^2$, so $X=-Y^2$. **(A1)**
4. Check the point $(1,1)$: $(-1,1)$ satisfies $X=-Y^2$. **(A1)**
5. The image is therefore the parabola $X=-Y^2$ in the rotated axes: a sideways parabola opening along the negative $X$-axis.

## Exam technique and mark-scheme wording

- **"Describe fully"** a transformation needs: the **type** (translation, stretch, reflection, rotation, enlargement), the **data** (vector, factor, line, angle and direction, scale factor) and the **centre or axis** if not the origin. For example: "translation by the vector $\begin{pmatrix}3\cr 0\end{pmatrix}$".
- **"Describe a sequence of transformations"**: give the transformations in the order you apply them, and check the order gives the equation asked for.
- For "find the equation of the image", show the substitution $x\mapsto x+a$ etc. and a check with one point. M1 for a correct substitution, A1 for the simplified equation, A1 for the correct domain or range and asymptotes.
- For **stretch**, the factor is $\frac1a$ for $y=f(ax)$; writing "stretch parallel to the $x$-axis, factor $\frac13$" earns the mark; "stretch by $3$" does not.
- When a question gives an asymptote or maximum, the answer must carry the updated value, with the key point's coordinates.
- For reflection in $y=x$, always check the domain restriction; mark schemes require the range condition or the correct sign of the root.
- AO3 questions chain two or three transformations; keep the order explicit in your working.

## Common examiner mistakes

1. Applying $y=f(x+a)$ as a shift to the right by $a$. It is a shift to the **left** by $a$.
2. Calling $y=f(ax)$ a stretch of factor $a$. It is a stretch of factor $\dfrac{1}{a}$.
3. Doing $y=f(ax+b)$ in the wrong order: factorise $ax+b=a\left(x+\frac{b}{a}\right)$, then stretch first and translate second.
4. Moving a maximum or minimum but forgetting to move the asymptote (or the other way round).
5. Reflecting in $y=x$ and keeping the old domain instead of turning it into the new range restriction.
6. Rotating a curve by substituting $(x,y)=(-Y,X)$ the wrong way round. Invert the matrix: $(X,Y)=(-y,x)$ means $x=Y$, $y=-X$.
7. Giving a stretch or rotation without its centre or direction, so the description is incomplete.
8. Losing the negative sign when substituting into $y=x^2$ under rotation: $y=-X$, so $-X=Y^2$.

## Self-check quiz

1. State the transformation taking $y=f(x)$ to $y=f(x+4)$.
2. Describe a sequence of transformations taking $y=f(x)$ to $y=3f(x)-2$.
3. A curve contains the point $(2,5)$. Find its image under $y=f(2x-6)+1$.
4. Curve $C$ has asymptote $y=1$ and passes through $(3,4)$. Find the point and the asymptote on the image under $y=2f(x+1)-3$.
5. The curve $y=(x-1)^2$ for $x\ge1$ is reflected in $y=x$. State the equation and domain of the image.
6. Describe a sequence of transformations taking $y=\frac1x$ to $y=\frac{1}{2x-4}+3$ and state the asymptotes.
7. Find the equation of the image of $y=x^2$ under rotation by $90^\circ$ anticlockwise about the origin.
8. Describe fully the transformation taking the graph of $y=x^2$ to the graph of $y=(x+3)^2-5$.

```youtube
id: 6vDVgsRSUFo
title: A-Level Maths: B9-20 [Graph Transformations: Transforming Graphs via ‘Replacing’]
channel: TLMaths
```

```youtube
id: lokEdLotXT4
title: A-Level Maths: B9-21 Graph Transformations: Combining Transformations - Does the Order Matter?
channel: TLMaths
```

## Self-check answers

1. Translation by the vector $\begin{pmatrix}-4\cr 0\end{pmatrix}$, a shift left by $4$. (A1)
2. Vertical stretch of factor $3$ about the $x$-axis, then a translation by the vector $\begin{pmatrix}0\cr -2\end{pmatrix}$. (A1, A1)
3. $2x-6=2$ gives $x=4$; $y=5+1=6$. The point is $(4,6)$. (M1, A1)
4. $x+1=3$ gives $x=2$; $y=2(4)-3=5$. The point is $(2,5)$ and the asymptote is $y=2(1)-3=-1$. (M1, A1, A1)
5. Swap $x$ and $y$: $x=(y-1)^2$, so $y=1\pm\sqrt{x}$. The condition $y\ge1$ selects $y=1+\sqrt{x}$, for $x\ge0$. (M1, A1, A1)
6. $y=\frac{1}{2(x-2)}+3$: horizontal stretch of factor $\frac12$, translation right by $2$, translation up by $3$. Asymptotes $x=2$ and $y=3$. (M1, A1, A1, A1)
7. $X=-y$, $Y=x$ gives $x=Y$, $y=-X$; then $-X=Y^2$, so $X=-Y^2$. (M1, A1, A1)
8. A single translation by the vector $\begin{pmatrix}-3\cr -5\end{pmatrix}$ (left $3$, down $5$). (A1, A1)
