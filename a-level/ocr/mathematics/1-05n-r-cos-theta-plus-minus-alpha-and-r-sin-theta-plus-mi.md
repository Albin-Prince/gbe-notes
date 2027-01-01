**Specification:** OCR A Level Mathematics A H240 — 1.05n R cos(θ ± α) and R sin(θ ± α) forms (Trigonometry).

## What you need to know

An expression of the form $a\cos\theta + b\sin\theta$ can always be written as ONE sine or cosine wave, for example $R\cos(\theta - \alpha)$ or $R\sin(\theta + \alpha)$. Here $R$ is a positive constant (the **amplitude**) and $\alpha$ is a constant angle (the **phase shift**). This **harmonic form** is used to find the maximum and minimum values of an expression and to solve equations such as $a\cos\theta + b\sin\theta = c$.

**Analogy:** two waves of the same frequency travelling along the same string add up to one bigger wave. The size of the result is $R$, and $\alpha$ tells you how far the combined wave has been shifted sideways. The two originals combine into one wave with an amplitude and a shift.

### 1. The four standard forms

Expanding with the addition formulae gives the matching rules:

| Form | Expansion | Matching condition |
| --- | --- | --- |
| $R\cos(\theta - \alpha)$ | $R\cos\theta\cos\alpha + R\sin\theta\sin\alpha$ | $a = R\cos\alpha$, $b = R\sin\alpha$, so $\tan\alpha = \frac{b}{a}$ |
| $R\cos(\theta + \alpha)$ | $R\cos\theta\cos\alpha - R\sin\theta\sin\alpha$ | $a = R\cos\alpha$, $b = -R\sin\alpha$, so $\tan\alpha = -\frac{b}{a}$ |
| $R\sin(\theta + \alpha)$ | $R\sin\theta\cos\alpha + R\cos\theta\sin\alpha$ | $b = R\cos\alpha$, $a = R\sin\alpha$, so $\tan\alpha = \frac{a}{b}$ |
| $R\sin(\theta - \alpha)$ | $R\sin\theta\cos\alpha - R\cos\theta\sin\alpha$ | $b = R\cos\alpha$, $a = -R\sin\alpha$, so $\tan\alpha = -\frac{a}{b}$ |

In every case:

$$R = \sqrt{a^2 + b^2} \qquad (R > 0)$$

and you must choose $\alpha$ in the correct quadrant so that the signs of $\cos\alpha$ and $\sin\alpha$ match the matching conditions above.

### 2. Method for writing $a\cos\theta + b\sin\theta$ in the form $R\cos(\theta - \alpha)$

1. Expand $R\cos(\theta - \alpha) = R\cos\theta\cos\alpha + R\sin\theta\sin\alpha$.
2. Compare coefficients: $R\cos\alpha = a$ and $R\sin\alpha = b$.
3. Square and add: $R^2(\cos^2\alpha + \sin^2\alpha) = a^2 + b^2$, so $R = \sqrt{a^2 + b^2}$.
4. Divide: $\tan\alpha = \frac{b}{a}$. Since $R > 0$, $\cos\alpha$ has the sign of $a$ and $\sin\alpha$ has the sign of $b$, which puts $\alpha$ in the right quadrant.
5. Write down the answer with $R$ exact (or to 3 significant figures) and $\alpha$ to the accuracy asked for.

### 3. Maximum and minimum values

For $a\cos\theta + b\sin\theta = R\cos(\theta - \alpha)$:

- The **maximum value** is $R$, when $\cos(\theta - \alpha) = 1$, i.e. $\theta - \alpha = 360^\circ k$ (or $2\pi k$ rad).
- The **minimum value** is $-R$, when $\cos(\theta - \alpha) = -1$, i.e. $\theta - \alpha = 180^\circ + 360^\circ k$ (or $\pi + 2\pi k$ rad).
- The difference between the maximum and minimum is $2R$.

### 4. Solving $a\cos\theta + b\sin\theta = c$

1. Write the left side as $R\cos(\theta - \alpha)$ (or $R\sin(\theta + \alpha)$ if the question asks for that form).
2. $\cos(\theta - \alpha) = \frac{c}{R}$. If $\left|\frac{c}{R}\right| > 1$ there are no solutions.
3. Find the principal value $\beta = \arccos\frac{c}{R}$. Since cosine repeats every $360^\circ$, the solutions for $\theta - \alpha$ are $\beta$ and $360^\circ - \beta$ in each cycle.
4. Add $\alpha$ to each value to get $\theta$.
5. List all values inside the given interval and give them to the accuracy asked for.

## Key terms

| Term | Meaning |
| --- | --- |
| Harmonic form | Writing $a\cos\theta + b\sin\theta$ as a single $R\cos(\theta\pm\alpha)$ or $R\sin(\theta\pm\alpha)$ |
| Amplitude | The positive constant $R = \sqrt{a^2 + b^2}$, the maximum value of the expression |
| Phase shift | The angle $\alpha$: how far the combined wave is shifted sideways |
| Coefficient matching | Equating the $\cos\theta$ and $\sin\theta$ parts after expanding |
| $\tan\alpha = \frac{b}{a}$ | Relation for $R\cos(\theta - \alpha)$; check the quadrant from the signs of $a$ and $b$ |
| Maximum value | $R$ for $R\cos(\theta - \alpha)$ or $R\sin(\theta + \alpha)$ |
| Minimum value | $-R$ |
| Principal value | The value returned by $\arccos$ or $\arcsin$, between $0$ and $\pi$ or between $-\frac{\pi}{2}$ and $\frac{\pi}{2}$ |
| Period | $360^\circ$ or $2\pi$ rad for sine and cosine |
| Quadrant | The sign pattern of $\cos\alpha$ and $\sin\alpha$ fixes which quadrant $\alpha$ lies in |
| Radians | Angle unit with $180^\circ = \pi$ rad |
| Significant figures | Rounded accuracy; 3 s.f. is typical unless told otherwise |

## Worked examples

### Example 1: writing in the form $R\cos(\theta - \alpha)$ (3 marks)

Express $3\cos\theta + 4\sin\theta$ in the form $R\cos(\theta - \alpha)$, where $R > 0$ and $0^\circ < \alpha < 90^\circ$. Hence state the maximum value of $3\cos\theta + 4\sin\theta$ and the first positive value of $\theta$ at which it occurs.

1. $R = \sqrt{3^2 + 4^2} = 5$ (M1).
2. $\tan\alpha = \frac{4}{3}$, so $\alpha = 53.13^\circ$ (to 2 d.p.) (A1). Check: $\cos\alpha = \frac{3}{5}$ and $\sin\alpha = \frac{4}{5}$, both positive, so $\alpha$ is in quadrant 1 as required.
3. So $3\cos\theta + 4\sin\theta = 5\cos(\theta - 53.13^\circ)$ (A1).
4. Maximum value is $5$, when $\cos(\theta - 53.13^\circ) = 1$, i.e. $\theta = 53.13^\circ$ (first positive value).

### Example 2: solving $3\cos\theta + 4\sin\theta = 2$ (4 marks)

Solve $3\cos\theta + 4\sin\theta = 2$ for $0^\circ \le \theta \le 360^\circ$, giving answers to 1 decimal place.

1. From Example 1, $5\cos(\theta - 53.13^\circ) = 2$, so $\cos(\theta - 53.13^\circ) = 0.4$ (M1).
2. Principal value: $\arccos(0.4) = 66.42^\circ$ (A1).
3. For $\theta - 53.13^\circ$ in $[-53.1^\circ, 306.9^\circ]$, the solutions are $66.42^\circ$ and $360^\circ - 66.42^\circ = 293.58^\circ$ (M1).
4. Add $53.13^\circ$: $\theta = 119.55^\circ$ or $346.71^\circ$, so $\theta = 119.6^\circ$ or $346.7^\circ$ to 1 d.p. (A1; both satisfy $\cos(\theta - 53.13^\circ) = 0.4$).

### Example 3: writing $5\sin\theta - 12\cos\theta$ as $R\sin(\theta - \alpha)$ (3 marks)

Express $5\sin\theta - 12\cos\theta$ in the form $R\sin(\theta - \alpha)$ with $R > 0$ and $0 < \alpha < \frac{\pi}{2}$.

1. $R\sin(\theta - \alpha) = R\sin\theta\cos\alpha - R\cos\theta\sin\alpha$; compare with $5\sin\theta - 12\cos\theta$: $R\cos\alpha = 5$ and $R\sin\alpha = 12$ (M1).
2. $R = \sqrt{5^2 + 12^2} = 13$ and $\tan\alpha = \frac{12}{5}$ (M1).
3. $\alpha = 1.176$ rad (67.38°); both cosine and sine are positive, so $\alpha$ is acute (A1). Answer: $13\sin(\theta - 67.38^\circ)$ or $13\sin(\theta - 1.176)$.

### Example 4: $R\cos(\theta - \alpha)$ with a non-acute shift (3 marks)

Express $5\cos\theta + 2\sin\theta$ in the form $R\cos(\theta - \alpha)$ with $R > 0$ and $0^\circ < \alpha < 90^\circ$, and state the maximum value.

1. $R = \sqrt{5^2 + 2^2} = \sqrt{29}$ (M1).
2. $R\cos\alpha = 5$ and $R\sin\alpha = 2$, so $\tan\alpha = \frac{2}{5}$ and $\alpha = 21.8^\circ$ (A1).
3. So $5\cos\theta + 2\sin\theta = \sqrt{29}\cos(\theta - 21.8^\circ)$; the maximum value is $\sqrt{29} \approx 5.39$, when $\theta = 21.8^\circ$ (A1).

## Exam technique and mark-scheme wording

- "**Show that** $a\cos\theta + b\sin\theta = R\cos(\theta - \alpha)$": expand $R\cos(\theta - \alpha)$, compare coefficients, and show $R = \sqrt{a^2 + b^2}$ and $\tan\alpha = \frac{b}{a}$. Writing the result without expanding earns no method mark.
- "**State the maximum value**": give $R$ (exact surd if possible) and say where it occurs; "**hence find the maximum**" means use the harmonic form, not calculus.
- "**Give the value of $\alpha$ to 2 decimal places**": keep more digits in the working to avoid rounding error in the final $\theta$.
- "**Give your answers in the interval** ...": list every solution in the interval; a common loss is giving only the principal one.
- "**In radians**": convert $\alpha$ with $180^\circ = \pi$ rad, and use intervals such as $0 \le \theta < 2\pi$.
- Do not accept "$\tan\alpha = \frac{a}{b}$" for the form $R\cos(\theta - \alpha)$; it is $\tan\alpha = \frac{b}{a}$.
- If the question fixes $\alpha$ as acute, check that the signs of your $a$ and $b$ are both positive (for $R\cos(\theta - \alpha)$). If $b$ is negative, $\alpha$ is in a different quadrant.

## Common examiner mistakes

1. Writing $R = a^2 + b^2$ instead of $\sqrt{a^2 + b^2}$. Correct: $R = \sqrt{a^2 + b^2}$.
2. Using $\tan\alpha = \frac{a}{b}$ for $R\cos(\theta - \alpha)$. Correct: $\tan\alpha = \frac{b}{a}$.
3. Ignoring the signs of $a$ and $b$ when choosing the quadrant for $\alpha$. Correct: $\cos\alpha$ takes the sign of $a$ and $\sin\alpha$ the sign of $b$.
4. Expanding $R\sin(\theta + \alpha)$ as $R\sin\theta\cos\alpha - R\cos\theta\sin\alpha$. Correct: it is $R\sin\theta\cos\alpha + R\cos\theta\sin\alpha$.
5. Giving only the principal value when solving the equation. Correct: include $\beta$ and $360^\circ - \beta$ (or $\pi - \beta$ equivalents) in the range.
6. Stating the minimum of $R\cos(\theta - \alpha)$ as $0$. Correct: the minimum is $-R$ and the maximum is $R$.
7. Rounding $\alpha$ too early (for example to the nearest degree) and then rounding the final answer. Correct: keep at least 4 significant figures in $\alpha$.
8. Mixing degrees and radians in the same answer. Correct: convert consistently.

## Self-check quiz

1. State the values of $R$ and the relation for $\tan\alpha$ when $a\cos\theta + b\sin\theta$ is written as $R\cos(\theta - \alpha)$.
2. Expand $R\sin(\theta + \alpha)$ and state the matching conditions for $a\sin\theta + b\cos\theta$.
3. Express $6\cos\theta + 8\sin\theta$ in the form $R\cos(\theta - \alpha)$ with $\alpha$ acute, and state its maximum value.
4. Find the minimum value of $3\cos\theta + 4\sin\theta$ and the first positive value of $\theta$ at which it occurs.
5. Express $5\sin\theta + 12\cos\theta$ in the form $R\sin(\theta + \alpha)$ with $\alpha$ acute.
6. Solve $2\cos\theta + 2\sin\theta = \sqrt{3}$ for $0^\circ \le \theta \le 360^\circ$, to 1 decimal place.
7. Explain why $3\cos\theta + 4\sin\theta = 6$ has no solutions.
8. Write $4\cos\theta - 3\sin\theta$ in the form $R\cos(\theta + \alpha)$ with $0^\circ < \alpha < 90^\circ$.

```youtube
id: Nfyfp0dP9io
title: A-Level Maths: E6-16 Equivalent Forms: Writing acosθ + bsinθ in the form rcos(θ±α) or rsin(θ±α)
channel: TLMaths
```

## Self-check answers

1. $R = \sqrt{a^2 + b^2}$ and $\tan\alpha = \frac{b}{a}$, with $\alpha$ in the quadrant where $\cos\alpha$ has the sign of $a$ and $\sin\alpha$ the sign of $b$ (2 marks).
2. $R\sin(\theta + \alpha) = R\sin\theta\cos\alpha + R\cos\theta\sin\alpha$; matching $b = R\cos\alpha$ and $a = R\sin\alpha$, so $R = \sqrt{a^2 + b^2}$ and $\tan\alpha = \frac{a}{b}$ (2 marks).
3. $R = \sqrt{36 + 64} = 10$, $\tan\alpha = \frac{8}{6} = \frac{4}{3}$, so $\alpha = 53.13^\circ$; expression $10\cos(\theta - 53.13^\circ)$; maximum $10$ (2 marks).
4. $R = 5$ and $\alpha = 53.13^\circ$; minimum value $-5$ when $\cos(\theta - 53.13^\circ) = -1$, so $\theta - 53.13^\circ = 180^\circ$ and $\theta = 233.13^\circ$ (first positive value) (2 marks).
5. $R = \sqrt{25 + 144} = 13$; $R\cos\alpha = 12$ and $R\sin\alpha = 5$, so $\tan\alpha = \frac{5}{12}$ and $\alpha = 22.62^\circ$; expression $13\sin(\theta + 22.62^\circ)$ (2 marks).
6. $2\cos\theta + 2\sin\theta = 2\sqrt{2}\cos(\theta - 45^\circ)$, so $\cos(\theta - 45^\circ) = \frac{\sqrt{3}}{2\sqrt{2}} = 0.6124$. $\arccos(0.6124) = 52.24^\circ$, so $\theta - 45^\circ = 52.24^\circ$ or $307.76^\circ$, giving $\theta = 97.2^\circ$ or $352.8^\circ$ to 1 d.p. (3 marks).
7. $R = 5$, so the maximum value of $3\cos\theta + 4\sin\theta$ is $5$; since $6 > 5$, the equation cannot hold for any $\theta$ (1 mark).
8. $R\cos(\theta + \alpha) = R\cos\theta\cos\alpha - R\sin\theta\sin\alpha$; $R\cos\alpha = 4$ and $R\sin\alpha = 3$, so $R = 5$ and $\alpha = 36.87^\circ$; expression $5\cos(\theta + 36.87^\circ)$ (2 marks).
