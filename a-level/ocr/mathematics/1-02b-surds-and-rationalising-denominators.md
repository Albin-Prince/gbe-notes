**Specification:** OCR A Level Mathematics A H240 — 1.02b Surds and rationalising denominators (Algebra and functions).

## What you need to know

A **surd** is a root that cannot be simplified to a whole number or a fraction, such as $\sqrt2$ or $\sqrt[3]{5}$: its decimal goes on forever without a repeating pattern. A-level questions ask you to keep answers in **exact surd form** instead of using a rounded decimal. To do that you need two things: the rules for simplifying surds, and a method for removing a surd from the bottom of a fraction, called **rationalising the denominator**.

**Analogy:** a surd is like a measurement that never stops (a never-ending decimal): $\sqrt2=1.41421\ldots$ You cannot write the exact decimal, so the surd symbol stores the exact value. Rationalising the denominator is tidying a fraction so the "messy" root sits on top, where it is easier to compare and combine.

### 1. What a surd is

- $\sqrt a$ is the non-negative number whose square is $a$. By convention $\sqrt a$ means the positive root; the two roots of $x^2=a$ are $\pm\sqrt a$.
- $\sqrt{a}$ is **irrational** unless $a$ is a perfect square. So $\sqrt9=3$ is not a surd, but $\sqrt2$, $\sqrt{12}$ and $\sqrt[3]{2}$ are.
- $\sqrt{ab}=\sqrt a\sqrt b$ and $\sqrt{\dfrac ab}=\dfrac{\sqrt a}{\sqrt b}$ for $a,b\ge0$ with $b\neq0$.
- $\sqrt{a^2}=|a|$ for all real $a$, and $(\sqrt a)^2=a$ for $a\ge0$.
- Surd form and fractional index form are the same thing: $\sqrt[n]{a^m}=a^{m/n}$.

### 2. Simplifying surds

1. Find the largest square factor of the number under the root.
2. Split the root on that factor and take the square root of the square part.
3. Write the answer in the form $k\sqrt n$ with $k$ a whole number and $n$ square-free.

Examples: $\sqrt{72}=\sqrt{36\times2}=6\sqrt2$; $\sqrt{48}=\sqrt{16\times3}=4\sqrt3$.

Only **like surds** (same number under the root) can be collected: $5\sqrt2+3\sqrt2=8\sqrt2$, but $\sqrt2+\sqrt3$ cannot be simplified.

Multiplying brackets works as usual: $(\sqrt3+2)(\sqrt3-5)=3-5\sqrt3+2\sqrt3-10=-7-3\sqrt3$.

### 3. Rationalising denominators

**Rule:** multiply the numerator and the denominator by the same expression, so the fraction is unchanged, but the bottom becomes rational.

**Case 1: denominator of the form $\sqrt a$.** Multiply top and bottom by $\sqrt a$.

$$\frac{1}{\sqrt a}=\frac{1}{\sqrt a}\times\frac{\sqrt a}{\sqrt a}=\frac{\sqrt a}{a}.$$

Example: $\dfrac{6}{\sqrt3}=\dfrac{6\sqrt3}{3}=2\sqrt3$.

**Case 2: denominator of the form $a\pm\sqrt b$ or $\sqrt a\pm\sqrt b$.** Multiply top and bottom by its **conjugate**, the same expression with the sign between the terms reversed. The product is the difference of two squares.

1. The conjugate of $3+\sqrt5$ is $3-\sqrt5$ and $(3+\sqrt5)(3-\sqrt5)=9-5=4$.
2. The conjugate of $\sqrt5-1$ is $\sqrt5+1$ and $(\sqrt5-1)(\sqrt5+1)=5-1=4$.

Example: $\dfrac{3}{\sqrt5-1}=\dfrac{3(\sqrt5+1)}{(\sqrt5-1)(\sqrt5+1)}=\dfrac{3(\sqrt5+1)}{4}$.

Example: $\dfrac{2}{3-\sqrt7}=\dfrac{2(3+\sqrt7)}{9-7}=3+\sqrt7$.

**Case 3: more work on top.** Expand and simplify the numerator after multiplying by the conjugate, then cancel any common factor with the rational denominator.

### 4. Writing a single surd as a product and vice versa

- $k\sqrt n=\sqrt{k^2n}$ for $k>0$: so $3\sqrt2=\sqrt{18}$.
- To compare two surds, square them (both positive): $2\sqrt5=\sqrt{20}$ and $3\sqrt2=\sqrt{18}$, so $2\sqrt5>3\sqrt2$.

## Key terms

| Term | Meaning |
| --- | --- |
| Surd | A root that is irrational, such as $\sqrt2$ or $\sqrt[3]{5}$ |
| Irrational | A number that cannot be written as a fraction of two integers; its decimal never repeats or ends |
| Rationalising the denominator | Multiplying top and bottom to remove a surd from the denominator |
| Conjugate | The expression $a-\sqrt b$ paired with $a+\sqrt b$ (or the reverse) so their product is rational |
| Like surds | Surds with the same number under the root, which can be added or subtracted |
| Difference of two squares | $(p-q)(p+q)=p^2-q^2$, the identity used to cancel the surd |
| Exact form | An answer left with surds or fractions rather than a rounded decimal |
| Square-free | A number with no square factor greater than $1$ |

## Worked examples

### Example 1: simplify a surd expression (3 marks)

Simplify $\sqrt{50}-\sqrt{18}+\sqrt8$.

1. $\sqrt{50}=\sqrt{25\times2}=5\sqrt2$; $\sqrt{18}=3\sqrt2$; $\sqrt8=2\sqrt2$ (M1 for two correct, A1 for all three).
2. $5\sqrt2-3\sqrt2+2\sqrt2=4\sqrt2$ (A1).

### Example 2: rationalise a conjugate denominator (3 marks)

Express $\dfrac{5}{2+\sqrt3}$ in the form $a+b\sqrt3$.

1. Multiply top and bottom by $2-\sqrt3$: $\dfrac{5(2-\sqrt3)}{(2+\sqrt3)(2-\sqrt3)}$ (M1).
2. Denominator: $2^2-(\sqrt3)^2=4-3=1$ (M1).
3. Answer: $10-5\sqrt3$ (A1).

### Example 3: rationalise with surds on both terms (3 marks)

Simplify $\dfrac{\sqrt5-\sqrt2}{\sqrt5+\sqrt2}$.

1. Multiply top and bottom by $\sqrt5-\sqrt2$: $\dfrac{(\sqrt5-\sqrt2)^2}{5-2}$ (M1).
2. Expand: $(5+2-2\sqrt{10})/3$ (M1).
3. Answer: $\dfrac{7-2\sqrt{10}}{3}$ (A1).

### Example 4: solving with surds (3 marks)

Solve $x^2=8$, leaving your answer in simplified surd form, and explain why a negative root is allowed.

1. $x=\pm\sqrt8$ because squaring a negative number also gives a positive result (1 mark for $\pm$).
2. $\sqrt8=2\sqrt2$ (M1).
3. So $x=\pm2\sqrt2$ (A1).

## Exam technique and mark-scheme wording

- "Give your answer in exact form" or "in the form $a+b\sqrt c$ where $a,b,c$ are integers" means leave the surd; a decimal loses the accuracy mark.
- When told to "show that the denominator is rational", write the multiplication by the conjugate on both numerator and denominator; do not just state the result.
- Compare surds by writing them as $\sqrt n$ or by squaring positive quantities. Do not square when signs are unknown.
- "Find the value of $a$ and $b$" (or "find integers $p$ and $q$"): match the rational part and the surd part separately and state both.
- For a "prove" or "show" question with surds, use algebra with letters (e.g. $(\sqrt m+\sqrt n)^2$) rather than a numerical example.

## Common examiner mistakes

1. Writing $\sqrt{a+b}=\sqrt a+\sqrt b$. Correct: $\sqrt{a+b}$ cannot be split; only products and quotients split.
2. Taking the square root and forgetting $\pm$ when solving $x^2=a$: writing $x=\sqrt a$. Correct: $x=\pm\sqrt a$.
3. Rationalising with the wrong conjugate: multiplying $\frac{1}{2+\sqrt3}$ by $\frac{2+\sqrt3}{2+\sqrt3}$. Correct: use $2-\sqrt3$, the opposite sign.
4. Forgetting to multiply the numerator by the conjugate as well as the denominator.
5. Leaving a surd in the denominator (for example writing the denominator as $3\sqrt2$ after rationalising). Correct: keep going until the bottom is rational.
6. Writing $\sqrt{72}=2\sqrt{36}$. Correct: find the largest square factor, $\sqrt{72}=\sqrt{36\times2}=6\sqrt2$.
7. Collecting unlike surds: writing $\sqrt2+\sqrt3=\sqrt5$. Correct: they cannot be combined.
8. Claiming $\sqrt{x^2}=x$ for all $x$. Correct: $\sqrt{x^2}=|x|$, so $\sqrt{(-3)^2}=3$.

## Self-check quiz

1. Simplify $\sqrt{63}$.
2. Simplify $3\sqrt8-2\sqrt{18}$.
3. Rationalise $\dfrac{2}{\sqrt7}$.
4. Rationalise $\dfrac{1}{4-\sqrt5}$.
5. Write $2\sqrt5$ as a single square root and compare it with $\sqrt{11}$.
6. Simplify $\dfrac{4}{\sqrt3+1}$ in the form $a(\sqrt3-1)$.
7. Solve $x^2=12$, giving exact answers.
8. Show that $\sqrt{18}+\sqrt2=4\sqrt2$.

```youtube
id: x25DsjbilsM
title: A-Level Maths: B2-08 [Surds: Introducing Rationalising the Denominator Part 1]
channel: TLMaths
```

## Self-check answers

1. $\sqrt{63}=\sqrt{9\times7}=3\sqrt7$ (1 mark).
2. $3\sqrt8=6\sqrt2$ and $2\sqrt{18}=6\sqrt2$, so the difference is $0$ (M1 for simplifying both, A1).
3. $\frac{2}{\sqrt7}\times\frac{\sqrt7}{\sqrt7}=\frac{2\sqrt7}{7}$ (M1, A1).
4. $\frac{4+\sqrt5}{(4-\sqrt5)(4+\sqrt5)}=\frac{4+\sqrt5}{16-5}=\frac{4+\sqrt5}{11}$ (M1 for conjugate, A1).
5. $2\sqrt5=\sqrt{20}>\sqrt{11}$ (M1 for $\sqrt{20}$, A1 for comparison).
6. $\frac{4(\sqrt3-1)}{(\sqrt3+1)(\sqrt3-1)}=\frac{4(\sqrt3-1)}{2}=2(\sqrt3-1)$ (M1, A1).
7. $x=\pm\sqrt{12}=\pm2\sqrt3$ (M1 for $\pm$, A1 for simplifying).
8. $\sqrt{18}=3\sqrt2$, so $\sqrt{18}+\sqrt2=3\sqrt2+\sqrt2=4\sqrt2$ (M1, A1).
