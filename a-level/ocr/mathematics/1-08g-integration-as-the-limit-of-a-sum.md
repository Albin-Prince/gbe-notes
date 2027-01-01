**Specification:** OCR A Level Mathematics A H240 — 1.08g Integration as the limit of a sum (Integration).

## What you need to know

Before calculus, area was found by cutting a region into many thin rectangles and adding their areas. As the rectangles get thinner, the total gets closer and closer to the true area. **Integration is defined as the limit of that sum** as the strip width tends to zero. This is what the symbol $\int$ (a stretched "S" for sum) and the "$dx$" record.

**Analogy:** imagine covering a curved field with narrow strips of turf. Each strip is a rectangle whose height is the curve at that strip. With a few wide strips you get a rough, stepped edge; with a thousand thin strips the steps become so small that the total area matches the field. Integration is the exact total you would get with infinitely thin strips.

### Setting up a sum

Split the interval $a\le x\le b$ into $n$ strips of equal width

$$h=\frac{b-a}{n}$$

The strip edges are at $x_0=a,\ x_1=a+h,\ \dots,\ x_n=b$ with $x_i=a+ih$.

- A **left-endpoint** rectangle on strip $i$ has height $f(x_{i-1})$.
- A **right-endpoint** rectangle has height $f(x_i)$.
- The **midpoint** rule uses the height at the middle of each strip.

The total area of the right-endpoint rectangles is

$$S_n=\sum_{i=1}^{n} f(x_i)\,h$$

For an increasing function this is an **overestimate**; for a decreasing function it is an **underestimate**; the left-endpoint sum does the opposite.

### The limit definition

$$\int_a^b f(x)\,dx = \lim_{n\to\infty}\ \sum_{i=1}^{n} f(x_i)\,\frac{b-a}{n} = \lim_{h\to 0}\ \sum f(x_i)\,h$$

As $n\to\infty$ (so $h\to0$), the upper and lower sums squeeze together to the same number: the area under the curve. This is the **definite integral**, and the fundamental theorem of calculus then gives $\int_a^b f(x)\,dx=F(b)-F(a)$ for an antiderivative $F$. That is why we can evaluate area without doing the long sum.

### Summation results you need

For the standard sums (with $\sum$ meaning $\sum_{i=1}^{n}$):

$$\sum 1 = n, \qquad \sum i = \frac{n(n+1)}{2}, \qquad \sum i^2 = \frac{n(n+1)(2n+1)}{6}, \qquad \sum i^3 = \left(\frac{n(n+1)}{2}\right)^2$$

The leading term of a sum of powers is what survives the limit. For $\int_0^1 x^2\,dx$ the leading term of $\frac{1}{n^3}\sum i^2$ is $\frac{2n^3}{6n^3}=\frac13$.

### Steps to evaluate an integral as a limit

1. Choose the interval and write $h=\frac{b-a}{n}$ and $x_i=a+ih$ (right endpoints).
2. Substitute into $S_n=\sum f(x_i)h$; expand so the sum splits into standard sums of powers of $i$.
3. Replace each sum by its formula in $n$.
4. Divide every term by the highest power of $n$.
5. Let $n\to\infty$: terms with $n$ still in the denominator vanish, leaving the limit.
6. Check against the antiderivative $F(b)-F(a)$.

### Riemann sums and sign

- The strips can sit on the curve or under it; the limit is the same.
- If $f(x)<0$ on the interval, the terms $f(x_i)h$ are negative, so the limit is negative: signed area again.
- For a continuous function on $[a,b]$ the upper and lower sums converge to the same value; for a function with a jump or asymptote the limit may fail to exist.

## Key terms

| Term | Meaning |
| --- | --- |
| Strip width $h$ | The width of each rectangle, $\frac{b-a}{n}$ |
| Partition | The points $x_0,x_1,\dots,x_n$ splitting the interval |
| Riemann sum | A sum $\sum f(x_i)\,h$ of rectangle areas |
| Limit of a sum | The integral, obtained as $n\to\infty$ |
| Right/left endpoint | The point in each strip where the height is measured |
| Overestimate | A sum larger than the true area (right sums for an increasing function) |
| Underestimate | A sum smaller than the true area |
| $\sum i$, $\sum i^2$, $\sum i^3$ | Standard sum formulas used to simplify $S_n$ |
| Definite integral | The limit of the sums, equal to $F(b)-F(a)$ |
| Signed area | Negative when the curve is below the axis |
| Continuous | Needed for upper and lower sums to share a limit |
| $dx$ | Records the limiting strip width $h\to0$ |

## Worked examples

### Example 1: integral of $x^2$ from a sum (5 marks)

Show that $\displaystyle \int_0^1 x^2\,dx=\frac13$ by taking the limit of right-endpoint sums.

1. With $a=0$, $b=1$: $h=\frac1n$ and $x_i=\frac{i}{n}$ (B1).
2. $S_n=\sum \left(\frac{i}{n}\right)^2\frac1n=\frac{1}{n^3}\sum i^2$ (M1).
3. $\sum i^2=\frac{n(n+1)(2n+1)}{6}$, so $S_n=\frac{2n^3+3n^2+n}{6n^3}$ (M1).
4. Divide by $n^3$: $S_n=\frac{2}{6}+\frac{1}{2n}+\frac{1}{6n^2}$ (M1).
5. As $n\to\infty$, the last two terms vanish, so the limit is $\frac13$ (A1), matching $\int_0^1 x^2\,dx=\left[\frac{x^3}{3}\right]_0^1=\frac13$.

### Example 2: a linear function (3 marks)

Find $\displaystyle \int_0^2 x\,dx$ from right-endpoint sums.

1. $h=\frac2n$, $x_i=\frac{2i}{n}$, so $S_n=\sum \frac{2i}{n}\cdot\frac{2}{n}=\frac{4}{n^2}\sum i$ (M1).
2. $\sum i=\frac{n(n+1)}{2}$, so $S_n=\frac{4}{n^2}\cdot\frac{n(n+1)}{2}=\frac{2n^2+2n}{n^2}=2+\frac2n$ (M1).
3. As $n\to\infty$, $S_n\to 2$ (A1). Check: $\left[\frac{x^2}{2}\right]_0^2=2$.

### Example 3: over- and under-estimates (4 marks)

For $f(x)=x^3$ on $[0,1]$, explain whether a right-endpoint sum is an over- or under-estimate, and find the error when $n=2$.

1. $x^3$ is increasing on $[0,1]$, so the right endpoint gives the tallest point of each strip: the sum is an overestimate (B1).
2. With $n=2$, $h=\frac12$, right endpoints $x_1=\frac12$, $x_2=1$: $S_2=\frac12\left(\frac18+1\right)=\frac{9}{16}$ (M1).
3. True area $=\frac14$; error $=\frac{9}{16}-\frac{4}{16}=\frac{5}{16}$ (M1).
4. With the left endpoints the sum is $\frac12\left(0+\frac18\right)=\frac{1}{16}$, an underestimate; the true value $\frac14$ lies between (A1).

### Example 4: negative values in the sum (2 marks)

Explain why the limit of the sums for $f(x)=x$ on $[-1,0]$ is negative.

1. Here $f(x_i)<0$ for every right endpoint except $x=0$, so every term $f(x_i)h$ is negative or zero (B1).
2. The limit is therefore $\int_{-1}^0 x\,dx=-\frac12$, the signed area below the $x$-axis (B1).

## Exam technique and mark-scheme wording

- "**Show that** $\int_a^b \dots dx = \dots$ by using rectangles / a sum" wants the four-line routine: write $h$ and $x_i$; write the sum; use the standard sum formula; take the limit. Marks are usually M1 for the sum, M1 for using the formula, A1 for the limit.
- Always state $h=\frac{b-a}{n}$ and the expression for $x_i=a+ih$ before summing; skipping this loses the first mark.
- When you take the limit, say what happens to each term with $n$ in the denominator: "as $n\to\infty$, $\frac1n\to0$". A bare answer "$=\frac13$" without the limit statement may lose the final mark.
- Use "overestimate/underestimate" only after stating the function is increasing/decreasing on the interval, and say why (right endpoint is the largest/smallest height of the strip).
- The question may ask for a sum with $n$ strips and then for the limit; answer both parts separately and label them.
- For a function that is not increasing or decreasing, compare the midpoint or left/right sums carefully; do not assume an overestimate.
- Write $\sum$ terms with clear limits ($\sum_{i=1}^n$); marks are lost for using $n$ where $i$ was meant.

## Common examiner mistakes

1. Using the wrong strip width, e.g. $h=\frac1n$ for the interval $[1,3]$. Correct: $h=\frac{b-a}{n}=\frac2n$.
2. Confusing $x_i$ with $i$: for $[0,1]$, $x_i=\frac{i}{n}$, not $i$.
3. Forgetting that $\sum i^2$ has the factor $\frac16$ or writing $\frac{n(n+1)}{2}$ for it. Correct: $\sum i^2=\frac{n(n+1)(2n+1)}{6}$.
4. Not dividing by the highest power of $n$ before taking the limit. Correct: simplify $S_n$ to $c+\frac{a}{n}+\cdots$ first.
5. Claiming a right-endpoint sum is always an overestimate. Correct: only for an increasing function; for a decreasing function it underestimates.
6. Leaving $h$ in the answer instead of taking the limit. Correct: the limit removes $h$ and gives the exact value.
7. Treating a negative limit as a mistake. Correct: a curve below the axis gives a negative limit (signed area).
8. Using the limit of a sum to "prove" the fundamental theorem without any working: the mark is for the summation algebra, not the answer alone.

## Self-check quiz

1. For $f(x)=x^2$ on $[0,2]$ with $n$ strips, write down $h$ and $x_i$.
2. Write $\displaystyle \int_0^1 (x+1)\,dx$ as a right-endpoint sum $S_n$ in terms of $n$, and simplify it.
3. Use a limit of sums with $\sum i^2=\frac{n(n+1)(2n+1)}{6}$ to find $\displaystyle \int_0^1 3x^2\,dx$.
4. State whether right-endpoint rectangles give an overestimate or underestimate for $f(x)=e^{-x}$ on $[0,1]$, and why.
5. A student claims the limit of sums for $\int_{-1}^1 x^3\,dx$ equals twice the area from $0$ to $1$. Explain the error.
6. For $n=3$ strips on $[0,3]$, find the right-endpoint sum for $f(x)=x$ and compare it with the exact integral.
7. In one line, explain why the notation $dx$ represents the strip width in the limit.

```youtube
id: 5r6lBRh92tE
title: A-Level Maths: H4-01 Integration: Integration as the Limit of a Sum
channel: TLMaths
```

## Self-check answers

1. $h=\frac{2}{n}$ and $x_i=\frac{2i}{n}$.

2. $S_n=\sum\left(\frac{i}{n}+1\right)\frac1n=\frac{1}{n^2}\sum i+\frac1n\cdot n=\frac{n+1}{2n}+1=\frac{3}{2}+\frac{1}{2n}$; limit $\frac32$.

3. $S_n=\frac{3}{n^3}\sum i^2=\frac{3(2n^3+3n^2+n)}{6n^3}\to 3\cdot\frac{2}{6}=1$.

4. $e^{-x}$ is decreasing, so the right endpoint gives the lowest point of each strip: the sum is an underestimate.

5. $x^3$ is negative on $[-1,0]$, so the signed area there is negative. The integral is $\int_0^1 x^3\,dx-\int_{-1}^0 |x^3|\,dx=0$, not twice the area (the two halves cancel).

6. $h=1$, right endpoints $1,2,3$: $S_3=1+2+3=6$. Exact $\int_0^3 x\,dx=\frac92=4.5$; the overestimate is $1.5$ (an error of $\frac32$).

7. Each term is $f(x_i)\,h$; as $n\to\infty$ the width $h$ becomes the infinitesimal "$dx$", and the sum sign becomes $\int$.
