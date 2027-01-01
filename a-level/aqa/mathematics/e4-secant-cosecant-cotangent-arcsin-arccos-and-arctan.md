**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, E4.

## What you need to know

**Analogy:** the three reciprocal functions are the "flipped" versions of the three basic graphs: wherever the original graph is at $1$ the reciprocal is at $1$; wherever the original graph heads to $0$, the reciprocal shoots up to infinity along an asymptote.

### 1. The three reciprocal trigonometric functions

Each one is "1 over" a basic function. They are **not** the inverse functions.

$$\sec x=\frac{1}{\cos x},\qquad \operatorname{cosec} x=\frac{1}{\sin x},\qquad \cot x=\frac{1}{\tan x}=\frac{\cos x}{\sin x}$$

The symbol $\csc x$ is also used for $\operatorname{cosec} x$. Each is undefined wherever the bottom is zero.

### 2. Graphs, domains and ranges

| Function | Domain ($x$ in radians) | Range | Period |
| --- | --- | --- | --- |
| $y=\sec x$ | $x\ne\frac{\pi}{2}+k\pi$ | $y\le -1$ or $y\ge 1$ | $2\pi$ |
| $y=\operatorname{cosec} x$ | $x\ne k\pi$ | $y\le -1$ or $y\ge 1$ | $2\pi$ |
| $y=\cot x$ | $x\ne k\pi$ | all real $y$ | $\pi$ |

1. **$\sec x$** comes from $\cos x$. Where $\cos x=0$ (at $x=\frac{\pi}{2}+k\pi$) there are vertical asymptotes. At $x=0$ the value is $1$ and this is a minimum "U-shape"; at $x=\pi$ the value is $-1$ and this is the top of an upside-down U. The graph is even: $\sec(-x)=\sec x$.
2. **$\operatorname{cosec} x$** comes from $\sin x$. It has asymptotes where $\sin x=0$ (at $x=k\pi$). It is the same U-shapes as $\sec x$, shifted right by $\frac{\pi}{2}$; minimum $1$ at $x=\frac{\pi}{2}$, maximum $-1$ at $x=\frac{3\pi}{2}$. It is odd: $\operatorname{cosec}(-x)=-\operatorname{cosec} x$.
3. **$\cot x$** comes from $\tan x$. It is a decreasing curve with period $\pi$, asymptotes at $x=k\pi$, crossing the $x$-axis at $x=\frac{\pi}{2}+k\pi$ (where $\cos x=0$).

Standard values follow from the exact values of $\sin$, $\cos$ and $\tan$: for example $\sec\frac{\pi}{3}=2$, $\operatorname{cosec}\frac{\pi}{6}=2$, $\cot\frac{\pi}{4}=1$, and $\sec\frac{2\pi}{3}=\frac{1}{\cos 2\pi/3}=-2$.

### 3. The inverse trigonometric functions

The inverse asks "which angle gives this ratio?". Because $\sin$, $\cos$ and $\tan$ repeat, each inverse is defined by **restricting** the original graph to a short piece so that it passes the horizontal line test.

| Function | Domain (input $x$) | Principal range (output, radians) | Meaning |
| --- | --- | --- | --- |
| $\arcsin x$ | $-1\le x\le 1$ | $-\frac{\pi}{2}\le y\le\frac{\pi}{2}$ | $\sin y=x$ |
| $\arccos x$ | $-1\le x\le 1$ | $0\le y\le\pi$ | $\cos y=x$ |
| $\arctan x$ | all real $x$ | $-\frac{\pi}{2}<y<\frac{\pi}{2}$ | $\tan y=x$ |

1. The graph of each inverse is the reflection of the restricted sine, cosine or tangent graph in the line $y=x$.
2. $\arcsin x$, $\arccos x$ and $\arctan x$ are written $\sin^{-1}x$, $\cos^{-1}x$, $\tan^{-1}x$ on calculators and in exams. The $-1$ is **not** a power.
3. The output is the **principal value**: the single angle in the stated range. For a ratio that can come from several angles, the calculator gives only the principal one; use symmetry to find others.
4. Useful exact values: $\arcsin\frac12=\frac{\pi}{6}$, $\arccos\frac12=\frac{\pi}{3}$, $\arccos\left(-\frac12\right)=\frac{2\pi}{3}$, $\arctan 1=\frac{\pi}{4}$, $\arctan(-1)=-\frac{\pi}{4}$, $\arcsin\left(-\frac{\sqrt3}{2}\right)=-\frac{\pi}{3}$.
5. Since $\cos y$ can be negative for $y$ in $\left(\frac{\pi}{2},\pi\right]$, $\arccos$ of a negative number is obtuse; $\arcsin$ and $\arctan$ of negative numbers give negative angles.

### 4. Solving equations with these functions

1. Rewrite with a basic function. For example $\sec x=2$ becomes $\cos x=\frac12$; $\cot x=\sqrt3$ becomes $\tan x=\frac{1}{\sqrt3}$.
2. Find all angles in the given interval by symmetry from the graphs, exactly as for $\sin$, $\cos$ and $\tan$.
3. For inverse functions, the answer is the principal value unless the question says otherwise. If $\theta=\arcsin k$, then $\sin\theta=k$ with $\theta$ in $\left[-\frac{\pi}{2},\frac{\pi}{2}\right]$; draw a right-angled triangle to find the other ratios.

## Key terms

| Term | Meaning |
| --- | --- |
| Secant | $\sec x=\frac{1}{\cos x}$; the reciprocal of cosine, not its inverse. |
| Cosecant | $\operatorname{cosec} x=\frac{1}{\sin x}$; the reciprocal of sine. |
| Cotangent | $\cot x=\frac{1}{\tan x}=\frac{\cos x}{\sin x}$; the reciprocal of tangent. |
| Reciprocal | One divided by the quantity: the reciprocal of $a$ is $\frac1a$. |
| Inverse function | The function that reverses another; it needs the original restricted to a one-to-one piece. |
| Principal value | The single output chosen for an inverse function, in its stated range. |
| Domain | The set of inputs a function accepts. |
| Range | The set of outputs a function produces. |
| Asymptote | A line the graph approaches but never meets; the reciprocal functions have vertical asymptotes where the original is zero. |
| Restriction | Shortening the domain of a function so that it has an inverse. |
| $\arcsin x$ | The angle in $\left[-\frac{\pi}{2},\frac{\pi}{2}\right]$ whose sine is $x$. |
| $\arccos x$ | The angle in $[0,\pi]$ whose cosine is $x$. |
| $\arctan x$ | The angle in $\left(-\frac{\pi}{2},\frac{\pi}{2}\right)$ whose tangent is $x$. |

## Worked examples

### Example 1 (4 marks)

Find the exact value of $\sec\dfrac{2\pi}{3}+\operatorname{cosec}\dfrac{\pi}{6}-\cot\dfrac{3\pi}{4}$.

Solution:

1. $\cos\frac{2\pi}{3}=-\frac12$, so $\sec\frac{2\pi}{3}=\frac{1}{-1/2}=-2$. (M1)
2. $\sin\frac{\pi}{6}=\frac12$, so $\operatorname{cosec}\frac{\pi}{6}=2$. (M1)
3. $\tan\frac{3\pi}{4}=-1$, so $\cot\frac{3\pi}{4}=\frac{1}{-1}=-1$. (M1)
4. The value is $-2+2-(-1)=1$. (A1)

### Example 2 (4 marks)

Solve $\sec x=2$ for $0\le x\le 2\pi$, giving exact answers in radians.

Solution:

1. $\sec x=\frac{1}{\cos x}$, so $\cos x=\dfrac12$. (M1)
2. Cosine is positive, so the solutions are in quadrants 1 and 4, with reference angle $\frac{\pi}{3}$. (M1)
3. First solution: $x=\dfrac{\pi}{3}$. (A1)
4. By symmetry, the second solution is $x=2\pi-\dfrac{\pi}{3}=\dfrac{5\pi}{3}$. (A1)

### Example 3 (4 marks)

Given that $x=\arcsin\dfrac35$ and $x$ is acute, find the exact values of $\cos x$, $\tan x$ and $\sec x$.

Solution:

1. By definition $\sin x=\dfrac35$ with $x$ in the first quadrant, so $\cos x$ is positive. (B1)
2. $\cos x=\sqrt{1-\left(\frac35\right)^2}=\sqrt{\frac{16}{25}}=\dfrac45$. (M1 A1)
3. $\tan x=\dfrac{\sin x}{\cos x}=\dfrac{3/5}{4/5}=\dfrac34$ and $\sec x=\dfrac{1}{\cos x}=\dfrac54$. (A1)

### Example 4 (5 marks)

Find the exact value, in radians, of $\arccos\left(-\dfrac{\sqrt3}{2}\right)+\arctan(-1)$.

Solution:

1. $\arccos\left(-\frac{\sqrt3}{2}\right)$ is in the second quadrant because the cosine is negative. (M1)
2. The related acute angle is $\frac{\pi}{6}$, so $\arccos\left(-\frac{\sqrt3}{2}\right)=\pi-\frac{\pi}{6}=\frac{5\pi}{6}$. (M1 A1)
3. $\arctan(-1)=-\frac{\pi}{4}$, which lies in the principal range $\left(-\frac{\pi}{2},\frac{\pi}{2}\right)$. (B1)
4. The sum is $\frac{5\pi}{6}-\frac{\pi}{4}=\frac{10\pi}{12}-\frac{3\pi}{12}=\frac{7\pi}{12}$. (A1)

## Exam technique and mark-scheme wording

- **Match each reciprocal to the right function.** Write $\sec x=\frac{1}{\cos x}$, $\operatorname{cosec} x=\frac{1}{\sin x}$, $\cot x=\frac{\cos x}{\sin x}$ at the start of a solution. A wrong match gives no marks, even if the rest of the algebra is right.
- **Exact values for reciprocal functions.** Find the exact value of the basic function first, then take the reciprocal: "$\cos\frac{2\pi}{3}=-\frac12$, so $\sec\frac{2\pi}{3}=-2$". Do not round.
- **Inverse functions: state the range.** When a question asks for the exact value of $\arccos\left(-\frac{\sqrt3}{2}\right)$, show that it is obtuse: "$\arccos\left(-\frac{\sqrt3}{2}\right)=\pi-\frac{\pi}{6}$". Calculators give a decimal; AQA wants the exact value when the input is a standard ratio.
- **"Give answers in radians"** means exact multiples of $\pi$ unless a decimal is asked for. Check the calculator is in radian mode before finding an approximate value.
- **Solving an equation** such as $\cot x=\sqrt3$: first convert to $\tan x=\frac{1}{\sqrt3}$, then find every angle in the interval. Method marks are for the conversion and the reference angle; accuracy marks for each correct angle.
- **Show the triangle.** In "Given $\arcsin\frac35$ find $\cos$" questions, drawing a right-angled triangle with opposite $3$, hypotenuse $5$, adjacent $4$ earns the method mark and avoids sign errors.

## Common examiner mistakes

1. Writing $\sec x=\frac{1}{\sin x}$ or $\operatorname{cosec} x=\frac{1}{\cos x}$. Secant goes with cosine; cosecant goes with sine.
2. Thinking $\sin^{-1}x$ means $\frac{1}{\sin x}$. The $-1$ means the inverse function, not a reciprocal.
3. Giving $\arctan(-1)=\frac{3\pi}{4}$ instead of $-\frac{\pi}{4}$: the principal range is $\left(-\frac{\pi}{2},\frac{\pi}{2}\right)$.
4. Giving $\arccos\left(-\frac12\right)=\frac{\pi}{3}$ (forgetting the sign) instead of $\frac{2\pi}{3}$: $\arccos$ of a negative number is obtuse.
5. Forgetting the asymptotes when sketching $\sec x$ or $\operatorname{cosec} x$, or drawing the graph through $y=0$: the range never includes values between $-1$ and $1$.
6. Giving only one solution of $\sec x=2$ in $[0,2\pi]$; symmetry gives both $\frac{\pi}{3}$ and $\frac{5\pi}{3}$.
7. Using degrees when the question asks for radians, or leaving the calculator in the wrong mode.
8. Writing $\operatorname{cosec}^2 x$ when $\operatorname{cosec} x$ is meant, then taking the reciprocal of $\sin^2 x$ in the wrong place.

## Self-check quiz

1. Write down the value of $\sec 0$ and $\cos 0$.
2. Write down the exact value of $\operatorname{cosec}\dfrac{\pi}{6}$ and of $\cot\dfrac{\pi}{4}$.
3. State the domain and range of $y=\sec x$.
4. State the principal range of $\arcsin x$ and of $\arccos x$.
5. Find the exact value of $\arcsin\left(-\dfrac{\sqrt3}{2}\right)$.
6. Solve $\cot x=\sqrt3$ for $0\le x\le\pi$.
7. Given $\theta=\arccos\dfrac{5}{13}$ is acute, find the exact value of $\tan\theta$.
8. Explain why $\arccos\left(-\dfrac{\sqrt2}{2}\right)=\dfrac{3\pi}{4}$ and not $\dfrac{\pi}{4}$.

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

1. $\sec 0=\frac{1}{\cos 0}=1$; $\cos 0=1$. (2 marks)
2. $\sin\frac{\pi}{6}=\frac12$, so $\operatorname{cosec}\frac{\pi}{6}=2$; $\tan\frac{\pi}{4}=1$, so $\cot\frac{\pi}{4}=1$. (2 marks)
3. Domain $x\ne\frac{\pi}{2}+k\pi$ for integers $k$; range $y\le -1$ or $y\ge 1$. (2 marks)
4. $\arcsin x$: $-\frac{\pi}{2}\le y\le\frac{\pi}{2}$ (that is, $\left[-\frac{\pi}{2},\frac{\pi}{2}\right]$). $\arccos x$: $0\le y\le\pi$. (2 marks)
5. $\sin\left(-\frac{\pi}{3}\right)=-\frac{\sqrt3}{2}$ and $-\frac{\pi}{3}$ lies in the principal range, so $\arcsin\left(-\frac{\sqrt3}{2}\right)=-\frac{\pi}{3}$. (2 marks)
6. $\cot x=\sqrt3$ means $\tan x=\frac{1}{\sqrt3}=\frac{\sqrt3}{3}$, so $x=\frac{\pi}{6}$ (the only solution in $0\le x\le\pi$, as $\tan$ has period $\pi$). (2 marks)
7. $\cos\theta=\frac{5}{13}$ with $\theta$ acute, so $\sin\theta=\frac{12}{13}$ and $\tan\theta=\frac{12/13}{5/13}=\frac{12}{5}$. (3 marks)
8. $\arccos$ returns an angle in $[0,\pi]$. The angle in the second quadrant with cosine $-\frac{\sqrt2}{2}$ is $\pi-\frac{\pi}{4}=\frac{3\pi}{4}$; $\frac{\pi}{4}$ has positive cosine. (2 marks)
