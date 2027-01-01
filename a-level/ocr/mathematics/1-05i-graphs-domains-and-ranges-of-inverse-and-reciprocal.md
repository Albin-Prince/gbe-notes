**Specification:** OCR A Level Mathematics A H240 — 1.05i Graphs, domains and ranges of inverse and reciprocal functions (Trigonometry).

## What you need to know

This note is about the **shape** of the six functions from 1.05h: the reciprocal functions $\sec x$, $\operatorname{cosec} x$, $\cot x$ and the inverse functions $\arcsin x$, $\arccos x$, $\arctan x$. For each you need to know its **graph**, its **domain** (allowed inputs), its **range** (possible outputs), and where its **asymptotes** are. Domains and ranges are best found from the graph: a vertical asymptote means a value the denominator can never be, and the height a curve can reach gives the range.

**Analogy:** the graph is a map of what the function is allowed to do. The domain is the set of roads that exist (where the function is defined), and the range is the set of places you can actually reach (the outputs). An asymptote is a road that runs to the horizon: you can get as close as you like but never arrive.

### 1. The reciprocal graphs

**$y=\sec x$:**

- Domain: $x\neq\dfrac{\pi}{2}+n\pi$ (where $\cos x=0$); asymptotes are vertical lines at those values.
- Range: $y\le-1$ or $y\ge1$, that is $|y|\ge1$. It never takes values between $-1$ and $1$.
- Period $2\pi$; it is an **even** function ($\sec(-x)=\sec x$).
- Shape: U-shaped curves, each with a minimum at $y=1$ where $\cos x=1$ and a maximum at $y=-1$ where $\cos x=-1$, separated by asymptotes.

**$y=\operatorname{cosec} x$:**

- Domain: $x\neq n\pi$ (where $\sin x=0$).
- Range: $|y|\ge1$.
- Period $2\pi$; it is an **odd** function ($\operatorname{cosec}(-x)=-\operatorname{cosec} x$).
- Shape: U-shaped curves like $\sec$, shifted by $\frac{\pi}{2}$: minima at $y=1$ when $\sin x=1$ ($x=\frac{\pi}{2}$), maxima at $y=-1$ when $\sin x=-1$.

**$y=\cot x$:**

- Domain: $x\neq n\pi$ (where $\sin x=0$).
- Range: all real numbers.
- Period $\pi$; it is an **odd** function.
- Shape: decreasing curves with asymptotes at $x=n\pi$, crossing the $x$-axis at $x=\frac{\pi}{2}+n\pi$.

**How to sketch a reciprocal graph from the basic one:**

1. Sketch the basic graph ($\cos$, $\sin$ or $\tan$) faintly on the same axes.
2. Draw vertical asymptotes where the basic graph is zero (reciprocal $\to\infty$).
3. Where the basic graph has value $1$, the reciprocal is $1$; where it is $-1$, the reciprocal is $-1$ (these are the turning points of the U-shapes).
4. Sketch the reciprocal curve: small values of the basic function become large values of the reciprocal, and vice versa.

### 2. The inverse graphs, domains and ranges

Because the trigonometric functions repeat, each inverse is defined only with a **principal range** so that it gives one answer for each input.

| Function | Domain | Range (principal) | Graph features |
| --- | --- | --- | --- |
| $y=\arcsin x$ | $-1\le x\le1$ | $-\dfrac{\pi}{2}\le y\le\dfrac{\pi}{2}$ | Increasing; through $(0,0)$; ends at $\left(-1,-\frac{\pi}{2}\right)$ and $\left(1,\frac{\pi}{2}\right)$ |
| $y=\arccos x$ | $-1\le x\le1$ | $0\le y\le\pi$ | Decreasing; through $(0,\frac{\pi}{2})$; ends at $(-1,\pi)$ and $(1,0)$ |
| $y=\arctan x$ | all real $x$ | $-\dfrac{\pi}{2}<y<\dfrac{\pi}{2}$ | Increasing sigmoid; horizontal asymptotes $y=\pm\dfrac{\pi}{2}$; through $(0,0)$ |

Each graph is the reflection of the restricted basic graph in the line $y=x$:

1. Restrict $y=\sin x$ to $-\frac{\pi}{2}\le x\le\frac{\pi}{2}$; reflect in $y=x$ to get $y=\arcsin x$ (swap domain and range).
2. Restrict $y=\cos x$ to $0\le x\le\pi$; reflect in $y=x$ to get $y=\arccos x$.
3. Restrict $y=\tan x$ to $-\frac{\pi}{2}<x<\frac{\pi}{2}$; reflect in $y=x$ to get $y=\arctan x$.

So the domain of each inverse is the range of the restricted original, and the range of the inverse is the restricted domain of the original.

### 3. Finding domains and ranges of composites

**Method:**

1. Start with the inner function and its domain.
2. For an inverse function $\arcsin$ or $\arccos$, require its input to lie in $[-1,1]$; for $\arctan$, any real input is allowed.
3. Combine the restrictions to find the domain of the whole expression.
4. To find the range, evaluate the outer function at the ends and at any stationary points of the inner function, and use the shape of the graph.

Example: for $y=\arcsin(2x-1)$, the input $2x-1$ must satisfy $-1\le2x-1\le1$, so $0\le2x\le2$ and $0\le x\le1$. The range is the full principal range, $-\frac{\pi}{2}\le y\le\frac{\pi}{2}$.

### 4. Evaluating inverse functions at non-principal angles

If you are asked for $\arcsin(\sin\theta)$ where $\theta$ is outside the principal range, do **not** just write $\theta$:

1. Find the value $\sin\theta$ using exact values or symmetry.
2. Find the angle in the principal range with that sine (or cosine, or tangent).
3. Write that angle as the answer.

Example: $\arcsin\left(\sin\dfrac{5\pi}{6}\right)$: $\sin\frac{5\pi}{6}=\frac12$, and the principal value is $\arcsin\frac12=\frac{\pi}{6}$. So the answer is $\frac{\pi}{6}$, not $\frac{5\pi}{6}$.

## Key terms

| Term | Meaning |
| --- | --- |
| Domain | The set of inputs for which the function is defined |
| Range | The set of output values the function can take |
| Principal range | The restricted output range that makes an inverse trigonometric function one-to-one |
| Asymptote | A line the graph approaches but never meets |
| One-to-one | Each output comes from exactly one input; needed for an inverse to be a function |
| Reflection in $y=x$ | How the graph of an inverse function relates to the original graph |
| Composite function | A function applied to the output of another, e.g. $\arcsin(2x-1)$ |
| Even function | $f(-x)=f(x)$; its graph is symmetric about the $y$-axis |
| Odd function | $f(-x)=-f(x)$; its graph has rotational symmetry about the origin |
| Periodic | Repeats its values at regular intervals (the period) |
| Undefined | Where the denominator is zero; the function has no value there |
| Horizontal asymptote | A $y$-value the graph tends to as $x\to\pm\infty$, as for $\arctan x$ |

## Worked examples

### Example 1: domain and range of a reciprocal function (3 marks)

State the domain and range of $y=\sec x$ for $0\le x\le2\pi$, and sketch one branch.

1. $\sec x$ is undefined where $\cos x=0$, so $x\neq\dfrac{\pi}{2}$, $\dfrac{3\pi}{2}$ (M1, A1).
2. Range: $y\le-1$ or $y\ge1$ (A1).
3. One branch: a U-shaped curve between $x=\frac{\pi}{2}$ and $x=\frac{3\pi}{2}$ with a minimum at $(\pi,-1)$, tending to $+\infty$ at both asymptotes.

### Example 2: domain of an inverse composite (3 marks)

Find the domain and range of $y=\arccos(3x)$.

1. $\arccos$ requires its input in $[-1,1]$: $-1\le3x\le1$ (M1).
2. Divide by 3: $-\dfrac13\le x\le\dfrac13$ (A1).
3. As $3x$ runs over $[-1,1]$, $\arccos(3x)$ runs over its full principal range $0\le y\le\pi$ (A1).

### Example 3: evaluating at a non-principal angle (3 marks)

Find the exact value of $\arcsin\left(\sin\dfrac{2\pi}{3}\right)$.

1. $\sin\dfrac{2\pi}{3}=\dfrac{\sqrt3}{2}$ (M1).
2. Solve $\arcsin\dfrac{\sqrt3}{2}$ in the principal range: $\dfrac{\pi}{3}$ (A1).
3. Check: $\frac{\pi}{3}\in\left[-\frac{\pi}{2},\frac{\pi}{2}\right]$, so the answer is $\dfrac{\pi}{3}$ (A1).

### Example 4: range of an inverse composite (3 marks)

Find the range of $y=\arctan(x^2)$ for real $x$.

1. $x^2\ge0$, so the input to $\arctan$ lies in $[0,\infty)$ (M1).
2. $\arctan$ is increasing, so its smallest value is $\arctan0=0$ (A1).
3. As $x^2\to\infty$, $\arctan(x^2)\to\dfrac{\pi}{2}$; the range is $0\le y<\dfrac{\pi}{2}$ (A1).

## Exam technique and mark-scheme wording

- "State the domain and range" expects exact conditions in the unit of the question (radians or degrees): for example domain $x\neq\frac{\pi}{2}+n\pi$, range $|y|\ge1$.
- Sketch questions: draw and label the asymptotes as dashed lines and label the turning points on the U-shapes; the asymptotes and one labelled point are usually worth marks.
- For composites, always show the inequality on the inner expression ("$-1\le 3x\le1$") before solving it; that line earns the method mark (M1).
- "Find the exact value" means give an angle in terms of $\pi$ or a fraction/root where possible; use the principal range to pick the angle (A1).
- If the question gives an interval in degrees, give domain and range answers in degrees; do not mix measures.
- For $\arcsin(\sin\theta)$ with $\theta$ outside the principal range, show the two steps: evaluate the inner trigonometric function, then apply the inverse in its principal range. A direct answer $\theta$ is wrong.
- Mention that a restricted domain is needed for an inverse to exist ("$\sin x$ is one-to-one only on $[-\frac{\pi}{2},\frac{\pi}{2}]$"); that explanation can earn a reasoning mark.

## Common examiner mistakes

1. Saying the range of $\sec x$ is all real numbers, or includes $0$. Correct: $|\sec x|\ge1$; the curve never crosses the $x$-axis.
2. Putting the asymptotes of $\operatorname{cosec} x$ at $x=\frac{\pi}{2}+n\pi$ (those are the asymptotes of $\sec x$). Correct: $\sin x=0$ at $x=n\pi$.
3. Giving $\arccos$ a range of $[-\frac{\pi}{2},\frac{\pi}{2}]$. Correct: $\arccos$ has range $[0,\pi]$.
4. Writing $\arctan(\sin x)=\frac{\pi}{2}$ as an exact maximum: the line $y=\frac{\pi}{2}$ is a horizontal asymptote that the graph never reaches, so the range is $(-\frac{\pi}{2},\frac{\pi}{2})$.
5. Forgetting to restrict the domain when finding a domain for $\arcsin(u)$: writing $u$ can be any real number. Correct: $-1\le u\le1$.
6. Writing $\arcsin(\sin\frac{5\pi}{6})=\frac{5\pi}{6}$. Correct: the answer must lie in $[-\frac{\pi}{2},\frac{\pi}{2}]$, so it is $\frac{\pi}{6}$.
7. Sketching $\cot x$ as increasing. Correct: $\cot x$ is decreasing between its asymptotes.
8. Using degrees and radians in the same domain statement: writing "$x\neq90^\circ+\pi n$". Correct: use one measure throughout, e.g. $x\neq\frac{\pi}{2}+n\pi$.

## Self-check quiz

1. State the domain and range of $y=\operatorname{cosec} x$.
2. State the domain and range of $y=\arccos x$.
3. Write down the asymptotes of $y=\cot x$ for $0\le x\le2\pi$.
4. Find the domain of $y=\arcsin(2x)$.
5. Find the domain of $y=\arccos(x-1)$.
6. Find the exact value of $\arccos\left(\cos\dfrac{4\pi}{3}\right)$.
7. Find the range of $y=\sec x$ for $-\dfrac{\pi}{2}<x<\dfrac{\pi}{2}$.
8. Explain why the domain of $\arcsin x$ is restricted to $[-1,1]$.

```youtube
id: c-Av9XSzQo8
title: Trigonometry : Graphs of sec, cosec and cot : ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. Domain $x\neq n\pi$; range $|y|\ge1$ (1 mark each).
2. Domain $-1\le x\le1$; range $0\le y\le\pi$ (1 mark each).
3. $x=0$ and $x=\pi$ (also $x=2\pi$ at the end point): $x=n\pi$ (1 mark each; 2 marks total).
4. $-1\le2x\le1$ (M1), so $-\dfrac12\le x\le\dfrac12$ (A1).
5. $-1\le x-1\le1$ (M1), so $0\le x\le2$ (A1).
6. $\cos\dfrac{4\pi}{3}=-\dfrac12$ (M1); the principal value in $[0,\pi]$ is $\arccos\left(-\dfrac12\right)=\dfrac{2\pi}{3}$ (A1).
7. For $-\frac{\pi}{2}<x<\frac{\pi}{2}$, $\cos x>0$, so $\sec x\ge1$; range $y\ge1$ (also written $[1,\infty)$) (M1, A1).
8. Sine takes values only between $-1$ and $1$, so the equation $\sin\theta=x$ has a solution only for $-1\le x\le1$; outside that interval there is no angle with sine $x$ (1 mark).
