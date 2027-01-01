**Specification:** OCR A Level Mathematics A H240 — 1.02t Solving modulus equations and inequalities graphically (Algebra and functions).

## What you need to know

Equations and inequalities that contain a modulus, such as $|2x-1|=x+2$ or $|x-1|<2$, are solved most safely by sketching the two sides as graphs and reading where they meet (equations) or where one is above the other (inequalities). Use the sketch to see how many answers to expect, then confirm each answer with algebra.

**Analogy:** an inequality with a modulus is like comparing your distance from a town on a straight road with a fixed limit: the answer is a stretch of road (an interval), not a single point. A sketch shows you the stretch at a glance.

### 1. The basic V and the number of solutions

The graph of $y=|ax+b|$ is a V with vertex at $x=-\dfrac{b}{a}$. A horizontal line $y=c$ meets it:

- twice when $c>0$;
- once at the vertex when $c=0$;
- never when $c<0$.

So $|ax+b|=c$ has two solutions if $c>0$, one if $c=0$ and none if $c<0$.

### 2. Solving an equation $|ax+b|=cx+d$ graphically and algebraically

1. Sketch $y=|ax+b|$ (V-shape) and $y=cx+d$ (straight line) on the same axes.
2. Mark each intersection and read the approximate $x$-value to confirm how many solutions there are.
3. Write the two cases for the modulus: $ax+b=cx+d$ and $ax+b=-(cx+d)$.
4. Solve each linear equation.
5. **Check each solution in the original equation.** The second case is only valid when $ax+b\leq 0$, and either case can produce an "extra" root that fails the check.

### 3. Inequalities from the graph

An inequality such as $|ax+b|<c$ asks: for which $x$ is the V **below** the horizontal line $y=c$? For $c>0$, the answer is the single interval between the two intersection points.

| Inequality | Graph reading | Solution ($c>0$) |
| --- | --- | --- |
| $\lvert X\rvert<c$ | V below $y=c$ | $-c<X<c$ |
| $\lvert X\rvert\leq c$ | V on or below $y=c$ | $-c\leq X\leq c$ |
| $\lvert X\rvert>c$ | V above $y=c$ | $X<-c$ or $X>c$ |
| $\lvert X\rvert\geq c$ | V on or above $y=c$ | $X\leq -c$ or $X\geq c$ |

Here $X$ stands for the expression inside the modulus, for example $X=2x-3$.

**Steps for an inequality $|ax+b|<c$:**

1. Solve $ax+b=0$ to find the vertex and sketch the V.
2. Solve the two boundary equations $ax+b=c$ and $ax+b=-c$.
3. From the sketch pick the interval where the V is below (or on) the line, or the two outer intervals where it is above.
4. Write the answer with correct strictness ($<$ excludes the boundary, $\leq$ includes it).

### 4. An inequality with a sloped line

For $|x|<x+2$:

1. The V $y=|x|$ has vertex at the origin; the line $y=x+2$ has intercept $2$ and gradient $1$.
2. The line cuts the right arm where $x=x+2$ (no solution: parallel) and the left arm where $-x=x+2$, giving $x=-1$.
3. The V is below the line for $x>-1$ (check $x=0$: $0<2$ is true).

The answer is $x>-1$. The check shows why: after you solve, substitute a test point in each region.

### 5. Using intervals for tolerance questions

A statement such as "the mass is $500\text{ g}$ to within $5\text{ g}$" is written $|m-500|\leq 5$, which gives $-5\leq m-500\leq 5$, that is $495\leq m\leq 505$. Use the graph of $y=|m-500|$ to see that the acceptable values lie between the two boundary values.

## Key terms

| Term | Meaning |
| --- | --- |
| Modulus inequality | An inequality containing $\lvert\ldots\rvert$, for example $\lvert x-1\rvert<2$ |
| Intersection | A point where two graphs meet; its $x$-value is a boundary of a solution set |
| Strict inequality | Uses $<$ or $>$, so the boundary value is not included |
| Non-strict inequality | Uses $\leq$ or $\geq$, so the boundary value is included |
| Solution set | All values of $x$ that satisfy the inequality |
| Interval notation | Writing a solution set as $-1<x<3$, or $x<-1$ or $x>3$ |
| Boundary point | An $x$-value where the graphs cross, dividing included and excluded regions |
| Vertex | The corner of the V, at the solution of $ax+b=0$ |
| Test point | A convenient value of $x$ used to check which region satisfies an inequality |
| Extra (spurious) root | A value produced by an algebra case that fails the original equation |

## Worked examples

### Example 1: solving a modulus equation (4 marks)

Solve $|2x-1|=x+2$.

1. Case 1: $2x-1=x+2$, so $x=3$ (M1, A1).
2. Case 2: $2x-1=-(x+2)$, so $2x-1=-x-2$, $3x=-1$, $x=-\dfrac{1}{3}$ (A1).
3. Check: at $x=3$, $|6-1|=5$ and $3+2=5$ (valid); at $x=-\dfrac{1}{3}$, $\left|-\dfrac{2}{3}-1\right|=\dfrac{5}{3}$ and $-\dfrac{1}{3}+2=\dfrac{5}{3}$ (valid).
4. Both solutions are correct: $x=3$ and $x=-\dfrac{1}{3}$. The sketch confirms two intersections (1 mark).

### Example 2: solving a modulus inequality (4 marks)

Solve $|x-1|\leq 2$.

1. Solve $x-1=2$: $x=3$; solve $x-1=-2$: $x=-1$ (M1, A1).
2. The V $y=|x-1|$ has vertex at $(1,0)$ and is on or below $y=2$ between the two crossings (M1).
3. Hence $-1\leq x\leq 3$ (A1).

### Example 3: equation with a sloped line on the right (4 marks)

Solve $|3x-2|=x$.

1. Sketch: the V has vertex at $x=\dfrac{2}{3}$ and the line $y=x$ passes through the origin.
2. Case 1: $3x-2=x$, so $2x=2$, $x=1$ (A1).
3. Case 2: $3x-2=-x$, so $4x=2$, $x=\dfrac{1}{2}$ (A1).
4. Check: at $x=1$, $|3-2|=1$ and $x=1$ (valid, since $3x-2>0$); at $x=\dfrac12$, $\left|\dfrac32-2\right|=\dfrac12$ and $x=\dfrac12$ (valid, since $3x-2<0$ at that point). Both are solutions (1 mark for the checks).

### Example 4: a context tolerance (3 marks)

A bolt is acceptable if its diameter $d$ mm lies within $0.2$ mm of $12$ mm. Write an inequality with a modulus and solve it.

1. $\lvert d-12\rvert\leq 0.2$ (M1).
2. $-0.2\leq d-12\leq 0.2$ (M1).
3. Add $12$: $11.8\leq d\leq 12.2$ mm (A1).

## Exam technique and mark-scheme wording

- "**Solve**" an inequality and "**find the set of values**" have the same meaning. Always give the final answer as a set of $x$-values, for example $-1\leq x\leq 3$, not as just two boundary numbers.
- Show the sketch or a clear algebraic statement of the two cases; the sketch earns the reasoning mark and shows how many roots or intervals to expect.
- Keep the correct strictness: if the question has $\leq$, the boundary is included; if it has $<$, the boundary is excluded. A common scheme mark "A1 dependent on correct inequality signs" is lost by using the wrong sign.
- An answer such as "$-1$ and $3$" with no inequality sign loses the accuracy mark for the solution set.
- Check both roots in the original equation and say which case each came from; this earns the check mark and catches extra roots.
- For "**explain**" or "**show**" questions, refer to the graph: "the graph of $y=\lvert x-1\rvert$ is below the line $y=2$ for $-1<x<3$".
- Use the interval notation for unions: "$x<-1$ or $x>3$" (do not write $-1>x>3$).
- If the right-hand side is negative, say at once that there are no solutions, because a modulus is non-negative.

## Common examiner mistakes

1. Reporting the two boundary values and forgetting to write the interval. Correct: give the range, for example $-1\leq x\leq 3$.
2. Using the wrong strictness (writing $<$ when the question had $\leq$). Correct: copy the sign from the question, then apply it to each boundary.
3. Missing the second case when solving $|ax+b|=cx+d$. Correct: solve both $ax+b=cx+d$ and $ax+b=-(cx+d)$.
4. Accepting a root that fails the check after solving the $-(\ )$ case. Correct: substitute every root into the original equation.
5. Writing $-1>x>3$ for "$x<-1$ or $x>3$". Correct: use two separate inequalities joined by "or".
6. Treating $|x|<c$ as $x<c$ only (missing the negative side). Correct: $-c<x<c$.
7. Forgetting the boundary is included for $\leq$: writing $-1<x<3$ when the question was $|x-1|\leq 2$. Correct: $-1\leq x\leq 3$.
8. Trying to solve $|ax+b|=c$ by squaring both sides and introducing spurious solutions without checking. Correct: check any squared equation's roots in the original.

## Self-check quiz

1. Solve $|x-2|=3$.
2. Solve $|x+1|<4$ and write the solution as an interval.
3. Solve $|2x-3|\geq 1$.
4. How many solutions does $|x-5|=-1$ have?
5. Solve $|x|=x$ for real $x$.
6. Solve $|3x+1|=x+3$.
7. Write "the temperature $T$ is within $2^\circ\text{C}$ of $20^\circ\text{C}$" as a modulus inequality and solve it.
8. Explain how a sketch of $y=|x-1|$ and $y=x$ shows the solution of $|x-1|=x$.

```youtube
id: kajCu-FeNvQ
title: A-Level Maths: B7-10 Graphs: Solving Modulus Inequalities
channel: TLMaths
```

## Self-check answers

1. $x-2=3$ or $x-2=-3$, giving $x=5$ or $x=-1$ (M1, A1 each).
2. $-4<x+1<4$, so $-5<x<3$.
3. $2x-3\geq 1$ gives $x\geq 2$; $2x-3\leq -1$ gives $x\leq 1$. Answer: $x\leq 1$ or $x\geq 2$ (1 mark each part).
4. None, since a modulus cannot be negative.
5. For $x\geq 0$, $x=x$ is true; for $x<0$, $-x=x$ gives $x=0$ which is not $<0$. So $x\geq 0$.
6. Case 1: $3x+1=x+3$, so $x=1$ (valid: $4=4$). Case 2: $3x+1=-(x+3)$, so $4x=-4$, $x=-1$ (valid: $|-2|=2=-1+3$). Answers: $x=1$ or $x=-1$.
7. $\lvert T-20\rvert\leq 2$, giving $18\leq T\leq 22$ ($^\circ\text{C}$).
8. The V $y=|x-1|$ has vertex $(1,0)$ and the line $y=x$ passes through the origin; the graphs meet once, on the right arm, where $x-1=x$ has no solution and $-(x-1)=x$ gives $x=\tfrac12$; checking confirms $x=\tfrac12$ is the only solution.
