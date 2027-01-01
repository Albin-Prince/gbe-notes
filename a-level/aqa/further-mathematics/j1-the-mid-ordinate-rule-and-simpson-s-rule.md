**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, J1.

## What you need to know

Some integrals cannot be done exactly in a useful form. For example, $\int_0^1\sqrt{1+x^3}\,dx$ has no antiderivative built from the standard functions. Numerical integration estimates the value of a definite integral by adding up the areas of simple shapes that fit under the curve.

**Analogy:** imagine measuring the area of a curved flower bed by covering it with narrow rectangular tiles. Narrow tiles follow the curved edge better, so the total area is closer to the truth.

### 1. What a definite integral measures

For a positive function $f$, the definite integral
$$\int_a^b f(x)\,dx$$
is the area between the curve $y=f(x)$, the $x$-axis and the vertical lines $x=a$ and $x=b$. If $F(x)$ is an antiderivative of $f$ (so $F'(x)=f(x)$), the Fundamental Theorem of Calculus gives $\int_a^b f(x)\,dx=F(b)-F(a)$. When no such $F$ can be written down, or the curve is only known from a table of values, we estimate the area with strips.

### 2. Setting up the strips (both rules)

1. Choose the number of strips $n$.
2. Find the strip width $h=\dfrac{b-a}{n}$.
3. The nodes (strip boundaries) are $x_i=a+ih$ for $i=0,1,\dots,n$, so $x_0=a$ and $x_n=b$.
4. Evaluate $f$ at the required points. Keep at least 4 decimal places in every intermediate value.
5. If the function contains $\sin$, $\cos$ or $\tan$, work in radians unless the question says degrees.

### 3. The mid-ordinate rule

The mid-ordinate rule replaces every strip by a rectangle whose height is the value of $f$ at the midpoint of the strip:
$$M_n=h\sum_{i=1}^{n}f\left(a+\left(i-\tfrac12\right)h\right).$$
Here $h=\dfrac{b-a}{n}$ is the width of each rectangle, and the midpoint ordinates (heights) are at $x=a+\tfrac12h,\;a+\tfrac32h,\;\dots,\;a+\left(n-\tfrac12\right)h$. There are $n$ rectangles, so the rule works for any $n$, odd or even.

**Why it works.** Each rectangle has area $h\times(\text{midpoint height})$, which is the area under a horizontal line through the midpoint of the strip.

**Why it is exact for linear functions.** For $f(x)=mx+c$ the curve is a straight line. The height at the midpoint equals the average of the heights at the two ends of the strip, so the midpoint rectangle has exactly the same area as the trapezium under the line. So the mid-ordinate rule gives the exact integral for every straight line, whatever the value of $n$. On a curved function it is usually more accurate than the trapezium rule with the same $n$.

### 4. Simpson's rule

Simpson's rule needs an **even** number of strips $n$ (an odd number of ordinates $f(x_0),f(x_1),\dots,f(x_n)$). With $h=\dfrac{b-a}{n}$,
$$S_n=\frac{h}{3}\left[f(x_0)+f(x_n)+4\sum_{\text{odd }i}f(x_i)+2\sum_{\text{even }i}f(x_i)\right].$$
Reading the rule carefully:

- the first and last ordinates $f(x_0)$ and $f(x_n)$ take weight $1$;
- the ordinates with odd index $i=1,3,5,\dots,n-1$ take weight $4$;
- the ordinates with even interior index $i=2,4,6,\dots,n-2$ take weight $2$.

So the weights always follow the pattern $1,4,2,4,2,\dots,4,1$.

**Where the rule comes from.** Take two neighbouring strips, with ordinates $f(x_0),f(x_1),f(x_2)$. There is exactly one quadratic through those three points. Integrating that quadratic over the two strips gives $\dfrac{h}{3}\big(f(x_0)+4f(x_1)+f(x_2)\big)$. Adding this over every pair of strips gives Simpson's rule with the $4,2,4,2,\dots$ weights.

**Why it is exact for quadratics and cubics.** The rule is exact on each pair of strips for any quadratic, because that is exactly the shape it integrated. It is also exact for cubics: the error in the quadratic fit cancels over the two strips.

**Estimating the error.** Run the rule with $n$ and again with $2n$ (or with half the strip width). The change in the answer gives an estimate of the error in the more accurate value. Simpson's rule error falls by a factor of about $16$ when the strip width is halved.

### 5. Method for an exam question

1. Write down $a$, $b$ and $n$, then $h=\dfrac{b-a}{n}$.
2. For the mid-ordinate rule, list the $n$ midpoints and their heights. For Simpson's rule, list the $n+1$ nodes $x_0,\dots,x_n$ and their heights.
3. Substitute into the formula, showing the weights clearly.
4. Add up the bracket first, then multiply by $h$ or $\dfrac{h}{3}$.
5. Give the answer to the accuracy asked for and, if asked, say whether it is an overestimate or underestimate (Simpson's rule is exact for cubics; the sign of the error depends on the sign of the fourth derivative).

| Rule | Formula factor | Number of strips | Exact for |
| --- | --- | --- | --- |
| Mid-ordinate | $h$ | any $n$ | linear functions |
| Simpson's rule | $\dfrac{h}{3}$ | even $n$ only | quadratics and cubics |

## Key terms

| Term | Meaning |
| --- | --- |
| Definite integral | The signed area $\int_a^b f(x)\,dx$ between the curve and the $x$-axis |
| Numerical integration | Estimating a definite integral without finding an antiderivative |
| Strip | One small interval of width $h$ into which $[a,b]$ is divided |
| Strip width $h$ | $h=\dfrac{b-a}{n}$, the width of each strip |
| Ordinate | A value $f(x_i)$: the height of the curve at a node |
| Mid-ordinate | The height $f$ at the midpoint of a strip |
| Node | A strip boundary $x_i=a+ih$ |
| Mid-ordinate rule | $M_n=h\sum f(\text{midpoint})$, rectangle at each midpoint |
| Simpson's rule | $S_n=\frac h3[f(x_0)+f(x_n)+4\sum f(x_{\text{odd}})+2\sum f(x_{\text{even}})]$ with even $n$ |
| Weight | The number (1, 4 or 2) multiplying an ordinate in Simpson's rule |
| Overestimate | An estimate larger than the exact value |
| Radians | The angle unit required for trigonometric functions in these rules |

## Worked examples

### Example 1: mid-ordinate rule for a cubic (4 marks)

Use the mid-ordinate rule with $n=4$ to estimate $\int_0^2 x^3\,dx$.

1. $h=\dfrac{2-0}{4}=0.5$ (B1).
2. The midpoints are $0.25,\;0.75,\;1.25,\;1.75$ (B1).
3. Heights: $0.25^3=0.015625$, $0.75^3=0.421875$, $1.25^3=1.953125$, $1.75^3=5.359375$. Sum $=7.75$ (M1).
4. $M_4=0.5\times7.75=3.875$.
5. The exact value is $\int_0^2x^3\,dx=\left[\frac{x^4}{4}\right]_0^2=4$, so $3.875$ is an underestimate (A1).

### Example 2: Simpson's rule for $e^x$ and an error estimate (5 marks)

Use Simpson's rule with $n=4$ to estimate $\int_0^1 e^x\,dx$. Estimate the error by also using $n=2$.

1. $n=4$: $h=\dfrac{1-0}{4}=0.25$ (B1).
2. Table of ordinates:

| $x$ | 0 | 0.25 | 0.5 | 0.75 | 1 |
| --- | --- | --- | --- | --- | --- |
| $f(x)=e^x$ | 1 | 1.284025 | 1.648721 | 2.117000 | 2.718282 |

3. $S_4=\dfrac{0.25}{3}\big[1+2.718282+4(1.284025+2.117000)+2(1.648721)\big]$ (M1 for the weights).
4. Bracket $=3.718282+4(3.401025)+3.297442=3.718282+13.604100+3.297442=20.619824$.
5. $S_4=\dfrac{1}{12}\times20.619824=1.718319$ (A1).
6. $n=2$: $h=0.5$. $S_2=\dfrac{0.5}{3}\big[1+2.718282+4(1.648721)\big]=\dfrac{0.5}{3}(10.313167)=1.718861$ (M1).
7. Exact value $e-1=1.718282$, so the $n=4$ error is about $1.718319-1.718282=0.000037$. The change from $n=2$ to $n=4$ is $1.718861-1.718319=0.000542$, roughly 16 times the error in $S_4$, as expected (A1).

### Example 3: Simpson's rule for a function with no easy antiderivative (5 marks)

Use Simpson's rule with $n=4$ to estimate $\int_0^1\sqrt{1+x^3}\,dx$, giving your answer to 4 decimal places.

1. $h=0.25$ (B1).
2. Table:

| $x$ | 0 | 0.25 | 0.5 | 0.75 | 1 |
| --- | --- | --- | --- | --- | --- |
| $\sqrt{1+x^3}$ | 1 | 1.007782 | 1.060660 | 1.192424 | 1.414214 |

3. $S_4=\dfrac{0.25}{3}\big[1+1.414214+4(1.007782+1.192424)+2(1.060660)\big]$ (M1).
4. Bracket $=2.414214+4(2.200206)+2.121320=2.414214+8.800824+2.121320=13.336358$ (M1).
5. $S_4=\dfrac{13.336358}{12}=1.1114$ to 4 decimal places (A1). (A1 for correct rounding.)

### Example 4: mid-ordinate rule with radians (4 marks)

Use the mid-ordinate rule with $n=2$ to estimate $\int_0^{\pi/2}\sin x\,dx$, and state whether it is an overestimate or underestimate.

1. $h=\dfrac{\pi/2-0}{2}=\dfrac{\pi}{4}$ (B1).
2. The midpoints are $\dfrac{\pi}{8}$ and $\dfrac{3\pi}{8}$. Heights: $\sin\dfrac{\pi}{8}=0.382683$, $\sin\dfrac{3\pi}{8}=0.923880$ (M1; radians).
3. $M_2=\dfrac{\pi}{4}(0.382683+0.923880)=\dfrac{\pi}{4}(1.306563)=1.0262$ to 4 decimal places (A1).
4. The exact value is $1$, so the answer is an overestimate (the curve is concave down, so the midpoint rectangles stick out above it) (A1).

## Exam technique and mark-scheme wording

- **Show $h$ and the list of ordinates.** AQA gives a method mark for the correct $h$ and another for a fully correct substitution with the right weights. Write the table of $x$ and $f(x)$ values even if you can do it on the calculator.
- **Check the number of strips before Simpson's rule.** If a question says "use Simpson's rule with $n=6$", that is valid. If it says "use Simpson's rule with the values in the table", count the intervals first; if the table has an odd number of intervals you cannot use Simpson's rule directly (say so, or use the mid-ordinate or trapezium rule instead if the question allows).
- **Keep enough decimal places.** Use at least 4 decimal places (or 5) in every intermediate value; a premature rounded value often loses the accuracy mark. Give the final answer to the accuracy the question asks for (usually 3 or 4 decimal places, or 3 significant figures).
- **"Show that" questions.** These give the target value in the question. Show the full substitution and bracket, then the final line; the answer mark depends on a correct bracket being seen.
- **Error estimates.** When asked to "estimate the error" by doubling $n$, compare your two values and state which you believe is more accurate (the larger $n$). Saying "the error is about the difference between $S_n$ and $S_{2n}$" is usually enough at A-level.
- **Explanation marks (AO2).** "Explain why Simpson's rule is exact for a quadratic" needs the reason: the rule is derived by integrating the quadratic through three points, which for a quadratic reproduces the function itself. "Explain why $n$ must be even" needs: pairs of strips are needed, three ordinates per quadratic.
- **Over/underestimate questions.** For the mid-ordinate rule on a concave-down curve (like $\sin x$ on $[0,\pi/2]$) the midpoints give an overestimate; on a concave-up curve they give an underestimate. Simpson's rule is exact for cubics, so its error depends on the fourth derivative sign, which the question would tell you.
- **AQA wording.** Command words are "use", "estimate", "give your answer to 3 decimal places", "state whether your answer is an overestimate or underestimate". "Estimate" tells you that a numerical method is expected, not an antiderivative. If the question says "using the values in the table", do not recalculate the table.

## Common examiner mistakes

1. **Using an odd number of strips in Simpson's rule.** Simpson's rule needs an even $n$. If $n$ is odd you cannot apply it; recount the nodes: $n$ strips means $n+1$ ordinates.
2. **Wrong weight pattern.** The sequence is $1,4,2,4,\dots,4,1$. Always multiply odd-index ordinates by $4$ and even interior ordinates by $2$; the endpoints have weight $1$.
3. **Forgetting the $\dfrac{h}{3}$ factor** or using $h$ instead of $\dfrac{h}{3}$ in Simpson's rule. The factor is $\dfrac{h}{3}$ for Simpson's rule and $h$ for the mid-ordinate rule.
4. **Using strip endpoints instead of midpoints in the mid-ordinate rule.** The mid-ordinate rule uses $a+\tfrac12h$, $a+\tfrac32h$, and so on, never $x_0$ or $x_n$.
5. **Degrees instead of radians.** Use radians for all trigonometric values in numerical integration unless told otherwise.
6. **Rounding numbers too early.** For example, rounding $e^{0.25}$ to $1.28$ before adding gives a wrong final decimal. Keep 4 to 5 decimal places and round only the final answer.
7. **Giving the exact value instead of the numerical estimate** when the question asks to "use Simpson's rule". You earn no method marks for $\ln 2$ if the question requires the rule's estimate.
8. **Wrong sign or wrong limits when the function is below the axis.** The rule estimates the signed integral; if the curve crosses the axis, the negative parts subtract automatically when you use the ordered formula.

## Self-check quiz

1. Use the mid-ordinate rule with $n=4$ to estimate $\int_0^2 x^2\,dx$.
2. Use Simpson's rule with $n=2$ to estimate $\int_0^1 e^x\,dx$, to 4 decimal places.
3. State why Simpson's rule requires an even number of strips.
4. Which of the two rules in this note is exact for cubic functions?
5. Use the mid-ordinate rule with $n=2$ to estimate $\int_0^1 \dfrac{1}{1+x}\,dx$, to 4 decimal places.
6. Use Simpson's rule with $n=4$ to estimate $\int_0^1 \dfrac{1}{1+x}\,dx$, to 4 decimal places.
7. What is the value of $h$ if Simpson's rule is used on $\int_1^4 f(x)\,dx$ with $n=6$?
8. Use the mid-ordinate rule with $n=2$ to estimate $\int_0^{\pi/2}\sin x\,dx$, to 4 decimal places. State whether this is an overestimate.

```youtube
id: WvhoOrzjMVY
title: AQA A-Level Further Maths J1-01 Numerical Methods: Deriving the Mid-Ordinate Rule
channel: TLMaths
```

```youtube
id: jp_nToaC2mY
title: AQA A-Level Further Maths J1-03 Numerical Methods: Deriving Simpson’s Rule
channel: TLMaths
```

## Self-check answers

1. $h=0.5$. Midpoints $0.25,0.75,1.25,1.75$; squares $0.0625,0.5625,1.5625,3.0625$, sum $5.25$. $M_4=0.5\times5.25=2.625$. (The exact value is $\frac83=2.6667$.) (B1, M1, A1)
2. $h=0.5$, $f(0)=1$, $f(0.5)=1.648721$, $f(1)=2.718282$. $S_2=\dfrac{0.5}{3}\big[1+2.718282+4(1.648721)\big]=1.7189$ (1.718861). (B1, M1, A1)
3. The rule is built by fitting a quadratic through three ordinates, which covers a pair of strips. So strips must come in pairs and $n$ must be even. (B1)
4. Simpson's rule is exact for quadratics and cubics. (The mid-ordinate rule is exact only for linear functions.) (B1)
5. $h=0.5$. Midpoints $0.25$ and $0.75$: $\dfrac{1}{1.25}=0.8$ and $\dfrac{1}{1.75}=0.571429$. Sum $=1.371429$. $M_2=0.5\times1.371429=0.6857$ to 4 decimal places. (The exact value is $\ln 2=0.6931$.) (M1, A1)
6. $h=0.25$. Values: $1,\;0.8,\;0.666667,\;0.571429,\;0.5$. $S_4=\dfrac{0.25}{3}\big[1+0.5+4(0.8+0.571429)+2(0.666667)\big]=\dfrac{0.25}{3}(8.319048)=0.6933$ to 4 decimal places (0.693254). (M1, A1)
7. $h=\dfrac{b-a}{n}=\dfrac{4-1}{6}=0.5$. (B1)
8. $h=\dfrac{\pi}{4}$. Midpoints $\dfrac{\pi}{8}$ and $\dfrac{3\pi}{8}$: heights $0.382683$ and $0.923880$, sum $1.306563$. $M_2=\dfrac{\pi}{4}\times1.306563=1.0262$ to 4 decimal places. It is an overestimate because $\sin x$ is concave down on $[0,\pi/2]$ and the exact value is $1$. (M1, A1, B1)
