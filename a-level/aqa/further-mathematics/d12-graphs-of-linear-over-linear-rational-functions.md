**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, D12.

## What you need to know

**Analogy:** a linear-over-linear function is a seesaw with one forbidden plank. Far from the forbidden value of $x$ the two linear parts cancel down to a steady height, and near the forbidden value the seesaw tips to infinity, so the graph is two separate curved branches hugging two dashed guide lines.

### 1. What a linear-over-linear rational function is

A **rational function** is a quotient of two polynomials. The linear-over-linear case is

$$y=\frac{ax+b}{cx+d},\qquad c\ne0,$$

where $a,b,c,d$ are real numbers. Its graph is a **hyperbola** (the shape of $y=\frac1x$, moved and stretched). Two special cases matter:

- If $bc-ad=0$, the numerator is a multiple of the denominator: $ax+b=k(cx+d)$ for $k=\frac ac$, so $y=\frac ac$ for every $x\ne-\frac dc$: the graph is a horizontal line with one point missing (a **hole**).
- If $bc-ad\ne0$, the graph has two branches and two asymptotes, as below.

### 2. Key features, with reasons

1. **Vertical asymptote:** the denominator is zero at $x=-\dfrac dc$. The numerator $a\left(-\frac dc\right)+b=\frac{bc-ad}{c}\ne0$ at that point when $bc-ad\ne0$, so $y\to\pm\infty$ there. Draw the dashed line $x=-\dfrac dc$.
2. **Horizontal asymptote:** divide every term by $x$:

$$y=\frac{a+\frac bx}{c+\frac dx}\to\frac ac\quad\text{as } x\to\pm\infty.$$

So the line $y=\dfrac ac$ is the horizontal asymptote (if $a=0$, it is $y=0$).
3. **Form that shows the asymptotes at once:** divide the numerator by the denominator:

$$\frac{ax+b}{cx+d}=\frac ac+\frac{bc-ad}{c(cx+d)}=\frac ac+\frac{k}{x+\frac dc},\qquad k=\frac{bc-ad}{c^2}.$$

This shows the graph is $y=\dfrac{k}{x}$ translated by $\left(-\dfrac dc,\ \dfrac ac\right)$: a translation only, no reflection, unless $k<0$.
4. **Intercepts:** put $x=0$ for the $y$-intercept $y=\dfrac bd$; put $y=0$ for the $x$-intercept $x=-\dfrac ba$ (when $a\ne0$).
5. **Range:** the equation $y=\frac ac$ has no solution, so the range is all real numbers except $\dfrac ac$: $\left\{y\in\mathbb{R}: y\ne\dfrac ac\right\}$. Every other value is reached once.
6. **No turning points:** a linear-over-linear hyperbola with $bc-ad\ne0$ has no maximum or minimum; it is decreasing on each branch when $bc-ad>0$, increasing when $bc-ad<0$.

### 3. Numbered method for sketching $y=\dfrac{ax+b}{cx+d}$

1. Check $bc-ad$. If $0$, the graph is the line $y=\frac ac$ with a hole at $x=-\frac dc$.
2. Write $y=\dfrac ac+\dfrac{k}{x+\frac dc}$. Draw dashed asymptotes $x=-\dfrac dc$ and $y=\dfrac ac$.
3. Find the intercepts: $(0,\frac bd)$ and $(-\frac ba,0)$ when they exist.
4. Find which way each branch goes: choose one easy value of $x$ on each side of the vertical asymptote and plot the point. If $k>0$ the branches lie in the "top-right" and "bottom-left" positions relative to the asymptote crossing; if $k<0$, the other way.
5. Join with two smooth branches that approach both asymptotes and never touch them. Label the asymptotes, intercepts and the point $\left(-\frac dc,\ \frac ac\right)$ (the centre).

### 4. Solving equations and inequalities with the graph

- **Intersection with a line $y=mx+n$:** solve $\frac{ax+b}{cx+d}=mx+n$. Multiply by $(cx+d)$ and rearrange to a quadratic $mx^2+(n+mc-a)x+(nd-b)=0$. The number of intersections is the number of real roots (discriminant), excluding $x=-\frac dc$.
- **Equation $y=p$ has no solution:** only when $p=\frac ac$ (the horizontal asymptote).
- **Inequality $\frac{ax+b}{cx+d}\ge0$** (or $\le0$): critical values are the zero of the numerator, $x=-\frac ba$, and the zero of the denominator, $x=-\frac dc$. Put them on a number line, test the sign in each of the three intervals (or read the sketch), and remember the denominator may not be zero: the vertical asymptote value is never included.

### 5. Where this leads: higher-degree rational functions (D13)

The same ideas work when the polynomials have degree 2 or more (see D13):

- Factorise the denominator to find **vertical asymptotes**. A factor that cancels with the numerator gives a **hole**, not an asymptote: $\frac{x^2+3x+2}{x^2-1}=\frac{(x+2)(x+1)}{(x-1)(x+1)}=\frac{x+2}{x-1}$ for $x\ne-1$ (hole at $x=-1$), a linear-over-linear hyperbola with asymptotes $x=1$, $y=1$.
- If numerator and denominator have the **same degree**, the horizontal asymptote is $y=\dfrac{\text{leading coefficient of numerator}}{\text{leading coefficient of denominator}}$.
- If the numerator degree is **one more**, divide to get a linear **oblique asymptote**: $\frac{x^2+1}{x-1}=x+1+\frac{2}{x-1}$, so the asymptote is $y=x+1$.
- Stationary points and ranges then come from calculus or quadratic theory, and inequalities are read from the sketch.

## Key terms

| Term | Meaning |
| --- | --- |
| Rational function | A function given as one polynomial divided by another |
| Hyperbola | The curve $y=\frac1x$ and any translation, stretch or reflection of it; two branches |
| Vertical asymptote | The line $x=-\frac dc$: the curve runs to $\pm\infty$ beside it |
| Horizontal asymptote | The line $y=\frac ac$: the height the curve tends towards as $x\to\pm\infty$ |
| Branch | One smooth connected part of the curve between asymptotes |
| Centre of the hyperbola | The point $\left(-\frac dc,\frac ac\right)$ where the asymptotes cross |
| Numerator | The top polynomial $ax+b$; its root gives the $x$-intercept |
| Denominator | The bottom polynomial $cx+d$; its root gives the vertical asymptote |
| Hole | A single missing point on an otherwise constant line, when $bc-ad=0$ |
| Domain | All $x\in\mathbb{R}$ except $x=-\frac dc$ |
| Range | All $y\in\mathbb{R}$ except $y=\frac ac$ |
| Translation | Moving a graph without turning or stretching it; here by $\left(-\frac dc,\frac ac\right)$ |

## Worked examples

### Example 1: sketching a basic hyperbola (7 marks)

Sketch $y=\dfrac{2x+1}{x-1}$, stating the asymptotes, intercepts and range.

1. Vertical asymptote: $x-1=0$ gives $x=1$ (B1).
2. Rewrite: $2x+1=2(x-1)+3$, so $y=2+\dfrac{3}{x-1}$. Hence the horizontal asymptote is $y=2$ (M1, A1).
3. Intercepts: $x=0$ gives $y=\frac{1}{-1}=-1$, point $(0,-1)$. $y=0$ gives $2x+1=0$, $x=-\frac12$, point $\left(-\frac12,0\right)$ (M1, A1).
4. Behaviour: as $x\to1^+$, $\frac{3}{x-1}\to+\infty$ so $y\to+\infty$; as $x\to1^-$, $y\to-\infty$ (M1). One test point: $x=3$ gives $y=2+\frac32=3.5$.
5. Sketch: dashed lines $x=1$ and $y=2$; the right branch passes through $(3,3.5)$ above $y=2$; the left branch passes through $(0,-1)$ and $\left(-\frac12,0\right)$ below $y=2$. Range: $y\in\mathbb{R}$, $y\ne2$ (A1).

### Example 2: intersecting a line (5 marks)

For $y=\dfrac{3x-2}{x+2}$, show that the curve never meets the line $y=x$.

1. Rewrite: $3x-2=3(x+2)-8$, so $y=3-\dfrac{8}{x+2}$. Asymptotes: $x=-2$ and $y=3$ (M1, A1).
2. Set $y=x$: $\dfrac{3x-2}{x+2}=x$. Multiply both sides by $(x+2)$, noting $x\ne-2$ (M1):
$$3x-2=x(x+2)=x^2+2x.$$
3. Rearrange: $x^2-x+2=0$ (M1).
4. Discriminant: $(-1)^2-4(1)(2)=1-8=-7<0$. There are no real roots, so the curve never meets $y=x$ (A1).
5. Check by graph: the curve leaves $(0,-1)$, crosses the axis at $\left(\frac23,0\right)$, and stays below the asymptote $y=3$; the line $y=x$ lies above it for every $x$ except possibly near $x=-2$, where the curve is on the lower branch.

### Example 3: inequality solved from the graph (5 marks)

Solve $\dfrac{2x+5}{x-3}\ge0$.

1. Critical values: numerator zero $x=-\frac52=-2.5$; denominator zero $x=3$ (a vertical asymptote, $x\ne3$) (B1).
2. Sign test on the three intervals: $x=-3$: $\frac{-1}{-6}=+\frac16>0$; $x=0$: $\frac{5}{-3}<0$; $x=4$: $\frac{13}{1}>0$ (M1).
3. So the quotient is positive for $x<-2.5$ and for $x>3$, and equal to $0$ at $x=-2.5$ (M1).
4. Solution: $x\le-\frac52$ or $x>3$ (A1, A1). Check: $y=\frac{2x+5}{x-3}=2+\frac{11}{x-3}$, and the sketch shows the left branch crossing $y=0$ at $x=-2.5$ and the right branch always positive.

### Example 4: finding the range from the equation (3 marks)

Find the range of $y=\dfrac{2x+5}{x-3}$.

1. $y=\dfrac{2x+5}{x-3}$ where $x\ne3$. Rearrange for $x$: $y(x-3)=2x+5$, $xy-3y=2x+5$, $x(y-2)=3y+5$ (M1).
2. So $x=\dfrac{3y+5}{y-2}$. This gives a value of $x$ for every $y$ except $y=2$ (and for $y=2$ it would require $0\times x=11$, impossible) (A1).
3. Range: $\{y\in\mathbb{R}: y\ne2\}$ (A1).

### Example 5: simplifying before sketching (3 marks)

Sketch $y=\dfrac{x^2+3x+2}{x^2-1}$.

1. Factorise: numerator $(x+2)(x+1)$, denominator $(x-1)(x+1)$, so $y=\dfrac{x+2}{x-1}$ for $x\ne-1$ (M1).
2. At $x=1$ the denominator is zero, so $x=1$ is a vertical asymptote. Dividing: $x+2=(x-1)+3$, so $y=1+\dfrac{3}{x-1}$ and $y=1$ is the horizontal asymptote (A1).
3. There is a **hole** at $x=-1$: the cancelled factor. The $y$-value there is $\frac{-1+2}{-1-1}=-\frac12$, so plot an open circle at $(-1,-\frac12)$ (A1).
4. Intercepts of the simplified curve: $(0,-2)$ and $(-2,0)$; the branches sit as in the basic hyperbola with asymptotes $x=1$ and $y=1$.

## Exam technique and mark-scheme wording

- "Sketch" wants: both asymptotes as dashed lines **with equations**, both intercepts with coordinates, the centre noted, and the two branches placed correctly. Method marks are for $y=\frac ac+\frac{k}{x+\frac dc}$ or for correct asymptotes; accuracy marks are for placing the branches on the correct sides.
- "Show that" for asymptotes means showing the rearrangement, not just stating: write $y=\frac ac+\frac{k}{x+\frac dc}$ and say "as $x\to\pm\infty$, the fraction $\to0$, so $y\to\frac ac$".
- For "find the values of $k$ for which the equation has no solution" style questions on $y=\frac{ax+b}{cx+d}=k$, the answer is the value of the horizontal asymptote $k=\frac ac$, and the reason is that $k(x+\frac dc)=\dots$ gives $0\times x=$ non-zero.
- For intersection questions say "multiply by the denominator, $x\ne-\frac dc$", form the quadratic, and use the discriminant; if the discriminant is negative write "no real roots, so no intersection" (A1, A1).
- Inequality answers need the asymptote value excluded: write $x\le-\frac52$ or $x>3$, never $x\ge3$.
- "Describe the transformation" questions: the graph is a translation of $y=\frac{k}{x}$ by $\left(-\frac dc,\frac ac\right)$; state the vector.
- AO3 modelling questions display the formula for a rate or cost and ask you to interpret the asymptote: say "the horizontal asymptote gives the limiting value as $x$ grows large".

## Common examiner mistakes

1. **Drawing a branch across the vertical asymptote.** Correct: the curve runs to $\pm\infty$ beside $x=-\frac dc$ and never crosses it.
2. **Giving the asymptotes as numbers.** Correct: $x=1$ and $y=2$, with the variable.
3. **Using the wrong asymptote for the denominator root.** Correct: vertical asymptote when the denominator is zero, $x=-\frac dc$; horizontal asymptote when the numerator and denominator degrees match, $y=\frac ac$.
4. **Forgetting the hole when $bc-ad=0$.** Correct: $y=\frac xx=1$ has a missing point at $x=0$ (a hole); the graph is a line, not a hyperbola.
5. **Including $x=3$ in the solution of an inequality.** Correct: exclude it with $>$ or $<$; the quotient is undefined there.
6. **Solving $\frac{ax+b}{cx+d}\ge0$ by multiplying by the denominator.** The denominator can be negative, which reverses the inequality. Correct: use critical values and a sign table or sketch.
7. **Giving the range as all real numbers.** Correct: the horizontal asymptote value is missing; for the range find the excluded $y$ by rearranging or by identifying $y=\frac ac$.
8. **Multiplying by $(cx+d)$ without noting $x\ne-\frac dc$.** Write the restriction; the excluded value can appear as a spurious solution.

## Self-check quiz

1. State the equations of the asymptotes of $y=\dfrac{5x-1}{x+4}$.
2. Find the coordinates of the points where $y=\dfrac{x+2}{x-3}$ crosses the axes.
3. Rewrite $y=\dfrac{4x+1}{2x-3}$ in the form $y=A+\dfrac{k}{x-a}$ and state its asymptotes.
4. Simplify $y=\dfrac{3x-6}{x-2}$ for $x\ne2$. What does the graph look like?
5. State the range of $y=\dfrac{2x+1}{x-1}$.
6. Show that $y=\dfrac{3x-2}{x+2}$ never meets the line $y=x$ (start from the quadratic).
7. Solve $\dfrac{2x+5}{x-3}\le0$.
8. For $y=\dfrac{x-1}{x+1}$, find the value of $x$ for which $y=3$.

```youtube
id: G5qZ6w_wqVU
title: AQA A-Level Further Maths D12-01 Rational Functions: How to Sketch y=(ax+b)/(cx+d)
channel: TLMaths
```

## Self-check answers

1. Denominator zero: $x=-4$ gives the vertical asymptote $x=-4$ (B1). Same degree, so $y=\frac51=5$ is the horizontal asymptote (B1).
2. Put $x=0$: $y=\frac{2}{-3}=-\frac23$, so $(0,-\frac23)$ (M1). Put $y=0$: $x+2=0$, $x=-2$, so $(-2,0)$ (A1).
3. $4x+1=2(2x-3)+7$, so $y=2+\dfrac{7}{2x-3}=2+\dfrac{7/2}{x-3/2}$ (M1). Asymptotes $x=\dfrac32$ and $y=2$ (A1, A1).
4. $3x-6=3(x-2)$, so $y=3$ for every $x\ne2$: a horizontal line $y=3$ with a hole at $(2,3)$ (M1, A1, B1).
5. $2x+1=2(x-1)+3$, so $y=2+\frac{3}{x-1}$; the excluded value is $y=2$. Range $\{y\in\mathbb{R}:y\ne2\}$ (M1, A1).
6. $\dfrac{3x-2}{x+2}=x$ gives $3x-2=x^2+2x$ (M1), so $x^2-x+2=0$ (M1). Discriminant $1-8=-7<0$ (A1): no real roots, so no intersection (A1).
7. Critical values $x=-\frac52$ and $x=3$ (excluded) (B1). Signs: positive for $x<-2.5$, negative for $-2.5<x<3$, positive for $x>3$ (M1). Solution: $-\frac52\le x<3$ (A1, A1).
8. $\dfrac{x-1}{x+1}=3$ gives $x-1=3(x+1)=3x+3$ (M1), so $-4=2x$ and $x=-2$ (A1). Check: $\frac{-2-1}{-2+1}=\frac{-3}{-1}=3$ (B1).
