**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 2 – statistics, SD5.

## What you need to know

A **continuous random variable** is a random quantity that can take any value in an interval, such as a lifetime, a weight or a waiting time. You met $E(X)$ and $\operatorname{Var}(X)$ for discrete variables earlier in the course. This note extends those ideas to continuous variables and to functions of them.

**Analogy:** think of a cake whose shape is given by the probability density function. The area of the whole cake is 1 (certainty). $E(X)$ is the point on the knife line where it would balance, and $\operatorname{Var}(X)$ measures how spread out the cake is around that balance point. A linear transformation stretches or shifts the cake: shifting moves the balance point, stretching also stretches the spread.

### 1. What you already have: a density function

For a continuous random variable $X$ with probability density function (pdf) $f(x)$:

1. $f(x)\ge0$ for all $x$.
2. $\int_{-\infty}^{\infty} f(x)\,dx=1$ (total probability is 1).
3. $P(a\le X\le b)=\int_a^b f(x)\,dx$ (probability is area under the curve).
4. $P(X=x)=0$ for every single value $x$, because an area with zero width is zero. So $\le$ and $<$ give the same answers for continuous variables.

### 2. Mean and variance of a continuous variable

The mean (expectation) is
$$E(X)=\int_{-\infty}^{\infty} x\,f(x)\,dx.$$
The mean of the square is
$$E(X^2)=\int_{-\infty}^{\infty} x^2\,f(x)\,dx.$$
The variance is
$$\operatorname{Var}(X)=E(X^2)-[E(X)]^2,$$
and the standard deviation is $\sigma=\sqrt{\operatorname{Var}(X)}$.

**Why $E(X^2)-[E(X)]^2$?** Write $Y=X$, so $X=X-\mu+\mu$ where $\mu=E(X)$. Squaring and taking means gives $E(X^2)=E((X-\mu)^2)+2\mu E(X-\mu)+\mu^2$. But $E(X-\mu)=0$, so $E(X^2)=\operatorname{Var}(X)+\mu^2$. Rearranging gives the rule.

### 3. Functions of a continuous variable: $E(g(X))$

For any function $g$,
$$E(g(X))=\int_{-\infty}^{\infty} g(x)\,f(x)\,dx.$$
In words: apply $g$ to the value $x$ inside the integral, not to the answer for $E(X)$. So $E(X^2)$ is NOT $[E(X)]^2$, and $E(1/X)$ is NOT $1/E(X)$.

Numbered method for $E(g(X))$:

1. Write down the interval where $f(x)\ne0$; outside it $f(x)=0$.
2. Set up $\int g(x)f(x)\,dx$ with limits of the support.
3. Integrate term by term.
4. Substitute the limits; give an exact value or 3 significant figures.

### 4. Linear functions: $E(aX+b)$ and $\operatorname{Var}(aX+b)$

For constants $a$ and $b$, and $X=aX+b$ a linear function of $X$:

$$E(aX+b)=a\,E(X)+b,$$
$$\operatorname{Var}(aX+b)=a^2\,\operatorname{Var}(X).$$

**Derivation of the mean rule.**
$$E(aX+b)=\int (ax+b)f(x)\,dx=a\int x f(x)\,dx+b\int f(x)\,dx=aE(X)+b(1)=aE(X)+b.$$

**Derivation of the variance rule.** Write $Y=aX+b$. Then $E(Y)=a\mu+b$ where $\mu=E(X)$, so
$$Y-E(Y)=a(X-\mu).$$
Hence $\operatorname{Var}(Y)=E(a^2(X-\mu)^2)=a^2E((X-\mu)^2)=a^2\operatorname{Var}(X)$.

Points to remember:

- Adding $b$ moves the mean by $b$ but does not change the spread.
- Multiplying by $a$ multiplies the mean by $a$ and the variance by $a^2$ (the square, always positive).
- The standard deviation multiplies by $\lvert a\rvert$: $\sigma_{aX+b}=\lvert a\rvert\sigma_X$.
- If $a$ is negative, the variance is still multiplied by $a^2$, not by a negative number.

### 5. Finding unknowns from $E(X)$ or $\operatorname{Var}(X)$

When a pdf contains an unknown constant $k$:

1. Use $\int f(x)\,dx=1$ to find $k$.
2. Compute $E(X)$ and $E(X^2)$ by integration.
3. Use $\operatorname{Var}(X)=E(X^2)-[E(X)]^2$.
4. If a transformed variable $Y=aX+b$ has a given mean or variance, convert back: $E(X)=\dfrac{E(Y)-b}{a}$ and $\operatorname{Var}(X)=\dfrac{\operatorname{Var}(Y)}{a^2}$.

## Key terms

| Term | Meaning |
| --- | --- |
| Continuous random variable | A variable that can take any value in an interval; each single value has probability 0 |
| Probability density function (pdf) | A function $f(x)\ge0$ with total area $\int f(x)\,dx=1$; probability is area under it |
| Support | The set of $x$ for which $f(x)\ne0$ |
| Expectation $E(X)$ | The mean value $\int x f(x)\,dx$ |
| $E(g(X))$ | The mean of the transformed variable $g(X)$, equal to $\int g(x)f(x)\,dx$ |
| $E(X^2)$ | The mean of the square, equal to $\int x^2 f(x)\,dx$ |
| Variance | $\operatorname{Var}(X)=E(X^2)-[E(X)]^2$, a measure of spread |
| Standard deviation | $\sigma=\sqrt{\operatorname{Var}(X)}$, spread in the units of $X$ |
| Linear function | A transformation of the form $Y=aX+b$ with constants $a$ and $b$ |
| Scale factor | The constant $a$ in $Y=aX+b$; variance scales by $a^2$ |
| Mean of $aX+b$ | $E(aX+b)=aE(X)+b$ |
| Variance of $aX+b$ | $\operatorname{Var}(aX+b)=a^2\operatorname{Var}(X)$ |
| Units of variance | The square of the units of $X$ (for example m$^2$ when $X$ is in metres) |

## Worked examples

### Example 1: mean and variance of a continuous variable (5 marks)

$X$ has pdf $f(x)=\dfrac{3}{8}x^2$ for $0\le x\le2$, and $0$ otherwise. Find $E(X)$ and $\operatorname{Var}(X)$.

1. Check total probability: $\int_0^2 \dfrac{3}{8}x^2\,dx=\dfrac{3}{8}\left[\dfrac{x^3}{3}\right]_0^2=\dfrac{3}{8}\cdot\dfrac{8}{3}=1$ ✓ (B1).
2. $E(X)=\int_0^2 x\cdot\dfrac{3}{8}x^2\,dx=\dfrac{3}{8}\int_0^2 x^3\,dx=\dfrac{3}{8}\left[\dfrac{x^4}{4}\right]_0^2=\dfrac{3}{8}\cdot4=\dfrac32$ (M1 A1).
3. $E(X^2)=\int_0^2 x^2\cdot\dfrac{3}{8}x^2\,dx=\dfrac{3}{8}\left[\dfrac{x^5}{5}\right]_0^2=\dfrac{3}{8}\cdot\dfrac{32}{5}=\dfrac{12}{5}$ (M1 A1).
4. $\operatorname{Var}(X)=E(X^2)-[E(X)]^2=\dfrac{12}{5}-\dfrac94=\dfrac{48-45}{20}=\dfrac{3}{20}=0.15$ (A1).

Units: $\operatorname{Var}(X)$ is in the square of the units of $X$; the standard deviation is $\sqrt{0.15}\approx0.387$.

### Example 2: a function of $X$ and a linear transformation (5 marks)

For the same $X$ as Example 1, find $E(3X^2-2X+1)$ and $\operatorname{Var}(4-2X)$.

1. By linearity of expectation (apply the formula to $g(x)=3x^2-2x+1$):
$$E(3X^2-2X+1)=3E(X^2)-2E(X)+1.$$
2. Substitute the values: $3\left(\dfrac{12}{5}\right)-2\left(\dfrac32\right)+1=\dfrac{36}{5}-3+1=\dfrac{36}{5}-2=\dfrac{26}{5}=5.2$ (M1 A1).
3. For $Y=4-2X$: $E(Y)=4-2E(X)=4-3=1$ (A1).
4. $\operatorname{Var}(Y)=(-2)^2\operatorname{Var}(X)=4\cdot\dfrac{3}{20}=\dfrac{3}{5}=0.6$ (M1 A1).

Do not compute $E(3X^2)$ as $3[E(X)]^2$: that is a different quantity.

### Example 3: $E(1/X)$ is not $1/E(X)$ (4 marks)

For the same $X$, find $E\left(\dfrac1X\right)$ and compare it with $\dfrac{1}{E(X)}$.

1. $E\left(\dfrac1X\right)=\int_0^2 \dfrac1x\cdot\dfrac{3}{8}x^2\,dx=\dfrac{3}{8}\int_0^2 x\,dx$ (M1).
2. Integrate: $\dfrac{3}{8}\left[\dfrac{x^2}{2}\right]_0^2=\dfrac{3}{8}\cdot2=\dfrac34=0.75$ (A1).
3. Meanwhile $\dfrac{1}{E(X)}=\dfrac{1}{1.5}=\dfrac23\approx0.667$ (B1).
4. The two are different ($0.75\ne0.667$): $E(1/X)\ne1/E(X)$ in general. Only linear functions pass through expectation unchanged (A1).

### Example 4: finding constants from a transformed variable (5 marks)

$Y=3X+2$ where $X$ is continuous with $E(X)=1.5$ and $\operatorname{Var}(X)=0.15$. It is known that $E(Y)=6.5$ and $\operatorname{Var}(Y)=1.35$. Check the values, and find $E(X^2)$.

1. $E(Y)=3(1.5)+2=4.5+2=6.5$ ✓ (M1 A1).
2. $\operatorname{Var}(Y)=3^2(0.15)=9(0.15)=1.35$ ✓ (M1).
3. From $\operatorname{Var}(X)=E(X^2)-[E(X)]^2$: $E(X^2)=\operatorname{Var}(X)+[E(X)]^2=0.15+2.25=2.4$ (A1).
4. So $E(X^2)=2.4$; notice this equals the answer $\dfrac{12}{5}$ from Example 1 (A1).

## Exam technique and mark-scheme wording

- Method marks come from writing the integral $\int x f(x)\,dx$ or $\int g(x)f(x)\,dx$ with the correct limits (the support of $f$). An unsupported answer gets no marks.
- Always state the support. If the question says "and $0$ otherwise", quote it in your integral limits.
- A1 marks are for the exact value or the value to the required accuracy. Give an exact fraction or surd unless the question asks for 3 significant figures.
- Show the check $\int f(x)\,dx=1$ when a pdf contains an unknown constant: this often earns the first mark and catches errors early.
- Command words: "find" needs the value; "show that" needs the algebra leading to the printed result; "state" needs no working but must be correct.
- For a linear transformation, write the rule explicitly: $E(aX+b)=aE(X)+b$ and $\operatorname{Var}(aX+b)=a^2\operatorname{Var}(X)$. Quoting the rule is often a B1 mark.
- Keep units: if $X$ is a length in cm, $E(X)$ is in cm and $\operatorname{Var}(X)$ is in cm$^2$. A final answer with the wrong units can lose the accuracy mark.
- Do not round early. Carry fractions or 4 significant figures through and round at the end.

## Common examiner mistakes

1. **Squaring the mean instead of the variance.** $\operatorname{Var}(aX+b)=a^2\operatorname{Var}(X)$, not $a\operatorname{Var}(X)$ and not $a^2E(X)$.
2. **Using $E(X^2)=[E(X)]^2$.** The two are different unless $X$ is constant. Always compute $E(X^2)=\int x^2 f(x)\,dx$ separately.
3. **Assuming $E(1/X)=1/E(X)$.** Functions other than linear ones do not pass through expectation; integrate $g(x)f(x)$.
4. **Forgetting the support in the limits.** Integrating from $-\infty$ to $\infty$ without splitting at the support blocks of the pdf gives wrong values.
5. **Using a negative value for $\operatorname{Var}(aX+b)$.** The variance is multiplied by $a^2$, which is positive even when $a$ is negative.
6. **Confusing $\operatorname{Var}(X)$ with the standard deviation.** The variance is in squared units; take the square root for the standard deviation.
7. **Subtracting instead of using the formula.** $\operatorname{Var}(X)\ne E(X^2)-E(X)$; the second term must be $[E(X)]^2$.
8. **Rounding the mean before computing the variance.** Use the exact $E(X)$ inside $E(X^2)-[E(X)]^2$.

## Self-check quiz

1. $X$ has pdf $f(x)=\dfrac{x}{2}$ for $0\le x\le2$ and $0$ otherwise. Find $E(X)$ and $\operatorname{Var}(X)$.
2. For the $X$ in Question 1, find $E(2X+5)$ and $\operatorname{Var}(2X+5)$.
3. For the $X$ in Question 1, find $E(X^2)$ and hence $E(X^2-3X)$.
4. $Y=4-3X$ where $E(X)=2$ and $\operatorname{Var}(X)=5$. Find $E(Y)$ and $\operatorname{Var}(Y)$.
5. $X$ has pdf $f(x)=kx$ for $0\le x\le a$ and $0$ otherwise, where $k=\dfrac{2}{a^2}$. Show that $E(X)=\dfrac{2a}{3}$.
6. For the $X$ in Question 5, find $\operatorname{Var}(X)$ in terms of $a$.
7. $X$ has pdf $f(x)=\dfrac12$ for $0\le x\le2$. Explain why $E(1/X)$ cannot be found from the formula $1/E(X)$ and state what happens if you try to integrate $g(x)=\dfrac1x$ over the support.
8. A variable $X$ has $E(X^2)=9.5$ and $\operatorname{Var}(X)=1.25$. Find $E(X)$ given that $E(X)>0$.

## Self-check answers

1. Check: $\int_0^2 \dfrac x2\,dx=\dfrac14[x^2]_0^2=1$ ✓. $E(X)=\int_0^2 \dfrac{x^2}{2}\,dx=\dfrac12\cdot\dfrac83=\dfrac43$. $E(X^2)=\int_0^2 \dfrac{x^3}{2}\,dx=\dfrac12\cdot4=2$. $\operatorname{Var}(X)=2-\dfrac{16}{9}=\dfrac29$. (M1 for each integral, A1)
2. $E(2X+5)=2\cdot\dfrac43+5=\dfrac83+5=\dfrac{23}{3}$. $\operatorname{Var}(2X+5)=4\cdot\dfrac29=\dfrac89$. (M1 A1 each)
3. $E(X^2)=2$ (from Question 1). $E(X^2-3X)=E(X^2)-3E(X)=2-3\cdot\dfrac43=2-4=-2$. (M1 A1)
4. $E(Y)=4-3(2)=-2$. $\operatorname{Var}(Y)=(-3)^2(5)=45$. (M1 A1 each)
5. $\int_0^a kx\,dx=k\dfrac{a^2}{2}=\dfrac{2}{a^2}\cdot\dfrac{a^2}{2}=1$ ✓. $E(X)=\int_0^a x\cdot\dfrac{2x}{a^2}\,dx=\dfrac{2}{a^2}\left[\dfrac{x^3}{3}\right]_0^a=\dfrac{2a}{3}$. (B1 M1 A1)
6. $E(X^2)=\int_0^a x^2\cdot\dfrac{2x}{a^2}\,dx=\dfrac{2}{a^2}\left[\dfrac{x^4}{4}\right]_0^a=\dfrac{a^2}{2}$. $\operatorname{Var}(X)=\dfrac{a^2}{2}-\dfrac{4a^2}{9}=\dfrac{9a^2-8a^2}{18}=\dfrac{a^2}{18}$. (M1 A1)
7. $1/X$ is not a linear function, so the linear rule does not apply. Since $f(x)=\dfrac12>0$ at $x=0$, the integral $\int_0^2 \dfrac1x\cdot\dfrac12\,dx$ diverges (the integrand tends to infinity at $0$), so $E(1/X)$ does not exist. $1/E(X)=1/1=1$ is not the answer. (B1 B1)
8. $[E(X)]^2=E(X^2)-\operatorname{Var}(X)=9.5-1.25=8.25$, so $E(X)=\sqrt{8.25}\approx2.87$ (positive root). (M1 A1)
