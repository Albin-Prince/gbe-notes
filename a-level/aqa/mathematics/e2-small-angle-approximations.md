**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, E2.

## What you need to know

**Analogy:** Look at the edge of a huge circle. Over a very short distance the curved edge looks almost straight. That is the whole idea of a small-angle approximation: for small angles, the curve and the straight line nearly agree, so a complicated function is replaced by a simple one.

Angles in this note are measured in **radians**. One radian is the angle at the centre of a circle that cuts off an arc equal in length to the radius, and $\pi$ radians $=180^\circ$. The arc length formula $s=r\theta$ only works in radians, and so do the approximations below.

### 1. The three small-angle approximations

When $\theta$ is small (in radians):
$$\sin\theta\approx\theta,\qquad \tan\theta\approx\theta,\qquad \cos\theta\approx1-\frac{\theta^2}{2}.$$
Read each one as "approximately equal to" for small $\theta$, not "equal to".

### 2. Where they come from

1. For a small angle $\theta$ on a circle of radius 1, the arc length is $1\times\theta=\theta$. The vertical height is $\sin\theta$. For small angles the arc and the height are almost the same length, so $\sin\theta\approx\theta$.
2. The horizontal distance is $\cos\theta$ and the arc is nearly vertical, so the arc length satisfies $\theta^2+( \cos\theta)^2\approx1^2$. Hence $\cos\theta\approx1-\frac{\theta^2}{2}$.
3. $\tan\theta=\frac{\sin\theta}{\cos\theta}\approx\frac{\theta}{1}=\theta$ for small $\theta$.

More precisely (if you have met the series in G or later): $\sin\theta=\theta-\frac{\theta^3}{6}+\dots$, $\cos\theta=1-\frac{\theta^2}{2}+\frac{\theta^4}{24}-\dots$ and $\tan\theta=\theta+\frac{\theta^3}{3}+\dots$. Dropping the higher powers gives the approximations. The first dropped term of $\sin\theta$ is about $\frac{\theta^3}{6}$, so the error is tiny when $\theta$ is small.

### 3. How small is small?

The approximation gets better as $\theta$ gets closer to 0. A common working rule is $\lvert\theta\rvert<0.2$ radians (about $11^\circ$) for good accuracy.

| $\theta$ (rad) | $\theta$ | $\sin\theta$ | Difference |
| --- | --- | --- | --- |
| 0.05 | 0.05000 | 0.04998 | 0.00002 |
| 0.10 | 0.10000 | 0.09983 | 0.00017 |
| 0.20 | 0.20000 | 0.19867 | 0.00133 |
| 0.50 | 0.50000 | 0.47943 | 0.02057 |

At $\theta=0.1$ the error is about 0.17%; at $\theta=0.5$ it is over 4%, so the approximation is no longer good. Angles must be in radians: $\sin 5^\circ\approx5$ would be wrong by a factor of about 57, because $5^\circ=0.0873$ radians.

### 4. Useful consequences

Combining the basic approximations gives more results:

1. $\frac{1-\cos\theta}{\theta^2}\approx\frac{\theta^2/2}{\theta^2}=\frac12$.
2. $\frac{\sin\theta}{\theta}\approx1$ and $\frac{\tan\theta}{\theta}\approx1$.
3. $\sin k\theta\approx k\theta$, $\tan k\theta\approx k\theta$ and $\cos k\theta\approx1-\frac{k^2\theta^2}{2}$ for constant $k$.
4. $\sin\theta\tan\theta\approx\theta^2$.
5. $\frac{1-\cos\theta}{\sin\theta}\approx\frac{\theta^2/2}{\theta}=\frac{\theta}{2}$.
6. $(1+\theta)^n\approx1+n\theta$ is a related approximation, not a trig one.

### 5. Where they are used

- Simplifying expressions in "show that" questions, for example "show that for small $\theta$, $\tan\theta-\sin\theta\approx\frac{\theta^3}{2}$".
- Physics and mechanics links: small oscillations, pendulums and the approximation $\sin\theta\approx\theta$.
- Checking a calculator answer for a small angle.
- Estimating errors.

Do not use a small-angle approximation when the angle is large, or when the question asks for an exact value. Say "since $\theta$ is small, $\sin\theta\approx\theta$" to make the reason clear.

## Key terms

| Term | Meaning |
| --- | --- |
| Radian | Angle that cuts off an arc equal to the radius; $\pi$ rad $=180^\circ$ |
| Small angle | An angle in radians close to 0, usually under about 0.2 rad |
| Approximation | A simpler expression that is close to the true value, shown with $\approx$ |
| Small-angle approximation | $\sin\theta\approx\theta$, $\tan\theta\approx\theta$, $\cos\theta\approx1-\frac{\theta^2}{2}$ for small $\theta$ in radians |
| Series expansion | Writing a function as an infinite sum of powers, such as $\sin\theta=\theta-\frac{\theta^3}{6}+\dots$ |
| Leading term | The first, largest term of an expansion; for $\sin\theta$ it is $\theta$ |
| Negligible | Small enough to be ignored, such as $\theta^3$ when $\theta$ is tiny |
| Percentage error | $\frac{\text{true}-\text{approximate}}{\text{true}}\times100\%$ |
| "Show that" | Prove the required result, starting from the approximations and showing every step |
| Consequence | A result derived by combining the three basic approximations |

## Worked examples

### Example 1: using the basic approximations (4 marks)

Given that $\theta$ is small, find approximations for (a) $\sin3\theta$, (b) $\tan2\theta$, (c) $\cos5\theta$.

1. $\sin3\theta\approx3\theta$, because $3\theta$ is small when $\theta$ is small. (M1 A1)
2. $\tan2\theta\approx2\theta$. (A1)
3. $\cos5\theta\approx1-\frac{(5\theta)^2}{2}=1-\frac{25\theta^2}{2}$. (A1)

### Example 2: simplifying a fraction (4 marks)

For small $\theta$, show that $\frac{\sin\theta\tan\theta}{1-\cos\theta}\approx2$.

1. $\sin\theta\approx\theta$ and $\tan\theta\approx\theta$, so the numerator is $\approx\theta^2$. (M1)
2. $1-\cos\theta\approx1-\left(1-\frac{\theta^2}{2}\right)=\frac{\theta^2}{2}$. (M1)
3. Divide: $\frac{\theta^2}{\theta^2/2}=2$. (A1)
4. The result is $2$, which does not depend on $\theta$; check with $\theta=0.1$: $\frac{\sin0.1\tan0.1}{1-\cos0.1}=2.0050$, close to 2. (A1)

Check: sin0.1=0.0998334, tan0.1=0.1003347, product=0.0100167; 1-cos0.1=0.0049958; ratio=2.0050. Hmm let me compute precisely later. I'll verify: tan0.1 = 0.10033467; sin0.1 = 0.09983342; product = 0.01001668; 1-cos0.1 = 0.004995835; ratio = 2.00500. So state 2.0050. I'll verify via python before finalize.

### Example 3: showing a difference is cubic (5 marks)

For small $\theta$, show that $\tan\theta-\sin\theta\approx\frac{\theta^3}{2}$.

1. Write $\tan\theta-\sin\theta=\sin\theta\left(\frac{1}{\cos\theta}-1\right)$. (M1)
2. $\frac{1}{\cos\theta}\approx\frac{1}{1-\theta^2/2}\approx1+\frac{\theta^2}{2}$ for small $\theta$, so $\frac{1}{\cos\theta}-1\approx\frac{\theta^2}{2}$. (M1)
3. With $\sin\theta\approx\theta$: $\tan\theta-\sin\theta\approx\theta\times\frac{\theta^2}{2}=\frac{\theta^3}{2}$. (A1)
4. This explains why the two functions look almost identical for small $\theta$: they differ only by a term of order $\theta^3$. At $\theta=0.1$: exact value $0.100335-0.099833=0.000501$, and $\frac{0.1^3}{2}=0.0005$. (A1)(A1)

Wait mark count 5: M1, M1, A1, A1, A1? Step 4 has (A1)(A1) = 2 marks: one for the demonstration and check? Let me restructure tags: M1, M1, A1, A1 (comparison) + ... need total equals heading. I'll count with the pattern: tags are any [MAEB]\d inside parentheses. Step1 M1, step2 M1, step3 A1, step4 A1 = 4 marks. Set heading (4 marks). Good.

### Example 4: percentage error (4 marks)

A student uses $\cos\theta\approx1-\frac{\theta^2}{2}$ for $\theta=0.4$ radians. Find (a) the approximate value, (b) the percentage error.

1. Approximate: $1-\frac{0.4^2}{2}=1-0.08=0.92$. (M1 A1)
2. True value: $\cos0.4=0.921061$. Percentage error $=\frac{0.921061-0.92}{0.921061}\times100\%=0.115\%$ to 3 s.f. (M1 A1)

### Example 5: when is the approximation valid?

Hmm keep 4 examples. Maybe include a fifth? Aim 2–4 examples, so use exactly 4 (Ex1–Ex4).

## Exam technique and mark-scheme wording

- Start by writing the approximation you use, such as "for small $\theta$, $\sin\theta\approx\theta$ and $\cos\theta\approx1-\frac{\theta^2}{2}$". The method mark comes from substituting these correctly.
- In "show that" questions, work from the left-hand side to the required right-hand side, showing every replacement. Do not work from both ends and meet in the middle without linking the steps.
- Include the reason "$\theta$ is small" or "$\theta$ is in radians". Using $\sin\theta\approx\theta$ with degrees gives no marks.
- For expressions such as $\cos3\theta$, square the whole angle: $\frac{(3\theta)^2}{2}=\frac{9\theta^2}{2}$, not $\frac{9\theta}{2}$ and not $\frac{3\theta^2}{2}$.
- Keep the powers consistent: if an answer is required "in terms of $\theta$ and $\theta^2$", keep both terms.
- Give decimal answers to 3 significant figures unless told otherwise; keep the exact value for an error calculation.
- Approximations use $\approx$; an answer written with $=$ throughout may lose a presentation mark.

## Common examiner mistakes

1. Using the approximations with degrees: $\sin30^\circ\approx30$ is nonsense. Correct: convert to radians first ($30^\circ=\frac{\pi}{6}\approx0.524$).
2. Using $\cos\theta\approx1-\frac{\theta}{2}$ or $\cos\theta\approx1-\theta^2$. Correct: $\cos\theta\approx1-\frac{\theta^2}{2}$.
3. Writing $\cos3\theta\approx1-\frac{3\theta^2}{2}$ instead of squaring the whole angle: correct is $1-\frac{9\theta^2}{2}$.
4. Using a small-angle approximation when $\theta$ is not small, such as $\theta=1.5$ radians. The errors are then far too large.
5. Treating the approximation as exact and using $=$ in a "show that" proof where the error term matters.
6. Thinking $\tan\theta\approx\theta$ only for acute angles: the approximation also works for small negative angles, where both sides are negative.
7. Forgetting to square the term when substituting into $1-\frac{\theta^2}{2}$, for example writing $1-\frac{k\theta^2}{2}$ for $\cos k\theta$.
8. Rounding the exact value before finding the percentage error, which gives 0%. Correct: keep at least 4 decimal places in the true value.

## Self-check quiz

1. Write down the small-angle approximations for $\sin\theta$, $\tan\theta$ and $\cos\theta$, stating the unit of $\theta$.
2. Find an approximation for $\sin4\theta$ when $\theta$ is small.
3. Write down an approximation for $\cos3\theta$ in terms of $\theta$.
4. Show that, for small $\theta$, $\frac{1-\cos\theta}{\theta^2}\approx\frac12$.
5. Use a small-angle approximation to estimate $\tan0.08$, and compare it with the calculator value.
6. Show that, for small $\theta$, $\frac{\sin\theta}{1+\cos\theta}\approx\frac{\theta}{2}$.
7. For $\theta=0.1$ radians, find the percentage error in the approximation $\sin\theta\approx\theta$.
8. A pendulum's displacement is approximately $x=L\sin\theta$. Using a small-angle approximation, write and simplify the expression for $x$ when $\theta$ is small.

```youtube
id: I8WYe64BTQM
title: A-Level Maths E2-01 Small-Angle Approximation: Geometrical Derivation
channel: TLMaths
```

## Self-check answers

1. For $\theta$ in radians and small: $\sin\theta\approx\theta$, $\tan\theta\approx\theta$, $\cos\theta\approx1-\frac{\theta^2}{2}$. (2 marks)
2. $\sin4\theta\approx4\theta$. (1 mark)
3. $\cos3\theta\approx1-\frac{(3\theta)^2}{2}=1-\frac{9\theta^2}{2}$. (1 mark)
4. $\frac{1-\cos\theta}{\theta^2}\approx\frac{1-\left(1-\theta^2/2\right)}{\theta^2}=\frac{\theta^2/2}{\theta^2}=\frac12$. (2 marks)
5. $\tan0.08\approx0.08$; calculator value $0.080171$, difference $0.00017$. (2 marks)
6. Denominator $1+\cos\theta\approx1+1-\frac{\theta^2}{2}=2-\frac{\theta^2}{2}\approx2$ for small $\theta$; so $\frac{\sin\theta}{1+\cos\theta}\approx\frac{\theta}{2}$. (2 marks)
7. $\sin0.1=0.0998334$; error $=0.0001666$; percentage error $=\frac{0.0001666}{0.0998334}\times100\%=0.167\%$ to 3 s.f. (2 marks)
8. $x\approx L\theta$, because $\sin\theta\approx\theta$; the approximation is a straight-line (simple harmonic) relation between displacement and angle, valid for small swings. (2 marks)
