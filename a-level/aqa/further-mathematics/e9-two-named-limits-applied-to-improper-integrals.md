**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, E9.

## What you need to know

Some improper integrals have a factor that goes to zero at one end and a factor that goes to infinity. Then the limit is not obvious: $0\times\infty$ is an indeterminate form. Two standard limits tell us which factor wins. They are the two "named limits" for this specification point:

$$\lim_{x\to\infty}x^ke^{-x}=0\qquad(k>0),$$

$$\lim_{x\to0^+}x^k\ln x=0\qquad(k>0).$$

Here $k$ is any positive power, including fractions such as $\frac12$. The second limit uses the right-hand limit because $\ln x$ is only real for $x>0$. These limits let us decide whether integrals such as $\int_0^1x^a\ln x\,dx$ and $\int_1^\infty x^be^{-x}\,dx$ converge, and they make the boundary terms in reductions vanish.

**Analogy:** an exponential decay $e^{-x}$ is a car that slows down for ever; a power $x^k$ is a distance that keeps growing. The first limit says the slowing wins: the distance stops mattering. A logarithm is a very slow-growing quantity, so near zero a small power $x^k$ shrinks faster than $\ln x$ falls.

### 1. Why the first limit is true

Write $x^ke^{-x}=\dfrac{x^k}{e^x}$ for $k>0$. The numerator and the denominator both go to infinity, so use L'Hôpital's rule repeatedly: each differentiation lowers the power of $x$ by 1 while $e^x$ stays $e^x$. After $m$ steps (with $m$ the whole part of $k$ plus one),

$$\lim_{x\to\infty}\frac{x^k}{e^x}=\lim_{x\to\infty}\frac{\text{constant}}{e^x}=0.$$

For example $\lim_{x\to\infty}\frac{x^2}{e^x}=\lim\frac{2x}{e^x}=\lim\frac{2}{e^x}=0$. The same works for fractional powers, and with $e^{-x}$ replaced by $e^{-ax}$ for $a>0$.

### 2. Why the second limit is true

Write $x^k\ln x=\dfrac{\ln x}{x^{-k}}$ for $k>0$. As $x\to0^+$, the numerator goes to $-\infty$ and the denominator $x^{-k}\to+\infty$, so L'Hôpital's rule applies:

$$\lim_{x\to0^+}\frac{\ln x}{x^{-k}}=\lim_{x\to0^+}\frac{1/x}{-kx^{-k-1}}=\lim_{x\to0^+}\frac{-x^k}{k}=0.$$

For example with $k=\frac12$: $\lim_{x\to0^+}\sqrt x\ln x=\lim\frac{\ln x}{x^{-1/2}}=\lim\frac{1/x}{-\frac12x^{-3/2}}=\lim(-2\sqrt x)=0$. More generally $\lim_{x\to0^+}x^k(\ln x)^m=0$ for any $k>0$ and any whole number $m$, by repeating the rule $m$ times.

### 3. Using the limits on improper integrals

Near $x=0$, $x^a\ln x$ is integrable when $a>-1$: the log grows slowly, and the power $x^a$ decays fast enough once integrated. Integrate by parts with $u=\ln x$, $dv=x^a\,dx$:

$$I=\int_0^1x^a\ln x\,dx=\left[\frac{x^{a+1}}{a+1}\ln x\right]_0^1-\int_0^1\frac{x^a}{a+1}\,dx.$$

At $x=1$, $\ln1=0$. At $x=0$, $\frac{x^{a+1}}{a+1}\ln x\to0$ by the second named limit with $k=a+1>0$. So the boundary term is zero and

$$\int_0^1x^a\ln x\,dx=-\frac{1}{(a+1)^2}\qquad(a>-1).$$

At $x=\infty$, $x^be^{-x}$ is always integrable for any $b$: the first named limit makes every boundary term at $\infty$ vanish, so the integral reduces to a factorial expression:

$$\int_1^\infty x^ne^{-x}\,dx=n!\,e^{-1}\sum_{k=0}^{n}\frac{1}{k!}.$$

For $n=1$ this gives $e^{-1}(1+1)=\frac{2}{e}$; for $n=2$ it gives $2e^{-1}\left(1+1+\frac12\right)=\frac{5}{e}$. You can also get this directly by integration by parts and using the limit at each stage.

### 4. Method for a question

1. Write the improper integral as a limit, for example $\lim_{\epsilon\to0^+}\int_\epsilon^1$ or $\lim_{R\to\infty}\int_1^R$.
2. Integrate by parts or substitute, keeping the limit notation.
3. When a boundary term has the form $x^ke^{-x}$ at $\infty$, or $x^k\ln x$ at $0^+$, quote the named limit and show it is zero.
4. Evaluate the remaining ordinary integral.
5. Say clearly that the integral converges, and give its exact value.

## Key terms

| Term | Meaning |
| --- | --- |
| Named limit | A standard limit you may quote: $\lim_{x\to\infty}x^ke^{-x}=0$ and $\lim_{x\to0^+}x^k\ln x=0$ for $k>0$ |
| Improper integral | An integral with an infinite limit or a discontinuity at an endpoint |
| Converges | The limit of the improper integral exists and is finite |
| Diverges | The limit does not exist or is infinite |
| Indeterminate form | An expression such as $0\times\infty$ whose value cannot be seen directly |
| L'Hôpital's rule | $\lim\frac{f(x)}{g(x)}=\lim\frac{f'(x)}{g'(x)}$ for $0/0$ or $\infty/\infty$ forms |
| Growth comparison | Deciding which factor wins as $x\to\infty$ or $x\to0$ |
| $k>0$ | The condition in both named limits; negative powers behave differently |
| Boundary term | The $uv$ part of integration by parts, evaluated at the limits |
| $e^{-1}$ | $1/e\approx0.3679$ |

## Worked examples

### Example 1: a logarithmic improper integral (5 marks)

Find $\int_0^1x^2\ln x\,dx$.

1. Write it as $\lim_{\epsilon\to0^+}\int_\epsilon^1x^2\ln x\,dx$. (M1)
2. Integrate by parts: $u=\ln x$, $dv=x^2\,dx$, so $du=\frac1x\,dx$ and $v=\frac{x^3}{3}$. (M1)
3. $\int x^2\ln x\,dx=\frac{x^3}{3}\ln x-\int\frac{x^2}{3}\,dx=\frac{x^3}{3}\ln x-\frac{x^3}{9}$. (A1)
4. Evaluate from $\epsilon$ to $1$: $\left(\frac13\ln1-\frac19\right)-\left(\frac{\epsilon^3}{3}\ln\epsilon-\frac{\epsilon^3}{9}\right)=-\frac19-\frac{\epsilon^3}{3}\ln\epsilon+\frac{\epsilon^3}{9}$. (M1)
5. As $\epsilon\to0^+$, $\epsilon^3\ln\epsilon\to0$ by the named limit with $k=3$, and $\epsilon^3\to0$. (A1)

So $\int_0^1x^2\ln x\,dx=-\frac19\approx-0.111$. The value is negative because $\ln x<0$ on $(0,1)$.

### Example 2: using the exponential limit (5 marks)

Show that $\int_1^\infty x^2e^{-x}\,dx$ converges and find its value.

1. Integrate by parts with $u=x^2$, $dv=e^{-x}dx$: $\int x^2e^{-x}dx=-x^2e^{-x}+2\int xe^{-x}dx$. (M1)
2. Again with $u=x$, $dv=e^{-x}dx$: $\int xe^{-x}dx=-xe^{-x}+\int e^{-x}dx=-xe^{-x}-e^{-x}$. (M1)
3. So an antiderivative is $-e^{-x}(x^2+2x+2)$. (A1)
4. Evaluate from $1$ to $R$: $\left[-e^{-x}(x^2+2x+2)\right]_1^R=-e^{-R}(R^2+2R+2)+5e^{-1}$. (M1)
5. As $R\to\infty$, $R^2e^{-R}\to0$, $Re^{-R}\to0$ and $e^{-R}\to0$ by the named limit ($k=2,1,0$ with $e^{-R}=1\cdot e^{-R}$). So the limit is $\frac{5}{e}$. (A1)

Hence $\int_1^\infty x^2e^{-x}\,dx=\frac{5}{e}\approx1.839$: the integral converges.

### Example 3: fractional power with a logarithm (4 marks)

Find $\int_0^1\sqrt x\ln x\,dx$.

1. Use the standard result with $a=\frac12$: $\int_0^1x^a\ln x\,dx=-\frac{1}{(a+1)^2}$. (M1)
2. Here $a+1=\frac32$, so $(a+1)^2=\frac94$. (M1)
3. The integral is $-\frac{1}{9/4}=-\frac49\approx-0.444$. (A1)
4. Check the condition $a>-1$: $\frac12>-1$, so the integral converges; the boundary term $\frac{x^{3/2}}{3/2}\ln x\to0$ by the named limit with $k=\frac32$. (A1)

## Exam technique and mark-scheme wording

- Whenever a boundary term has the form $x^ke^{-x}$ at $\infty$ or $x^k\ln x$ at $0$, write "$\to0$ by the limit $\lim_{x\to\infty}x^ke^{-x}=0$" (or the $\ln$ version). This is worth a mark and shows you checked convergence.
- "**Show that** the integral converges" means you must handle the limit explicitly, not just compute an antiderivative.
- "**Find**" or "**Evaluate**" expects the exact value ($\frac{5}{e}$, $-\frac19$). Leave answers in exact form.
- Quote the condition $k>0$ when you use a named limit, and check it holds for your power.
- In integration by parts, make the choice of $u$ and $dv$ clear: "$u=\ln x$, $dv=x^2\,dx$". Examiners award the method mark for that choice.
- For AO3 context questions (for example a probability density or a mean value that must be finite), finish with a sentence saying what the finite value means.

## Common examiner mistakes

1. Treating $x^k\ln x$ at $x=0$ as "$\ln0$ times $0$ is undefined" and giving up. Use the named limit: it tends to $0$ for $k>0$.
2. Using the $\ln x$ limit when the power of $x$ is negative or zero: for $k\le0$ the limit is not zero (for example $\ln x\to-\infty$).
3. Writing $x^ke^{-x}\to1$ or leaving it undecided at $\infty$. The exponential always wins: the limit is $0$.
4. Forgetting to write the improper integral as a limit; then the boundary term at $0$ or $\infty$ is not justified.
5. Losing a sign in $v$: for $dv=e^{-x}dx$, $v=-e^{-x}$, so $-v$ in the parts formula gives $+e^{-x}$.
6. Dropping the factor from the antiderivative when applying limits at $x=1$ (the term $5e^{-1}$ in Example 2 comes from all three parts of $x^2+2x+2$).
7. Claiming divergence because the integrand is negative (Example 1). A finite negative value still means convergence.
8. Applying the formula $\int_0^1x^a\ln x\,dx=-\frac{1}{(a+1)^2}$ when $a\le-1$; the condition $a>-1$ must hold.

## Self-check quiz

1. State the two named limits, including the condition on $k$.
2. Evaluate $\lim_{x\to\infty}x^3e^{-x}$.
3. Evaluate $\lim_{x\to0^+}x^{1/2}\ln x$.
4. Find $\int_0^1x\ln x\,dx$.
5. Find $\int_0^1\ln x\,dx$.
6. Use parts to write an antiderivative of $xe^{-x}$ and find $\int_1^\infty xe^{-x}\,dx$.
7. Evaluate $\int_0^1x^{1/2}\ln x\,dx$.
8. Explain why $\int_1^\infty x^{10}e^{-x}\,dx$ converges even though $x^{10}$ grows very fast.

```youtube
id: gQMzRR9g6OI
title: AQA A-Level Further Maths E9-01 Limits: Limit of x^k e^(-x) as x tends to ∞
channel: TLMaths
```

```youtube
id: 5ahfYx4_odU
title: AQA A-Level Further Maths E9-02 Limits: Limit of x^k ln(x) as x tends to 0
channel: TLMaths
```

## Self-check answers

1. $\lim_{x\to\infty}x^ke^{-x}=0$ and $\lim_{x\to0^+}x^k\ln x=0$, both for $k>0$. (2 marks)
2. $0$: $x^3/e^x\to0$ by the named limit with $k=3$. (1 mark)
3. $0$ by the second named limit with $k=\frac12$: $\frac{\ln x}{x^{-1/2}}\to0$. (1 mark)
4. $\int_0^1x\ln x\,dx=-\frac{1}{(1+1)^2}=-\frac14$. (M1 A1)
5. $a=0$: $\int_0^1\ln x\,dx=-\frac{1}{(0+1)^2}=-1$. (M1 A1)
6. $\int xe^{-x}dx=-xe^{-x}-e^{-x}$; so $\left[-e^{-x}(x+1)\right]_1^R=-e^{-R}(R+1)+2e^{-1}\to\frac{2}{e}\approx0.736$. (M1 M1 A1)
7. $a=\frac12$: $-\frac{1}{(3/2)^2}=-\frac49$. (M1 A1)
8. Every boundary term at $\infty$ contains $x^me^{-x}$ with $m\le10$, which tends to $0$ by the first named limit. So the limit exists and the integral converges; $e^{-x}$ decays faster than any power grows. (2 marks)
