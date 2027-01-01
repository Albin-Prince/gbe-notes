**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, D13.

## What you need to know

**Analogy:** A rational function is a tug-of-war between two quadratics. Close to a zero of the bottom one the fraction shoots off to infinity; far from the origin both quadratics are dominated by their leading terms, so the tug-of-war settles to a fixed level.

A **rational function** is one polynomial divided by another. Here both are quadratics:
$$ y=\frac{ax^2+bx+c}{dx^2+ex+f}, \qquad d\ne 0. $$
The **domain** is every real number $x$ except values that make the denominator zero.

### 1. Factorise, cancel, find holes
1. Factorise the denominator $dx^2+ex+f$.
2. Cancel any factor common to the numerator and the denominator. A cancelled factor $(x-h)$ leaves a **hole** at $x=h$: one point is missing from the graph.
3. Every factor of the denominator that remains gives a zero, hence a **vertical asymptote** $x=r$: a vertical line the curve approaches but never touches.

### 2. The asymptote at infinity
Compare the leading terms $ax^2$ and $dx^2$.
- Same degree (the usual case here): horizontal asymptote $y=\dfrac{a}{d}$, the ratio of leading coefficients.
- Numerator of lower degree: horizontal asymptote $y=0$.
- Numerator of higher degree: divide out; the quotient gives an **oblique asymptote**.

Algebraic division is often the quickest first step, because it splits off the asymptote:
$$ y=\frac{x^2-9}{x^2-4}=\frac{(x^2-4)-5}{x^2-4}=1-\frac{5}{x^2-4}. $$
The constant $1$ is the horizontal asymptote. The fraction $\dfrac{5}{x^2-4}$ is small for large $\lvert x\rvert$, and its sign shows whether the curve approaches $y=1$ from above or below.

### 3. Intercepts
1. $y$-intercept: put $x=0$; then $y=\dfrac{c}{f}$ (provided $f\ne 0$).
2. $x$-intercepts: solve the numerator $ax^2+bx+c=0$; discard any root that was cancelled (that value is a hole).

### 4. Signs and behaviour near an asymptote
Make a sign table for numerator and denominator on the intervals separated by their roots.
- On each side of a vertical asymptote the curve goes to $+\infty$ or $-\infty$; the sign table decides which.
- If a denominator factor is squared, the sign is the same on both sides.
- Far left and right the curve approaches the horizontal asymptote from the side given by the sign of the remainder.

### 5. Symmetry
If replacing $x$ by $-x$ leaves $y$ unchanged (only even powers of $x$), the graph is **even**: symmetric about the $y$-axis, so sketch the right side and reflect it. Otherwise sketch each branch separately.

### 6. Stationary points
Differentiate with the quotient rule
$$ \frac{d}{dx}\left(\frac{u}{v}\right)=\frac{u'v-uv'}{v^2}, $$
set the numerator of the derivative to zero and solve. Reject non-real roots and any value in a hole. (D14 shows how to find stationary values by quadratic theory, without calculus.)

### 7. Method for a sketch
1. Factorise, cancel, and record any holes.
2. Draw and label the vertical asymptotes.
3. Find the horizontal or oblique asymptote.
4. Find and label all intercepts.
5. Build the sign table and decide the direction at each asymptote.
6. Find stationary points and classify them (for example with the sign of the gradient either side).
7. Join the points with smooth branches. No branch may cross a vertical asymptote.

### 8. Inequalities from the graph
To solve $\dfrac{ax^2+bx+c}{dx^2+ex+f}\ge 0$, read where the curve is above the $x$-axis. Include roots of the numerator; exclude vertical asymptotes. Check one test value in each interval.

## Key terms

| Term | Meaning |
| --- | --- |
| Rational function | A function given as one polynomial divided by another. |
| Numerator, denominator | The top and bottom polynomials of the fraction. |
| Domain | The set of $x$-values where the function is defined; here, where the denominator is not zero. |
| Vertical asymptote | A line $x=r$ the curve approaches as $y\to\pm\infty$; the denominator is zero at $x=r$. |
| Horizontal asymptote | The line $y=k$ approached as $x\to\pm\infty$; here $k=a/d$. |
| Oblique asymptote | A sloping line $y=mx+c$ approached when the numerator has higher degree; found by division. |
| Hole (removable discontinuity) | A single missing point where a factor cancelled. |
| Even function | A function with $f(-x)=f(x)$; its graph is symmetric about the $y$-axis. |
| Intercept | A point where the curve meets an axis. |
| Improper rational function | One where the numerator degree is at least the denominator degree; divide out first. |
| Sign table | A table of the sign of each factor on every interval between its roots. |
| Stationary point | A point where the gradient is zero; found from the derivative or by quadratic theory. |

## Worked examples

### Example 1 (4 marks)
Sketch $y=\dfrac{x^2-9}{x^2-4}$, giving all asymptotes, intercepts and stationary points.

1. Divide out: $y=1-\dfrac{5}{x^2-4}$; the denominator is $(x-2)(x+2)$ (M1).
2. Vertical asymptotes: $\dfrac{x^2-9}{x^2-4}$ has no common factor, so the denominator is zero at $x=\pm 2$. Asymptotes $x=2$ and $x=-2$ (B1).
3. Horizontal asymptote: degrees are equal, so $y=1$ (B1).
4. Intercepts: $x=0$ gives $y=\dfrac{-9}{-4}=\dfrac94$, so $\left(0,\dfrac94\right)$; $y=0$ gives $x^2=9$, so $(\pm 3,0)$ (B1).
5. Signs: for $\lvert x\rvert<2$ both numerator and denominator are negative, so $y>0$ (minimum $\dfrac94$ at $x=0$); for $2<\lvert x\rvert<3$ the numerator is negative and the denominator positive, so $y<0$; for $\lvert x\rvert>3$, $y>0$ and $y<1$.
6. Differentiate: $\dfrac{dy}{dx}=\dfrac{10x}{(x^2-4)^2}$, which is zero at $x=0$ only, giving the minimum $\left(0,\dfrac94\right)$ (M1A1).
7. Sketch: symmetric about the $y$-axis. The middle branch has its lowest point at $\left(0,\dfrac94\right)$ and rises to $+\infty$ as $x\to\pm2$ from inside. For $2<x<3$ the branch falls from $-\infty$ at $x=2^+$ to $(3,0)$; for $x>3$ it rises from $(3,0)$ towards $y=1$ from below. Reflect this for $x<0$.

### Example 2 (4 marks)
Find the hole, the asymptotes and the intercepts of $y=\dfrac{x^2-4}{x^2-x-2}$.

1. Factorise: $y=\dfrac{(x-2)(x+2)}{(x-2)(x+1)}$ (M1).
2. Cancel $(x-2)$: $y=\dfrac{x+2}{x+1}$ for $x\ne 2$ (M1).
3. Hole at $x=2$: the cancelled expression gives $y=\dfrac{4}{3}$, so the hole is $\left(2,\dfrac43\right)$ (A1).
4. Vertical asymptote: $x=-1$, from the factor left in the denominator.
5. Horizontal asymptote: after cancelling, numerator and denominator both have degree 1 with leading ratio 1, so $y=1$.
6. Intercepts: $x=0$ gives $y=2$, the point $(0,2)$; $y=0$ gives $x=-2$, the point $(-2,0)$.
7. Check the shape: $y=1+\dfrac{1}{x+1}$. As $x\to-1^+$, $y\to+\infty$; as $x\to-1^-$, $y\to-\infty$; as $x\to\pm\infty$, $y\to1$ from above on the right and from below on the left. The sketch is the usual hyperbola with one point removed at $\left(2,\dfrac43\right)$ (B1).

### Example 3 (5 marks)
Show that the curve $y=\dfrac{x^2+1}{x-1}$ has an oblique asymptote, and find its stationary points.

1. The numerator has degree 2 and the denominator degree 1, so divide (M1):
$$ x^2+1=(x-1)(x+1)+2, \qquad y=x+1+\frac{2}{x-1}. $$
2. As $x\to\pm\infty$, $\dfrac{2}{x-1}\to 0$, so the oblique asymptote is $y=x+1$ (A1).
3. Vertical asymptote $x=1$ (from the denominator). Intercepts: $x=0$ gives $y=-1$; there are no $x$-intercepts since $x^2+1>0$ (B1).
4. Differentiate:
$$ \frac{dy}{dx}=1-\frac{2}{(x-1)^2}=\frac{(x-1)^2-2}{(x-1)^2}. $$
Set the numerator to zero: $(x-1)^2=2$, so $x=1\pm\sqrt2$ (M1).
5. Values: at $x=1+\sqrt2$, $y=(1+\sqrt2)+1+\dfrac{2}{\sqrt2}=2+2\sqrt2$, a minimum; at $x=1-\sqrt2$, $y=2-2\sqrt2$, a maximum of the left branch (A1).
6. Sketch: the right branch lies above the asymptote $y=x+1$ with minimum $(1+\sqrt2,\;2+2\sqrt2)\approx(2.41,4.83)$; the left branch lies below it with maximum $(1-\sqrt2,\;2-2\sqrt2)\approx(-0.41,-0.83)$.

## Exam technique and mark-scheme wording

- "State the equations of the asymptotes" needs equations: $x=2$, $y=1$. A value on its own earns no mark.
- A sketch mark is for the correct shape: labels for each asymptote and intercept, and the correct side of each asymptote. Show the calculation of the intercepts before sketching.
- For a hole, write "the curve has a removable discontinuity (hole) at $\left(2,\frac43\right)$". Say "cancel" and give the domain $x\ne 2$.
- If the question says "show that", the direction is given: start from the division or factorisation and finish with the stated form.
- When an oblique asymptote is asked for, the mark is for the equation of the line $y=x+1$, not for the quotient alone.
- AO2 marks come from linking the graph to the algebra (sign of $y$ on each interval). AO3 marks come from interpreting stationary points or solving inequalities from the curve.
- Give exact values (surd and fraction forms) unless the question asks for decimals.

## Common examiner mistakes

1. Drawing a branch that crosses a vertical asymptote. It cannot: the function is undefined there. Draw separate branches.
2. Forgetting the hole after cancelling a common factor. State the missing point's coordinates.
3. Writing the horizontal asymptote as $y=0$ when the degrees are equal. It is $y=\dfrac{a}{d}$.
4. Assuming $y\to+\infty$ on both sides of a vertical asymptote. Use the sign table: the two sides usually have opposite signs.
5. Missing that the function is even. Then the sketch reflects the right-hand side and looks symmetric.
6. Not labelling asymptotes, intercepts or stationary points on the sketch.
7. Attempting to divide when there is nothing to divide: if numerator and denominator have equal degree, the horizontal asymptote is just the ratio of leading coefficients.
8. Solving $\dfrac{x^2-9}{x^2-4}\ge0$ without excluding $x=\pm2$ from the solution set.

## Self-check quiz

1. State the equations of the asymptotes of $y=\dfrac{3x^2+1}{x^2-4}$.
2. Find the coordinates of the hole in the graph of $y=\dfrac{x^2-1}{x^2-3x+2}$.
3. Find the $x$-intercepts and the $y$-intercept of $y=\dfrac{x^2+4}{x^2-1}$.
4. Write $y=\dfrac{2x^2+3x+1}{x}$ in the form quotient plus remainder.
5. State the behaviour of $y=\dfrac{x^2-9}{x^2-4}$ as (a) $x\to2^+$, (b) $x\to-\infty$.
6. Find the coordinates of the stationary point of $y=\dfrac{x^2+1}{x^2-4}$.
7. Solve $\dfrac{x^2-9}{x^2-4}\ge0$.
8. Write $y=\dfrac{4x^2-1}{2x^2+3}$ in the form $c+\dfrac{k}{2x^2+3}$ and state its horizontal asymptote.

```youtube
id: ivxUQCs4JDM
title: AQA A-Level Further Maths D13-01 Rational Functions: How to Sketch y=(ax^2+bx+c)/(dx^2+ex+f)
channel: TLMaths
```

## Self-check answers

1. Denominator zero when $x^2=4$, so $x=2$ and $x=-2$. Equal degrees give $y=\dfrac31=3$. (1 mark each)
2. $\dfrac{(x-1)(x+1)}{(x-1)(x-2)}=\dfrac{x+1}{x-2}$ for $x\ne1$. At $x=1$, $y=\dfrac{2}{-1}=-2$, so the hole is $(1,-2)$. (M1 for cancel, A1 for coordinates)
3. $x^2+4=0$ has no real solutions, so there are no $x$-intercepts. At $x=0$, $y=\dfrac{4}{-1}=-4$: the $y$-intercept is $(0,-4)$. (B1 each)
4. $2x^2+3x+1=2x^2+3x+1$, so divide term by term: $y=2x+3+\dfrac1x$. (M1 for dividing, A1)
5. (a) Numerator $\to-5$, denominator $\to0^+$, so $y\to-\infty$. (b) $x^2-4\to+\infty$, so $-\dfrac{5}{x^2-4}\to0^-$ and $y\to1$ from below. (A1 each)
6. Write $y=1+\dfrac{5}{x^2-4}$. Then $\dfrac{dy}{dx}=\dfrac{-10x}{(x^2-4)^2}$, zero only at $x=0$. At $x=0$, $y=\dfrac{1}{-4}=-\dfrac14$. Stationary point $\left(0,-\dfrac14\right)$, a local maximum of the middle branch (for example $y(1)=-\dfrac23<-\dfrac14$). (M1 for derivative, A1 for coordinates)
7. Numerator zero at $x=\pm3$; denominator zero at $x=\pm2$. Signs: positive on $-2<x<2$ and on $\lvert x\rvert>3$; negative on $2<\lvert x\rvert<3$. So $x\le-3$, or $-2<x<2$, or $x\ge3$. (B1 for boundary values, B1 for correct intervals, B1 for excluding $\pm2$)
8. $4x^2-1=2(2x^2+3)-7$, so $y=2-\dfrac{7}{2x^2+3}$. Horizontal asymptote $y=2$. (M1 for division, A1)
