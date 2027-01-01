**Specification:** OCR A Level Mathematics A H240 — 1.05h Reciprocal and inverse trigonometric functions (Trigonometry).

## What you need to know

Two new families of trigonometric functions come from the three basic ones. The **reciprocal** functions are one divided by $\sin$, $\cos$ or $\tan$. The **inverse** functions do the opposite job: given a ratio, they return the angle. They look similar in notation but mean completely different things, so keep them apart: $\cos^{-1}x$ is the angle whose cosine is $x$, while $\dfrac{1}{\cos x}=\sec x$.

**Analogy:** the inverse is like a "reverse journey": $\sin$ takes an angle to a number, and $\arcsin$ takes the number back to an angle. The reciprocal is just "flipping the fraction upside down": if $\cos\theta=0.5$, the reciprocal is $2$. Reversing a journey and flipping a fraction are not the same move.

### 1. The three reciprocal functions

- $\sec\theta=\dfrac{1}{\cos\theta}$ (secant),
- $\operatorname{cosec}\theta=\dfrac{1}{\sin\theta}$ (cosecant),
- $\cot\theta=\dfrac{1}{\tan\theta}=\dfrac{\cos\theta}{\sin\theta}$ (cotangent).

Rules and conditions:

1. Each is undefined where its denominator is zero: $\sec\theta$ where $\cos\theta=0$ ($\theta=90^\circ+180^\circ n$ or $\frac{\pi}{2}+n\pi$); $\operatorname{cosec}\theta$ where $\sin\theta=0$ ($\theta=n\pi$); $\cot\theta$ where $\sin\theta=0$.
2. The reciprocal of $\sin$, $\cos$ or $\tan$ is **not** the inverse: $\operatorname{cosec}\theta\neq\sin^{-1}\theta$.
3. The reciprocal functions inherit their values from the basic ones: $\sec60^\circ=2$, $\operatorname{cosec}30^\circ=2$, $\cot45^\circ=1$.

### 2. The two Pythagorean identities for reciprocals

Starting from $\sin^2\theta+\cos^2\theta=1$:

1. Divide every term by $\cos^2\theta$: $\tan^2\theta+1=\sec^2\theta$, that is $\sec^2\theta=1+\tan^2\theta$.
2. Divide every term by $\sin^2\theta$: $1+\cot^2\theta=\operatorname{cosec}^2\theta$.

These identities are used to simplify expressions and to solve equations, for example to change a $\sec^2$ into a $\tan^2$.

### 3. The three inverse functions

- $\arcsin x$ (also written $\sin^{-1}x$): the angle whose sine is $x$.
- $\arccos x$ (also written $\cos^{-1}x$): the angle whose cosine is $x$.
- $\arctan x$ (also written $\tan^{-1}x$): the angle whose tangent is $x$.

Because sine and cosine repeat for many angles, the inverse is only a **function** if we restrict the output to a **principal range**:

| Inverse | Domain (inputs) | Principal range (outputs) |
| --- | --- | --- |
| $\arcsin x$ | $-1\le x\le1$ | $-\dfrac{\pi}{2}\le\arcsin x\le\dfrac{\pi}{2}$ ($-90^\circ$ to $90^\circ$) |
| $\arccos x$ | $-1\le x\le1$ | $0\le\arccos x\le\pi$ ($0^\circ$ to $180^\circ$) |
| $\arctan x$ | all real $x$ | $-\dfrac{\pi}{2}<\arctan x<\dfrac{\pi}{2}$ ($-90^\circ$ to $90^\circ$) |

For any $x$ in the domain: $\sin(\arcsin x)=x$, but $\arcsin(\sin\theta)=\theta$ only when $\theta$ lies in the principal range. For other angles, use symmetry first (for example $\sin(\pi-\theta)=\sin\theta$).

### 4. Solving equations with reciprocal and inverse functions

**Reciprocal equation, e.g. $\sec\theta=k$:**

1. Rewrite as $\cos\theta=\dfrac{1}{k}$ (check $|k|\ge1$; otherwise no solution).
2. Solve the cosine equation in the required interval using the principal value and symmetry.
3. Reject any value where $\cos\theta=0$.

**Inverse equation, e.g. $\arctan x=\dfrac{\pi}{4}$:**

1. "Undo" the inverse: $x=\tan\dfrac{\pi}{4}$.
2. Check that the answer lies in the domain of the inverse.
3. If the answer must be exact, use the exact values table.

**Simplifying expressions with identities:**

1. Look for $\sec^2$, $\operatorname{cosec}^2$ or $\cot^2$ and use the Pythagorean identities.
2. Write everything in $\sin$ and $\cos$ if in doubt: $\sec\theta=\frac{1}{\cos\theta}$.
3. Cancel common factors only; never cancel a term across a sum.

### 5. Exact values of the reciprocal functions

From the exact values of $\sin$, $\cos$ and $\tan$: $\sec\frac{\pi}{3}=2$, $\sec\frac{\pi}{4}=\sqrt2$, $\operatorname{cosec}\frac{\pi}{6}=2$, $\operatorname{cosec}\frac{\pi}{4}=\sqrt2$, $\cot\frac{\pi}{3}=\frac{1}{\sqrt3}$, $\cot\frac{\pi}{4}=1$, $\cot\frac{\pi}{6}=\sqrt3$. These are useful for exact solutions and for simplifying surd expressions.

## Key terms

| Term | Meaning |
| --- | --- |
| Secant ($\sec\theta$) | The reciprocal of cosine: $\sec\theta=\frac{1}{\cos\theta}$ |
| Cosecant ($\operatorname{cosec}\theta$) | The reciprocal of sine: $\operatorname{cosec}\theta=\frac{1}{\sin\theta}$ |
| Cotangent ($\cot\theta$) | The reciprocal of tangent: $\cot\theta=\frac{\cos\theta}{\sin\theta}$ |
| Inverse trigonometric function | $\arcsin$, $\arccos$ or $\arctan$: returns the angle for a given ratio |
| Principal range | The restricted set of output angles over which the inverse is a function |
| Domain | The set of allowed input values |
| Range | The set of possible output values |
| Undefined | A value where the denominator is zero, e.g. $\sec90^\circ$ |
| Identity | An equation true for every allowed value, e.g. $\sec^2\theta=1+\tan^2\theta$ |
| Pythagorean identity | $\sin^2\theta+\cos^2\theta=1$ and its reciprocal versions |
| Exact value | A value written as a fraction or surd |
| $\sin^{-1}x$ notation | Means $\arcsin x$ (the inverse), not $1/\sin x$ |

## Worked examples

### Example 1: finding reciprocals from a ratio (3 marks)

Given that $\sin\theta=\dfrac35$ and $\theta$ is obtuse, find the exact values of $\operatorname{cosec}\theta$, $\cos\theta$ and $\sec\theta$.

1. $\operatorname{cosec}\theta=\dfrac{1}{\sin\theta}=\dfrac53$ (A1).
2. $\cos^2\theta=1-\sin^2\theta=1-\dfrac{9}{25}=\dfrac{16}{25}$, so $\cos\theta=\pm\dfrac45$ (M1). The angle is obtuse, so $\cos\theta$ is negative: $\cos\theta=-\dfrac45$ (A1).
3. $\sec\theta=\dfrac{1}{\cos\theta}=-\dfrac54$.

### Example 2: simplifying with a reciprocal identity (3 marks)

Simplify $\dfrac{\sec^2\theta-1}{\tan^2\theta}$ for $\theta$ where both sides are defined.

1. Use $\sec^2\theta=1+\tan^2\theta$, so $\sec^2\theta-1=\tan^2\theta$ (M1).
2. The expression becomes $\dfrac{\tan^2\theta}{\tan^2\theta}$ (M1).
3. It equals $1$, provided $\tan\theta\neq0$ (A1).

### Example 3: solving a reciprocal equation (3 marks)

Solve $\sec\theta=2$ for $0\le\theta<2\pi$, in exact form.

1. $\cos\theta=\dfrac12$ (M1).
2. Principal value $\dfrac{\pi}{3}$; the cosine is positive in quadrants 1 and 4, so the other solution is $2\pi-\dfrac{\pi}{3}=\dfrac{5\pi}{3}$ (A1).
3. Solutions $\theta=\dfrac{\pi}{3}$, $\dfrac{5\pi}{3}$ (A1).

### Example 4: inverse function values (2 marks)

Find the exact value of $\arcsin\left(-\dfrac{\sqrt3}{2}\right)$ and $\arccos\left(-\dfrac12\right)$.

1. $\arcsin\left(-\dfrac{\sqrt3}{2}\right)=-\dfrac{\pi}{3}$ (principal range $[-\frac{\pi}{2},\frac{\pi}{2}]$) (A1).
2. $\arccos\left(-\dfrac12\right)=\dfrac{2\pi}{3}$ (principal range $[0,\pi]$) (A1).

## Exam technique and mark-scheme wording

- Write the reciprocal definition before substituting: "$\sec\theta=\frac{1}{\cos\theta}$" earns a method mark (M1) and makes the working clear.
- In "find the exact value" questions, leave surds and fractions as the table gives; do not use decimals.
- For an inverse function, quote the principal value. If the answer is in an interval such as $0\le\theta<2\pi$, find all solutions using symmetry rather than quoting only the calculator value.
- For "simplify" or "show that", name the identity you use ("using $\sec^2\theta=1+\tan^2\theta$"); method marks are given for a valid identity or for converting to $\sin$ and $\cos$.
- Remember the sign: if the question says "$\theta$ is obtuse", then $\cos\theta<0$ and $\tan\theta<0$; use this to choose the sign of a square root (A1).
- Do not confuse $\sec^{-1}\theta$ or $\cos^{-1}\theta$ with a reciprocal in your answer: use $\arcsin$, $\arccos$ or $\arctan$ when writing the inverse in working.
- State when an expression is undefined (for example $\theta=\frac{\pi}{2}$ for $\sec\theta$) if the question asks for domains or restrictions.

## Common examiner mistakes

1. Mixing up reciprocals: writing $\sec\theta=\frac{1}{\sin\theta}$. Correct: $\sec\theta=\frac{1}{\cos\theta}$, $\operatorname{cosec}\theta=\frac{1}{\sin\theta}$.
2. Writing $\cos^{-1}x=\frac{1}{\cos x}$. Correct: $\cos^{-1}x=\arccos x$ is an angle; the reciprocal is $\sec x$.
3. Forgetting the principal range of $\arccos$, giving a negative angle where the answer should be in $[0,\pi]$. Correct: $\arccos(-\frac12)=\frac{2\pi}{3}$, not $-\frac{\pi}{3}$.
4. Ignoring the quadrant when finding $\cos\theta$ from $\sin\theta$: taking the positive root for an obtuse angle. Correct: an obtuse angle has $\cos\theta<0$.
5. Writing $\operatorname{cosec}\theta=\sec\theta$ or $\cot\theta=\frac{1}{\cos\theta}$. Correct: $\cot\theta=\frac{\cos\theta}{\sin\theta}=\frac{1}{\tan\theta}$.
6. Using $\sin^{-1}$ for a reciprocal in an identity: writing $\sec^2\theta=1+\sin^{-2}\theta$. Correct: $\sec^2\theta=1+\tan^2\theta$.
7. Solving $\sec\theta=k$ with $|k|<1$: it has no solution because $|\cos\theta|\le1$. Correct: state that there is no solution.
8. Giving only the principal value for an equation in a larger interval. Correct: find all solutions using symmetry and the period.

## Self-check quiz

1. Write down the definitions of $\sec\theta$, $\operatorname{cosec}\theta$ and $\cot\theta$.
2. Given $\cos\theta=\frac{5}{13}$ and $\theta$ is acute, find $\sec\theta$ and $\tan\theta$.
3. Simplify $\operatorname{cosec}^2\theta-\cot^2\theta$.
4. Solve $\operatorname{cosec}\theta=2$ for $0\le\theta<2\pi$.
5. Find the exact value of $\arctan(-\sqrt3)$.
6. Find the exact value of $\arccos\left(\dfrac{\sqrt2}{2}\right)$.
7. State the domain and principal range of $\arcsin x$.
8. Show that $\tan\theta\cdot\cot\theta=1$ for $\theta$ where both are defined.

```youtube
id: zXRy32ahN94
title: A-Level Maths: E4-01 Trigonometry: Introducing cosec(x), sec(x) & cot(x)
channel: TLMaths
```

```youtube
id: YPgh0UVydR8
title: A-Level Maths: E4-08 Trigonometry: Introducing arcsin(x)
channel: TLMaths
```

## Self-check answers

1. $\sec\theta=\dfrac{1}{\cos\theta}$, $\operatorname{cosec}\theta=\dfrac{1}{\sin\theta}$, $\cot\theta=\dfrac{\cos\theta}{\sin\theta}$ (1 mark each, 3 total).
2. $\sec\theta=\dfrac{13}{5}$ (1 mark). $\sin\theta=\sqrt{1-\frac{25}{169}}=\dfrac{12}{13}$, so $\tan\theta=\dfrac{\sin\theta}{\cos\theta}=\dfrac{12}{5}$ (M1, A1).
3. $\operatorname{cosec}^2\theta-\cot^2\theta=1$ by the identity $\operatorname{cosec}^2\theta=1+\cot^2\theta$ (M1, A1).
4. $\sin\theta=\frac12$ (M1); $\theta=\dfrac{\pi}{6}$ or $\theta=\pi-\dfrac{\pi}{6}=\dfrac{5\pi}{6}$ (A1, A1).
5. $\arctan(-\sqrt3)=-\dfrac{\pi}{3}$ (in the principal range) (A1).
6. $\arccos\left(\dfrac{\sqrt2}{2}\right)=\dfrac{\pi}{4}$ (A1).
7. Domain $-1\le x\le1$; principal range $-\dfrac{\pi}{2}\le\arcsin x\le\dfrac{\pi}{2}$ (1 mark each).
8. $\tan\theta=\dfrac{\sin\theta}{\cos\theta}$ and $\cot\theta=\dfrac{\cos\theta}{\sin\theta}$ (M1); the product is $\dfrac{\sin\theta\cos\theta}{\cos\theta\sin\theta}=1$, provided $\sin\theta\neq0$ and $\cos\theta\neq0$ (A1).
