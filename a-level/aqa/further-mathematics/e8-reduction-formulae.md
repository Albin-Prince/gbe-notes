**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, E8.

## What you need to know

A **reduction formula** is a rule that writes an integral with a large index, called $I_n$, in terms of integrals with smaller indices. You do not find $I_n$ directly. You find a link such as $I_n=\frac{n-1}{n}I_{n-2}$, then use that link again and again until you reach an integral you can do by hand. This is how you evaluate $\int_0^{\pi/2}\sin^6x\,dx$ or $\int_0^\infty x^4e^{-x}\,dx$ without repeated long calculations.

**Analogy:** a reduction formula is like a staircase. Each step takes you from one result to a simpler one, and you keep stepping down until you reach the ground floor, an integral you already know.

### 1. How a reduction formula is built

Every reduction formula is proved by one of three routes:

1. **Integration by parts.** Write the integrand as a product $u\cdot dv$, choosing $dv$ so that $v$ is easy (for example $dv=\sin x\,dx$ gives $v=-\cos x$).
2. **A trig identity or algebraic split.** For example $\sin^n x=\sin^{n-2}x\sin^2x=\sin^{n-2}x(1-\cos^2x)$, or $x^n=x\cdot x^{n-1}$.
3. **A substitution** that moves the index along.

The boundary terms from integration by parts must be evaluated and simplified. Often they vanish, and what is left is the useful reduction.

### 2. The sine reduction formula

Let $I_n=\int_0^{\pi/2}\sin^n x\,dx$ for a whole number $n\ge0$.

1. Write $I_n=\int_0^{\pi/2}\sin^{n-1}x\,\sin x\,dx$ with $u=\sin^{n-1}x$ and $dv=\sin x\,dx$.
2. Then $du=(n-1)\sin^{n-2}x\cos x\,dx$ and $v=-\cos x$.
3. So $I_n=\left[-\sin^{n-1}x\cos x\right]_0^{\pi/2}+(n-1)\int_0^{\pi/2}\sin^{n-2}x\cos^2x\,dx$.
4. The boundary term is zero at both ends (for $n\ge2$).
5. Use $\cos^2x=1-\sin^2x$: $I_n=(n-1)\int_0^{\pi/2}\sin^{n-2}x\,dx-(n-1)I_n$.
6. Add $(n-1)I_n$ to both sides: $nI_n=(n-1)I_{n-2}$, so

$$I_n=\frac{n-1}{n}\,I_{n-2}\qquad(n\ge2).$$

This reduces the index by 2. The base values come from the starting integrals:

$$I_0=\int_0^{\pi/2}1\,dx=\frac{\pi}{2},\qquad I_1=\int_0^{\pi/2}\sin x\,dx=1.$$

Even indices lead down to $I_0$ (a multiple of $\pi$); odd indices lead down to $I_1$ (a fraction). The same reduction holds for $\int_0^{\pi/2}\cos^nx\,dx$ by the substitution $x\mapsto\frac{\pi}{2}-x$.

### 3. Reduction for $x^ne^x$

For $K_n=\int x^ne^x\,dx$ (indefinite), integrate by parts with $u=x^n$, $dv=e^x\,dx$:

$$K_n=x^ne^x-n\int x^{n-1}e^x\,dx=x^ne^x-nK_{n-1}.$$

For definite limits the same rule holds with the boundary term evaluated:

$$\int_a^b x^ne^x\,dx=\left[x^ne^x\right]_a^b-n\int_a^b x^{n-1}e^x\,dx.$$

### 4. Reduction for $x^ne^{-x}$ on $[0,\infty)$

Let $J_n=\int_0^\infty x^ne^{-x}\,dx$. Integrate by parts with $u=x^n$, $dv=e^{-x}dx$:

$$J_n=\left[-x^ne^{-x}\right]_0^\infty+n\int_0^\infty x^{n-1}e^{-x}\,dx=0+nJ_{n-1},$$

because $\lim_{x\to\infty}x^ne^{-x}=0$ (see note E9) and $x^n=0$ at $x=0$ for $n\ge1$. With $J_0=\int_0^\infty e^{-x}dx=1$ we get

$$J_n=n!$$

The method also works on $\int_1^\infty$: the boundary term no longer vanishes at $x=1$, so collect the extra piece.

### 5. A general method

1. Write the target as $I_n$.
2. Split the integrand as $u\cdot dv$ (or use an identity) so that the new integral has index $n-1$ or $n-2$.
3. Evaluate the boundary terms; state when they are zero.
4. Rearrange into the reduction formula.
5. Write down the base value ($I_0$, $I_1$, $J_0$ and so on).
6. Apply the formula repeatedly and simplify. Keep fractions exact.

## Key terms

| Term | Meaning |
| --- | --- |
| Reduction formula | An equation that expresses $I_n$ in terms of a lower-index integral such as $I_{n-1}$ or $I_{n-2}$ |
| $I_n$ | Notation for a family of integrals indexed by the whole number $n$ |
| Base value | The lowest integral in the family, such as $I_0$ or $J_0$, evaluated directly |
| Integration by parts | $\int u\,dv=uv-\int v\,du$, for a product |
| Boundary term | The $uv$ part of integration by parts evaluated at the limits |
| Indefinite integral | An integral without limits; includes $+C$ |
| Improper integral | An integral with an infinite limit or an infinite integrand |
| Index reduces by 2 | The sine formula steps from $n$ to $n-2$, so even and odd indices use different base values |
| $n!$ | Factorial: $n(n-1)\cdots2\cdot1$, with $0!=1$ |
| Whole number $n$ | $n=0,1,2,\dots$; conditions such as $n\ge2$ must be stated |

## Worked examples

### Example 1: sine reduction (6 marks)

Given $I_n=\int_0^{\pi/2}\sin^nx\,dx$, show that $I_n=\frac{n-1}{n}I_{n-2}$ for $n\ge2$, and find $I_6$.

1. Write $I_n=\int_0^{\pi/2}\sin^{n-1}x\sin x\,dx$; take $u=\sin^{n-1}x$, $dv=\sin x\,dx$. (M1)
2. $du=(n-1)\sin^{n-2}x\cos x\,dx$, $v=-\cos x$. (M1)
3. $I_n=\left[-\sin^{n-1}x\cos x\right]_0^{\pi/2}+(n-1)\int_0^{\pi/2}\sin^{n-2}x\cos^2x\,dx$. (A1)
4. Boundary term is $0-0=0$ (for $n\ge2$); $\cos^2x=1-\sin^2x$. (M1)
5. $I_n=(n-1)I_{n-2}-(n-1)I_n$, so $nI_n=(n-1)I_{n-2}$ and $I_n=\frac{n-1}{n}I_{n-2}$. (A1)
6. $I_6=\frac{5}{6}I_4=\frac{5}{6}\cdot\frac{3}{4}I_2=\frac{5}{6}\cdot\frac{3}{4}\cdot\frac{1}{2}I_0=\frac{5}{6}\cdot\frac{3}{4}\cdot\frac{1}{2}\cdot\frac{\pi}{2}=\frac{5\pi}{32}$. (A1)

So $I_6=\frac{5\pi}{32}\approx0.491$.

### Example 2: $x^ne^{-x}$ reduction (5 marks)

Let $J_n=\int_0^\infty x^ne^{-x}\,dx$. Show that $J_n=nJ_{n-1}$ and find $J_4$.

1. Integrate by parts with $u=x^n$, $dv=e^{-x}dx$: $du=nx^{n-1}dx$, $v=-e^{-x}$. (M1)
2. $J_n=\left[-x^ne^{-x}\right]_0^\infty+n\int_0^\infty x^{n-1}e^{-x}\,dx$. (M1)
3. The boundary term is $0$: at $\infty$, $x^ne^{-x}\to0$; at $0$, $x^n=0$ for $n\ge1$. (A1)
4. So $J_n=nJ_{n-1}$. (A1)
5. $J_0=\int_0^\infty e^{-x}dx=1$, so $J_4=4\cdot3\cdot2\cdot1\cdot J_0=24$. (A1)

### Example 3: definite integral by reduction (5 marks)

Show that $K_n=\int x^ne^x\,dx=x^ne^x-nK_{n-1}$, and use it to find $\int_0^1x^3e^x\,dx$.

1. Integration by parts with $u=x^n$, $dv=e^xdx$: $K_n=x^ne^x-n\int x^{n-1}e^x\,dx=x^ne^x-nK_{n-1}$. (M1 A1)
2. For definite limits, $\int_0^1x^ne^x\,dx=\left[x^ne^x\right]_0^1-n\int_0^1x^{n-1}e^x\,dx$. (M1)
3. $n=0$: $\int_0^1e^x\,dx=e-1$.
4. $n=1$: $\left[xe^x\right]_0^1-1(e-1)=e-(e-1)=1$.
5. $n=2$: $\left[x^2e^x\right]_0^1-2(1)=e-2$.
6. $n=3$: $\left[x^3e^x\right]_0^1-3(e-2)=e-3e+6=6-2e$. (A1 A1)

So $\int_0^1x^3e^x\,dx=6-2e\approx0.563$.

## Exam technique and mark-scheme wording

- "**Show that** $I_n=\dots$" is a proof. AQA awards marks for the split into $u$ and $dv$, for the derivatives and the integral $v$, for the boundary term evaluated, and for rearranging. Always write the rearrangement explicitly: $nI_n=(n-1)I_{n-2}$ followed by the final form.
- "**Hence**" means use the formula you just proved. "**Hence or otherwise**" means the formula is a route but not compulsory. "**Evaluate**" means get a numerical or exact value.
- State the range of $n$: "$n\ge2$" for the sine formula, "$n\ge1$" where the boundary term needs $x^n=0$.
- Show at least one application of the formula before jumping to the base value, so the examiner sees the repeated use.
- For improper integrals, write the limit formally: $\left[-x^ne^{-x}\right]_0^\infty$ is read as $\lim_{R\to\infty}$; mention that the boundary term vanishes.
- Exact answers are normal: keep $\pi$ and fractions. Decimals are accepted only if asked.

## Common examiner mistakes

1. Not showing integration by parts, only quoting the formula. The proof marks are for the method.
2. Losing the $n-1$ factor or the minus sign in $v=-\cos x$, giving $I_n=\frac{n}{n+1}I_{n-2}$ wrongly.
3. Rearranging $nI_n=(n-1)I_{n-2}$ as $I_n=\frac{n}{n-1}I_{n-2}$: divide both sides by $n$, not multiply.
4. Using the wrong base value: even $n$ ends at $I_0=\frac{\pi}{2}$, odd $n$ ends at $I_1=1$.
5. For $\int_0^\infty$, forgetting to check that the boundary term vanishes. At the lower limit $x=0$ the term $x^ne^{-x}$ is $0$ only for $n\ge1$.
6. Treating the lower limit $1$ in $\int_1^\infty$ as zero; the boundary term there contributes an extra piece.
7. Forgetting $+C$ for an indefinite reduction formula, or dropping the limits partway.
8. Mis-counting the steps: $I_6$ uses $I_4$, $I_2$, $I_0$, which is three factors $\frac56\cdot\frac34\cdot\frac12$, not two.

## Self-check quiz

1. State the reduction formula for $I_n=\int_0^{\pi/2}\sin^nx\,dx$ and the values of $I_0$ and $I_1$.
2. Find $I_5=\int_0^{\pi/2}\sin^5x\,dx$.
3. Write down $J_n=\int_0^\infty x^ne^{-x}\,dx$ in terms of $n$, and give $J_3$.
4. Given $K_n=\int x^ne^x\,dx=x^ne^x-nK_{n-1}$, find $K_2$.
5. Use the reduction formula to write $I_4$ in terms of $I_0$, then evaluate.
6. Show that $\int_0^{\pi/2}\cos^nx\,dx$ has the same reduction formula as $\int_0^{\pi/2}\sin^nx\,dx$.
7. Evaluate $\int_0^1x^2e^x\,dx$.
8. Explain why even and odd values of $I_n$ both end at a simple base value, and state both base values.

```youtube
id: 8gLPj4XC9vM
title: AQA A-Level Further Maths E8-01 Reduction Formulae: Introduction
channel: TLMaths
```

```youtube
id: B1ko3eoTTYA
title: AQA A-Level Further Maths E8-04 Reduction Formulae: sin^n(x)
channel: TLMaths
```

## Self-check answers

1. $I_n=\frac{n-1}{n}I_{n-2}$ for $n\ge2$; $I_0=\frac{\pi}{2}$, $I_1=1$. (2 marks)
2. $I_5=\frac45I_3=\frac45\cdot\frac23I_1=\frac{8}{15}\approx0.533$. (M1 A1)
3. $J_n=nJ_{n-1}$, so $J_n=n!$; $J_3=3!=6$. (M1 A1)
4. $K_2=x^2e^x-2K_1$ and $K_1=xe^x-K_0$, $K_0=e^x$, so $K_2=x^2e^x-2xe^x+2e^x=e^x(x^2-2x+2)+C$. (M1 A1)
5. $I_4=\frac34I_2=\frac34\cdot\frac12I_0=\frac34\cdot\frac12\cdot\frac{\pi}{2}=\frac{3\pi}{16}\approx0.589$. (M1 A1)
6. Substitute $u=\frac{\pi}{2}-x$: $\int_0^{\pi/2}\cos^nx\,dx=\int_{\pi/2}^0\cos^n(\frac{\pi}{2}-u)(-du)=\int_0^{\pi/2}\sin^nu\,du=I_n$. (M1 A1)
7. From Example 3, $\int_0^1x^2e^x\,dx=e-2\approx0.718$. (2 marks)
8. The formula steps by 2, so even $n$ reaches $I_0=\frac{\pi}{2}$ and odd $n$ reaches $I_1=1$. (2 marks)
