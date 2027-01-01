**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, F4.

## What you need to know

**Analogy:** the log laws are the index laws wearing a disguise. Multiplying powers adds their indices, so adding two logarithms multiplies their numbers.

**1. The three laws.** For any allowed base $a$ ($a>0$, $a\ne1$) and positive numbers $x$ and $y$, and any real number $k$:

$$\log_a(xy)=\log_a x+\log_a y, \qquad \log_a\frac{x}{y}=\log_a x-\log_a y, \qquad \log_a(x^k)=k\log_a x.$$

Why they work: write $x=a^m$ and $y=a^n$, so $\log_a x=m$ and $\log_a y=n$. Then $xy=a^{m+n}$ gives $\log_a(xy)=m+n$; $\frac xy=a^{m-n}$ gives $\log_a\frac xy=m-n$; and $x^k=(a^m)^k=a^{mk}$ gives $\log_a(x^k)=km$. This uses the index laws only.

**2. Special cases** that follow from the laws:

- $\log_a a=1$ and $\log_a 1=0$;
- $\log_a a^k=k$ and $\log_a\frac1a=-1$;
- $\log_a\frac1x=-\log_a x$ (take $k=-1$);
- $\log_a\sqrt x=\frac12\log_a x$ (take $k=\frac12$).

**3. Change of base.** For bases $a$ and $b$ ($a,b>0$, $a,b\ne1$) and $x>0$:

$$\log_a x=\frac{\log_b x}{\log_b a}.$$

So to get a logarithm in base $a$ on a calculator use $\log_a x=\frac{\ln x}{\ln a}$ or $\log_a x=\frac{\log_{10} x}{\log_{10} a}$. For example $\log_2 7=\frac{\ln7}{\ln2}\approx2.807$.

**4. Combining and splitting.** Combining logs into one log is the usual first step in solving equations:

1. Apply the power law to move each coefficient inside its log.
2. Apply the addition law to combine sums, and the subtraction law to combine differences.
3. Remember the laws apply only to the log of a product, quotient or power — never to a sum.

For example $\ln 2+2\ln3=\ln2+\ln9=\ln18$, and $\log x+\log(x+1)=\log(x(x+1))$.

**5. Method: solving a logarithmic equation.**

1. Use the laws to combine each side into a single logarithm (or into the form "$\log$ of something = number").
2. Rewrite in exponential form, for example $\log_a X=c\Rightarrow X=a^c$; or if $\log_a X=\log_a Y$ then $X=Y$.
3. Solve the resulting equation (often a quadratic).
4. Check every answer in the ORIGINAL equation: every log input must be positive. Reject any value that makes an input zero or negative, even if it solves the quadratic.

**6. Checking answers is part of the answer.** Because the laws hold only for positive numbers, an equation such as $\ln x+\ln(x-1)=\ln6$ has two algebraic roots, $x=3$ and $x=-2$, but $x=-2$ makes $\ln(-2)$ undefined, so only $x=3$ is a solution.

**7. Useful exact values** to recognise: $\log_2 8=3$, $\log_3 9=2$, $\log_5\frac15=-1$, $\ln e^{-3}=-3$, $\log_{10}\sqrt{10}=\frac12$.

## Key terms

| Term | Meaning |
| --- | --- |
| Product law | $\log_a(xy)=\log_a x+\log_a y$ for $x,y>0$ |
| Quotient law | $\log_a\frac xy=\log_a x-\log_a y$ for $x,y>0$ |
| Power law | $\log_a(x^k)=k\log_a x$ for $x>0$ and any real $k$ |
| Change of base | $\log_a x=\frac{\ln x}{\ln a}$ rewrites a log with a new base |
| Common logarithm | $\log x=\log_{10}x$, the base 10 logarithm |
| Natural logarithm | $\ln x=\log_e x$ |
| Valid solution | A value that makes every logarithm input positive |
| Extraneous root | A root from the algebra that fails the positivity check and must be rejected |
| Coefficient | A multiplier in front of a log; it moves inside as a power |
| Positive input | The condition $x>0$ required by every logarithm |

## Worked examples

### Example 1: writing as a single logarithm (3 marks)

Write $2\log_a 3+\log_a 5-\log_a 15$ as a single logarithm, where $a>1$.

$2\log_a 3=\log_a 3^2=\log_a 9$ (M1). Then $\log_a 9+\log_a 5=\log_a 45$ (A1), and $\log_a 45-\log_a 15=\log_a\frac{45}{15}=\log_a 3$ (A1).

### Example 2: solving with the product law (4 marks)

Solve $\log_2 x+\log_2(x-2)=3$.

Combine the left side: $\log_2 x(x-2)=3$ (M1). Rewrite: $x(x-2)=2^3=8$ (A1), so $x^2-2x-8=0$, giving $(x-4)(x+2)=0$, so $x=4$ or $x=-2$ (A1). Check: $x=-2$ makes $\log_2(-2)$ undefined, so reject it. Only $x=4$ works: $\log_2 4+\log_2 2=2+1=3$. Solution $x=4$ (A1).

### Example 3: solving with the quotient law (4 marks)

Solve $\log_3(x+6)-\log_3 x=2$.

Combine: $\log_3\frac{x+6}{x}=2$ (M1). Rewrite: $\frac{x+6}{x}=3^2=9$ (A1), so $x+6=9x$, giving $8x=6$ and $x=\frac34$ (A1). Check: $\log_3 6.75-\log_3 0.75=\log_3 9=2$ and both inputs are positive, so $x=\frac34$ (A1).

### Example 4: change of base and unknown logs (4 marks)

Given $\log_a 2=p$ and $\log_a 3=q$, express in terms of $p$ and $q$: (a) $\log_a 12$, (b) $\log_a\frac{9}{2}$.

(a) $12=4\times3=2^2\times3$, so $\log_a 12=2\log_a 2+\log_a 3=2p+q$ (M1 A1). (b) $\frac92=3^2\div2$, so $\log_a\frac92=2\log_a 3-\log_a 2=2q-p$ (M1 A1).

## Exam technique and mark-scheme wording

- A "write as a single logarithm" mark is for applying the laws in the right direction; do not leave the answer as $\log_a 9+\log_a 5$.
- In solving questions, write "reject" next to an inadmissible root and give a reason: "since $\log_2(-2)$ is undefined". The rejection sentence is often worth a mark.
- For change of base, show the formula $\log_a x=\frac{\ln x}{\ln a}$; a bare decimal with no formula may only score the accuracy mark.
- "Show that" questions expect every law to be named or displayed, for example "using $\log_a(xy)=\log_a x+\log_a y$".
- AO2 marks come from deriving or justifying a law from the index laws; AO3 marks from interpreting a log equation in context, such as finding the time when a quantity reaches a value.
- Do not write "$\log$" without a base unless you have stated the base, for example "taking $\log_{10}$ of both sides".

## Common examiner mistakes

1. Writing $\log(x+y)=\log x+\log y$ or $\log x\log y=\log(xy)$. Correct: only the log of a PRODUCT splits into a sum: $\log(xy)=\log x+\log y$.
2. Writing $\log_a(x^k)=(\log_a x)^k$. Correct: the power comes down in front, $\log_a(x^k)=k\log_a x$; $(\log_a x)^k$ has no simplification.
3. Forgetting to check positivity and keeping a negative root. Correct: substitute each root back and reject any that gives a log of zero or of a negative number.
4. Cancelling logs incorrectly, for example from $\log_2 x+\log_2 3=\log_2 8$ getting $3x=8$ after dropping the logs on the left before combining. Correct: combine first, $\log_2(3x)=\log_2 8$, then $3x=8$.
5. Using the power law on a sum: $\log(x+1)^2=2\log(x+1)$ is valid only when $x+1>0$; if $x+1<0$ the right side does not exist.
6. Writing $\log_a 1=1$ or $\log_a a=0$. Correct: $\log_a 1=0$ and $\log_a a=1$.
7. Applying a log law with a negative or zero number, such as $\log(-2)+\log(-3)=\log 6$. Correct: the law holds only for positive inputs.
8. Rounding early in a change-of-base calculation, for example using $\ln2\approx0.7$ and losing accuracy. Correct: keep full calculator values and round only the final answer.

## Self-check quiz

1. Write $\log_2 5+\log_2 4$ as a single logarithm and evaluate it.
2. Write $\log_a 12-\log_a 3$ as a single logarithm.
3. Write $3\log_{10}2$ as the logarithm of a single number.
4. Evaluate $\log_5 10+\log_5 2.5$.
5. Solve $\log_2 x=4$.
6. Solve $\log_4(x+3)=2$.
7. Solve $\ln x+\ln(x-1)=\ln 6$.
8. Solve $2\log_2 x=\log_2(x+6)$.

```youtube
id: M3TVZT05XOA
title: A-Level Maths: F4-01 [Laws of Logarithms: Introducing the Laws of Logarithms]
channel: TLMaths
```

## Self-check answers

1. $\log_2(5\times4)=\log_2 20$ (1 mark); $\log_2 20\approx4.322$ (1 mark).
2. $\log_a\frac{12}{3}=\log_a 4$ (1 mark).
3. $\log_{10}2^3=\log_{10}8$ (1 mark).
4. $\log_5(10\times2.5)=\log_5 25=2$ (1 mark for combining, 1 for answer, 2 marks).
5. $x=2^4=16$ (1 mark).
6. $x+3=4^2=16$, so $x=13$ (1 mark).
7. $\ln x(x-1)=\ln6$, so $x^2-x-6=0$, $(x-3)(x+2)=0$, $x=3$ or $x=-2$ (2 marks); $x=-2$ is rejected because $\ln(-2)$ is undefined, so $x=3$ (1 mark).
8. $\log_2 x^2=\log_2(x+6)$, so $x^2=x+6$, giving $x=3$ or $x=-2$ (2 marks); reject $x=-2$, so $x=3$. Check: $2\log_2 3=\log_2 9$ and $\log_2 9=\log_2(3+6)$ (1 mark).
