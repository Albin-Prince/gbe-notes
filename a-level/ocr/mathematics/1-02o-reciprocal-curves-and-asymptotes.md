**Specification:** OCR A Level Mathematics A H240 — 1.02o Reciprocal curves and asymptotes (Algebra and functions).

## What you need to know

A **reciprocal function** has the variable on the bottom of a fraction. The two curves you must be able to sketch are $y=\dfrac{a}{x}$ and $y=\dfrac{a}{x^2}$, where $a$ is a non-zero constant. A line that a curve gets closer and closer to but never meets is called an **asymptote**.

**Analogy:** an asymptote is like the horizon as you walk along a straight road: the road hugs the horizon line but never reaches it. A graph hugs its asymptote for ever without touching or crossing it.

### 1. The graph of $y = \dfrac{a}{x}$

The rule $y=\dfrac{a}{x}$ is undefined when $x=0$, because you cannot divide by zero. So $x=0$ is not in the **domain** (the set of allowed inputs), and the graph is made of two separate pieces called **branches**.

- The **vertical asymptote** is the line $x=0$ (the $y$-axis): as $x$ gets close to $0$, $y$ grows without limit.
- The **horizontal asymptote** is the line $y=0$ (the $x$-axis): as $x\to+\infty$ or $x\to-\infty$, $y\to 0$.
- The curve never crosses either axis, so the **range** (the set of outputs) is $y\neq 0$.
- For $a>0$ the branches lie in the first and third quadrants (top right and bottom left). For $a<0$ they lie in the second and fourth quadrants.

Table of values for $y=\dfrac{2}{x}$:

| $x$ | $0.1$ | $0.5$ | $1$ | $2$ | $4$ | $10$ |
| --- | --- | --- | --- | --- | --- | --- |
| $y$ | $20$ | $4$ | $2$ | $1$ | $0.5$ | $0.2$ |

The points show the pattern: small positive $x$ gives huge positive $y$; large $x$ gives tiny positive $y$. For negative $x$ the same thing happens with negative $y$, giving the mirror-image branch.

**Steps to sketch $y=\dfrac{a}{x}$:**

1. Draw the axes and light dashed lines for the asymptotes $x=0$ and $y=0$.
2. Decide the quadrants from the sign of $a$: $a>0$ gives top-right and bottom-left; $a<0$ gives top-left and bottom-right.
3. Plot two or three points on each branch, for example $(1,a)$ and $(a,1)$ when $a>0$.
4. Draw each branch as a smooth curve that flattens towards the $x$-axis and dives towards the $y$-axis.
5. Label the asymptotes with their equations, $x=0$ and $y=0$.

### 2. The graph of $y = \dfrac{a}{x^2}$

Here the variable is squared, so $x^2>0$ for every $x\neq 0$. That changes the shape in three ways:

- **Both branches are on the same side of the $x$-axis.** For $a>0$ both are above it ($y>0$); for $a<0$ both are below it ($y<0$).
- The graph is **symmetric about the $y$-axis**, because $(-x)^2=x^2$ gives the same $y$. It is an even function.
- Near $x=0$ the curve rises (or falls) faster than $y=\dfrac{a}{x}$, and it still has asymptotes $x=0$ and $y=0$. There is no point where $x=0$, so the $y$-axis is still a vertical asymptote.

Table of values for $y=\dfrac{4}{x^2}$:

| $x$ | $0.5$ | $1$ | $2$ | $4$ | $10$ |
| --- | --- | --- | --- | --- | --- |
| $y$ | $16$ | $4$ | $1$ | $0.25$ | $0.04$ |

**Steps to sketch $y=\dfrac{a}{x^2}$:**

1. Draw the axes and dashed asymptotes $x=0$ and $y=0$.
2. Put both branches on the side of the $x$-axis given by the sign of $a$.
3. Plot two or three points in each half ($x>0$ and $x<0$) to fix the height.
4. Draw two smooth U-like branches that flatten along the $x$-axis and rise along the $y$-axis.
5. Mark the symmetry about the $y$-axis and label the asymptotes.

### 3. Comparing the two graphs

| Feature | $y=\dfrac{a}{x}$ | $y=\dfrac{a}{x^2}$ |
| --- | --- | --- |
| Asymptotes | $x=0$ and $y=0$ | $x=0$ and $y=0$ |
| Domain | $x\neq 0$ | $x\neq 0$ |
| Range | $y\neq 0$ | $y>0$ if $a>0$; $y<0$ if $a<0$ |
| Branches | Opposite quadrants | Same side of the $x$-axis |
| Symmetry | Rotational symmetry about the origin | Mirror symmetry in the $y$-axis |
| Behaviour near $x=0$ | $y$ tends to $+\infty$ or $-\infty$ | both ends head the same way, to $+\infty$ or $-\infty$ |

### 4. Reading equations off these graphs

An equation such as $\dfrac{6}{x}=x$ can be solved by sketching $y=\dfrac{6}{x}$ and $y=x$ and reading the $x$-coordinates of the intersections. Since the branches of $y=\dfrac{a}{x^2}$ never cross the $x$-axis, the equation $\dfrac{a}{x^2}=0$ has no solution, while $\dfrac{a}{x^2}=c$ has two solutions (one positive, one negative) exactly when $a$ and $c$ have the same sign.

## Key terms

| Term | Meaning |
| --- | --- |
| Reciprocal function | A function with the variable in the denominator, such as $y=a/x$ |
| Asymptote | A line the curve approaches but never touches or crosses |
| Vertical asymptote | A line $x=c$ that the curve approaches as $y$ grows without limit |
| Horizontal asymptote | A line $y=d$ that the curve approaches as $x$ tends to plus or minus infinity |
| Domain | The set of allowed input values |
| Range | The set of output values the function can take |
| Branch | One separate piece of a curve that is not joined to the rest |
| Hyperbola | The name for the two-branch shape of $y=a/x$ |
| Symmetry about the $y$-axis | The left and right halves are mirror images, as for $y=a/x^2$ |
| Rotational symmetry about the origin | Turning the graph through $180^\circ$ gives the same graph |
| Undefined | The rule gives no value at that input (here dividing by zero) |
| Constant of proportionality | The number $a$ that fixes the size of a reciprocal or proportional relationship |

## Worked examples

### Example 1: sketching $y=\dfrac{a}{x}$ with a negative constant (3 marks)

Sketch $y=-\dfrac{3}{x}$, showing the asymptotes and one plotted point on each branch.

1. $a=-3<0$, so the branches lie in the second and fourth quadrants (1 mark).
2. Asymptotes are $x=0$ and $y=0$, drawn dashed and labelled (1 mark).
3. Points: $(1,-3)$ in the fourth quadrant and $(-1,3)$ in the second quadrant; smooth curves through them that flatten to the axes (1 mark).

### Example 2: features of a squared reciprocal (4 marks)

The curve is $y=\dfrac{8}{x^2}$. State its asymptotes, symmetry, range and the behaviour as $x\to\pm\infty$.

1. Asymptotes: $x=0$ and $y=0$ (1 mark).
2. Symmetry: mirror symmetry in the $y$-axis because $x^2=(-x)^2$ (1 mark).
3. Range: $y>0$, since $x^2>0$ for $x\neq 0$ and $8>0$ (1 mark).
4. As $x\to\pm\infty$, $y\to 0$ from above; both branches flatten onto the positive $x$-axis without touching it (1 mark).

### Example 3: reciprocal graph meets a line (4 marks)

By sketching $y=\dfrac{6}{x}$ and $y=x+1$ on the same axes, find how many solutions the equation $\dfrac{6}{x}=x+1$ has and state them.

1. Sketch the two branches of $y=\dfrac{6}{x}$ in the first and third quadrants.
2. Sketch the line $y=x+1$; it crosses the $y$-axis at $1$ and has gradient $1$.
3. The line cuts the first-quadrant branch twice; reading off gives intersections at $x=-3$ and $x=2$ (M1).
4. Check: $\dfrac{6}{-3}=-2$ and $-3+1=-2$; $\dfrac{6}{2}=3$ and $2+1=3$, so both are solutions (A1). Two solutions: $x=-3$ and $x=2$ (A1).

## Exam technique and mark-scheme wording

- "**Sketch**" means show the shape and key features: asymptotes as dashed lines labelled $x=0$ and $y=0$, the correct quadrants, and the curve flattening towards the axes. Exact scale is not needed.
- Do **not** let a branch touch or cross an asymptote. A curve drawn crossing an axis loses the shape mark.
- State the asymptote equations, not just "the axes". The expected wording is "$x=0$ is a vertical asymptote and $y=0$ is a horizontal asymptote".
- For "state the domain" write $x\in\mathbb{R},\ x\neq 0$ or simply $x\neq 0$. For range write $y\neq 0$ for $y=a/x$, and $y>0$ (or $y<0$) for $y=a/x^2$.
- You can earn a mark for the reason: "since $x^2>0$, $y$ cannot be $0$ or negative".
- When using graphs to solve an equation, a mark is for the correct number of intersections and another for the $x$-values read off. Verify algebraic answers by substitution; do not accept a reading given to more accuracy than the sketch allows (usually 1 decimal place).

## Common examiner mistakes

1. Drawing a branch so that it touches or crosses the axes. Correct: the axes are asymptotes; the branches get closer but never meet them.
2. Drawing only one branch of $y=a/x$. Correct: there are two branches, in opposite quadrants.
3. Putting both branches of $y=a/x^2$ on opposite sides of the $x$-axis. Correct: $x^2\geq 0$, so both are on the same side (above for $a>0$).
4. Confusing the symmetries: $y=a/x$ has rotational symmetry about the origin, $y=a/x^2$ has mirror symmetry in the $y$-axis.
5. Writing the range as $y\geq 0$ for $y=a/x^2$. Correct: $y=0$ is never reached, so $y>0$.
6. Forgetting that $x=0$ is excluded from the domain. Correct: the function is undefined at $x=0$.
7. Getting the quadrants wrong for a negative $a$. Correct: $y=-a/x$ branches are in the second and fourth quadrants.
8. Solving $\dfrac{a}{x^2}=0$ as if it had a root. Correct: it has no solution because a fraction is zero only when its numerator is zero.

## Self-check quiz

1. State the equations of the two asymptotes of $y=\dfrac{5}{x}$.
2. For $y=-\dfrac{2}{x}$, in which quadrants do the branches lie?
3. State the domain and range of $y=\dfrac{7}{x^2}$.
4. Describe the symmetry of the graph of $y=\dfrac{1}{x}$.
5. As $x\to 0^+$, what happens to $y=\dfrac{1}{x^2}$?
6. Explain why $\dfrac{4}{x}=0$ has no solution.
7. A curve has graph $y=\dfrac{k}{x^2}$ and passes through $(2,3)$. Find $k$ and state the equation of the curve.
8. How many times does the line $y=2$ meet $y=\dfrac{3}{x}$? Explain.

```youtube
id: 0rNOJNW2qGI
title: A-Level Maths: B7-18 [Graphs: Introducing Reciprocal Graphs of the form y = a/x]
channel: TLMaths
```

## Self-check answers

1. $x=0$ and $y=0$ (the axes).
2. Second and fourth quadrants, because $a=-2<0$.
3. Domain $x\neq 0$; range $y>0$ (1 mark each).
4. Rotational symmetry about the origin (order 2): rotating the graph $180^\circ$ about the origin gives the same graph.
5. $y\to+\infty$; the right-hand branch rises without limit beside the $y$-axis.
6. A fraction equals zero only when its numerator is zero; here the numerator is $4\neq 0$. (Also $y=0$ is an asymptote that the graph never touches.)
7. $3=\dfrac{k}{2^2}$ gives $k=12$ (M1); $y=\dfrac{12}{x^2}$ (A1).
8. Twice: $y=2$ crosses the first-quadrant branch at $x=1.5$ and the third-quadrant branch at $x=-1.5$ (1 mark for the two intersections, 1 mark for the reasoning from opposite quadrants).
