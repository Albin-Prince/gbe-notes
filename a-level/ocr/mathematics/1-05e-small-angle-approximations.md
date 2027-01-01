**Specification:** OCR A Level Mathematics A H240 — 1.05e Small angle approximations (Trigonometry).

## What you need to know

When an angle $\theta$ is **small** and measured **in radians**, the trigonometric functions can be replaced by very simple expressions:

$$\sin\theta\approx\theta,\qquad \cos\theta\approx1-\frac{\theta^2}{2},\qquad \tan\theta\approx\theta$$

These are called the **small-angle approximations**. They turn hard trigonometric expressions into easy algebra, and they are used in optics, physics and mechanics (for example for small swings of a pendulum). They are only accurate for small angles **in radians**: at $\theta=0.1$ rad the error in $\sin\theta\approx\theta$ is less than $0.2\%$, but at $\theta=0.5$ rad it is about $4\%$.

**Analogy:** zooming in on a curved graph with a magnifying glass. Near the origin, the smooth curve of $y=\sin x$ looks almost exactly like the straight line $y=x$. The curve $y=\cos x$ has a flat top there, so it looks like the constant $1$ with a small dip of size $\frac{x^2}{2}$.

### 1. Where the approximations come from

For small $\theta$ in radians, the power series (Maclaurin series) of each function begins:

- $\sin\theta=\theta-\dfrac{\theta^3}{6}+\dfrac{\theta^5}{120}-\cdots$
- $\cos\theta=1-\dfrac{\theta^2}{2}+\dfrac{\theta^4}{24}-\cdots$
- $\tan\theta=\theta+\dfrac{\theta^3}{3}+\dfrac{2\theta^5}{15}+\cdots$

If $\theta$ is small, powers such as $\theta^3$ and $\theta^4$ are much smaller than $\theta$ or $\theta^2$. For example, if $\theta=0.1$, then $\theta^3=0.001$. Keeping only the leading term gives the approximations above. This is why the approximations are called the **first-order** (or leading-term) approximations.

### 2. When the approximations are valid

1. The angle must be in **radians**. $\sin10^\circ\approx10$ is nonsense; convert first: $10^\circ=0.1745$ rad.
2. The angle must be small. In exam work, "small" means $\theta$ close to $0$, typically $|\theta|<0.2$ rad; the question will say "for small $\theta$" or "as $\theta\to0$".
3. Match the form: use $\sin\theta\approx\theta$ and $\tan\theta\approx\theta$ for functions that are approximately linear near zero, and $\cos\theta\approx1-\frac{\theta^2}{2}$ for the cosine, which is approximately $1$ with a second-order correction.
4. If the question asks for an approximation "to a given order", keep terms up to that order and drop higher powers only when justified.

### 3. Standard limits you can prove with them

Dividing the approximations gives the limits used throughout calculus:

$$\lim_{\theta\to0}\frac{\sin\theta}{\theta}=1,\qquad \lim_{\theta\to0}\frac{\tan\theta}{\theta}=1,\qquad \lim_{\theta\to0}\frac{1-\cos\theta}{\theta^2}=\frac12$$

**Method for a limit:**

1. Check that the angle (and the variable's whole expression) tends to $0$.
2. Replace each $\sin(\cdot)$ and $\tan(\cdot)$ by its argument, and each $\cos(\cdot)$ by $1-\frac{(\cdot)^2}{2}$.
3. Simplify the algebra; the awkward factor usually cancels.
4. Evaluate the remaining limit by substitution.

### 4. Approximating expressions in algebra

Examples of the method in action:

- For small $\theta$: $\sin3\theta\approx3\theta$, $\tan2\theta\approx2\theta$, $\cos4\theta\approx1-\dfrac{16\theta^2}{2}=1-8\theta^2$.
- $\sin\theta\cos\theta\approx\theta\left(1-\frac{\theta^2}{2}\right)\approx\theta$ for very small $\theta$; the leading term is $\theta$.
- $\dfrac{1-\cos2\theta}{\theta^2}\approx\dfrac{1-\left(1-2\theta^2\right)}{\theta^2}=\dfrac{2\theta^2}{\theta^2}=2$, which agrees with the limit formula ($\frac12\times2^2=2$).

### 5. Using them in context

- **Pendulum motion:** for a small angle $\theta$, $\sin\theta\approx\theta$, so the restoring force is proportional to the angle, which gives approximately simple harmonic motion.
- **Optics:** for rays close to the axis ("paraxial rays"), $\sin\theta\approx\tan\theta\approx\theta$ gives simple lens equations.
- **Numerical accuracy:** state the approximation you use and the range of angles for which it is valid. An examiner may ask why the approximation fails for a large angle: the neglected terms $\theta^3/6$ are no longer small.

## Key terms

| Term | Meaning |
| --- | --- |
| Radian | The angle unit where $\pi$ rad $=180^\circ$; required for these approximations |
| Small-angle approximation | $\sin\theta\approx\theta$, $\tan\theta\approx\theta$, $\cos\theta\approx1-\frac{\theta^2}{2}$ for small $\theta$ in radians |
| Limit | The value a function approaches as the variable approaches a point |
| Leading term | The first term kept in a series expansion |
| Higher-order term | A term containing a higher power of $\theta$, which is much smaller when $\theta$ is small |
| Paraxial / small-angle optics | The approximation for rays close to the axis |
| Series expansion | Writing a function as a sum of powers of $\theta$ |
| Percentage error | The relative difference between an approximation and the true value |
| $\theta\to0$ | "$\theta$ tends to zero"; the variable gets arbitrarily close to zero |
| Justification | Explaining why neglected terms are small enough to ignore |

## Worked examples

### Example 1: a limit (2 marks)

Find $\lim_{x\to0}\dfrac{\sin3x}{x}$.

1. For small $x$, $\sin3x\approx3x$ (M1).
2. $\dfrac{3x}{x}=3$, so the limit is $3$ (A1).

### Example 2: a limit with cosine (3 marks)

Find $\lim_{x\to0}\dfrac{1-\cos4x}{x^2}$.

1. $\cos4x\approx1-\dfrac{(4x)^2}{2}=1-8x^2$ (M1).
2. Numerator $\approx1-(1-8x^2)=8x^2$ (M1).
3. Limit $=\dfrac{8x^2}{x^2}=8$ (A1).

### Example 3: simplifying a ratio (2 marks)

For small $\theta$, simplify $\dfrac{\tan2\theta}{\sin5\theta}$.

1. $\tan2\theta\approx2\theta$ and $\sin5\theta\approx5\theta$ (M1).
2. The ratio $\approx\dfrac{2\theta}{5\theta}=\dfrac{2}{5}$ (A1).

### Example 4: approximating a cosine value (2 marks)

Use the small-angle approximation to estimate $\cos0.1$ and state whether it is an over- or under-estimate.

1. $\cos0.1\approx1-\dfrac{0.1^2}{2}=1-0.005=0.995$ (M1).
2. The next term $+\dfrac{0.1^4}{24}$ is positive, so the true value is slightly larger (0.995004...); the approximation is a slight under-estimate (A1).

## Exam technique and mark-scheme wording

- "For small $\theta$, show that ..." expects the substitution $\sin\theta\approx\theta$ (or $\cos\theta\approx1-\frac{\theta^2}{2}$) as a visible line of working; that earns the method mark (M1). The simplified expression earns the accuracy mark (A1).
- Always write the approximation you use and say "in radians". An answer that uses $\sin\theta\approx\theta$ with degrees earns no marks.
- In limit questions, say what happens to the variable, for example "as $x\to0$, $\sin3x\approx3x$"; the examiner accepts the use of the approximation in place of full series.
- If a question asks for the error or the range of validity, compare the first neglected term with the term kept, or quote a numerical error.
- When a question gives an exact expression to evaluate "to 1 significant figure" or "approximately", round only at the end.
- Keep the factor inside the approximation: $\sin(3\theta)\approx3\theta$, not $3\sin\theta\approx3\theta$ (they are not the same statement when you substitute).
- If the question says "hence", use the approximation just established rather than starting a new method.

## Common examiner mistakes

1. Using the approximation with degrees: writing $\sin20\approx20$. Correct: convert to radians first ($20^\circ\approx0.349$ rad).
2. Writing $\sin\theta\approx\theta$ for an angle as large as $1$ rad or $90^\circ$. Correct: the error is large; the approximation is for small $\theta$ only.
3. Using $\cos\theta\approx1$ when the question needs the $\theta^2$ term: this loses the answer when something cancels. Correct: use $1-\frac{\theta^2}{2}$ when the constant term cancels.
4. Squaring the wrong thing: writing $\cos2\theta\approx1-\frac{\theta^2}{2}$. Correct: $\cos2\theta\approx1-\frac{(2\theta)^2}{2}=1-2\theta^2$.
5. Using $\tan\theta\approx\theta$ with $\sin\theta\approx\theta$ and claiming $\tan\theta-\sin\theta\approx0$ exactly when both appear. Correct: their leading terms cancel and you must keep the next term to find the limit.
6. Estimating $\sin0.5\approx0.5$ and claiming it is exact or accurate to 3 s.f. Correct: quote the error ($\sin0.5=0.479$, about $4\%$ high).
7. Forgetting "in radians" in the answer. Correct: state the unit of angle.
8. Applying the approximation to a non-small argument such as $\sin(\pi-\theta)$ without checking: you must apply it to a small quantity. Correct: first use symmetry to rewrite in terms of a small angle.

## Self-check quiz

1. State the small-angle approximations for $\sin\theta$, $\cos\theta$ and $\tan\theta$.
2. Find $\lim_{x\to0}\dfrac{\sin5x}{2x}$.
3. Find $\lim_{x\to0}\dfrac{1-\cos2x}{x^2}$.
4. For small $\theta$, express $\sin2\theta+\cos2\theta$ in the form $a+b\theta+c\theta^2$.
5. Find $\lim_{x\to0}\dfrac{\tan3x}{\sin2x}$.
6. Estimate $\sin0.05$ using the approximation and say whether it is an over- or under-estimate.
7. Explain why $\tan\theta\approx\theta$ is not valid for $\theta=1$ rad.
8. Find $\lim_{\theta\to0}\dfrac{\tan\theta-\sin\theta}{\theta^3}$ using the approximations.

```youtube
id: UpBNm-SsKPw
title: Small Angle Approximations
channel: Maths Genie
```

## Self-check answers

1. $\sin\theta\approx\theta$, $\cos\theta\approx1-\frac{\theta^2}{2}$, $\tan\theta\approx\theta$ for small $\theta$ in radians (1 mark).
2. $\sin5x\approx5x$ (M1); limit $=\dfrac{5x}{2x}=\dfrac{5}{2}$ (A1).
3. $\cos2x\approx1-2x^2$ (M1); numerator $\approx2x^2$; limit $=2$ (A1).
4. $\sin2\theta\approx2\theta$ and $\cos2\theta\approx1-2\theta^2$ (M1); total $\approx1+2\theta-2\theta^2$ (A1).
5. $\tan3x\approx3x$, $\sin2x\approx2x$ (M1); limit $=\dfrac{3}{2}$ (A1).
6. $\sin0.05\approx0.05$ (M1); the true value is $0.049979...$, smaller, so the approximation is an over-estimate (A1).
7. The error is about $\theta^3/3$; at $\theta=1$ rad this is about $0.33$ on a value of about $1.56$, a large error, so the neglected higher-order terms are not small (1 mark).
8. $\tan\theta\approx\theta+\frac{\theta^3}{3}$ and $\sin\theta\approx\theta-\frac{\theta^3}{6}$ (M1); difference $\approx\frac{\theta^3}{3}+\frac{\theta^3}{6}=\frac{\theta^3}{2}$; limit $=\frac12$ (A1).
