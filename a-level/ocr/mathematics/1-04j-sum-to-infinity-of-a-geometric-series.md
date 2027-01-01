**Specification:** OCR A Level Mathematics A H240 — 1.04j Sum to infinity of a geometric series (Sequences and series).

## What you need to know

Some geometric series keep adding up to a fixed total, even though you add infinitely many terms. Their sum **converges** to a limit. We call that limit the **sum to infinity**, written $S_\infty$.

**Analogy:** imagine walking half the distance to a wall, then half of what is left, then half again. You take infinitely many steps, yet you never pass the wall: the total distance settles on the wall's position.

### 1. When does a geometric series converge?

Start from the sum of the first $n$ terms of a GP with first term $a$ and common ratio $r$ (see note 1.04i):

$$S_n = \frac{a(1 - r^{\,n})}{1 - r}, \qquad r \ne 1.$$

As $n$ gets larger, $r^{\,n}$ becomes smaller in size if and only if $|r| < 1$. Then $r^{\,n} \to 0$ and

$$S_\infty = \frac{a}{1 - r}, \qquad \text{valid only when } |r| < 1.$$

- The series is **convergent** if $|r| < 1$; it has a finite sum to infinity.
- The series is **divergent** if $|r| \ge 1$ (and $a \ne 0$); the sum has no finite total.
- This works for negative $r$ too, for example $r = -\tfrac13$: the terms jump above and below the total and the sum still settles.

### 2. Finding $a$, $r$ or a term from $S_\infty$

Use $S_\infty = \dfrac{a}{1 - r}$ together with any other given fact, such as a term $u_k = ar^{k-1}$ or a second condition.

1. Substitute the known values into $S_\infty = \frac{a}{1-r}$.
2. Solve for the unknown ($a$ or $r$).
3. Before using the formula, always check $|r| < 1$ holds for the answer.
4. If you are asked for a term or a finite sum, use the $a$ and $r$ you found.

### 3. Setting up the series from sigma notation

The sum $\sum_{n=1}^{\infty} u_n$ is a GP if the terms have a constant ratio. To find $a$ and $r$:

1. Write out the first few terms by substituting $n = 1, 2, 3$.
2. $a$ is the first term; $r$ is any term divided by the term before it.
3. Check $|r| < 1$, then use $S_\infty = \frac{a}{1-r}$.

### 4. A useful rearrangement

From $S_\infty = \dfrac{a}{1-r}$:

$$a = S_\infty(1 - r), \qquad r = 1 - \frac{a}{S_\infty}.$$

The second is useful when a question gives the first term and the sum to infinity.

## Key terms

| Term | Meaning |
| --- | --- |
| Convergent series | A series whose sum settles to a finite limit as more terms are added |
| Divergent series | A series whose sum does not settle to a finite limit |
| Sum to infinity $S_\infty$ | The limiting value of $S_n$ as $n \to \infty$ |
| Condition for convergence | $\|r\| < 1$ for a geometric series |
| Limit | The value the partial sums approach |
| Common ratio $r$ | Multiplier between neighbouring terms |
| First term $a$ | The starting value of the series |
| Geometric series | Series whose terms have a constant ratio |
| Alternating series | Series whose terms alternate in sign (may converge if $\|r\| < 1$) |
| Divergence test | If $\|r\| \ge 1$ the geometric series does not converge |

## Worked examples

### Example 1: finding $r$ from $S_\infty$ (3 marks)

A geometric series has first term 8 and sum to infinity 12. Find the common ratio and the fourth term.

1. $\dfrac{8}{1 - r} = 12$, so $1 - r = \dfrac{8}{12} = \dfrac23$. (M1)
2. $r = 1 - \dfrac23 = \dfrac13$, and $|r| < 1$ so the series does converge. (A1)
3. $u_4 = 8\left(\dfrac13\right)^3 = \dfrac{8}{27}$. (A1)

### Example 2: sum to infinity and a term (3 marks)

A GP has first term 20 and second term 12. Find the sum to infinity.

1. $r = \dfrac{12}{20} = \dfrac35$. (M1)
2. $|r| = \tfrac35 < 1$, so $S_\infty$ exists. (1 mark)
3. $S_\infty = \dfrac{20}{1 - \frac35} = \dfrac{20}{\frac25} = 50$. (A1)

### Example 3: recognising a GP in sigma form (3 marks)

Evaluate $\sum_{n=1}^{\infty} 3\left(\dfrac14\right)^{n-1}$.

1. By substituting $n = 1, 2, 3$: $3 + \tfrac34 + \tfrac{3}{16} + \cdots$, so $a = 3$ and $r = \tfrac14$. (M1)
2. $|r| < 1$, so $S_\infty = \dfrac{a}{1-r} = \dfrac{3}{1 - \frac14}$. (M1)
3. $= \dfrac{3}{\frac34} = 4$. (A1)

### Example 4: two conditions (4 marks)

A geometric series has third term $2$ and sum to infinity $16$. Find $a$ and $r$.

1. $ar^2 = 2$ and $\dfrac{a}{1-r} = 16$, so $a = 16(1 - r)$. (M1)
2. Substitute: $16(1 - r)r^2 = 2$, so $8r^2(1 - r) = 1$. (M1)
3. Try $r = \tfrac12$: $8 \cdot \tfrac14 \cdot \tfrac12 = 1$. So $r = \tfrac12$ satisfies the equation. (M1)
4. Then $a = 16\left(\tfrac12\right) = 8$, and $|r| < 1$ is satisfied. (A1)

## Exam technique and mark-scheme wording

- Write "SC" for "series converges" only after showing $|r| < 1$. Stating the condition earns a mark in "explain whether" questions.
- For "find the sum to infinity", show $r$ first, then the formula with the values substituted. "State" questions need only the value.
- Do not accept $S_\infty$ when $|r| \ge 1$: say "the series diverges" and explain that $|r| \ge 1$.
- "Given that the series converges, find..." means $|r| < 1$ can be used to reject a solution.
- "Show that $S_\infty = k$" questions: start from the given term equations, eliminate $a$, and reach the exact value. Give exact fractions, not decimals.

## Common examiner mistakes

1. Using $S_\infty = \frac{a}{1-r}$ without checking $|r| < 1$. Correct: state the condition and check it first.
2. Taking the wrong sign for $r$ when a square root is involved; the condition $|r|<1$ decides whether a candidate is possible.
3. Using $r$ where $a$ is needed in the formula. Correct: $a$ is the first term; if the series starts at $n = 2$, the first term is $ar$.
4. Believing a negative $r$ always diverges. Correct: it converges when $|r| < 1$, e.g. $r = -\frac12$.
5. Confusing $S_\infty$ with $S_n$. Correct: $S_\infty$ is the limit as $n$ becomes large.
6. Giving a decimal when an exact fraction is asked for. Correct: leave in exact form unless told otherwise.
7. Forgetting that a constant series ($r = 1$) diverges (its sum is $na \to \infty$).

## Self-check quiz

1. State which of these geometric series converge: (a) $r = -\tfrac12$, (b) $r = \tfrac54$, (c) $r = 0.99$.
2. Find $S_\infty$ for $a = 6$, $r = \tfrac13$.
3. A GP has $a = 5$ and $S_\infty = 20$. Find $r$ and the third term.
4. The second term of a GP is 8 and the sum to infinity is 32. Find $a$ and $r$.
5. Evaluate $\sum_{n=1}^{\infty} 4\left(\dfrac25\right)^{n-1}$.
6. A GP has $r = -\tfrac15$ and $S_\infty = \tfrac{25}{6}$. Find $a$.
7. Explain why $1 + \tfrac32 + \tfrac94 + \cdots$ has no sum to infinity.

```youtube
id: MTOKAA8rRA0
title: Geometric Series - Sum to Infinity : ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. (a) converges, $|r| = \tfrac12 < 1$; (b) diverges, $\tfrac54 > 1$; (c) converges, $0.99 < 1$. (2 marks)
2. $S_\infty = \dfrac{6}{1 - \frac13} = \dfrac{6}{\frac23} = 9$. (2 marks)
3. $1 - r = \dfrac{5}{20} = \tfrac14$, so $r = \tfrac34$; $u_3 = 5\left(\tfrac34\right)^2 = \tfrac{45}{16} = 2.8125$. (3 marks)
4. $ar = 8$ and $\frac{a}{1-r} = 32$, so $a = 32(1-r)$. Then $32r(1-r) = 8$, so $4r(1-r) = 1$ and $4r^2 - 4r + 1 = 0$, giving $(2r - 1)^2 = 0$ and $r = \tfrac12$. Then $a = 32 \cdot \tfrac12 = 16$; check $ar = 8$ and $|r| < 1$. (3 marks)
5. $a = 4$, $r = \tfrac25$; $S_\infty = \dfrac{4}{1 - \frac25} = \dfrac{4}{\frac35} = \dfrac{20}{3}$. (2 marks)
6. $a = S_\infty(1 - r) = \tfrac{25}{6}\left(1 + \tfrac15\right) = \tfrac{25}{6} \cdot \tfrac65 = 5$. (2 marks)
7. $r = \tfrac32$, so $|r| \ge 1$; the terms grow and the sum diverges. (1 mark)
