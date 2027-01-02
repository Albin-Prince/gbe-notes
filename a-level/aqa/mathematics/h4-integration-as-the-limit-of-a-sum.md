**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, H4.

## What you need to know

Integration can be built from ordinary area. Cut the region under a curve into $n$ thin vertical strips, add the areas of the strips as rectangles, and then let the number of strips grow without limit. The limiting value of the sum is the definite integral. This idea is called **integration as the limit of a sum**.

**Analogy:** counting the area of a curved lawn by laying down many narrow rectangular strips of turf. Each strip is a rough rectangle, so the total is only an estimate. Make the strips narrower and more numerous and the estimate closes in on the true area.

### 1. Rectangles under a curve

Take a curve $y=f(x)$ on $[a,b]$. Split $[a,b]$ into $n$ strips of equal width
$$h=\frac{b-a}{n}.$$
The strip edges are at $x=a,a+h,a+2h,\ldots,a+nh=b$. Take the height of the $r$-th strip as the value at its right edge, $f(a+rh)$.

Each strip has area $\approx f(a+rh)\,h$, so the total is the **Riemann sum**
$$S_n=\sum_{r=1}^{n} f(a+rh)\,h.$$
As $n\to\infty$ the width $h\to0$ and the sum tends to the exact integral:
$$\lim_{n\to\infty}\sum_{r=1}^{n} f(a+rh)\,\frac{b-a}{n}=\int_a^b f(x)\,dx.$$
Using the left edges $f(a+(r-1)h)$ or the midpoints of the strips gives the same limit for continuous functions.

### 2. Sums you need

To take the limit algebraically, expand the sum and use the standard results
$$\sum_{r=1}^{n} 1=n,\qquad \sum_{r=1}^{n} r=\frac{n(n+1)}{2},$$
$$\sum_{r=1}^{n} r^2=\frac{n(n+1)(2n+1)}{6},\qquad \sum_{r=1}^{n} r^3=\left(\frac{n(n+1)}{2}\right)^2.$$
Then divide each term by the power of $n$ and let $n\to\infty$; terms with $n$ on the bottom vanish.

### 3. Deriving $\int_0^a x^2\,dx$ from first principles

1. Here $b=a$ and the lower limit is $0$, so $h=\frac{a}{n}$ and the right edges are $x_r=\frac{ar}{n}$.
2. The sum is $S_n=\sum_{r=1}^{n}\left(\frac{ar}{n}\right)^2\frac{a}{n}=\frac{a^3}{n^3}\sum_{r=1}^{n} r^2$.
3. Substitute $\sum r^2=\frac{n(n+1)(2n+1)}{6}$: $S_n=\frac{a^3(n+1)(2n+1)}{6n^2}$.
4. Expand the top: $(n+1)(2n+1)=2n^2+3n+1$. Divide by $n^2$: $2+\frac3n+\frac{1}{n^2}$.
5. Let $n\to\infty$: the $\frac3n$ and $\frac1{n^2}$ terms vanish, leaving $S_n\to\frac{2a^3}{6}=\frac{a^3}{3}$.
6. So $\int_0^a x^2\,dx=\frac{a^3}{3}$, as the power rule predicts.

### 4. Limits of sums are integrals

A limit of the form $\lim_{n\to\infty}\sum f\!\left(\frac{r}{n}\right)\frac1n$ is $\int_0^1 f(x)\,dx$; more generally a factor $\frac{b-a}{n}$ with points $a+\frac{r(b-a)}{n}$ gives $\int_a^b f(x)\,dx$. Recognising the integral is often faster than expanding the sum.

### 5. Trapezium strips and parametric curves

- The **trapezium rule** adds trapezium strips of width $h$ with parallel sides $f(x_r)$ and $f(x_{r+1})$. It is another sum of strips, and its value also tends to $\int_a^b f(x)\,dx$ as $h\to0$. For an increasing function, left rectangles underestimate the area and right rectangles overestimate it.
- If a curve is given parametrically, $x=x(t)$, $y=y(t)$, a thin strip of width $\delta x\approx\frac{dx}{dt}\delta t$ has area $y\,\delta x\approx y\frac{dx}{dt}\delta t$. Summing over $t$ and letting $\delta t\to0$ gives
$$\int y\,dx=\int y\,\frac{dx}{dt}\,dt.$$
This is the limit-of-a-sum idea applied to a parametric curve.

There is no formula sheet in AQA 7357; the standard sums above and the definition of the limit of a sum must be recalled.

## Key terms

| Term | Meaning |
| --- | --- |
| Limit of a sum | The value a sum of strip areas tends to as the number of strips tends to infinity |
| Riemann sum | A sum $\sum f(x_r)h$ of rectangle areas approximating an integral |
| Strip width $h$ | $\frac{b-a}{n}$, the width of each of $n$ equal strips |
| Right-edge height | The height $f(a+rh)$ used for the $r$-th rectangle |
| Lower estimate | A sum that is less than the true area, for example left rectangles for an increasing function |
| Upper estimate | A sum that is greater than the true area |
| Standard sums | $\sum r$, $\sum r^2$, $\sum r^3$ used to evaluate limiting sums |
| Trapezium rule | Sum of trapezium strips, another approximation whose limit is the integral |
| Convergence | The approach of $S_n$ to a fixed value as $n\to\infty$ |
| Limit | The value a sequence or function approaches |
| Parametric curve | A curve given by $x=x(t)$, $y=y(t)$ with parameter $t$ |
| Signed area | Area counted positive above the axis and negative below |

## Worked examples

### Example 1: finding an integral from first principles (6 marks)

Use rectangles of width $h=\frac2n$ to show that $\lim_{n\to\infty}\sum_{r=1}^{n}\left(1+\frac{2r}{n}\right)\frac2n=\int_1^3 x\,dx$ and evaluate it.

1. The points are $1+\frac{2r}{n}$ with $a=1$, $b=3$, $h=\frac2n$, so the sum tends to $\int_1^3 x\,dx$ (M1).
2. Expand: $\sum_{r=1}^n\left(\frac2n+\frac{4r}{n^2}\right)=n\cdot\frac2n+\frac4{n^2}\sum_{r=1}^n r$ (M1).
3. Use $\sum r=\frac{n(n+1)}{2}$: $S_n=2+\frac{4}{n^2}\cdot\frac{n(n+1)}{2}=2+\frac{2(n+1)}{n}=4+\frac2n$ (A1).
4. Let $n\to\infty$: $S_n\to4$ (A1).
5. Direct check: $\int_1^3 x\,dx=\left[\frac{x^2}{2}\right]_1^3=\frac92-\frac12=4$ (M1)(A1).

### Example 2: recognising an integral from a sum (4 marks)

Evaluate $\lim_{n\to\infty}\sum_{r=1}^{n}\frac{r^2}{n^3}$.

1. Write the sum as $\frac1n\sum_{r=1}^n\left(\frac{r}{n}\right)^2$, which has the form $\sum f\left(\frac rn\right)\frac1n$ with $f(x)=x^2$ (M1).
2. So the limit is $\int_0^1 x^2\,dx$ (M1).
3. $\int_0^1 x^2\,dx=\left[\frac{x^3}{3}\right]_0^1=\frac13$ (A1).
4. Check by sums: $\frac{1}{n^3}\cdot\frac{n(n+1)(2n+1)}{6}\to\frac{2}{6}=\frac13$ (A1).

### Example 3: using $\sum r^3$ for a limit (5 marks)

Show that $\lim_{n\to\infty}\sum_{r=1}^{n}\left(\frac{r}{n}\right)^3\frac1n=\frac14$.

1. The sum is $\frac{1}{n^4}\sum_{r=1}^n r^3$ (M1).
2. Use $\sum r^3=\left(\frac{n(n+1)}{2}\right)^2=\frac{n^2(n+1)^2}{4}$ (M1).
3. So the sum is $\frac{n^2(n+1)^2}{4n^4}=\frac{(n+1)^2}{4n^2}=\frac14\left(1+\frac1n\right)^2$ (A1).
4. As $n\to\infty$, $\frac1n\to0$, so the limit is $\frac14$ (A1).
5. Interpretation: it is $\int_0^1 x^3\,dx=\left[\frac{x^4}{4}\right]_0^1=\frac14$ (A1).

### Example 4: area under a parametric curve as a limit (5 marks)

A curve has parametric equations $x=t^2$, $y=3t^2$ for $0\le t\le2$. Use strips of width $\delta x\approx\frac{dx}{dt}\delta t$ to find the area between the curve and the $x$-axis.

1. $\frac{dx}{dt}=2t$, so a strip has area $\approx y\,\frac{dx}{dt}\,\delta t=3t^2\cdot2t\,\delta t=6t^3\delta t$ (M1)(A1).
2. The limits in $t$ are $t=0$ to $t=2$; summing and letting $\delta t\to0$ gives $\int_0^2 6t^3\,dt$ (M1).
3. Integrate: $\left[\frac{6t^4}{4}\right]_0^2=\frac32\cdot16=24$ (A1).
4. Area $=24$ square units (A1).

## Exam technique and mark-scheme wording

- "Use the limit of a sum" means show the sum $S_n$ with the strip width and heights, expand it, use a standard sum, and take the limit. Do not just write the integral.
- Name the standard sum you use: "using $\sum_{r=1}^n r^2=\frac{n(n+1)(2n+1)}{6}$". Method marks are for the correct sum formula and the algebra leading to the limit.
- Show the limiting step clearly: "as $n\to\infty$, $\frac{2}{n}\to0$, so $S_n\to4$".
- If a limit is given directly, write "this is $\int_0^1 f(x)\,dx$ with $f(x)=\ldots$" and then evaluate.
- For parametric strips, show $\delta x\approx\frac{dx}{dt}\delta t$ and the new limits in $t$. The marks are for the substitution and the limits.
- State whether rectangles are left or right endpoints, and whether the estimate is an overestimate or underestimate. For an increasing function right rectangles overestimate the area.
- Give exact values unless told otherwise.

## Common examiner mistakes

1. Writing the integral with no limiting argument. Correct: show $S_n$ and the limit $n\to\infty$.
2. Forgetting the strip width $h$ in each term. Correct: every term carries $h=\frac{b-a}{n}$.
3. Using the wrong standard sum, for example $\sum r^2=\frac{n(n+1)}{2}$. Correct: $\sum r^2=\frac{n(n+1)(2n+1)}{6}$.
4. Failing to take the limit and leaving an answer in terms of $n$. Correct: let $n\to\infty$ and cancel the terms that vanish.
5. Choosing the wrong limits for a sum: using $\frac{r}{n}$ for $\int_1^3 x\,dx$. Correct: points are $a+\frac{r(b-a)}{n}$ with $a=1$, $b=3$.
6. Thinking a finite number of rectangles gives the exact area. Correct: only the limit as $n\to\infty$ is exact.
7. In a parametric strip, forgetting to replace $dx$ by $\frac{dx}{dt}\,dt$ and mixing variables. Correct: change the width and the limits together.
8. Confusing the trapezium rule with the exact integral. Correct: the trapezium rule is an approximation; its limit as $h\to0$ is the integral.

## Self-check quiz

1. State the strip width $h$ for splitting $[1,5]$ into $n$ equal strips.
2. A sum $\sum_{r=1}^{n} f\left(1+\frac{4r}{n}\right)\frac4n$ tends to which integral?
3. Evaluate $\lim_{n\to\infty}\sum_{r=1}^{n}\frac{2r}{n^2}$.
4. Evaluate $\lim_{n\to\infty}\frac{1}{n^3}\sum_{r=1}^{n} r^2$.
5. Given $\sum_{r=1}^n r=\frac{n(n+1)}{2}$, find $\lim_{n\to\infty}\sum_{r=1}^n \frac{3r}{n^2}$.
6. For $y=x^2$ on $[0,2]$ with right rectangles of width $\frac2n$, write down $S_n$ and its limit.
7. Explain whether right rectangles give an overestimate or underestimate of $\int_0^1 x^2\,dx$.
8. A parametric curve has $x=t^2$, $y=2t$ for $0\le t\le1$. Write the area between the curve and the $x$-axis as a limit-of-a-sum integral in $t$ and evaluate it.

```youtube
id: 5r6lBRh92tE
title: A-Level Maths: H4-01 Integration: Integration as the Limit of a Sum
channel: TLMaths
```

```youtube
id: nTU-qatNJvs
title: A-Level Maths: H4-02 Integration: An Example of finding an Area as the Limit of a Sum
channel: TLMaths
```

## Self-check answers

1. $h=\frac{5-1}{n}=\frac4n$. (1 mark)
2. $a=1$, $b=5$, so the limit is $\int_1^5 f(x)\,dx$. (1 mark)
3. $\frac{2}{n^2}\cdot\frac{n(n+1)}{2}=\frac{n+1}{n}\to1$; this is $\int_0^1 2x\,dx=1$. (2 marks)
4. $\frac{n(n+1)(2n+1)}{6n^3}\to\frac{2}{6}=\frac13$; this is $\int_0^1 x^2\,dx$. (2 marks)
5. $\frac{3}{n^2}\cdot\frac{n(n+1)}{2}=\frac32\cdot\frac{n+1}{n}\to\frac32$; this is $\int_0^1 3x\,dx=\frac32$. (2 marks)
6. $S_n=\sum_{r=1}^{n}\left(\frac{2r}{n}\right)^2\frac2n=\frac{8}{n^3}\cdot\frac{n(n+1)(2n+1)}{6}$, which tends to $\frac83$; $\int_0^2 x^2\,dx=\frac83$. (3 marks)
7. $x^2$ is increasing on $[0,1]$, so the right edge is the highest point of each strip and right rectangles overestimate the area. (1 mark)
8. $\frac{dx}{dt}=2t$, so area $=\int_0^1 (2t)(2t)\,dt=\int_0^1 4t^2\,dt=\left[\frac{4t^3}{3}\right]_0^1=\frac43$ square units. (3 marks)
