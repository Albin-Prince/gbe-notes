**Specification:** OCR A Level Mathematics A H240 — 1.05g Exact trigonometric values (Trigonometry).

## What you need to know

Some angles have trigonometric values that can be written **exactly** as fractions and surds, without a calculator. These are the angles in the two special right-angled triangles: the right isosceles triangle ($45^\circ$, $\frac{\pi}{4}$) and half of an equilateral triangle ($30^\circ$, $\frac{\pi}{6}$ and $60^\circ$, $\frac{\pi}{3}$). Together with $0^\circ$ and $90^\circ$, they give the exact values you must know, and using quadrant symmetry they give exact values for many other angles.

**Analogy:** the exact values are the "times-tables" of trigonometry. A calculator gives $0.8660...$; the exact value tells you it is really $\frac{\sqrt3}{2}$. Knowing the tables lets you switch between surds and decimals and keeps answers exact.

### 1. The two special triangles

**Right isosceles triangle** (angles $45^\circ,45^\circ,90^\circ$; legs $1,1$; hypotenuse $\sqrt2$ by Pythagoras):

- $\sin45^\circ=\dfrac{1}{\sqrt2}=\dfrac{\sqrt2}{2}$,
- $\cos45^\circ=\dfrac{\sqrt2}{2}$,
- $\tan45^\circ=1$.

**Half an equilateral triangle** (equilateral side $2$, split into two right triangles with angles $30^\circ,60^\circ,90^\circ$; sides $1,\sqrt3,2$):

- $\sin30^\circ=\dfrac12$, $\cos30^\circ=\dfrac{\sqrt3}{2}$, $\tan30^\circ=\dfrac{1}{\sqrt3}=\dfrac{\sqrt3}{3}$,
- $\sin60^\circ=\dfrac{\sqrt3}{2}$, $\cos60^\circ=\dfrac12$, $\tan60^\circ=\sqrt3$.

### 2. The exact values table

| $\theta$ | $0$ | $\frac{\pi}{6}$ ($30^\circ$) | $\frac{\pi}{4}$ ($45^\circ$) | $\frac{\pi}{3}$ ($60^\circ$) | $\frac{\pi}{2}$ ($90^\circ$) |
| --- | --- | --- | --- | --- | --- |
| $\sin\theta$ | $0$ | $\frac12$ | $\frac{\sqrt2}{2}$ | $\frac{\sqrt3}{2}$ | $1$ |
| $\cos\theta$ | $1$ | $\frac{\sqrt3}{2}$ | $\frac{\sqrt2}{2}$ | $\frac12$ | $0$ |
| $\tan\theta$ | $0$ | $\frac{\sqrt3}{3}$ | $1$ | $\sqrt3$ | undefined |

The pattern in the sine row for $0,\frac{\pi}{6},\frac{\pi}{4},\frac{\pi}{3},\frac{\pi}{2}$ is $\frac{\sqrt0}{2},\frac{\sqrt1}{2},\frac{\sqrt2}{2},\frac{\sqrt3}{2},\frac{\sqrt4}{2}$, and the cosine row is the sine row read backwards. The tangent is $\sin/\cos$.

Also learn: $\sin180^\circ=0$, $\cos180^\circ=-1$, $\tan180^\circ=0$, and $\sin90^\circ=1$, $\cos90^\circ=0$.

### 3. Quadrant signs (CAST)

For any angle, the sign of each ratio depends on its quadrant. Starting at the positive $x$-axis and turning anticlockwise:

1. **Quadrant 1** ($0^\circ$–$90^\circ$, $0$–$\frac{\pi}{2}$): **A**ll positive.
2. **Quadrant 2** ($90^\circ$–$180^\circ$, $\frac{\pi}{2}$–$\pi$): **S**ine positive only.
3. **Quadrant 3** ($180^\circ$–$270^\circ$, $\pi$–$\frac{3\pi}{2}$): **T**angent positive only.
4. **Quadrant 4** ($270^\circ$–$360^\circ$, $\frac{3\pi}{2}$–$2\pi$): **C**osine positive only.

### 4. Finding exact values for any angle

**Method:**

1. Find the **related acute angle** (the reference angle to the nearest multiple of $180^\circ$ or $\pi$): for example $150^\circ$ has reference angle $30^\circ$; $\frac{5\pi}{4}$ has reference angle $\frac{\pi}{4}$; $\frac{11\pi}{6}$ has reference angle $\frac{\pi}{6}$.
2. Look up the exact value for the reference angle.
3. Apply the sign from the quadrant where the angle lies (CAST).

Examples:

- $\sin150^\circ=\sin30^\circ=\dfrac12$ (Q2, sine positive).
- $\cos150^\circ=-\cos30^\circ=-\dfrac{\sqrt3}{2}$ (Q2, cosine negative).
- $\sin\dfrac{4\pi}{3}=-\sin\dfrac{\pi}{3}=-\dfrac{\sqrt3}{2}$ (Q3, sine negative).
- $\tan\dfrac{7\pi}{4}=-\tan\dfrac{\pi}{4}=-1$ (Q4, tangent negative).

### 5. Solving equations exactly

1. Find the principal value from the table (not the calculator), in the unit of the question.
2. Use the symmetries of the graph to get the other solutions:
   - $\sin\theta=\sin(\pi-\theta)$,
   - $\cos\theta=\cos(2\pi-\theta)$,
   - add multiples of the period ($2\pi$ for $\sin$, $\cos$; $\pi$ for $\tan$).
3. Filter to the required interval and check with a sketch.

Example: solve $\sin\theta=\dfrac{\sqrt3}{2}$ for $0\le\theta<2\pi$: principal value $\frac{\pi}{3}$; partner $\pi-\frac{\pi}{3}=\frac{2\pi}{3}$. Solutions $\frac{\pi}{3},\frac{2\pi}{3}$.

### 6. Exact values of reciprocal and inverse functions

The exact values also give exact values for the reciprocal functions $\sec\theta=\frac{1}{\cos\theta}$, $\operatorname{cosec}\theta=\frac{1}{\sin\theta}$ and $\cot\theta=\frac{1}{\tan\theta}$. For example, $\sec60^\circ=\frac{1}{\cos60^\circ}=2$, and $\operatorname{cosec}\frac{\pi}{4}=\frac{1}{\sin(\pi/4)}=\sqrt2$. You should also recognise the principal inverse values: $\sin^{-1}\frac12=\frac{\pi}{6}$, $\cos^{-1}\frac{\sqrt2}{2}=\frac{\pi}{4}$, $\tan^{-1}\sqrt3=\frac{\pi}{3}$.

## Key terms

| Term | Meaning |
| --- | --- |
| Exact value | A value written as a fraction or surd, not a decimal |
| Reference (related) acute angle | The acute angle between the terminal side and the nearest $x$-axis |
| CAST diagram | Quadrant sign rule: All, Sine, Tangent, Cosine positive |
| Quadrant | One of the four quarters of the coordinate plane |
| Surd | A root that cannot be simplified to a rational number, e.g. $\sqrt3$ |
| Rationalising | Rewriting $\frac{1}{\sqrt3}$ as $\frac{\sqrt3}{3}$ |
| Principal value | The value returned by the inverse function on its principal range |
| Symmetry identity | $\sin(\pi-\theta)=\sin\theta$, $\cos(2\pi-\theta)=\cos\theta$ |
| Reciprocal function | $\sec$, $\operatorname{cosec}$ or $\cot$: one over $\cos$, $\sin$ or $\tan$ |
| Period | Length of interval after which a trig function repeats |
| Interval | The range of angles the question asks for solutions in |
| Tan undefined | $\tan90^\circ$ has no value because $\cos90^\circ=0$ |

## Worked examples

### Example 1: exact value in another quadrant (2 marks)

Find the exact value of $\sin\dfrac{5\pi}{6}$ and $\cos\dfrac{5\pi}{6}$.

1. $\frac{5\pi}{6}$ is in quadrant 2 with reference angle $\frac{\pi}{6}$ (M1).
2. $\sin\dfrac{5\pi}{6}=\sin\dfrac{\pi}{6}=\dfrac12$ and $\cos\dfrac{5\pi}{6}=-\cos\dfrac{\pi}{6}=-\dfrac{\sqrt3}{2}$ (A1).

### Example 2: simplifying an exact expression (3 marks)

Show that $\tan\dfrac{2\pi}{3}=\dfrac{\sin(2\pi/3)}{\cos(2\pi/3)}=-\sqrt3$.

1. $\frac{2\pi}{3}$ is in quadrant 2, reference angle $\frac{\pi}{3}$ (M1).
2. $\sin\dfrac{2\pi}{3}=\dfrac{\sqrt3}{2}$, $\cos\dfrac{2\pi}{3}=-\dfrac12$ (M1).
3. $\tan\dfrac{2\pi}{3}=\dfrac{\sqrt3/2}{-1/2}=-\sqrt3$ (A1).

### Example 3: solving an exact equation (3 marks)

Solve $\cos\theta=-\dfrac{\sqrt3}{2}$ for $0\le\theta<360^\circ$, giving exact answers in degrees.

1. Reference angle: $\cos^{-1}\left(\frac{\sqrt3}{2}\right)=30^\circ$; cosine is negative in quadrants 2 and 3 (M1).
2. Solutions: $180^\circ-30^\circ=150^\circ$ and $180^\circ+30^\circ=210^\circ$ (A1, A1).

### Example 4: exact value with a tan ratio (2 marks)

Find the exact value of $\tan225^\circ$.

1. $225^\circ$ is in quadrant 3 with reference angle $45^\circ$; tangent is positive in quadrant 3 (M1).
2. $\tan225^\circ=\tan45^\circ=1$ (A1).

## Exam technique and mark-scheme wording

- "Give your answer in exact form" or "in surd form" means leave $\sqrt2$, $\sqrt3$ and fractions; a decimal such as $0.866$ scores no accuracy mark.
- "Show that" questions expect the reference angle and the quadrant sign to be stated; each can carry a method mark (M1).
- When solving an equation exactly, list **all** solutions in the interval; use symmetry lines like "$180^\circ-30^\circ$" so the method is visible (M1).
- Acceptable exact forms: $\frac{1}{\sqrt3}=\frac{\sqrt3}{3}$; either is accepted unless the question specifies rationalised form.
- State the unit of your answers: degrees for degree intervals, radians (often as multiples of $\pi$) for radian intervals.
- For "without a calculator", show the special triangle or the table value used; do not just quote a decimal.
- Check whether the interval includes its end points ($\le$ or $<$); the number of solutions listed must match the interval.

## Common examiner mistakes

1. Mixing up $\sin$ and $\cos$ of $30^\circ$ and $60^\circ$: writing $\sin30^\circ=\frac{\sqrt3}{2}$. Correct: $\sin30^\circ=\frac12$ and $\sin60^\circ=\frac{\sqrt3}{2}$.
2. Getting the quadrant sign wrong: $\sin150^\circ=-\frac12$. Correct: sine is positive in quadrant 2, so $\sin150^\circ=+\frac12$.
3. Using $\frac{1}{\sqrt3}$ as a final answer when the question says "rationalise the denominator". Correct: $\frac{\sqrt3}{3}$.
4. Forgetting that $\tan90^\circ$ is undefined and writing $\tan90^\circ=0$ or $1$. Correct: $\cos90^\circ=0$, so $\tan90^\circ$ is undefined.
5. Giving a decimal instead of an exact value. Correct: leave surds and fractions as asked.
6. Listing only the principal solution of an exact equation: $\cos\theta=-\frac{\sqrt3}{2}$ gives only $150^\circ$ and misses $210^\circ$. Correct: use the quadrant diagram to find all solutions.
7. Confusing $\sin^{-1}\frac{\sqrt3}{2}$ with $\frac{1}{\sin(\sqrt3/2)}$. Correct: $\sin^{-1}$ is the inverse function; the reciprocal is $\operatorname{cosec}$.
8. Failing to convert degrees to radians (or back) when the question mixes the two. Correct: $\frac{\pi}{6}=30^\circ$, $\frac{\pi}{4}=45^\circ$, $\frac{\pi}{3}=60^\circ$.

## Self-check quiz

1. Write down the exact value of $\sin45^\circ$.
2. Write down the exact value of $\cos\dfrac{\pi}{6}$.
3. Find the exact value of $\tan120^\circ$.
4. Find the exact value of $\sin\dfrac{7\pi}{6}$.
5. Solve $\sin\theta=\dfrac{\sqrt2}{2}$ for $0\le\theta<2\pi$, in exact form.
6. Solve $\tan\theta=-\sqrt3$ for $0^\circ\le\theta<360^\circ$.
7. Find the exact value of $\sec60^\circ$.
8. Explain how to use the reference angle and CAST to find $\cos210^\circ$.

```youtube
id: UjgOR07zOzY
title: Exact trigonometric values - Corbettmaths
channel: corbettmaths
```

## Self-check answers

1. $\sin45^\circ=\dfrac{\sqrt2}{2}$ (1 mark).
2. $\cos\dfrac{\pi}{6}=\dfrac{\sqrt3}{2}$ (1 mark).
3. Reference angle $60^\circ$, quadrant 2 where tangent is negative (M1); $\tan120^\circ=-\sqrt3$ (A1).
4. Reference angle $\dfrac{\pi}{6}$, quadrant 3 where sine is negative (M1); $\sin\dfrac{7\pi}{6}=-\dfrac12$ (A1).
5. Principal value $\dfrac{\pi}{4}$ (M1); second value $\pi-\dfrac{\pi}{4}=\dfrac{3\pi}{4}$ (A1). Solutions $\dfrac{\pi}{4},\dfrac{3\pi}{4}$.
6. Principal value $60^\circ$; tangent is negative in quadrants 2 and 4 (M1): $180^\circ-60^\circ=120^\circ$ and $360^\circ-60^\circ=300^\circ$ (A1, A1).
7. $\sec60^\circ=\dfrac{1}{\cos60^\circ}=\dfrac{1}{1/2}=2$ (M1, A1).
8. $210^\circ$ lies in quadrant 3, where only tangent is positive, and its reference angle is $30^\circ$ (1 mark); $\cos210^\circ=-\cos30^\circ=-\dfrac{\sqrt3}{2}$ (1 mark).
