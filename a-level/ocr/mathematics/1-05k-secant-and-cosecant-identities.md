**Specification:** OCR A Level Mathematics A H240 — 1.05k Secant and cosecant identities (Trigonometry).

## What you need to know

The three **reciprocal trigonometric functions** are defined as the reciprocals of the three basic ratios: $\sec\theta = \frac{1}{\cos\theta}$, $\operatorname{cosec}\theta = \frac{1}{\sin\theta}$ and $\cot\theta = \frac{1}{\tan\theta} = \frac{\cos\theta}{\sin\theta}$. Two more identities follow from $\sin^2\theta + \cos^2\theta = 1$ by dividing through, and they turn expressions with $\sec$, $\operatorname{cosec}$ and $\cot$ into expressions with $\tan$ and $1$.

**Analogy:** think of the three reciprocal functions as "flipped" versions of the three basic ones. A number and its reciprocal multiply to 1: $3 \times \frac{1}{3} = 1$. In the same way $\sec\theta \times \cos\theta = 1$. The name tells you which ratio is flipped: $\sec$ goes with $\cos$ and $\operatorname{cosec}$ goes with $\sin$.

### 1. Definitions, domains and ranges

| Function | Definition | Undefined when | Range |
| --- | --- | --- | --- |
| $\sec\theta$ | $\frac{1}{\cos\theta}$ | $\cos\theta = 0$, i.e. $\theta = 90^\circ, 270^\circ$ | $\sec\theta \ge 1$ or $\sec\theta \le -1$ |
| $\operatorname{cosec}\theta$ | $\frac{1}{\sin\theta}$ | $\sin\theta = 0$, i.e. $\theta = 0^\circ, 180^\circ$ | $\operatorname{cosec}\theta \ge 1$ or $\operatorname{cosec}\theta \le -1$ |
| $\cot\theta$ | $\frac{\cos\theta}{\sin\theta} = \frac{1}{\tan\theta}$ | $\sin\theta = 0$ | all real values |

Key points:

- The range of $\sec$ and $\operatorname{cosec}$ never includes a value between $-1$ and $1$, because the cosine or sine has size at most 1. So $\sec\theta = \frac{1}{2}$ has no solution.
- The period of $\sec\theta$ and $\operatorname{cosec}\theta$ is $360^\circ$ (or $2\pi$ rad); the period of $\cot\theta$ is $180^\circ$ (or $\pi$ rad), the same as $\tan\theta$.
- The graph of $y = \sec x$ has a U-shaped branch above the $x$-axis and an upside-down U below it, with vertical asymptotes where $\cos x = 0$.
- $\sec\theta = \cos^{-1}\theta$ is WRONG notation: $\cos^{-1}\theta$ means $\arccos\theta$, the inverse function, not the reciprocal.

### 2. The two identities

Start from $\sin^2\theta + \cos^2\theta = 1$.

**Divide every term by $\cos^2\theta$** (valid when $\cos\theta \ne 0$):

$$\frac{\sin^2\theta}{\cos^2\theta} + 1 = \frac{1}{\cos^2\theta} \quad\Rightarrow\quad \tan^2\theta + 1 = \sec^2\theta$$

$$\sec^2\theta \equiv 1 + \tan^2\theta$$

**Divide every term by $\sin^2\theta$** (valid when $\sin\theta \ne 0$):

$$\frac{\cos^2\theta}{\sin^2\theta} + 1 = \frac{1}{\sin^2\theta} \quad\Rightarrow\quad \cot^2\theta + 1 = \operatorname{cosec}^2\theta$$

$$\operatorname{cosec}^2\theta \equiv 1 + \cot^2\theta$$

### 3. Useful consequences

- $\tan\theta + \cot\theta \equiv \sec\theta\operatorname{cosec}\theta$.
- $\sec^2\theta - \tan^2\theta \equiv 1$ and $\operatorname{cosec}^2\theta - \cot^2\theta \equiv 1$ (rearrangements of the identities).
- $\cot\theta = \frac{1}{\tan\theta}$; $\tan\theta = \frac{1}{\cot\theta}$.
- Exact values follow from the basic ones: $\sec 60^\circ = \frac{1}{\cos 60^\circ} = 2$, $\operatorname{cosec} 30^\circ = 2$, $\cot 45^\circ = 1$, $\sec 45^\circ = \sqrt{2}$, $\operatorname{cosec} 60^\circ = \frac{2}{\sqrt{3}}$.

### 4. Simplifying and proving

1. Write every term using $\sin$ and $\cos$, or rewrite any $\sec^2$, $\operatorname{cosec}^2$ or $\cot^2$ using the identities.
2. Get a common denominator if the expression has fractions.
3. Use $\sin^2\theta + \cos^2\theta = 1$ to simplify numerator or denominator.
4. For a proof, work from one side only; never move terms across the $\equiv$ sign.

### 5. Solving equations with sec, cosec or cot

1. Rewrite in terms of $\sin$, $\cos$ or $\tan$ where possible: for example $\sec\theta = -2$ means $\cos\theta = -\frac{1}{2}$.
2. If the equation is quadratic in one function (for example $\sec^2\theta$ and $\tan\theta$), use the identity to turn it into a quadratic in $\tan\theta$.
3. Check every root: if you squared a reciprocal equation, reject any root that makes the original denominator zero or gives a ratio outside $[-1, 1]$.
4. Find all angles in the given interval, and check whether the interval is in degrees or radians.

## Key terms

| Term | Meaning |
| --- | --- |
| Secant, $\sec\theta$ | $\frac{1}{\cos\theta}$; defined for $\cos\theta \ne 0$ |
| Cosecant, $\operatorname{cosec}\theta$ | $\frac{1}{\sin\theta}$; defined for $\sin\theta \ne 0$ |
| Cotangent, $\cot\theta$ | $\frac{\cos\theta}{\sin\theta} = \frac{1}{\tan\theta}$; defined for $\sin\theta \ne 0$ |
| Reciprocal | The number you multiply by to get 1; e.g. the reciprocal of $\frac{2}{3}$ is $\frac{3}{2}$ |
| Asymptote | A line the curve approaches but never touches; here a vertical line where a denominator is zero |
| Period | Number of degrees (or radians) before the graph repeats |
| Domain restriction | A value of $\theta$ for which a function is not defined |
| $\sec^2\theta \equiv 1 + \tan^2\theta$ | Identity obtained by dividing $\sin^2\theta + \cos^2\theta = 1$ by $\cos^2\theta$ |
| $\operatorname{cosec}^2\theta \equiv 1 + \cot^2\theta$ | Identity obtained by dividing by $\sin^2\theta$ |
| Exact value | A value written as a surd or fraction rather than a decimal |
| Extraneous root | A solution produced by squaring that does not satisfy the original equation |
| Radians | Angle unit; $180^\circ = \pi$ rad, $90^\circ = \frac{\pi}{2}$ rad |

## Worked examples

### Example 1: finding the reciprocal ratios (3 marks)

Given $\operatorname{cosec}\theta = \frac{5}{4}$ and $\theta$ is obtuse, find the exact values of $\sec\theta$ and $\cot\theta$.

1. $\sin\theta = \frac{1}{\operatorname{cosec}\theta} = \frac{4}{5}$ (M1).
2. $\cos^2\theta = 1 - \frac{16}{25} = \frac{9}{25}$. Obtuse means quadrant 2, where cosine is negative, so $\cos\theta = -\frac{3}{5}$ (A1).
3. $\sec\theta = \frac{1}{\cos\theta} = -\frac{5}{3}$ and $\cot\theta = \frac{\cos\theta}{\sin\theta} = \frac{-3/5}{4/5} = -\frac{3}{4}$ (A1).

### Example 2: proof (3 marks)

Prove that $\sec^2\theta + \operatorname{cosec}^2\theta \equiv \sec^2\theta\operatorname{cosec}^2\theta$.

1. LHS $= \frac{1}{\cos^2\theta} + \frac{1}{\sin^2\theta}$ (M1).
2. Common denominator: $= \frac{\sin^2\theta + \cos^2\theta}{\sin^2\theta\cos^2\theta}$ (M1).
3. $\sin^2\theta + \cos^2\theta = 1$, so the expression is $\frac{1}{\sin^2\theta\cos^2\theta} = \sec^2\theta\operatorname{cosec}^2\theta$ = RHS (A1).

### Example 3: solving in radians (3 marks)

Solve $\sec\theta = -\sqrt{2}$ for $0 \le \theta < 2\pi$.

1. $\cos\theta = -\frac{1}{\sqrt{2}}$ (M1).
2. Cosine is negative in quadrants 2 and 3, with reference angle $\frac{\pi}{4}$ (M1).
3. $\theta = \pi - \frac{\pi}{4} = \frac{3\pi}{4}$ and $\theta = \pi + \frac{\pi}{4} = \frac{5\pi}{4}$ (A1).

### Example 4: quadratic in tan (4 marks)

Solve $2\tan^2\theta + \sec^2\theta = 5$ for $0^\circ \le \theta \le 360^\circ$, to 1 decimal place.

1. Use $\sec^2\theta = 1 + \tan^2\theta$: $2\tan^2\theta + 1 + \tan^2\theta = 5$ (M1).
2. $3\tan^2\theta = 4$, so $\tan^2\theta = \frac{4}{3}$ and $\tan\theta = \pm\frac{2}{\sqrt{3}} = \pm 1.1547$ (M1).
3. $\tan\theta = 1.1547$ gives the principal value $\theta = 49.1^\circ$; tangent repeats every $180^\circ$, so the solutions are $49.1^\circ$ and $229.1^\circ$ (A1).
4. $\tan\theta = -1.1547$ gives $\theta = 180^\circ - 49.1^\circ = 130.9^\circ$ and $310.9^\circ$ (A1).
5. All four angles are in the interval, and none makes $\cos\theta = 0$, so the solutions are $49.1^\circ, 130.9^\circ, 229.1^\circ, 310.9^\circ$.

## Exam technique and mark-scheme wording

- "**Show that** ..." or "**Prove that** ..." requires a chain from one side to the other with reasons. Credit comes from replacing $\sec^2$ or $\operatorname{cosec}^2$ by the identity or by writing everything in $\sin$ and $\cos$.
- "**Give your answers in radians**" (or an interval such as $0 \le \theta < 2\pi$) means exact multiples of $\pi$ where possible, for example $\frac{\pi}{3}$, not $1.05$.
- "**Hence solve**" means use the identity you have just proved; show the substitution explicitly.
- For "**find the exact value**", leave surds and fractions; do not round.
- If you square both sides, write "checking in the original equation" or substitute back. Marks are lost for including an extraneous root.
- State which identity you are using. "Using $\sec^2\theta = 1 + \tan^2\theta$" is accepted; an unexplained leap is not.
- Do not accept $\sec\theta = \frac{1}{\sin\theta}$ or $\operatorname{cosec}\theta = \frac{1}{\cos\theta}$. Learn the pairs by their first letters: $\sec$ pairs with $\cos$, $\operatorname{cosec}$ pairs with $\sin$, $\cot$ pairs with $\tan$.

## Common examiner mistakes

1. Writing $\sec\theta = \frac{1}{\sin\theta}$ or $\operatorname{cosec}\theta = \frac{1}{\cos\theta}$. Correct: $\sec\theta = \frac{1}{\cos\theta}$ and $\operatorname{cosec}\theta = \frac{1}{\sin\theta}$.
2. Confusing $\cos^{-1}\theta$ with $\sec\theta$. Correct: $\cos^{-1}\theta$ is the inverse (an angle); $\sec\theta$ is the reciprocal (a number).
3. Writing $\sec^2\theta = 1 - \tan^2\theta$. Correct: $\sec^2\theta = 1 + \tan^2\theta$.
4. Forgetting the range restriction and accepting $\sec\theta = 0.5$ as a solution. Correct: $|\sec\theta| \ge 1$ always, so there is no solution.
5. Squaring an equation and keeping every root. Correct: substitute roots back and reject any that fail the original equation.
6. Ignoring the period of $\tan$ and giving only one root from each tangent value. Correct: add $180^\circ$ (or $\pi$) repeatedly; $\sec$ and $\operatorname{cosec}$ repeat every $360^\circ$ (or $2\pi$).
7. Writing $\cot\theta = \frac{\sin\theta}{\cos\theta}$. Correct: $\cot\theta = \frac{\cos\theta}{\sin\theta}$.
8. Giving a radian interval answer in degrees. Correct: match the units of the interval.

## Self-check quiz

1. Define $\sec\theta$, $\operatorname{cosec}\theta$ and $\cot\theta$, and state where each is undefined.
2. Show how dividing $\sin^2\theta + \cos^2\theta = 1$ by $\cos^2\theta$ gives $\sec^2\theta = 1 + \tan^2\theta$.
3. Given $\sec\theta = -\frac{5}{4}$ and $90^\circ < \theta < 180^\circ$, find the exact values of $\sin\theta$ and $\cot\theta$.
4. Simplify $\sec\theta \cdot \cos\theta + \cot\theta \cdot \tan\theta$.
5. Prove that $\frac{1}{\sec^2\theta} + \frac{1}{\operatorname{cosec}^2\theta} = 1$.
6. Solve $\operatorname{cosec}\theta = 2$ for $0^\circ \le \theta \le 360^\circ$.
7. Solve $\cot^2\theta = 3$ for $0 \le \theta < \pi$, giving exact answers.
8. Explain why $\operatorname{cosec}\theta = \frac{1}{3}$ has no solutions.

```youtube
id: YXTAotqt2iI
title: A-Level Maths: E5-05 Trigonometric Identities: Proving 1 + cot^2 θ = cosec^2 θ
channel: TLMaths
```

## Self-check answers

1. $\sec\theta = \frac{1}{\cos\theta}$ (undefined where $\cos\theta = 0$); $\operatorname{cosec}\theta = \frac{1}{\sin\theta}$ (undefined where $\sin\theta = 0$); $\cot\theta = \frac{\cos\theta}{\sin\theta}$ (undefined where $\sin\theta = 0$) (3 marks).
2. $\frac{\sin^2\theta}{\cos^2\theta} + 1 = \frac{1}{\cos^2\theta}$, which is $\tan^2\theta + 1 = \sec^2\theta$ (2 marks).
3. $\cos\theta = -\frac{4}{5}$; $\sin^2\theta = 1 - \frac{16}{25} = \frac{9}{25}$ and sine is positive in quadrant 2, so $\sin\theta = \frac{3}{5}$ (1 mark); $\cot\theta = \frac{\cos\theta}{\sin\theta} = -\frac{4}{3}$ (1 mark).
4. $\sec\theta\cos\theta = 1$ and $\cot\theta\tan\theta = 1$, so the sum is $2$ (1 mark).
5. LHS $= \cos^2\theta + \sin^2\theta = 1$ (2 marks).
6. $\sin\theta = \frac{1}{2}$, so $\theta = 30^\circ, 150^\circ$ (1 mark).
7. $\tan^2\theta = \frac{1}{3}$, so $\tan\theta = \pm\frac{1}{\sqrt{3}}$. In $[0, \pi)$: $\theta = \frac{\pi}{6}, \frac{5\pi}{6}$ (2 marks).
8. $|\sin\theta| \le 1$, so $\left|\frac{1}{\sin\theta}\right| \ge 1$; $\frac{1}{3}$ has size less than 1, so no angle gives it (1 mark).
