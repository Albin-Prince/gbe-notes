**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, B1.

## What you need to know

An **index** (or power) tells you how many times a number is multiplied by itself: $a^n=a\times a\times\cdots\times a$ with $n$ copies of $a$. The number $a$ is the **base** and $n$ is the **exponent**.

**Analogy:** an index is a shortcut for repeated multiplication, like "3 floors up" is a shortcut for "go up one, go up one, go up one". Each law below just says that the shortcut obeys simple rules for adding and multiplying floors.

### The laws of indices (for all rational exponents)

For any positive $a,b$ and any rational numbers $m,n$:

$$a^m\times a^n=a^{m+n}, \qquad \frac{a^m}{a^n}=a^{m-n}, \qquad (a^m)^n=a^{mn}, \qquad (ab)^n=a^n b^n.$$

Also $(a/b)^n=\frac{a^n}{b^n}$ and $a^{-n}=\frac{1}{a^n}$. Some useful special cases:

1. $a^0=1$ for any $a\ne0$, since $\frac{a^n}{a^n}=a^{n-n}=a^0=1$.
2. $a^{-n}=\frac{1}{a^n}$, so a negative index means "one over".
3. $a^{1/n}=\sqrt[n]{a}$, the $n$th root.
4. $a^{m/n}=(\sqrt[n]{a})^m=\sqrt[n]{a^m}$: the bottom of the fraction is the root, the top is the power.

For example: $8^{2/3}=(\sqrt[3]{8})^2=2^2=4$; $16^{3/4}=(\sqrt[4]{16})^3=2^3=8$; $9^{-1/2}=\frac{1}{\sqrt9}=\frac13$; $2^{-3}=\frac18$.

The negative sign changes the power into a reciprocal; it does not make the answer negative. Similarly $4^{1/2}=2$, not $\pm2$: by convention the root sign gives the positive root.

### Working with algebra

The same laws apply to letters. To simplify $\frac{6x^4y^{-2}}{2x^{-1}y^3}$, divide the numbers and subtract the indices of like bases: $3x^{4-(-1)}y^{-2-3}=3x^5y^{-5}=\frac{3x^5}{y^5}$. A square root or cube root can be written as a power: $\sqrt x=x^{1/2}$ and $\frac{1}{\sqrt[3]{x}}=x^{-1/3}$. This form is useful later for differentiating and integrating.

### Solving index equations

To solve an equation where the unknown is in the index, write both sides with the same base, then equate the indices.

1. Rewrite each side as a power of the same base (for example $4=2^2$, $8=2^3$, $27=3^3$).
2. Use the laws to combine each side into one power.
3. Equate the indices and solve the resulting linear equation.
4. Check the answer in the original equation.

Some equations are **quadratic in disguise**: for $2^{2x}-5(2^x)+4=0$, let $u=2^x$. Then $u^2-5u+4=0$, so $(u-1)(u-4)=0$ and $u=1$ or $u=4$, giving $x=0$ or $x=2$.

### Roots and surds written as powers

Every root can be written as a power, and this connects indices with surds:

- $\sqrt x=x^{1/2}$ and $\sqrt{x^3}=x^{3/2}$.
- $\sqrt[3]{x}=x^{1/3}$ and $\frac{1}{\sqrt x}=x^{-1/2}$.
- $\sqrt{x}\times\sqrt{x}=x^{1/2}\times x^{1/2}=x^{1}=x$, which agrees with the rule for roots.

When an expression mixes roots and powers, write everything as a power of the same base first, then use the laws. For example $\frac{\sqrt x}{x}=\frac{x^{1/2}}{x^{1}}=x^{-1/2}$.

### Checking a simplification

A correct answer satisfies three tests:

1. Every index is positive, unless the question asks for negative or fractional indices.
2. No number still has a factor that is a perfect power (so $8x^6$ is written as a cube, not left as $8x^6$ inside a root).
3. Substituting simple numbers into the original and into the answer gives the same value. For example, at $x=2,y=1$: $(8x^6y^{-3})^{2/3}=(8\times64)^{2/3}=512^{2/3}=64$, and $\frac{4x^4}{y^2}=4\times16=64$. ✓

## Key terms

| Term | Meaning |
| --- | --- |
| Base | The number being raised to a power, for example $a$ in $a^n$. |
| Index (exponent, power) | The number that says how many copies of the base are multiplied. |
| Rational number | A number that can be written as a fraction of two integers. |
| Rational exponent | An index written as a fraction, such as $\frac{2}{3}$. |
| Reciprocal | $\frac{1}{a}$, the result of raising $a$ to the power $-1$. |
| $n$th root | The number whose $n$th power is $a$, written $\sqrt[n]{a}$. |
| Negative index | $a^{-n}=\frac{1}{a^n}$. |
| Fractional index | $a^{1/n}=\sqrt[n]{a}$ and $a^{m/n}=(\sqrt[n]{a})^m$. |
| Zero index | $a^0=1$ for every $a\ne0$. |
| Like bases | Powers with the same base, which can be combined by adding or subtracting indices. |
| Quadratic in disguise | An equation such as $2^{2x}-5(2^x)+4=0$, solved by substituting $u=2^x$. |
| Simplest form | An answer with positive indices, no common factors and roots evaluated. |

## Worked examples

### Example 1: evaluating rational and negative indices (4 marks)

Evaluate $27^{2/3}+16^{-1/2}$.

1. $27^{2/3}=(\sqrt[3]{27})^2=3^2=9$. (M1 A1)
2. $16^{-1/2}=\frac{1}{\sqrt{16}}=\frac14$. (M1)
3. The total is $9+\frac14=\frac{37}{4}$ or $9.25$. (A1)

### Example 2: simplifying algebraic powers (3 marks)

Simplify $\left(8x^{6}y^{-3}\right)^{2/3}$, giving your answer with positive indices.

1. Raise each factor to the power $\frac23$: $8^{2/3}=4$, $(x^6)^{2/3}=x^{4}$, $(y^{-3})^{2/3}=y^{-2}$. (M1 A1)
2. Write with a positive index: $\frac{4x^4}{y^2}$. (A1)

### Example 3: solving an index equation (4 marks)

Solve $4^{x+1}=8^{x-1}$.

1. Write both sides with base $2$: $4^{x+1}=2^{2x+2}$ and $8^{x-1}=2^{3x-3}$. (M1)
2. Equate the indices: $2x+2=3x-3$. (M1)
3. So $x=5$. (A1)
4. Check: $4^{6}=4096$ and $8^{4}=4096$. ✓ (A1)

### Example 4: a quadratic in disguise (5 marks)

Solve $2^{2x}-5(2^{x})+4=0$.

1. Let $u=2^x$. Then $2^{2x}=(2^x)^2=u^2$, so the equation is $u^2-5u+4=0$. (M1)
2. Factorise: $(u-1)(u-4)=0$, so $u=1$ or $u=4$. (M1 A1)
3. $2^x=1$ gives $x=0$; $2^x=4$ gives $x=2$. (A1)
4. Check: for $x=0$, $1-5+4=0$; for $x=2$, $16-20+4=0$. ✓ (A1)

## Exam technique and mark-scheme wording

- **"Evaluate"**: give an exact value as an integer or fraction, not a decimal, unless the question asks for a decimal.
- **"Simplify, giving your answer with positive indices"**: leaving $y^{-2}$ scores 0 on the last mark. Rewrite it as $\frac{1}{y^2}$.
- **Show the root step**: write $27^{2/3}=(\sqrt[3]{27})^2$ before $3^2$. The M1 is for the root and power interpretation.
- **Index equations**: write both sides as the same base before equating indices; the mark scheme awards B1 or M1 for the correct base conversion.
- **Quadratic in disguise**: write "let $u=2^x$" (or similar) and solve for $u$ first, then find $x$. Give all solutions in the required range.
- **"Show that"**: keep each index law step visible; do not jump from the equation to the answer.

## Common examiner mistakes

1. Writing $a^{-n}=-a^n$. Correct: $a^{-n}=\frac{1}{a^n}$ (a reciprocal, not a negative).
2. Treating $a^{m/n}$ as $\frac{a^m}{a^n}$. Correct: $a^{m/n}=(\sqrt[n]{a})^m$.
3. Adding indices when multiplying powers of different bases, such as $2^3\times3^2=6^5$. Correct: the law holds only for the same base.
4. Forgetting that $(\sqrt[3]{8})^2$ is positive: writing $\pm2$ or $\pm4$. Correct: the root is the positive real root, so the answer is $4$.
5. Writing $x^0=0$ or $2^0=0$. Correct: any non-zero number to the power $0$ is $1$.
6. For multiplying a whole term by a power: $(2x)^3=6x^3$. Correct: $(2x)^3=8x^3$.
7. In $(x^6)^{2/3}$ multiplying the exponents wrongly: $x^{6+2/3}$. Correct: $(a^m)^n=a^{mn}$, so $x^{4}$.
8. In a quadratic-in-disguise question, solving for $u$ and stopping. Correct: convert back with $u=2^x$ and solve for $x$.

## Self-check quiz

1. Evaluate $16^{3/4}$.
2. Evaluate $25^{-1/2}$.
3. Evaluate $\left(\frac{8}{27}\right)^{2/3}$.
4. Simplify $(x^{4}y^{-2})^{1/2}$, giving your answer with positive indices.
5. Simplify $\frac{5x^3\times 2x^{-2}}{x^5}$.
6. Solve $2^{x}=8^{2-x}$.
7. Solve $9^{x}=3^{x+2}$.
8. Solve $3^{2x}-4(3^x)+3=0$.

```youtube
id: HlPnLOPmapE
title: A-Level Maths: B1-01 [Indices: The Laws of Indices]
channel: TLMaths
```

## Self-check answers

1. $16^{3/4}=(\sqrt[4]{16})^3=2^3=8$. (M1 A1)
2. $25^{-1/2}=\frac{1}{\sqrt{25}}=\frac15$. (M1 A1)
3. $\sqrt[3]{\frac{8}{27}}=\frac23$, so $\left(\frac23\right)^2=\frac49$. (M1 A1)
4. $x^2y^{-1}=\frac{x^2}{y}$. (M1 A1)
5. $5x^3\times2x^{-2}=10x$, so the fraction is $10x^{-4}=\frac{10}{x^4}$. (M1 A1)
6. $2^x=2^{3(2-x)}=2^{6-3x}$, so $x=6-3x$, $4x=6$, $x=\frac32$. (M1 A1)
7. $3^{2x}=3^{x+2}$, so $2x=x+2$ and $x=2$. (M1 A1)
8. Let $u=3^x$: $u^2-4u+3=0$, $(u-1)(u-3)=0$, so $u=1$ or $u=3$, giving $x=0$ or $x=1$. (M1 A1 A1)
