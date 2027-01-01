**Specification:** OCR A Level Mathematics A H240 — 1.05o Solving trigonometric equations (Trigonometry).

## What you need to know

A **trigonometric equation** asks for the angles that make a statement about $\sin$, $\cos$ or $\tan$ true, usually inside a given interval such as $0^\circ \le \theta < 360^\circ$ or $0 \le x < 2\pi$. Because the trigonometric functions repeat (are **periodic**), an equation usually has several solutions. The job is to find every solution in the interval, and no others.

**Analogy:** the sine graph is like the tide: it rises and falls on a fixed cycle. Asking "when is the depth 3 m?" does not have one answer — the tide reaches 3 m twice in each cycle. You find one time, then use the shape of the cycle to find the rest.

### 1. The basic method (one trigonometric ratio)

1. Rearrange the equation into the form $\sin\theta = k$, $\cos\theta = k$ or $\tan\theta = k$, where $-1 \le k \le 1$ for sine and cosine. If $|k| > 1$, there is no solution.
2. Find the **principal value** with your calculator: $\arcsin k$ is in $[-90^\circ, 90^\circ]$, $\arccos k$ is in $[0^\circ, 180^\circ]$, $\arctan k$ is in $(-90^\circ, 90^\circ)$.
3. Use symmetry to find the other solution in the same $360^\circ$ cycle (see the table below).
4. Add or subtract the period ($360^\circ$ for $\sin$ and $\cos$, $180^\circ$ for $\tan$) until you have every solution in the interval.

| Ratio | Principal value $\theta_1$ | Second solution in the cycle | Period |
| --- | --- | --- | --- |
| $\sin\theta = k$ | $\arcsin k$ | $180^\circ - \theta_1$ | $360^\circ$ |
| $\cos\theta = k$ | $\arccos k$ | $360^\circ - \theta_1$ | $360^\circ$ |
| $\tan\theta = k$ | $\arctan k$ | $\theta_1 + 180^\circ$ | $180^\circ$ |

Remember the **CAST** sign pattern: in quadrant 1 all ratios are positive; in quadrant 2 only sine is positive; in quadrant 3 only tangent is positive; in quadrant 4 only cosine is positive.

### 2. Equations that need an identity first

1. If the equation mixes $\sin^2$ and $\cos$, or $\tan$ and $\sin$, or $\sin 2\theta$ and $\sin\theta$, use an identity so only ONE trigonometric function of one angle remains.
2. Useful replacements: $\cos^2\theta = 1 - \sin^2\theta$; $\sin^2\theta = 1 - \cos^2\theta$; $\tan\theta = \frac{\sin\theta}{\cos\theta}$; $\sin 2\theta = 2\sin\theta\cos\theta$; $\cos 2\theta = 2\cos^2\theta - 1$ or $1 - 2\sin^2\theta$.
3. Rearrange to a quadratic in the ratio, for example $a\sin^2\theta + b\sin\theta + c = 0$.
4. Factorise or use the quadratic formula. Solve each factor for the ratio. Reject any ratio outside $[-1, 1]$.

### 3. Equations with $\sin k\theta$, $\cos k\theta$ or $\tan k\theta$

1. Solve for the whole angle $X = k\theta$ first, over the scaled interval (if $0 \le \theta \le 360^\circ$ then $0 \le 2\theta \le 720^\circ$ for $k = 2$).
2. Divide every solution by $k$.
3. Check each final value lies in the original interval for $\theta$.

### 4. Equations with a common factor (do not divide!)

If both sides share a factor such as $\sin\theta$ or $\cos\theta$, move everything to one side and factorise:

$$2\sin\theta\cos\theta = \cos\theta \quad\Rightarrow\quad \cos\theta(2\sin\theta - 1) = 0$$

Dividing by $\cos\theta$ would lose the solutions where $\cos\theta = 0$. Also check that any solution does not make a denominator zero when the original equation had fractions.

### 5. Working in radians

- Change the interval first: $360^\circ = 2\pi$, $180^\circ = \pi$, $90^\circ = \frac{\pi}{2}$.
- For exact values, write answers as fractions of $\pi$: for example $\sin\theta = \frac{1}{2}$ gives $\theta = \frac{\pi}{6}, \frac{5\pi}{6}$.
- Set your calculator to radians. A mixed degree/radian answer loses marks.

### 6. Solving $a\sin\theta + b\cos\theta = c$

Write the left-hand side as $R\sin(\theta + \alpha)$ or $R\cos(\theta - \alpha)$ (see 1.05n), then solve the single-ratio equation for $\theta \pm \alpha$ and finish as in method 1.

## Key terms

| Term | Meaning |
| --- | --- |
| Trigonometric equation | An equation involving $\sin$, $\cos$ or $\tan$ of an unknown angle |
| Principal value | The value returned by $\arcsin$, $\arccos$ or $\arctan$ |
| Periodic function | Function whose values repeat every fixed interval (its period) |
| Period | $360^\circ$ or $2\pi$ for $\sin$/$\cos$; $180^\circ$ or $\pi$ for $\tan$ |
| CAST | Sign pattern of the ratios by quadrant: cos in Q4, all in Q1, sin in Q2, tan in Q3 |
| Reference angle | The acute angle between the line and the $x$-axis used to build other solutions |
| Quadratic in a trigonometric function | Equation such as $2\sin^2\theta - \sin\theta - 1 = 0$ |
| Interval | Range of angles where solutions are required, e.g. $0 \le \theta < 2\pi$ |
| Extraneous root | A value produced by an operation such as squaring that fails in the original equation |
| Lost root | A valid solution thrown away by dividing by a factor that can be zero |
| Radians | Angle unit with $\pi$ rad $= 180^\circ$ |
| Exact answer | Answer left as a fraction of $\pi$ (or a surd) rather than a decimal |

## Worked examples

### Example 1: quadratic in $\sin x$ in radians (4 marks)

Solve $2\sin^2 x - \sin x - 1 = 0$ for $0 \le x < 2\pi$.

1. Factorise: $(2\sin x + 1)(\sin x - 1) = 0$ (M1).
2. So $\sin x = -\frac{1}{2}$ or $\sin x = 1$ (A1).
3. $\sin x = -\frac{1}{2}$: reference angle $\frac{\pi}{6}$, negative in quadrants 3 and 4, so $x = \pi + \frac{\pi}{6} = \frac{7\pi}{6}$ and $x = 2\pi - \frac{\pi}{6} = \frac{11\pi}{6}$ (M1).
4. $\sin x = 1$: $x = \frac{\pi}{2}$ (A1). Solutions: $x = \frac{\pi}{2}, \frac{7\pi}{6}, \frac{11\pi}{6}$.

### Example 2: double angle equation (4 marks)

Solve $\cos 2x = \cos x$ for $0^\circ \le x < 360^\circ$.

1. Use $\cos 2x = 2\cos^2 x - 1$: $2\cos^2 x - \cos x - 1 = 0$ (M1).
2. $(2\cos x + 1)(\cos x - 1) = 0$, so $\cos x = -\frac{1}{2}$ or $\cos x = 1$ (M1).
3. $\cos x = -\frac{1}{2}$: reference angle $60^\circ$, negative in quadrants 2 and 3, so $x = 180^\circ - 60^\circ = 120^\circ$ and $x = 180^\circ + 60^\circ = 240^\circ$ (A1).
4. $\cos x = 1$: $x = 0^\circ$ ($360^\circ$ is outside the interval). Solutions: $x = 0^\circ, 120^\circ, 240^\circ$ (A1).

### Example 3: scaled angle, $\tan 3\theta$ (3 marks)

Solve $\tan 3\theta = \sqrt{3}$ for $0^\circ \le \theta < 180^\circ$.

1. For $0^\circ \le \theta < 180^\circ$, $0^\circ \le 3\theta < 540^\circ$ (M1).
2. $\tan 3\theta = \sqrt{3}$ has reference angle $60^\circ$ and period $180^\circ$: $3\theta = 60^\circ, 240^\circ, 420^\circ$ (M1).
3. Divide by 3: $\theta = 20^\circ, 80^\circ, 140^\circ$; all lie in the interval (A1).

### Example 4: factorising, not dividing (4 marks)

Solve $2\sin\theta = \tan\theta$ for $0^\circ \le \theta < 360^\circ$.

1. Write $\tan\theta = \frac{\sin\theta}{\cos\theta}$: $2\sin\theta = \frac{\sin\theta}{\cos\theta}$ (M1), valid for $\cos\theta \ne 0$.
2. Multiply by $\cos\theta$: $2\sin\theta\cos\theta - \sin\theta = 0$, so $\sin\theta(2\cos\theta - 1) = 0$ (M1).
3. $\sin\theta = 0$ gives $\theta = 0^\circ, 180^\circ$; $\cos\theta = \frac{1}{2}$ gives $\theta = 60^\circ, 300^\circ$ (A1).
4. None makes $\cos\theta = 0$. Solutions: $\theta = 0^\circ, 60^\circ, 180^\circ, 300^\circ$ (A1).

## Exam technique and mark-scheme wording

- "**Solve** ... for $0 \le \theta < 360^\circ$": marks are given for a correct method (identity, factorising), then accuracy marks for each correctly placed solution. Give all solutions; extra solutions outside the interval lose the accuracy mark.
- "**Give answers to 1 decimal place**" means use a calculator and keep working shown; "**give exact answers**" means surds and fractions of $\pi$.
- "**Show that**" means prove the intermediate equation; "**hence solve**" continues from it.
- If the question changes the angle to $2\theta$ or $3\theta$, scale the interval in your working; examiners look for the scaled interval or all solutions divided correctly.
- Do not write "$\theta = 30^\circ$" only when two or more solutions exist. A typical mark is lost for each missing solution.
- In radians intervals, write $\pi$ forms first (for example $\frac{5\pi}{6}$), then decimals if asked.
- When you divide by $\cos\theta$ or $\sin\theta$, say "$\cos\theta \ne 0$" or keep the factor. The mark for a lost root is not awarded.
- If the equation has fractions, check any solution that makes a denominator zero; state that it is rejected.

## Common examiner mistakes

1. Dividing both sides by $\sin\theta$ or $\cos\theta$ and losing solutions. Correct: move to one side and factorise.
2. Giving only the principal value. Correct: use the symmetry table and period to find every solution in the interval.
3. Forgetting to scale the interval for $2\theta$ or $3\theta$, or forgetting to divide every solution by 2 or 3. Correct: write $0 \le 2\theta < 720^\circ$ explicitly.
4. Using $\cos^2\theta = 1 + \sin^2\theta$. Correct: $\cos^2\theta = 1 - \sin^2\theta$.
5. Accepting a ratio such as $\sin\theta = 1.5$ and trying to take $\arcsin$. Correct: $|\sin\theta| \le 1$, so no solution.
6. Using a degree interval with radian answers (or the reverse). Correct: match the units.
7. Solving $\cos 2x = \cos x$ by "cancelling $\cos$" to get $2x = x$. Correct: use the identity and factorise.
8. Forgetting the period of $\tan$ is $180^\circ$, not $360^\circ$. Correct: add $180^\circ$ repeatedly for tangent equations.

## Self-check quiz

1. Write down the principal value range and period for $\sin\theta = k$, $\cos\theta = k$ and $\tan\theta = k$.
2. Solve $\sin\theta = \frac{1}{2}$ for $0^\circ \le \theta < 360^\circ$.
3. Solve $\cos\theta = -\frac{\sqrt{3}}{2}$ for $0 \le \theta < 2\pi$, giving exact answers.
4. Solve $2\cos^2\theta + \sin\theta = 1$ for $0^\circ \le \theta \le 360^\circ$.
5. Solve $\sin 2\theta = \cos\theta$ for $0^\circ \le \theta < 360^\circ$.
6. Solve $\tan 2\theta = -1$ for $0^\circ \le \theta < 180^\circ$.
7. Solve $\sin\theta + \sqrt{3}\cos\theta = 1$ for $0^\circ \le \theta < 360^\circ$, giving answers to 1 decimal place.
8. Explain why dividing $\sin\theta\cos\theta = \sin\theta$ by $\sin\theta$ is wrong, and state the full solution for $0^\circ \le \theta < 360^\circ$.

```youtube
id: _McuKeG9DQI
title: Solving Trigonometric Equations
channel: 1st Class Maths
```

## Self-check answers

1. $\sin$: principal value in $[-90^\circ, 90^\circ]$, period $360^\circ$; $\cos$: $[0^\circ, 180^\circ]$, period $360^\circ$; $\tan$: $(-90^\circ, 90^\circ)$, period $180^\circ$ (3 marks).
2. $\theta = 30^\circ, 150^\circ$ (1 mark).
3. Negative cosine in quadrants 2 and 3; reference angle $\frac{\pi}{6}$, so $\theta = \frac{5\pi}{6}, \frac{7\pi}{6}$ (2 marks).
4. $2(1 - \sin^2\theta) + \sin\theta = 1$, so $(2\sin\theta + 1)(\sin\theta - 1) = 0$; $\sin\theta = -\frac{1}{2}$ gives $210^\circ, 330^\circ$; $\sin\theta = 1$ gives $90^\circ$. Solutions: $90^\circ, 210^\circ, 330^\circ$ (3 marks).
5. $2\sin\theta\cos\theta = \cos\theta$, so $\cos\theta(2\sin\theta - 1) = 0$; $\cos\theta = 0$ gives $90^\circ, 270^\circ$; $\sin\theta = \frac{1}{2}$ gives $30^\circ, 150^\circ$. Solutions: $30^\circ, 90^\circ, 150^\circ, 270^\circ$ (2 marks).
6. $2\theta$ in $[0^\circ, 360^\circ)$: $\tan 2\theta = -1$ gives $2\theta = 135^\circ, 315^\circ$, so $\theta = 67.5^\circ, 157.5^\circ$ (2 marks).
7. Write $\sin\theta + \sqrt{3}\cos\theta = 2\sin(\theta + 60^\circ)$: $R = 2$ with $R\cos\alpha = 1$ and $R\sin\alpha = \sqrt{3}$, so $\alpha = 60^\circ$ (1 mark). Then $2\sin(\theta + 60^\circ) = 1$, so $\sin(\theta + 60^\circ) = 0.5$ (1 mark). For $60^\circ \le \theta + 60^\circ < 420^\circ$, the solutions are $\theta + 60^\circ = 150^\circ$ and $\theta + 60^\circ = 390^\circ$, giving $\theta = 90^\circ$ or $330^\circ$ (1 mark).
8. $\sin\theta$ can be zero, so dividing loses the solutions $\theta = 0^\circ, 180^\circ$. Factorising: $\sin\theta(\cos\theta - 1) = 0$, giving $\sin\theta = 0 \Rightarrow 0^\circ, 180^\circ$ and $\cos\theta = 1 \Rightarrow 0^\circ$; full solution $0^\circ, 180^\circ$ (3 marks).
