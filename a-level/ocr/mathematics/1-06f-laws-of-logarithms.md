**Specification:** OCR A Level Mathematics A H240 — 1.06f Laws of logarithms (Exponentials and logarithms).

## What you need to know

The laws of logarithms let you combine several logarithms into one, split one logarithm into parts, and bring powers down in front. They work for any base $a>0$, $a\neq1$, with all arguments positive.

**Analogy:** logarithms turn multiplication into addition, like counting zeroes: $100\times10000=10^2\times10^4=10^6$. The logs (2 and 4) add to give the log of the answer (6). The product law says exactly this for any base.

### 1. Why the laws hold

Let $x=a^{m}$ and $y=a^{n}$, so $m=\log_a x$ and $n=\log_a y$. The index laws give the logarithm laws:

- $xy=a^{m}a^{n}=a^{m+n}$, so $\log_a(xy)=m+n=\log_a x+\log_a y$.
- $\frac{x}{y}=a^{m}/a^{n}=a^{m-n}$, so $\log_a\frac{x}{y}=m-n=\log_a x-\log_a y$.
- $x^{k}=(a^{m})^{k}=a^{mk}$, so $\log_a(x^{k})=km=k\log_a x$.

### 2. The laws

For $a>0$, $a\neq1$, $x>0$, $y>0$ and any real $k$:

$$\log_a(xy)=\log_a x+\log_a y$$

$$\log_a\frac{x}{y}=\log_a x-\log_a y$$

$$\log_a(x^{k})=k\log_a x$$

Also $\log_a\left(\frac1x\right)=-\log_a x$, $\log_a\sqrt{x}=\frac12\log_a x$, and change of base $\log_a x=\frac{\log_b x}{\log_b a}$ (in particular $\log_a x=\frac{\ln x}{\ln a}$). The same laws hold for $\ln$ (base $e$) and $\log$ (base 10).

### 3. What the laws do NOT allow

There is no law for the log of a sum or a difference:

$$\log_a(x+y)\neq\log_a x+\log_a y$$

For example $\ln(1+1)=\ln2\approx0.693$, but $\ln1+\ln1=0$. Also $\frac{\log_a x}{\log_a y}\neq\log_a\frac{x}{y}$ in general; the quotient law is about the arguments, not the logs. And $\log_a x\cdot\log_a y$ cannot be combined.

### 4. Method: write as a single logarithm

1. Bring every power down in front: $k\log_a x=\log_a(x^{k})$.
2. Combine sums as products, reading the product law from right to left.
3. Combine differences as quotients.
4. Write the single logarithm, keeping arguments positive.

For example $2\log_3 x+\log_3 5=\log_3(x^{2})+\log_3 5=\log_3(5x^{2})$ for $x>0$.

### 5. Method: split a logarithm (expand)

1. Factor or divide the argument into a product or quotient.
2. Apply the product or quotient law.
3. Bring powers down in front.
4. Check every argument is positive.

For example $\ln\left(\frac{x^{3}}{y}\right)=3\ln x-\ln y$ for $x,y>0$.

### 6. Using the laws to evaluate and to solve

- Numerical values: $\log_2 6+\log_2 4=\log_2 24$, or directly $\log_2 6+2$. And $\log_3 18-\log_3 2=\log_3 9=2$.
- To solve an equation with logs on both sides, combine each side into one log, then equate the arguments. Always check the answers are in the domain.
- For example $\log_2 x+\log_2(x-2)=3$ gives $\log_2(x(x-2))=3$, so $x(x-2)=8$, $x^{2}-2x-8=0$, $(x-4)(x+2)=0$. Since the argument $x$ must be positive and $x-2$ must be positive, $x=4$ is the only solution.

## Key terms

| Term | Meaning |
| --- | --- |
| Product law | $\log_a(xy)=\log_a x+\log_a y$ for $x,y>0$ |
| Quotient law | $\log_a\frac{x}{y}=\log_a x-\log_a y$ for $x,y>0$ |
| Power law | $\log_a(x^{k})=k\log_a x$ for any real $k$ |
| Single logarithm | One log term obtained by combining several with the laws |
| Expanding a logarithm | Rewriting one log as a sum or difference of logs |
| Change of base | $\log_a x=\frac{\log_b x}{\log_b a}$ |
| Domain check | Every argument must be positive; reject other solutions |
| Natural logarithm | $\ln x=\log_e x$, which obeys the same laws |
| Base | The number raised to the power, $a$ in $\log_a x$ |
| Argument | The positive number inside the log |
| Extraneous solution | A root of the algebra that fails the domain and must be rejected |

## Worked examples

### Example 1: write as a single logarithm (2 marks)

Write $3\log_2 x-\log_2 4$ as a single logarithm, where $x>0$.

1. $3\log_2 x=\log_2(x^{3})$ (M1).
2. $\log_2(x^{3})-\log_2 4=\log_2\left(\frac{x^{3}}{4}\right)$ (A1).

### Example 2: expand (3 marks)

Expand $\ln\left(\frac{4x^{2}}{y}\right)$, where $x>0$, $y>0$.

1. $\ln(4x^{2})-\ln y$ (M1).
2. $\ln4+2\ln x-\ln y$ (M1 for each of $\ln4$ and $2\ln x$; A1 for the complete answer).

### Example 3: solve a log equation (4 marks)

Solve $\log_2 x+\log_2(x-2)=3$.

1. Combine the left side: $\log_2(x(x-2))=3$ (M1).
2. Rewrite in exponential form: $x(x-2)=2^{3}=8$ (M1).
3. $x^{2}-2x-8=0$, so $(x-4)(x+2)=0$ and $x=4$ or $x=-2$ (A1).
4. $x=-2$ is rejected because $x$ and $x-2$ must be positive, so $x=4$ (A1).

### Example 4: evaluate (2 marks)

Without a calculator, evaluate $\log_3 54-\log_3 2$.

1. $\log_3 54-\log_3 2=\log_3\left(\frac{54}{2}\right)=\log_3 27$ (M1).
2. $\log_3 27=3$ (A1).

### Example 5: combining with change of base (3 marks)

Show that $\log_2 5\cdot\log_5 8=3$.

1. Change base to $e$: $\log_2 5=\frac{\ln5}{\ln2}$ and $\log_5 8=\frac{\ln8}{\ln5}$ (M1).
2. The $\ln5$ cancels: product $=\frac{\ln8}{\ln2}$ (M1).
3. $=\log_2 8=3$ (A1).

## Exam technique and mark-scheme wording

- "Write as a single logarithm" needs the power brought down first and the arguments combined; the method mark is for showing one of these steps, not only the final answer.
- When solving log equations, always write the domain check or the rejection reason: "reject $x=-2$ because $\log_2 x$ requires $x>0$". This is usually a separate mark.
- Do not accept $\log(x+y)=\log x+\log y$ in any form; if you see such a line, the mark is lost.
- In "show that" questions, show the substitution and cancellation, for example $\frac{\ln8}{\ln2}=\log_2 8=3$.
- Leave answers exact in $\ln$ or $\log_a$ unless a decimal accuracy is asked for.
- For an equation with logs on both sides, combine each side completely before equating arguments, and state that arguments are positive.

## Common examiner mistakes

1. Writing $\log_2(x+3)=\log_2 x+\log_2 3$. Correct: there is no sum law.
2. Dropping the power when bringing it down: $2\log_3 x=\log_3 x$ or $\log_3(2x)$. Correct: $\log_3(x^{2})$.
3. Forgetting to reject a root that makes an argument negative, for example keeping $x=-2$ above. Correct: state the rejection.
4. Writing $\frac{\log_2 8}{\log_2 2}=\log_2 4$. Correct: $\log_2 8-\log_2 2=\log_2 4$; division of logs is not a law.
5. Combining $\log_a x-\log_a y$ as $\log_a(y-x)$ or $\log_a(x-y)$. Correct: $\log_a\frac{x}{y}$.
6. Using a law with the wrong base on the right: $k\log_a x=\log_a(kx)$. Correct: $\log_a(x^{k})$.
7. Expanding $\ln(3x^{2}+1)$ as $\ln3+2\ln x$. Correct: a sum inside the log cannot be split.
8. Changing base wrongly: $\log_2 5\cdot\log_5 8$ written as $\log_2 40$. Correct: the product of these logs is $\log_2 8=3$.

## Self-check quiz

1. Write $\log_3 5+\log_3 4$ as a single logarithm.
2. Write $4\log_2 x-\log_2 3$ as a single logarithm.
3. Expand $\ln\left(\frac{x^{2}}{e}\right)$.
4. Evaluate $\log_4 32-\log_4 2$ without a calculator.
5. Solve $\log_3 x+\log_3(x+6)=3$.
6. Solve $\ln(x+1)-\ln x=2$, giving $x$ in terms of $e$.
7. Show that $\log_5 2\cdot\log_2 25=2$.
8. Explain why $\log_2 x+\log_2(x-1)$ is undefined for $x=\frac12$.

```youtube
id: SKbjpf_PoZI
title: Laws of Logarithms - Corbettmaths
channel: corbettmaths
```

## Self-check answers

1. $\log_3 20$ (1 mark).
2. $\log_2\left(\frac{x^{4}}{3}\right)$ (1 mark for power law, A1).
3. $2\ln x-1$ (M1; A1).
4. $\log_4\left(\frac{32}{2}\right)=\log_4 16$ (M1) $=2$ (A1).
5. $\log_3(x(x+6))=3$ (M1), so $x(x+6)=27$ (M1), $x^{2}+6x-27=0$, $(x+9)(x-3)=0$, so $x=3$ (reject $x=-9$ as both arguments must be positive) (A1, A1).
6. $\ln\left(\frac{x+1}{x}\right)=2$ (M1), so $\frac{x+1}{x}=e^{2}$, $x+1=e^{2}x$ (M1), so $x=\frac{1}{e^{2}-1}$ (A1).
7. $\log_5 2=\frac{\ln2}{\ln5}$ and $\log_2 25=\frac{\ln25}{\ln2}$ (M1); product $=\frac{\ln25}{\ln5}=\log_5 25=2$ (A1).
8. $x-1=-\frac12$ is negative, so $\log_2(x-1)$ is undefined; both arguments must be positive (1 mark).
