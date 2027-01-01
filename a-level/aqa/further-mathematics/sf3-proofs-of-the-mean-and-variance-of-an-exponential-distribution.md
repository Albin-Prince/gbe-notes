**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 2 – statistics, SF3.

## What you need to know

**Analogy:** the mean and variance of the exponential come from the factorial integral $\int_0^\infty x^n e^{-x}\,dx = n!$. Each integration by parts peels off one power of $x$ and one factor of $n$, like unwinding a clock spring.

### 1. What has to be proved

For $X \sim \operatorname{Exp}(\lambda)$ with density $f(x) = \lambda e^{-\lambda x}$ for $x \ge 0$:

1. $E(X) = \frac{1}{\lambda}$;
2. $E(X^2) = \frac{2}{\lambda^2}$;
3. $\operatorname{Var}(X) = E(X^2) - (E(X))^2 = \frac{2}{\lambda^2} - \frac{1}{\lambda^2} = \frac{1}{\lambda^2}$;
4. standard deviation $= \sqrt{\operatorname{Var}(X)} = \frac{1}{\lambda}$.

The method is always the definition of expectation for a continuous random variable: $E(g(X)) = \int g(x)f(x)\,dx$ over the support.

### 2. Proof of $E(X) = 1/\lambda$ by integration by parts

Start from the definition:

$$E(X) = \int_0^\infty x \lambda e^{-\lambda x}\,dx.$$

Use integration by parts $\int u\,dv = uv - \int v\,du$ with $u = x$ and $dv = \lambda e^{-\lambda x}\,dx$. Then $du = dx$ and $v = -e^{-\lambda x}$:

$$E(X) = \left[-x e^{-\lambda x}\right]_0^\infty + \int_0^\infty e^{-\lambda x}\,dx.$$

The boundary term is zero: at $\infty$, $x e^{-\lambda x} \to 0$ because the exponential decays faster than $x$ grows; at 0, $0 \times 1 = 0$. The remaining integral is

$$\int_0^\infty e^{-\lambda x}\,dx = \left[-\frac{1}{\lambda}e^{-\lambda x}\right]_0^\infty = 0 - \left(-\frac{1}{\lambda}\right) = \frac{1}{\lambda}.$$

Hence $E(X) = \frac{1}{\lambda}$.

### 3. Proof of $E(X^2) = 2/\lambda^2$

By the same method with $u = x^2$ and $dv = \lambda e^{-\lambda x}\,dx$ (so $v = -e^{-\lambda x}$, $du = 2x\,dx$):

$$E(X^2) = \left[-x^2 e^{-\lambda x}\right]_0^\infty + \int_0^\infty 2x e^{-\lambda x}\,dx.$$

The boundary term is 0 again. In the remaining integral, write $2x e^{-\lambda x} = \frac{2}{\lambda}\,x\lambda e^{-\lambda x}$ to recognise $E(X)$:

$$E(X^2) = \frac{2}{\lambda}\int_0^\infty x\lambda e^{-\lambda x}\,dx = \frac{2}{\lambda} \cdot \frac{1}{\lambda} = \frac{2}{\lambda^2}.$$

Then $\operatorname{Var}(X) = E(X^2) - (E(X))^2 = \frac{2}{\lambda^2} - \left(\frac{1}{\lambda}\right)^2 = \frac{1}{\lambda^2}$ and the standard deviation is $\frac{1}{\lambda}$.

### 4. The reduction formula route

Define $I_n = \int_0^\infty x^n e^{-x}\,dx$ for a whole number $n \ge 0$. Integration by parts with $u = x^n$, $dv = e^{-x}\,dx$ gives

$$I_n = \left[-x^n e^{-x}\right]_0^\infty + n\int_0^\infty x^{n-1}e^{-x}\,dx = n I_{n-1},$$

because the boundary term vanishes for $n \ge 1$. With $I_0 = \int_0^\infty e^{-x}\,dx = 1$, the recurrence gives $I_n = n!$.

Now substitute $u = \lambda x$ in the expectation integral (so $x = u/\lambda$ and $dx = du/\lambda$):

$$E(X^n) = \int_0^\infty x^n \lambda e^{-\lambda x}\,dx = \frac{1}{\lambda^n}\int_0^\infty u^n e^{-u}\,du = \frac{n!}{\lambda^n}.$$

Check: $n = 1$ gives $1/\lambda$, $n = 2$ gives $2/\lambda^2$, $n = 3$ gives $6/\lambda^3$.

### 5. Skewness and the median

From $E(X)$, $E(X^2)$ and $E(X^3) = 6/\lambda^3$ the distribution is right-skewed: the skewness coefficient is 2, a fixed positive number for every $\lambda$ (the score $z = (x - 1/\lambda)/(1/\lambda)$ removes the scale). A sign check: $P(X > E(X)) = e^{-1} \approx 0.368 < 0.5$, so the mean lies to the right of the median $m = \ln 2 / \lambda \approx 0.693/\lambda$.

### 6. Method for a proof question

1. Write $E(X) = \int_0^\infty x f(x)\,dx$ (or the definition you need).
2. State the integration-by-parts choices: $u$ and $dv$.
3. Evaluate the boundary term and say why it is zero at both ends.
4. Evaluate the remaining integral and simplify.
5. For variance, find $E(X^2)$ the same way, then use $\operatorname{Var}(X) = E(X^2) - (E(X))^2$.

## Key terms

| Term | Meaning |
| --- | --- |
| Expectation, $E(X)$ | The long-run mean of $X$: $\int x f(x)\,dx$ over the support |
| $E(g(X))$ | $\int g(x)f(x)\,dx$ over the support |
| $E(X^2)$ | The mean of the squares; used to find the variance |
| Variance | $E(X^2) - (E(X))^2$, a measure of spread squared |
| Standard deviation | The square root of the variance |
| Integration by parts | $\int u\,dv = uv - \int v\,du$; the main tool for polynomial times exponential integrals |
| Reduction formula | A recurrence such as $I_n = nI_{n-1}$ that reduces an integral to a smaller index |
| Boundary term | The $[uv]$ part of integration by parts; here it is zero at 0 and at infinity |
| Improper integral | An integral with limit of infinity, evaluated as a limit |
| Factorial integral | $\int_0^\infty x^n e^{-x}\,dx = n!$ |
| Skewness | A measure of asymmetry; for the exponential it is 2 (positive, right-skewed) |
| Median | The value $m$ with $P(X \le m) = 0.5$; for the exponential $m = \ln 2/\lambda$ |

## Worked examples

### Example 1: prove $E(X) = 1/\lambda$ (2 marks)

The random variable $X$ has density $f(x) = \lambda e^{-\lambda x}$ for $x \ge 0$. Prove that $E(X) = \frac{1}{\lambda}$.

Solution: $E(X) = \int_0^\infty x\lambda e^{-\lambda x}\,dx$ (M1 definition). Take $u = x$, $dv = \lambda e^{-\lambda x}\,dx$, so $du = dx$, $v = -e^{-\lambda x}$ (M1). Then

$$E(X) = \left[-xe^{-\lambda x}\right]_0^\infty + \int_0^\infty e^{-\lambda x}\,dx.$$

The first term is 0 at both limits, since $xe^{-\lambda x} \to 0$ as $x \to \infty$ (A1). $\int_0^\infty e^{-\lambda x}\,dx = \left[-\frac{1}{\lambda}e^{-\lambda x}\right]_0^\infty = \frac{1}{\lambda}$ (M1 A1).

### Example 2: prove $\operatorname{Var}(X) = 1/\lambda^2$ (2 marks)

For the same $X$, prove that $\operatorname{Var}(X) = \frac{1}{\lambda^2}$.

Solution: $E(X^2) = \int_0^\infty x^2\lambda e^{-\lambda x}\,dx$ (M1). With $u = x^2$, $dv = \lambda e^{-\lambda x}\,dx$: $E(X^2) = \left[-x^2e^{-\lambda x}\right]_0^\infty + \int_0^\infty 2xe^{-\lambda x}\,dx$ (M1). The boundary term vanishes, and $\int_0^\infty 2xe^{-\lambda x}\,dx = \frac{2}{\lambda}\int_0^\infty x\lambda e^{-\lambda x}\,dx = \frac{2}{\lambda} \cdot \frac{1}{\lambda} = \frac{2}{\lambda^2}$ (M1 A1). So $\operatorname{Var}(X) = E(X^2) - (E(X))^2 = \frac{2}{\lambda^2} - \frac{1}{\lambda^2} = \frac{1}{\lambda^2}$ (M1 A1).

### Example 3: reduction formula and $E(X^2)$ (2 marks)

Using $I_n = \int_0^\infty x^n e^{-x}\,dx$, show that $I_n = n!$ and hence show that $E(X^2) = 2/\lambda^2$ for $X \sim \operatorname{Exp}(\lambda)$.

Solution: $I_n = \left[-x^ne^{-x}\right]_0^\infty + n\int_0^\infty x^{n-1}e^{-x}\,dx = nI_{n-1}$ (M1 A1), with $I_0 = 1$ (B1), so $I_n = n \times (n-1) \times \dots \times 1 = n!$ (A1). Substituting $u = \lambda x$: $E(X^2) = \int_0^\infty x^2\lambda e^{-\lambda x}\,dx = \frac{1}{\lambda^2}\int_0^\infty u^2e^{-u}\,du = \frac{2}{\lambda^2}$ (M1 A1).

### Example 4: using the results in context (2 marks)

The waiting time $T$ minutes until the next call at a centre satisfies $T \sim \operatorname{Exp}(0.2)$. Write down $E(T)$ and $\operatorname{Var}(T)$, and use a probability to show that $T$ is right-skewed with mean greater than the median.

Solution: $E(T) = 1/0.2 = 5$ minutes (A1); $\operatorname{Var}(T) = 1/0.2^2 = 25$ minutes$^2$ (A1). Median $= \ln 2/0.2 \approx 3.47$ minutes, less than 5. Also $P(T > 5) = e^{-1} \approx 0.368 < 0.5$, so the median is below 5 and the long right tail pulls the mean above the median (M1 A1): the distribution is right-skewed.

## Exam technique and mark-scheme wording

- "Prove" or "show that" questions need the definition written down first: $E(X) = \int_0^\infty x f(x)\,dx$. Writing only the answer earns no marks.
- Name the integration-by-parts choices ("take $u = x$, $dv = \lambda e^{-\lambda x}dx$") to secure the method mark.
- Say why the boundary term vanishes: "$xe^{-\lambda x} \to 0$ as $x \to \infty$" earns a reasoning mark. Do not simply drop it.
- For variance, always finish with $\operatorname{Var}(X) = E(X^2) - (E(X))^2$; a variance left as $2/\lambda^2$ loses the last mark.
- When a reduction formula is requested, state $I_0$ and the recurrence $I_n = nI_{n-1}$, then conclude $I_n = n!$ by induction or by listing the product.
- Give final variance in squared units and the standard deviation in the ordinary units.
- Substitute the numerical $\lambda$ only at the end of a proof; do the algebra in symbols first.

## Common examiner mistakes

1. Using $\operatorname{Var}(X) = E(X^2)$ and forgetting to subtract $(E(X))^2$.
2. Dropping the boundary term without a reason; the mark scheme wants the limit statement $x^n e^{-\lambda x} \to 0$.
3. Forgetting the factor $\lambda$ in the density when integrating: $E(X) = \int_0^\infty x e^{-\lambda x}\,dx$ gives $1/\lambda^2$, not $1/\lambda$.
4. Choosing $u = \lambda e^{-\lambda x}$ and $dv = x\,dx$ for integration by parts; the polynomial must be $u$ so that it differentiates to something simpler.
5. Confusing the standard deviation with the variance: standard deviation $= 1/\lambda$ (same number as the mean), variance $= 1/\lambda^2$.
6. Writing the median as $1/\lambda$; the median is $\ln 2/\lambda$, less than the mean.
7. Stating the skewness as 0 (symmetric) because "the mean and standard deviation are equal"; equal mean and standard deviation does not mean symmetry.
8. In the reduction formula, using $I_0 = 0$; $I_0 = \int_0^\infty e^{-x}\,dx = 1$.

## Self-check quiz

1. State $E(X)$ and $\operatorname{Var}(X)$ for $X \sim \operatorname{Exp}(\lambda)$.
2. For $T \sim \operatorname{Exp}(0.2)$ (minutes), state the mean and standard deviation of $T$.
3. State what is meant by $I_n$ and write the reduction relation between $I_n$ and $I_{n-1}$.
4. Evaluate $\int_0^\infty x^3 e^{-x}\,dx$.
5. For $X \sim \operatorname{Exp}(4)$, find $E(X^2)$ and $\operatorname{Var}(X)$.
6. For $X \sim \operatorname{Exp}(\lambda)$, show that $P(X > E(X)) = e^{-1}$ and use it to explain why the mean is greater than the median.
7. For $X \sim \operatorname{Exp}(0.5)$, find $E(X^3)$.
8. Explain why the boundary term $[-x^2e^{-\lambda x}]_0^\infty$ is zero, and state one difference between the variance and the standard deviation of $X \sim \operatorname{Exp}(1)$.

## Self-check answers

1. $E(X) = 1/\lambda$ and $\operatorname{Var}(X) = 1/\lambda^2$. (A1 A1)
2. Mean $= 1/0.2 = 5$ minutes; standard deviation $= \sqrt{25} = 1/0.2 = 5$ minutes. (M1 A1)
3. $I_n = \int_0^\infty x^n e^{-x}\,dx$; $I_n = nI_{n-1}$ for $n \ge 1$, with $I_0 = 1$. (B1 B1)
4. $I_3 = 3! = 6$. (M1 for reduction, A1)
5. $E(X^2) = 2/\lambda^2 = 2/16 = 1/8 = 0.125$; $\operatorname{Var}(X) = 1/\lambda^2 = 1/16 = 0.0625$. (A1 A1)
6. $E(X) = 1/\lambda$, so $P(X > 1/\lambda) = e^{-\lambda \times 1/\lambda} = e^{-1} \approx 0.368$ (M1 A1). Since $P(X > \text{mean}) = 0.368 < 0.5$, the mean lies to the right of the median; the distribution is right-skewed (A1).
7. $E(X^3) = 3!/\lambda^3 = 6/0.5^3 = 6/0.125 = 48$. (M1 formula, A1)
8. At $x = 0$ the factor $x^2$ makes the term 0; as $x \to \infty$ the exponential decays faster than $x^2$ grows, so $x^2e^{-\lambda x} \to 0$ (B1). For $\lambda = 1$: variance $= 1$, standard deviation $= 1$; variance is in squared units, standard deviation in ordinary units (B1).
