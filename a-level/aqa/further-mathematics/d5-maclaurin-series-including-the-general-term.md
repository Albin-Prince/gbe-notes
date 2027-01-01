**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, D5.

## What you need to know

A **Maclaurin series** writes a function as an infinite sum of powers of $x$:
$$f(x)=a_0+a_1x+a_2x^2+a_3x^3+\cdots$$
It is built so that the series has the same value as the function, and the same gradient, curvature and so on, at $x=0$. Near $x=0$ a few terms give an excellent approximation.

**Analogy:** a bendy road can be described near one point by a straight-line estimate, plus a bend correction, plus a tighter-curvature correction. Each extra term matters only as you move further from the starting point.

### Where the formula comes from

Suppose $f(x)=a_0+a_1x+a_2x^2+a_3x^3+\cdots$. Differentiate repeatedly:

- Put $x=0$: $f(0)=a_0$.
- $f'(x)=a_1+2a_2x+3a_3x^2+\cdots$, so putting $x=0$ gives $a_1=f'(0)$.
- $f''(x)=2a_2+6a_3x+\cdots$, so $a_2=\dfrac{f''(0)}{2!}$.
- In general $a_n=\dfrac{f^{(n)}(0)}{n!}$, where $f^{(n)}$ is the $n$th derivative and $n!$ is the factorial $n(n-1)\cdots2\times1$, with $0!=1$.

This gives the Maclaurin formula, valid wherever the function has all the needed derivatives at $0$:
$$f(x)=f(0)+xf'(0)+\frac{x^2}{2!}f''(0)+\frac{x^3}{3!}f'''(0)+\cdots+\frac{x^n}{n!}f^{(n)}(0)+\cdots$$

### Numbered method: build a series from scratch

1. Write down $f(x),f'(x),f''(x),f'''(x),\dots$ in a table.
2. Evaluate each one at $x=0$.
3. Put the values into the formula, keeping the factorials $2!=2$, $3!=6$, $4!=24$ in the denominators.
4. Simplify each coefficient to a fraction.
5. Read the pattern of signs and powers to write the **general term** in $x^n$.

The series only exists if the derivatives at $0$ exist. Polynomials, $e^{kx}$, $\sin kx$, $\cos kx$ and $\ln(1+x)$ all have Maclaurin series; $|x|$, $\sqrt{x}$ and $1/x$ do not, because they are not differentiable enough at $0$.

### Finding the general term

The $n$th coefficient is $a_n=\dfrac{f^{(n)}(0)}{n!}$. Write $a_n x^n$ and check it gives each term already found:

- For $f(x)=e^{kx}$: $f^{(n)}(x)=k^n e^{kx}$, so $f^{(n)}(0)=k^n$ and the general term is $\dfrac{k^n x^n}{n!}$.
- For $f(x)=\ln(1+x)$: the signs alternate and the denominators are $1,2,3,4,\dots$, so the general term is $(-1)^{n+1}\dfrac{x^n}{n}$ for $n\ge 1$.
- Neither $n=0$ nor negative $n$ is allowed in a general term unless the question says so; state "$n\ge1$" or "$n\ge0$".

### Building series without differentiating again

Save time by using known series (see the D6 note) and changing $x$:

1. To expand $f(ax)$, replace every $x$ in the series of $f(x)$ by $ax$; a constant power $(ax)^n=a^nx^n$.
2. To expand a **product** $g(x)h(x)$, expand each factor to at least the required power, multiply out, and collect like powers. Terms of higher order than asked can be dropped, but each factor usually needs one term beyond the order you keep.
3. To expand a **composition** $f(g(x))$, substitute the series of $g(x)$ into the series of $f$.

## Key terms

| Term | Meaning |
| --- | --- |
| Maclaurin series | Expansion $f(x)=\sum \dfrac{f^{(n)}(0)}{n!}x^n$ about $x=0$ |
| Series expansion | Writing a function as an infinite sum of powers of $x$ |
| General term | Formula for the $n$th term, such as $\dfrac{x^n}{n!}$, valid for all $n$ |
| $n$th derivative $f^{(n)}$ | Result of differentiating $f$ $n$ times |
| Factorial $n!$ | Product $n(n-1)\cdots2\times1$, with $0!=1$ and $1!=1$ |
| Coefficient | Number $a_n$ multiplying $x^n$ |
| $O(x^N)$ | Notation for terms of order $x^N$ and higher, too small to matter near $0$ |
| Valid for all $x$ | The series equals the function for every real $x$ |
| Radius of convergence | Distance from $0$ within which a series converges, e.g. $1$ for $\ln(1+x)$ |
| Term in $x^n$ | The piece $a_nx^n$ of the expansion |
| Alternating series | Series whose signs alternate, such as $x-\dfrac{x^2}{2}+\dfrac{x^3}{3}-\cdots$ |
| Approximation near $0$ | Using the first few terms; accurate when $x$ is small |

## Worked examples

### Example 1 (5 marks)

Find the Maclaurin series of $e^{2x}$ up to and including the term in $x^4$, and give its general term.

1. $f(x)=e^{2x}$, $f(0)=1$.
2. $f'(x)=2e^{2x}$, $f'(0)=2$ (M1).
3. $f''(x)=4e^{2x}$, $f''(0)=4$; $f'''(0)=8$; $f^{(4)}(0)=16$ (M1 for pattern).
4. Substitute: $e^{2x}=1+2x+\dfrac{4x^2}{2!}+\dfrac{8x^3}{3!}+\dfrac{16x^4}{4!}+\cdots$
5. Simplify: $1+2x+2x^2+\dfrac{4}{3}x^3+\dfrac{2}{3}x^4+\cdots$ (A1 A1).

General term: $\dfrac{2^n x^n}{n!}$ (A1).

### Example 2 (5 marks)

Find the Maclaurin series of $\ln(1+x)$ up to the term in $x^4$, and give its general term.

1. $f(x)=\ln(1+x)$, $f(0)=\ln1=0$ (B1).
2. $f'(x)=(1+x)^{-1}$, $f'(0)=1$; $f''(x)=-(1+x)^{-2}$, $f''(0)=-1$ (M1).
3. $f'''(x)=2(1+x)^{-3}$, $f'''(0)=2$; $f^{(4)}(x)=-6(1+x)^{-4}$, $f^{(4)}(0)=-6$ (M1).
4. Substitute: $0+x-\dfrac{x^2}{2!}+\dfrac{2x^3}{3!}-\dfrac{6x^4}{4!}+\cdots$ (M1).
5. Simplify: $\ln(1+x)=x-\dfrac{x^2}{2}+\dfrac{x^3}{3}-\dfrac{x^4}{4}+\cdots$ (A1).

General term: $(-1)^{n+1}\dfrac{x^n}{n}$ for $n\ge1$ (A1). This series is valid for $-1<x\le1$.

### Example 3 (5 marks)

Using standard series, find the expansion of $e^x\cos x$ up to and including the term in $x^4$.

1. Write both factors to $x^4$: $e^x=1+x+\dfrac{x^2}{2}+\dfrac{x^3}{6}+\dfrac{x^4}{24}$ and $\cos x=1-\dfrac{x^2}{2}+\dfrac{x^4}{24}$ (M1 A1).
2. Multiply out and collect powers by total degree (M1):
   - $x^1$: $x\cdot1=x$.
   - $x^2$: $1\cdot\left(-\dfrac{x^2}{2}\right)+\dfrac{x^2}{2}\cdot1=-\dfrac{x^2}{2}+\dfrac{x^2}{2}=0$.
   - $x^3$: $\dfrac{x^3}{6}\cdot1+x\cdot\left(-\dfrac{x^2}{2}\right)=\dfrac{x^3}{6}-\dfrac{x^3}{2}=-\dfrac{x^3}{3}$.
   - $x^4$: $1\cdot\dfrac{x^4}{24}+\dfrac{x^2}{2}\cdot\left(-\dfrac{x^2}{2}\right)+\dfrac{x^4}{24}\cdot1=\dfrac{x^4}{24}-\dfrac{x^4}{4}+\dfrac{x^4}{24}=-\dfrac{x^4}{6}$ (M1).
3. So $e^x\cos x=1+x-\dfrac{x^3}{3}-\dfrac{x^4}{6}+\cdots$ (A1). The series is valid for all $x$.

### Example 4 (4 marks)

Find the Maclaurin series of $e^{-x}\sin x$ up to the term in $x^3$.

1. $e^{-x}=1-x+\dfrac{x^2}{2}-\dfrac{x^3}{6}$ and $\sin x=x-\dfrac{x^3}{6}$ (M1).
2. Multiply and collect by powers:
   - $x^1$: $1\cdot x=x$.
   - $x^2$: $(-x)\cdot x=-x^2$.
   - $x^3$: $1\cdot\left(-\dfrac{x^3}{6}\right)+\dfrac{x^2}{2}\cdot x=-\dfrac{x^3}{6}+\dfrac{x^3}{2}=\dfrac{x^3}{3}$ (M1).
3. So $e^{-x}\sin x=x-x^2+\dfrac{x^3}{3}+\cdots$ (A1).
4. Valid for all $x$ (A1), because both factors are valid for all $x$.

## Exam technique and mark-scheme wording

- "Find the Maclaurin series of ... up to and including the term in $x^3$" is an AO1 technique question. Method marks (M1) come from listing the derivatives and evaluating them at $0$, or from writing the correct standard series. Accuracy marks (A1) come from the simplified coefficients.
- Always show the derivative values at $0$ in a small table or list: it earns the first M1 even if a later coefficient is wrong.
- "Give the general term": write a formula in $n$ and say what $n$ starts from, for example "$\dfrac{(-1)^{n+1}x^n}{n}$, $n\ge1$". A formula that only works for one term scores no marks.
- "State the range of validity": answer with an inequality in $x$, not $n$, e.g. $-1<x\le1$. A correct series with no validity where it is asked loses the last mark.
- "Hence" means use the series you just found. Do not start again with derivatives.
- When asked for "the first three non-zero terms", count non-zero terms only: $1+x+0x^2-\dfrac{x^3}{3}$ has three non-zero terms, so go on to the next needed power if the question says so.
- Leave coefficients as exact fractions. A decimal loses accuracy marks unless the question asks for a decimal.
- For products (AO2/AO3) the mark scheme wants evidence of multiplying the two series and collecting powers; show the working for each power rather than only the final line.

## Common examiner mistakes

1. **Forgetting the factorial in the denominator.** Each term is $\dfrac{f^{(n)}(0)}{n!}x^n$, so the $x^3$ term has $3!=6$, not $3$. Correct: $\dfrac{f'''(0)}{6}x^3$.
2. **Dropping the sign pattern.** For $\ln(1+x)$ and $\cos x$ the signs alternate. Correct: $x-\dfrac{x^2}{2}+\dfrac{x^3}{3}-\dfrac{x^4}{4}$.
3. **Using degrees.** All calculus series assume radians. Correct: differentiate and expand in radians; never write $\sin x$ as $x-\cdots$ with $x$ in degrees.
4. **Stopping a factor too early in a product.** To get the $x^4$ term of $e^x\cos x$, both factors need their $x^4$ term; expanding $e^x$ only to $x^2$ loses marks.
5. **Giving the general term for the wrong starting index.** $\ln(1+x)$'s series starts at $n=1$; writing $n\ge0$ makes the first term wrong.
6. **Claiming a series is valid for all $x$ when it is not.** $\ln(1+x)$ is valid only for $-1<x\le1$. State the restriction when validity is asked.
7. **Using the Maclaurin formula on a function that is not differentiable at $0$.** $|x|$ and $\sqrt{x}$ have no Maclaurin series. Check the derivatives at $0$ exist first.
8. **Mixing up the series for $e^{kx}$ and $\sin kx$.** $e^{2x}$ has all powers with positive coefficients; $\sin 2x$ has odd powers with alternating signs. Correct: $e^{2x}=1+2x+2x^2+\cdots$ and $\sin2x=2x-\dfrac{4}{3}x^3+\cdots$.

## Self-check quiz

1. Find the first four terms of the Maclaurin series of $e^{3x}$, and write its general term.
2. Write the general term of the Maclaurin series of $\sin x$, starting at $n=0$.
3. Find the first three non-zero terms of the Maclaurin series of $\ln(1+2x)$ by differentiation.
4. By substituting $x\to -x$ into the standard series for $e^x$, find the series of $e^{-x}$ up to $x^4$ and its general term.
5. Using standard series, find the expansion of $x e^x$ up to and including the term in $x^4$.
6. Find the expansion of $\sin 2x$ up to the term in $x^5$ using the standard series for $\sin x$.
7. Using standard series, find the expansion of $e^{2x}\cos x$ up to and including the term in $x^3$.
8. Find the first three non-zero terms of the Maclaurin series of $\ln(1-x)$, and state its general term.

```youtube
id: i-VJLSz0vY8
title: A-Level Further Maths D5-01 Maclaurin Series: Introduction
channel: TLMaths
```

## Self-check answers

1. $f^{(n)}(0)=3^n$, so $e^{3x}=1+3x+\dfrac{9x^2}{2}+\dfrac{9x^3}{2}+\cdots$ since $\dfrac{27}{6}=\dfrac92$; general term $\dfrac{3^n x^n}{n!}$. (M1 derivatives, A1 terms, A1 general term.)
2. $\sin x=\sum_{n=0}^\infty \dfrac{(-1)^n x^{2n+1}}{(2n+1)!}=x-\dfrac{x^3}{6}+\dfrac{x^5}{120}-\cdots$. (A1)
3. $f(0)=0$, $f'(0)=2$, $f''(0)=-4$, $f'''(0)=16$. So $\ln(1+2x)=2x-\dfrac{4x^2}{2}+\dfrac{16x^3}{6}=2x-2x^2+\dfrac{8x^3}{3}+\cdots$. (M1 A1 A1)
4. $e^{-x}=1-x+\dfrac{x^2}{2}-\dfrac{x^3}{6}+\dfrac{x^4}{24}+\cdots$; general term $\dfrac{(-1)^n x^n}{n!}$. (A1 A1)
5. Multiply by $x$: $x e^x=x\left(1+x+\dfrac{x^2}{2}+\dfrac{x^3}{6}+\cdots\right)=x+x^2+\dfrac{x^3}{2}+\dfrac{x^4}{6}+\cdots$; general term $\dfrac{x^{n+1}}{n!}$. (M1 A1)
6. Replace $x$ by $2x$: $\sin2x=2x-\dfrac{(2x)^3}{6}+\dfrac{(2x)^5}{120}=2x-\dfrac{4}{3}x^3+\dfrac{4}{15}x^5+\cdots$. (M1 A1 A1)
7. $e^{2x}=1+2x+2x^2+\dfrac{4}{3}x^3$ and $\cos x=1-\dfrac{x^2}{2}$. Product: $1+2x+\left(2-\dfrac12\right)x^2+\left(\dfrac43-1\right)x^3=1+2x+\dfrac32x^2+\dfrac13x^3+\cdots$. (M1 A1 A1)
8. Replace $x$ by $-x$ in $\ln(1+x)$: $\ln(1-x)=-x-\dfrac{x^2}{2}-\dfrac{x^3}{3}-\cdots$; general term $-\dfrac{x^n}{n}$, $n\ge1$, valid $-1\le x<1$. (A1 A1 A1)
