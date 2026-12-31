**Specification:** AQA GCSE Mathematics 8300 (Higher tier) · **Sub-point:** A19 Solving simultaneous equations · **Tier:** Higher

## What you need to know

**Simultaneous equations** are two equations with two unknowns that must both be true at the same time. Solving them means finding the pair of values (one for each unknown) that works in **both** equations.

For example, $x + y = 7$ and $x - y = 1$ are solved by $x = 4$ and $y = 3$, because $4 + 3 = 7$ and $4 - 3 = 1$. Both equations are satisfied at the same time.

On a graph, each linear equation is a straight line. The solution is the **point where the two lines cross**. That is why the graphical method gives an approximate answer: you have to read the coordinates off the graph.

At Higher tier you must solve:

- two **linear** simultaneous equations algebraically (elimination or substitution);
- one **linear** and one **quadratic** equation, by substitution;
- simultaneous equations graphically, and give approximate solutions.

### Method 1: Elimination (adding or subtracting)

The idea is to make the coefficients of one unknown the **same** in both equations, then add or subtract the equations to remove that unknown.

Example: solve

$$2x + y = 11 \qquad 3x - y = 4$$

The $y$ terms are $+y$ and $-y$. Adding the two equations removes $y$:

$$5x = 15 \quad\Rightarrow\quad x = 3$$

Substitute $x = 3$ into the first equation: $2(3) + y = 11$, so $y = 5$. The solution is **$x = 3$, $y = 5$**. Check in the second equation: $3(3) - 5 = 4$. ✓

Rules for choosing add or subtract:

- If the coefficients of one unknown are **the same sign**, **subtract** the equations.
- If the coefficients have **opposite signs**, **add** the equations.

When the coefficients do not match, multiply one or both equations to make them match.

Example: solve

$$3x + 2y = 12 \qquad 2x + 5y = 8$$

Multiply the first equation by $5$ and the second by $2$ to make the $y$ coefficients both $10$:

$$15x + 10y = 60 \qquad 4x + 10y = 16$$

Subtract: $11x = 44$, so $x = 4$. Substitute into $3x + 2y = 12$: $12 + 2y = 12$, so $y = 0$. Solution **$x = 4$, $y = 0$**. Check: $2(4) + 5(0) = 8$. ✓

### Method 2: Substitution

Use substitution when one equation is already written as $y = \ldots$ or $x = \ldots$, or when it is easy to rearrange.

Example: solve $y = 3x - 2$ and $2x + y = 8$. Replace $y$ in the second equation with $3x - 2$:

$$2x + (3x - 2) = 8 \quad\Rightarrow\quad 5x = 10 \quad\Rightarrow\quad x = 2$$

Then $y = 3(2) - 2 = 4$. Solution **$x = 2$, $y = 4$**.

### Method 3: One linear and one quadratic equation

When one equation is linear and the other is quadratic (for example a circle or a parabola), solve by **substituting the linear equation into the quadratic one**. This produces a quadratic equation, which can have **two pairs of solutions**.

Example: solve $y = x + 1$ and $x^2 + y^2 = 25$. Substitute $y = x + 1$ into the quadratic equation:

$$x^2 + (x + 1)^2 = 25$$

Expand the bracket:

$$x^2 + x^2 + 2x + 1 = 25 \quad\Rightarrow\quad 2x^2 + 2x - 24 = 0$$

Divide by $2$:

$$x^2 + x - 12 = 0 \quad\Rightarrow\quad (x + 4)(x - 3) = 0$$

So $x = -4$ or $x = 3$. Use $y = x + 1$ to find the matching $y$-values: when $x = -4$, $y = -3$; when $x = 3$, $y = 4$. The two pairs of solutions are **$(-4, -3)$ and $(3, 4)$**.

### Method 4: Graphically

Draw both graphs accurately and read off the coordinates of the point(s) where they cross. Check the coordinates by substituting them back into both equations. A line and a curve can cross $0$, $1$ or $2$ times. A line that just touches the curve (a tangent) gives one repeated solution.

### How many solutions?

- Two straight lines that are not parallel cross once, so there is exactly one solution.
- Two parallel lines with different intercepts never cross, so there are no solutions.
- Two identical lines cross everywhere, so there are infinitely many solutions.
- A line and a curve can cross $0$, $1$ or $2$ times.

### Checking your answers

Always substitute both values into **both** original equations. The pair must make both equations true.

## Key terms

| Term | Meaning |
| --- | --- |
| Simultaneous equations | Two or more equations that must all be true at the same time |
| Elimination | Adding or subtracting equations to remove one unknown |
| Substitution | Replacing one unknown with an expression from the other equation |
| Linear equation | An equation where each unknown appears only to the first power; its graph is a straight line |
| Quadratic equation | An equation containing an unknown squared; its graph is a curve |
| Coefficient | The number multiplying an unknown, e.g. 3 in $3x$ |
| Intersection point | The point where two graphs cross; the graphical solution |
| Parallel lines | Lines with the same gradient that never meet; no simultaneous solution |
| Consistent equations | Equations that share at least one solution |
| Solution pair | The pair $(x, y)$ that satisfies both equations |

## Worked examples

**Worked example 1 (3 marks).** Solve $3x + 2y = 16$ and $x - y = 2$.

From the second equation, $x = y + 2$. Substitute into the first:

- $3(y + 2) + 2y = 16$ (M1)
- $5y + 6 = 16$, so $5y = 10$ and $y = 2$ (M1)
- $x = y + 2 = 4$, so $x = 4$, $y = 2$ (A1)

Check: $3(4) + 2(2) = 16$ ✓ and $4 - 2 = 2$ ✓.

**Worked example 2 (3 marks).** Solve $4x + 3y = 18$ and $2x - 5y = -4$.

- Multiply the second equation by $2$: $4x - 10y = -8$ (M1)
- Subtract from the first: $3y - (-10y) = 18 - (-8)$, so $13y = 26$ and $y = 2$ (M1)
- $4x + 6 = 18$, so $4x = 12$ and $x = 3$ (A1)

Check: $2(3) - 5(2) = 6 - 10 = -4$ ✓.

**Worked example 3 (4 marks).** Solve $x^2 + y^2 = 25$ and $y = x - 1$.

- Substitute: $x^2 + (x - 1)^2 = 25$ (M1)
- Expand: $x^2 + x^2 - 2x + 1 = 25$, so $2x^2 - 2x - 24 = 0$ and $x^2 - x - 12 = 0$ (M1)
- $(x - 4)(x + 3) = 0$, so $x = 4$ or $x = -3$ (M1)
- $y = x - 1$, so the pairs are $(4, 3)$ and $(-3, -4)$ (A1)

Check: $4^2 + 3^2 = 25$ ✓ and $(-3)^2 + (-4)^2 = 25$ ✓.

**Worked example 4 (2 marks).** The line $y = 2x - 3$ and the curve $y = x^2 - 3$ are drawn on the same axes. How many solutions do the equations have?

Set the expressions equal: $x^2 - 3 = 2x - 3$, so $x^2 = 2x$ and $x(x - 2) = 0$. This gives $x = 0$ or $x = 2$, so the graphs meet at **two points**: $(0, -3)$ and $(2, 1)$. There are two solutions (B1 for $x(x - 2) = 0$, B1 for two solutions).

## Exam technique and mark-scheme wording

- **"Solve the simultaneous equations"** means find the values of **both** unknowns. Write the answer clearly, for example $x = 3$, $y = 5$, or as the pair $(3, 5)$.
- You must give **both** values. One correct unknown without the other usually loses the final accuracy mark.
- **Elimination:** show the multiplication and the addition or subtraction. The method mark (M1) is for a correct elimination step; the accuracy mark (A1) is for both values correct.
- **Substitution:** write the substitution in brackets, for example $x^2 + (x - 1)^2 = 25$, so the examiner can see the method (M1).
- **Linear and quadratic:** expect **two pairs** of solutions. Find both $x$-values and both matching $y$-values. Missing a pair loses marks.
- If one equation is not in the form $y = \ldots$, rearrange it first, for example $2x + y = 7 \Rightarrow y = 7 - 2x$.
- **Graphical solution:** read the coordinates of the intersection point and give them as $x = \ldots$, $y = \ldots$. Check by substitution.
- Always **check** by substituting the pair into both original equations — it only takes a few seconds.
- **"Show that..."**: substitute the given pair into both equations and simplify to show that both sides are equal.
- **Word problems:** define the variables, write two equations from the information, solve, then answer in the context of the question with units.

## Common examiner mistakes

- **Finding only one unknown.** Find $x$ and then substitute back to find $y$; both are needed for the answer.
- **Giving only one solution pair for a linear/quadratic system.** The quadratic usually gives two $x$-values, so there are two pairs.
- **Sign errors when subtracting equations.** Subtract every term, including the signs: $18 - (-8) = 26$, not $10$.
- **Forgetting to substitute back.** After finding one unknown, always use the simpler equation to find the other.
- **Only scaling part of an equation.** When you multiply an equation by a number, multiply every term, including the constant on the right.
- **Assuming two lines always cross.** Parallel lines with different intercepts have no solution.
- **Not rearranging correctly before substituting.** From $2x + y = 7$, $y = 7 - 2x$, not $y = 2x - 7$.
- **Reading a graph too roughly.** Read the coordinates carefully and check by substitution.
- **Stopping at $x$ in a word problem.** Re-read the question to see what it asks for, for example the length or the cost.

## Self-check quiz

1. Solve $2x + y = 10$ and $x - y = 2$.
2. Solve $3x + 2y = 16$ and $5x - 2y = 8$.
3. Solve $x + 2y = 7$ and $3x - y = 7$.
4. Solve $y = x + 1$ and $y = 2x - 3$.
5. Solve $y = x$ and $x^2 + y^2 = 8$.
6. Solve $y = x + 2$ and $x^2 + y^2 = 10$.
7. Two straight lines with the same gradient but different $y$-intercepts are drawn. How many solutions do their equations have? Explain.
8. The curve $y = x^2 - 4x + 7$ and the line $y = 3$ meet at one point. How many solutions does $x^2 - 4x + 7 = 3$ have? Explain.

```youtube
id: kVhABlRQOGc
title: Simultaneous Equations - GCSE Maths
channel: 1st Class Maths
```

```youtube
id: FrECUQpaa80
title: Solving Simultaneous Equations by Substitution - Corbettmaths
channel: corbettmaths
```

## Self-check answers

1. Add: $3x = 12$ (M1), so $x = 4$. Then $4 - y = 2$, so $y = 2$ (A1).
2. Add: $8x = 24$ (M1), so $x = 3$. Then $9 + 2y = 16$, so $2y = 7$ and $y = 3.5$ (A1).
3. Multiply the second equation by $2$: $6x - 2y = 14$ (M1). Add to the first: $7x = 21$, so $x = 3$. Then $3 + 2y = 7$, so $y = 2$ (A1).
4. $x + 1 = 2x - 3$ (M1), so $x = 4$. Then $y = 5$ (A1).
5. $x^2 + x^2 = 8$ (M1), so $2x^2 = 8$ and $x^2 = 4$, giving $x = \pm 2$ (M1). The pairs are $(2, 2)$ and $(-2, -2)$ (A1).
6. $x^2 + (x + 2)^2 = 10$ (M1), so $2x^2 + 4x - 6 = 0$ and $x^2 + 2x - 3 = 0$ (M1). $(x + 3)(x - 1) = 0$, so $x = -3$ or $x = 1$ (M1). The pairs are $(-3, -1)$ and $(1, 3)$ (A1).
7. They are parallel, so they never meet. There are no solutions (B1).
8. $x^2 - 4x + 7 = 3$ gives $x^2 - 4x + 4 = 0$ (M1), so $(x - 2)^2 = 0$ and $x = 2$. One repeated solution, because the line is a tangent to the curve (A1).
