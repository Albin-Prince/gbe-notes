**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, F5.

## What you need to know

**Analogy:** when the unknown sits in the exponent, logarithms act like a lift: they bring the power down to floor level so you can solve an ordinary equation.

**1. The problem.** An exponential equation has the unknown in the power, such as $2^x=5$, $e^{3x}=20$ or $3^{2x+1}=5^{x-1}$. There are three main methods: make the bases the same, take logarithms of both sides, or substitute to get a quadratic.

**2. Method A: same base.** If both sides can be written as powers of the same base, equate the indices.

$$a^m=a^n \Rightarrow m=n \quad (a>0,\ a\ne1).$$

For example $2^{3x}=4^{x+1}$ becomes $2^{3x}=2^{2x+2}$, so $3x=2x+2$ and $x=2$.

**3. Method B: take logarithms.** If $a^x=b$ with $a>0$, $a\ne1$ and $b>0$, take $\ln$ (or $\log_{10}$) of both sides:

$$x\ln a=\ln b \quad\Rightarrow\quad x=\frac{\ln b}{\ln a}=\log_a b.$$

The power law $\ln(a^x)=x\ln a$ is what frees the unknown. If $b\le0$ there is no solution, because $a^x$ is always positive.

**4. Method B with base $e$.** For $e^{kx}=c$ with $c>0$, taking $\ln$ of both sides gives $kx=\ln c$, so $x=\frac{\ln c}{k}=\frac1k\ln c$.

**5. Method B with two exponentials.** If $a^{f(x)}=b^{g(x)}$, take logs of both sides, expand both brackets, collect the $x$ terms and solve:

$$f(x)\ln a=g(x)\ln b.$$

Keep the logarithms as symbols until the final step, then evaluate with a calculator.

**6. Method C: quadratic in disguise.** An equation such as $3^{2x}-4(3^x)+3=0$ can be written in terms of $u=3^x$, because $3^{2x}=(3^x)^2=u^2$. Then $u^2-4u+3=0$, so $u=1$ or $u=3$. Since $u=a^x>0$, reject any negative value of $u$, then solve $3^x=1$ and $3^x=3$ by logs. Common forms: $4^x=(2^x)^2$, $e^{2x}=(e^x)^2$, $9^x=(3^x)^2$, and $2^{2x+1}=2(2^x)^2$.

**7. Method: solving $a^{f(x)}=b$ step by step.**

1. Check $b>0$. If $b\le0$, state that there is no solution.
2. Take $\ln$ of both sides (or rewrite with the same base if that is easy).
3. Bring each power down using $\ln(a^x)=x\ln a$.
4. Rearrange to make $x$ the subject.
5. Evaluate and give the answer to the accuracy asked (usually 3 significant figures), or leave it exact.
6. Substitute back to check the answer is sensible.

**8. Exact or decimal.** Unless told otherwise, an equation with $e$ can be solved exactly, for example $e^{2x}=7$ gives $x=\frac12\ln7$. A decimal answer is also acceptable if you show the exact form first.

**9. Check for rejected roots.** In a quadratic-in-disguise equation, a root $u\le0$ gives no real $x$, because $a^x$ cannot be negative or zero. Always say "reject $u=\ldots$ since $a^x>0$".

## Key terms

| Term | Meaning |
| --- | --- |
| Exponential equation | An equation with the unknown in an exponent, such as $a^x=b$ |
| Taking logarithms | Applying $\ln$ (or $\log_{10}$) to both sides of an equation |
| Power law | $\ln(a^x)=x\ln a$, which brings the exponent down |
| Same-base method | Rewriting both sides as powers of one base and equating indices |
| Quadratic in disguise | An equation like $a^{2x}-ba^x+c=0$ that becomes a quadratic in $u=a^x$ |
| Substitution | Replacing $a^x$ by a new letter $u$ to simplify the algebra |
| Rejected root | A solution of the quadratic in $u$ with $u\le0$, which gives no real $x$ |
| Valid solution | A value of $x$ that satisfies the original equation |
| Base $e$ | The natural base for which $e^{kx}=c$ gives $x=\frac{\ln c}{k}$ |
| Exact form | An answer left with $\ln$, such as $\frac12\ln7$ |

## Worked examples

### Example 1: same base (3 marks)

Solve $2^{3x}=4^{x+1}$.

Write $4=2^2$, so $4^{x+1}=2^{2x+2}$ (M1). Then $2^{3x}=2^{2x+2}$, so $3x=2x+2$ (M1), giving $x=2$ (A1).

### Example 2: taking logs of both sides (4 marks)

Solve $5^x=12$ to 3 decimal places.

Take $\ln$ of both sides (M1): $x\ln5=\ln12$ (M1), so $x=\frac{\ln12}{\ln5}$ (A1) $=1.544$ to 3 d.p. (A1). Check: $5^{1.544}\approx12.0$.

### Example 3: quadratic in disguise (5 marks)

Solve $3^{2x}-4(3^x)+3=0$.

Let $u=3^x$, so $3^{2x}=u^2$ (M1). Then $u^2-4u+3=0$, giving $(u-1)(u-3)=0$, so $u=1$ or $u=3$ (M1 A1). Since $u=3^x>0$, both are accepted. $3^x=1$ gives $x=0$; $3^x=3$ gives $x=1$ (M1). Solutions: $x=0$ and $x=1$ (A1). Check: $x=0$ gives $1-4+3=0$; $x=1$ gives $9-12+3=0$.

### Example 4: base $e$ (4 marks)

Solve $3e^{2x}=40$ to 3 significant figures.

Divide by 3: $e^{2x}=\frac{40}{3}$ (M1). Take $\ln$: $2x=\ln\frac{40}{3}$ (M1), so $x=\frac12\ln\frac{40}{3}$ (A1) $=1.295$ to 3 s.f. (A1).

## Exam technique and mark-scheme wording

- "Take logarithms of both sides" is a method mark. Show the log applied to the WHOLE side: $\ln(3^{2x+1})=\ln(5^{x-1})$, not $\ln3^{2x+1}=\ln5^{x-1}$ with terms lost in the expansion.
- When you use Method A, state the index you used, for example "writing $4^{x+1}=2^{2x+2}$", because the step is the first method mark.
- "Give your answer to 3 significant figures" means show the exact log form first, then the decimal: $x=\frac{\ln12}{\ln5}=1.544$.
- In a quadratic-in-disguise question, the substitution statement $u=3^x$ and the rejection of negative $u$ are separate marks. Write both.
- For equations with $e$, "give your answer in exact form" means leave $\ln$: $x=\frac12\ln\frac{40}{3}$. Do not give only a decimal.
- AO2 marks come from justifying the log step with the power law; AO3 marks come from exponential models in context, for example finding the time for a quantity to halve.

## Common examiner mistakes

1. Writing $\ln(a^x)=(\ln a)^x$ or $\ln(a^x)=x+\ln a$. Correct: $\ln(a^x)=x\ln a$.
2. Applying the log only to part of a side, for example $3^{2x+1}=5^{x-1}$ becoming $(2x+1)\ln3=x-1$. Correct: $(2x+1)\ln3=(x-1)\ln5$.
3. Expanding $\ln(AB)$ wrongly as $(\ln A)(\ln B)$ when taking logs of a product. Correct: $\ln(AB)=\ln A+\ln B$.
4. Keeping a negative value of $u$ in a quadratic-in-disguise equation. Correct: $u=a^x>0$, so reject any $u\le0$.
5. Forgetting that $b$ must be positive in $a^x=b$: if $b\le0$ there is no solution. Correct: state "no real solution since $a^x>0$".
6. Using the wrong base in the final division: $x=\frac{\ln a}{\ln b}$ instead of $\frac{\ln b}{\ln a}$. Correct: for $a^x=b$, $x=\frac{\ln b}{\ln a}$; check that $5^x=12$ gives a positive answer since $12>5$.
7. Solving $3^{2x}=9$ as $2x=9$ instead of $3^{2x}=3^2$, so $x=1$. Correct: write both sides as powers of 3 first, then $2x=2$.
8. Rounding too early inside a two-exponential equation and losing the last significant figure. Correct: keep the logarithms as symbols until the last line.

## Self-check quiz

1. Solve $2^x=32$.
2. Solve $e^x=10$, giving the exact value and the value to 3 significant figures.
3. Solve $3^x=20$ to 3 significant figures.
4. Solve $e^{3x}=4$, giving the exact value and the value to 3 significant figures.
5. Solve $4^{x+1}=8^x$.
6. Solve $7^x=2^{x+1}$ to 3 significant figures.
7. Solve $2^{2x}-5(2^x)+4=0$.
8. Solve $100e^{0.2x}=300$ to 3 significant figures.

```youtube
id: 5VEO8OLmG7E
title: A-Level Maths: F5-01 [Exponential Equations: Solve 2^x = 5]
channel: TLMaths
```

```youtube
id: w3Hoff_mS6Q
title: A-Level Maths: F5-12 [Exponential Equations: Solve 2^(4+x) = 7^(1-x)]
channel: TLMaths
```

## Self-check answers

1. $32=2^5$, so $x=5$ (1 mark).
2. $x=\ln10\approx2.30$ (1 mark exact, 1 mark decimal, 2 marks).
3. $x=\frac{\ln20}{\ln3}\approx2.73$ (M1 for $\ln$, A1, 2 marks).
4. $3x=\ln4$, so $x=\frac13\ln4\approx0.462$ (M1, A1, A1, 3 marks).
5. $2^{2x+2}=2^{3x}$ (M1), so $2x+2=3x$, giving $x=2$ (A1). Check: $4^3=64=8^2$.
6. $x\ln7=(x+1)\ln2$ (M1), so $x(\ln7-\ln2)=\ln2$ and $x=\frac{\ln2}{\ln7-\ln2}\approx0.553$ (A1, A1, 3 marks).
7. Let $u=2^x$: $u^2-5u+4=0$, so $u=1$ or $u=4$ (M1 A1). Both positive, so $2^x=1\Rightarrow x=0$ and $2^x=4\Rightarrow x=2$ (A1, A1, 4 marks).
8. $e^{0.2x}=3$ (M1), so $0.2x=\ln3$ and $x=\frac{\ln3}{0.2}\approx5.49$ (M1, A1, A1, 4 marks).
