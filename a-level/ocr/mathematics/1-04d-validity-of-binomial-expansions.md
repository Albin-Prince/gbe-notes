**Specification:** OCR A Level Mathematics A H240 — 1.04d Validity of binomial expansions (Sequences and series).

## What you need to know

An infinite binomial expansion of $(1+u)^n$ (with $n$ not a positive integer) only converges to the function when $|u|<1$. This condition is the **validity** of the expansion. For $(1+bx)^n$ it is $|bx|<1$; for $(a+bx)^n$ you first factor out $a^n$ and the condition becomes $\left|\frac ba x\right|<1$.

**Analogy:** the validity range is the stretch on a bungee rope: inside it the series is reliable and settles down, outside it the terms grow instead of shrinking and the total blows up.

### 1. The rule

- $(1+x)^n$ is valid for $\lvert x\rvert<1$, i.e. $-1<x<1$.
- $(1+bx)^n$ is valid for $|bx|<1$: for example $(1+3x)^n$ needs $3|x|<1$, so $|x|<\frac13$.
- $(1-bx)^n$ is valid for $|bx|<1$ too (the sign does not matter for the range): for example $(1-2x)^n$ needs $\frac12$.
- $(a+bx)^n=a^n\left(1+\frac ba x\right)^n$ is valid for $\left|\frac ba x\right|<1$, i.e. $|x|<\left|\frac ab\right|$.

### 2. Method: find the validity (numbered)

1. Write the bracket so the first term is 1: if it is $(a+bx)^n$, take out $a^n$ to get $\left(1+\frac ba x\right)^n$.
2. Identify $u$, the term added to 1 (including its sign and any factor). For example for $(1-5x)^n$, $u=-5x$.
3. Write the condition $|u|<1$.
4. Solve the inequality: this gives a range such as $-\frac15<x<\frac15$.
5. State it in the form the question asks ("valid for $|x|<\frac15$" or "for $-\frac15<x<\frac15$").

### 3. Why the condition appears

For the infinite series, the terms contain $(bx)^r$. If $|bx|<1$, these powers get smaller as $r$ grows and the series settles to a finite value. If $|bx|\ge1$, the terms do not shrink to zero, so the series cannot converge. For a positive integer $n$, the series stops after $n+1$ terms and there is no validity condition.

### 4. Method: substituting a value into an expansion (numbered)

1. Check the value of $x$ lies in the validity range: if it does not, do not use the series.
2. Substitute into the terms you already have.
3. Add the terms in order, keeping enough accuracy to match the requested precision.
4. State the answer and whether the approximation is reasonable, based on the size of the first neglected term.
5. If asked "by choosing a suitable value of $x$", pick a simple fraction such as $x=0.01$ or $x=\frac1{10}$ inside the range.

### 5. Choosing x for an approximation

To estimate a number such as $\sqrt{1.04}$ or $\frac{1}{0.98}$, write it as $(1+x)^n$ or $(1-x)^n$ with a small $x$, check $\lvert x\rvert<1$, and use the first few terms.
- $\sqrt{1.04}=\left(1+0.04\right)^{1/2}$: $|0.04|<1$ ✓.
- $\dfrac{1}{1.02}=(1+0.02)^{-1}$: valid.
- $\sqrt{1.2}$: $x=0.2$ valid but convergence is slower, so the terms are larger; take more terms.

### 6. Validity when the series is used as an identity

Inside its validity range the series equals $(1+x)^n$, so you may differentiate or integrate term by term (if a later question asks) and substitute values. Outside the range the equality fails, so any result is meaningless. In an exam, "state the set of values of $x$ for which the expansion is valid" is normally worth 1 mark and needs both the condition and the solved range.

### 7. Checking the range in examples

| Expansion | Condition | Range of $x$ |
| --- | --- | --- |
| $(1+x)^{-1}$ | $\lvert x\rvert<1$ | $-1<x<1$ |
| $(1-3x)^{1/2}$ | $\lvert 3x\rvert<1$ | $-\frac13<x<\frac13$ |
| $(1+2x)^{-2}$ | $\lvert 2x\rvert<1$ | $-\frac12<x<\frac12$ |
| $(4+x)^{-1}$ | $\left\lvert\frac x4\right\rvert<1$ | $-4<x<4$ |
| $(2-5x)^{-1/2}$ | $\left\lvert\frac{-5x}{2}\right\rvert<1$ | $\left\lvert x\right\rvert<\frac25$ |

## Key terms

| Term | Meaning |
| --- | --- |
| Validity | The values of $x$ for which an infinite binomial series converges |
| Convergence | Partial sums approach a limit |
| Range of validity | The solved inequality, e.g. $-\frac13<x<\frac13$ |
| Scaled bracket | $(1+\frac ba x)$ obtained by factoring $a^n$ out of $(a+bx)^n$ |
| Term-by-term | Treating each term of the series separately when substituting or integrating |
| Approximation | Estimating a value by summing a few terms |
| Neglected term | The first term left out, used to judge accuracy |
| Validity condition | $\|u\|<1$ for the bracket $(1+u)^n$ |
| Positive integer power | The series ends, so no validity condition is needed |
| Identity within range | The series equals the function for all valid $x$ |
| Radius of convergence | The threshold value of $x$ at the edge of the valid range |
| Substitution | Replacing $x$ by a chosen value to estimate |

## Worked examples

### Example 1: state the validity (2 marks)

State the values of $x$ for which the binomial expansion of $(1-3x)^{1/2}$ is valid.

1. Need $\lvert -3x\rvert<1$ (M1).
2. So $|x|<\frac13$, i.e. $-\frac13<x<\frac13$ (A1).

### Example 2: validity after scaling (3 marks)

Find the first two terms of the expansion of $(4+x)^{-1}$ in ascending powers of $x$, and state the validity.

1. $(4+x)^{-1}=4^{-1}\left(1+\frac x4\right)^{-1}$ (M1).
2. $=\frac14\left(1-\frac x4+\cdots\right)=\frac14-\frac{x}{16}+\cdots$ (A1).
3. Valid for $\left\lvert\frac x4\right\rvert<1$, i.e. $|x|<4$ (A1).

### Example 3: approximate using the expansion (4 marks)

Use the binomial expansion of $(1-2x)^{-1/2}$ to estimate $\frac{1}{\sqrt{0.98}}$ to 4 decimal places.

1. $\frac{1}{\sqrt{0.98}}=(1-2x)^{-1/2}$ with $2x=0.02$, so $x=0.01$; valid since $\lvert 2x\rvert<1$ (M1).
2. Series: $1+\left(-\frac12\right)(-2x)+\frac{(-\frac12)(-\frac32)}{2}(-2x)^2=1+x+\frac32x^2+\cdots$ (M1).
3. With $x=0.01$: $1+0.01+0.00015+\cdots$ (M1).
4. Next term is $\frac{(-\frac12)(-\frac32)(-\frac52)}{6}(-2x)^3\approx 0.0000025$; answer $1.0102$ (to 4 d.p.) (A1).

### Example 4: explain when the expansion cannot be used (2 marks)

Explain why the expansion of $(1+2x)^{-1}$ cannot be used to find $(1+6)^{-1}$ with $x=3$.

1. The validity requires $\lvert 2x\rvert<1$, i.e. $|x|<\frac12$ (M1).
2. $x=3$ is outside this range, so the series does not converge and the equality fails (A1).

## Exam technique and mark-scheme wording

- "State the set of values of $x$ for which the expansion is valid" — write the inequality and solve it. 1 mark usually for the condition, 1 for the solved range if both are asked.
- Always write the condition in the form of the bracket: for $(1+5x)^n$ write "$|5x|<1$", not "$\lvert x\rvert<1$".
- For $(a+bx)^n$, show the factorisation $a^n(1+\frac ba x)^n$; the validity mark depends on using $\frac ba x$.
- When approximating, show the substituted values and the value of the first neglected term; this earns the accuracy/reasoning mark and justifies the precision.
- If a question says "using your expansion", you must use it — do not compute the value directly.
- Check that the substituted $x$ is inside the range before you start; say "valid since …" in the solution.
- For a "show that the approximation is accurate to…" question, compute the size of the next term and show it is too small to affect that decimal place.

## Common examiner mistakes

1. Writing $\lvert x\rvert<1$ when the bracket is $1+3x$ or $1-2x$. Correct: $\lvert 3x\rvert<1$, i.e. $|x|<\frac13$.
2. Ignoring the sign of the bracket: using $x<1$ only instead of $\lvert x\rvert<1$. Correct: include both sides, $-1<x<1$.
3. Forgetting to scale when $a\ne1$: declaring $(4+x)^{-1}$ valid for $\lvert x\rvert<1$. Correct: valid for $\left\lvert\frac x4\right\rvert<1$.
4. Using the expansion outside the valid range and quoting a number. Correct: state the range and refuse the substitution.
5. Applying a validity condition to a positive integer power (which is finite). Correct: no range needed; the expansion is an identity for all $x$.
6. Solving $|bx|<1$ as $bx<1$ only. Correct: $-1<bx<1$.
7. Confusing $x$ with $bx$ when substituting in the approximation (putting $x=0.02$ when the bracket is $1+2x$ and $x=0.02$ was the bracket value). Correct: use the bracket value, or set $2x=0.02$ and $x=0.01$ consistently.
8. Ignoring the size of the neglected terms when judging accuracy. Correct: quote the first neglected term.

## Self-check quiz

1. State the range of $x$ for which $(1+x)^{-1}$ is valid.
2. State the range of $x$ for which $(1+2x)^{-3}$ is valid.
3. State the range for $(1-4x)^{1/2}$.
4. State the range for $(3+x)^{-1}$.
5. Why does the expansion of $(1+x)^{3}$ need no validity condition?
6. State the range for $(2-5x)^{-2}$.
7. Use the first two terms of $(1-2x)^{-1}$ to approximate $(1-0.02)^{-1}$, and comment on accuracy.
8. Explain why $(1+3x)^{-1}$ cannot be expanded at $x=1$ to give $4^{-1}$.

```youtube
id: _5CGSTLAjeQ
title: Binomial Expansion | Validity for Rational Powers | ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. $\lvert x\rvert<1$ (1 mark).
2. $\lvert 2x\rvert<1$: $|x|<\frac12$ (1 mark).
3. $\lvert -4x\rvert<1$: $|x|<\frac14$ (1 mark).
4. $\left|\frac x3\right|<1$: $|x|<3$ (1 mark).
5. $n=3$ is a positive integer, so the series stops after 4 terms; it is valid for all $x$ (1 mark).
6. $\left|\frac{5x}{2}\right|<1$: $|x|<\frac25$ (1 mark).
7. $(1-2x)^{-1}=1+2x+\cdots$; with $2x=0.02$, $x=0.01$: $1+0.02=1.02$; next term is $(2x)^2=0.0004$, so $1.0200$ is accurate to 4 s.f., true value $1/0.98\approx1.0204$ (2 marks).
8. Validity requires $\lvert 3x\rvert<1$, i.e. $|x|<\frac13$; $x=1$ is outside, so the series diverges (1 mark).
