**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, E7.

## What you need to know

**Analogy:** a trigonometric equation is like a clock that shows the same reading twice a day. Asking "when does the hand point at 3?" has more than one answer, so you must list every time inside the stated interval.

### 1. What a trigonometric equation is

A **trigonometric equation** is an equation that contains $\sin x$, $\cos x$ or $\tan x$, such as $\sin x=0.5$. The sine graph repeats every $360^\circ$, so this equation has infinitely many solutions. An exam question asks for the solutions **in an interval**, for example $0\le x<360^\circ$ or $0\le\theta<2\pi$.

A **solution** is a value of the angle that makes the equation true. A question may say "solve", "find all values of $x$" or "find the values of $\theta$ in the range".

### 2. Principal value and the second solution

The **principal value** is the angle your calculator gives for the inverse trigonometric function. It is not the only solution.

| Equation | Principal value | Where else the ratio has the same value | General solutions |
| --- | --- | --- | --- |
| $\sin x=k$ | $\sin^{-1}k$ in $[-90^\circ,90^\circ]$ | $180^\circ-\text{principal}$ (sine is also $+$ in Q2) | $x=\text{principal}+360^\circ n$ or $180^\circ-\text{principal}+360^\circ n$ |
| $\cos x=k$ | $\cos^{-1}k$ in $[0^\circ,180^\circ]$ | $360^\circ-\text{principal}$ (cosine is also $+$ in Q4) | $x=\pm\text{principal}+360^\circ n$ |
| $\tan x=k$ | $\tan^{-1}k$ in $(-90^\circ,90^\circ)$ | principal $+180^\circ$ (tangent repeats every $180^\circ$) | $x=\text{principal}+180^\circ n$ |

Here $n$ is any integer. The **CAST diagram** tells you which functions are positive in each quadrant: Q1 **A**ll, Q2 **S**ine only, Q3 **T**angent only, Q4 **C**osine only. A quick sketch of the trig graph does the same job.

### 3. Method for solving in an interval

1. Rearrange to isolate one trigonometric function, or use an identity to write the equation in one function only.
2. Find the principal value with your calculator (check it is in degree or radian mode to match the interval).
3. Use symmetry and periodicity (or a sketch) to list every angle in the interval.
4. Reject any value of $\sin x$ or $\cos x$ outside $[-1,1]$, because those have no solutions.
5. Check each final angle lies in the interval. For an inequality such as $0\le x<360^\circ$, exclude $360^\circ$ itself.

### 4. Quadratic equations in a trigonometric function

An equation such as $2\sin^2x-\sin x-1=0$ is a quadratic in disguise. Substitute $u=\sin x$, solve the quadratic for $u$, then solve $\sin x=u$ for each valid $u$. If the quadratic does not factorise, use the quadratic formula. The same idea works with $\cos$ and $\tan$.

### 5. Using identities and the harmonic form

- A **mixed** equation such as $2\cos x=\sin x$ becomes $\tan x=2$ after dividing by $\cos x$ (valid because $\cos x=0$ does not satisfy it).
- An equation with $\cos 2x$ and $\sin x$ becomes a quadratic in $\sin x$ using $\cos2x=1-2\sin^2x$.
- An equation $a\sin x+b\cos x=c$ is solved by writing the left side in **harmonic form** $R\sin(x+\alpha)$, where $R=\sqrt{a^2+b^2}$ and $\tan\alpha=b/a$ with $\alpha$ chosen so that $R\cos\alpha=a$ and $R\sin\alpha=b$.

### 6. Multiple angles: scale the interval first

If the angle is $2x$, $3x$ or $x+30^\circ$, let $\theta$ be the whole angle. For $0\le x\le360^\circ$, the angle $2x+30^\circ$ runs from $30^\circ$ to $750^\circ$. Solve for $\theta$ over that wider range, then convert back to $x$ and keep only values in the original interval.

## Key terms

| Term | Meaning |
| --- | --- |
| Trigonometric equation | An equation involving $\sin$, $\cos$ or $\tan$ of an unknown angle |
| Solution set | All values of the angle in the given interval that satisfy the equation |
| Interval | The range of angles the question allows, e.g. $0\le x<2\pi$ |
| Principal value | The angle returned by the inverse trig function on a calculator |
| CAST diagram | Quadrant diagram showing where each trig ratio is positive |
| Reference angle | The acute angle between the line and the horizontal axis, used to build other solutions |
| Period | The smallest positive angle over which a trig function repeats; $360^\circ$ for sin and cos, $180^\circ$ for tan |
| Quadratic in $\sin x$ | An equation of the form $a\sin^2x+b\sin x+c=0$ |
| Extraneous value | A value of $\sin x$ or $\cos x$ outside $[-1,1]$, giving no solution |
| Multiple-angle equation | An equation where the unknown is multiplied, e.g. $\sin 3x$ or $\cos 2x$ |
| Harmonic form | Writing $a\sin x+b\cos x$ as $R\sin(x+\alpha)$ or $R\cos(x-\alpha)$ |
| Radian mode | Calculator setting used when the interval is given in radians |

## Worked examples

### Example 1 (4 marks)

Solve $2\sin^2x-\sin x-1=0$ for $0\le x<360^\circ$.

Let $u=\sin x$, so $2u^2-u-1=0$. This factorises as $(2u+1)(u-1)=0$ (M1), giving $u=-\tfrac12$ or $u=1$ (A1).

For $\sin x=-\tfrac12$: the reference angle is $30^\circ$ and sine is negative in Q3 and Q4, so $x=180^\circ+30^\circ=210^\circ$ and $x=360^\circ-30^\circ=330^\circ$ (M1).

For $\sin x=1$: $x=90^\circ$. All three solutions lie in the interval: $x=90^\circ,210^\circ,330^\circ$ (A1).

### Example 2 (5 marks)

Solve $\sin(2x+30^\circ)=0.5$ for $0\le x\le360^\circ$.

1. Scale the interval: $0\le x\le360^\circ$ gives $30^\circ\le 2x+30^\circ\le750^\circ$ (M1).
2. Let $\theta=2x+30^\circ$. The principal value is $\sin^{-1}(0.5)=30^\circ$, and the second solution in the first cycle is $180^\circ-30^\circ=150^\circ$ (A1).
3. The sine graph repeats every $360^\circ$, so add $360^\circ$ until the values pass $750^\circ$: $\theta=30^\circ,150^\circ,390^\circ,510^\circ,750^\circ$ (M1).
4. Convert back: $x=(\theta-30^\circ)/2$, giving $x=0^\circ,60^\circ,180^\circ,240^\circ,360^\circ$ (A1), and all five lie in $0\le x\le360^\circ$ (A1).

### Example 3 (5 marks)

Solve $4\sin x+3\cos x=2$ for $0\le x<360^\circ$.

1. Write the left side as $R\sin(x+\alpha)$. Comparing coefficients gives $R=\sqrt{4^2+3^2}=5$ (M1).
2. $5\sin(x+\alpha)=5\sin x\cos\alpha+5\cos x\sin\alpha$, so $\cos\alpha=\tfrac45$ and $\sin\alpha=\tfrac35$. Thus $\tan\alpha=\tfrac34$ and $\alpha=36.87^\circ$ (M1, A1).
3. The equation is $5\sin(x+36.87^\circ)=2$, so $\sin(x+36.87^\circ)=0.4$ (M1). The principal value is $23.58^\circ$, so $x+36.87^\circ=23.58^\circ$ or $180^\circ-23.58^\circ=156.42^\circ$.
4. Hence $x=-13.29^\circ$ (outside the interval) or $x=119.55^\circ$. Adding $360^\circ$ to the first gives $x=346.71^\circ$. To 1 d.p., $x=119.6^\circ$ or $346.7^\circ$ (A1).

## Exam technique and mark-scheme wording

- Show the principal value and how the other solutions arise. AQA usually gives M1 for one correct angle inside the interval and A1 for all the solutions in the interval.
- "Solve for $0\le x<360^\circ$" means list every solution. Missing one loses the final accuracy mark; giving extra solutions outside the interval also loses it.
- For a multiple angle, write the scaled interval explicitly. That line often earns a method mark.
- In harmonic form state "$R=\sqrt{a^2+b^2}=5$" and "$\tan\alpha=\tfrac34$" before using them. Choose $\alpha$ acute, then check the sign of the coefficients.
- If the question asks for radians, give answers as multiples or fractions of $\pi$ where possible, or to 3 s.f.
- If a quadratic gives $\sin x=1.4$, say "no solution since $-1\le\sin x\le1$" to secure the reasoning mark.

## Common examiner mistakes

1. Dividing both sides by $\sin x$ or $\cos x$ and losing solutions. Correct: factorise, then set each factor to zero.
2. Forgetting to scale the interval for a multiple angle. Correct: $0\le x\le360^\circ$ with angle $2x+30^\circ$ means $30^\circ\le\theta\le750^\circ$.
3. Giving only the calculator value. Correct: find every solution in the interval using symmetry or a sketch.
4. Using the wrong quadrant for a negative ratio. Correct: $\sin x=-\tfrac12$ gives $210^\circ$ and $330^\circ$, not $30^\circ$ and $150^\circ$.
5. Quoting $\sin x=1.5$ as a solution. Correct: reject it, because $\lvert\sin x\rvert\le1$.
6. Mixing degrees and radians. Correct: match the calculator mode to the interval; $360^\circ=2\pi$ radians.
7. Getting $\alpha$ wrong in $R\sin(x+\alpha)$. Correct: $R=\sqrt{a^2+b^2}$ and $\tan\alpha=b/a$ for $a\sin x+b\cos x$.
8. Rounding early and then giving a solution outside the interval. Correct: keep full accuracy until the final answer and check each value.

## Self-check quiz

1. Solve $\sin x=0.5$ for $0\le x<360^\circ$.
2. Solve $\tan x=-1$ for $0\le x<360^\circ$.
3. Solve $\cos 2x=0.5$ for $0\le x<360^\circ$.
4. Solve $\sin x\,(2\sin x-1)=0$ for $0\le x<360^\circ$.
5. Solve $\sin x=-0.5$ for $0\le x\le720^\circ$.
6. Explain why $\cos x=3$ has no solutions.
7. Write $3\sin x+4\cos x$ in the form $R\sin(x+\alpha)$ with $R>0$ and $0^\circ<\alpha<90^\circ$.
8. Solve $\sin 3x=0.5$ for $0\le x<360^\circ$.

```youtube
id: _McuKeG9DQI
title: Solving Trigonometric Equations
channel: 1st Class Maths
```

```youtube
id: iff8AWpbiyQ
title: Harder Trigonometric Equations
channel: 1st Class Maths
```

## Self-check answers

1. Principal value $30^\circ$; sine is positive in Q2 too: $x=30^\circ,150^\circ$. (2 marks)
2. Principal value $-45^\circ$; tangent adds $180^\circ$: $x=135^\circ,315^\circ$. (2 marks)
3. Scale: $0\le2x<720^\circ$. $\cos\theta=0.5$ gives $\theta=60^\circ,300^\circ,420^\circ,660^\circ$, so $x=30^\circ,150^\circ,210^\circ,330^\circ$. (3 marks)
4. $\sin x=0$ gives $x=0^\circ$ or $180^\circ$; $\sin x=0.5$ gives $x=30^\circ$ or $150^\circ$. Solutions: $0^\circ,30^\circ,150^\circ,180^\circ$. (3 marks)
5. Reference angle $30^\circ$; sine negative in Q3 and Q4: $210^\circ,330^\circ$; add $360^\circ$: $570^\circ,690^\circ$. Solutions $210^\circ,330^\circ,570^\circ,690^\circ$. (3 marks)
6. The cosine graph has range $-1\le\cos x\le1$, and $3$ is outside this range, so no angle has cosine equal to 3. (1 mark)
7. $R=\sqrt{3^2+4^2}=5$ and $\tan\alpha=\tfrac43$, so $\alpha=53.13^\circ$. Hence $3\sin x+4\cos x=5\sin(x+53.13^\circ)$. (2 marks)
8. Scale: $0\le3x<1080^\circ$. $\sin\theta=0.5$ gives $\theta=30^\circ,150^\circ,390^\circ,510^\circ,750^\circ,870^\circ$; dividing by 3 gives $x=10^\circ,50^\circ,130^\circ,170^\circ,250^\circ,290^\circ$. (3 marks)
