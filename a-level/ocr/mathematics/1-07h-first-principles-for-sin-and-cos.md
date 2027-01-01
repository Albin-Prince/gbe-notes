**Specification:** OCR A Level Mathematics A H240 — 1.07h First principles for sin and cos (Differentiation).

## What you need to know

A derivative tells you the gradient of a curve at a single point. For a curved graph the gradient changes from point to point, so you find it by taking a chord between two nearby points and seeing what that chord's gradient tends to as the points get closer together. When you do that with sin x or cos x it works the same way, and it produces two of the most useful results in A-level maths.

**Analogy:** imagine jogging along a curved path and wanting to know the slope right under your feet. You cannot measure it with a long stair-step; but if you take a tiny step and measure the rise and run, the slope you get is almost the tangent slope. Making the step smaller and smaller gives the exact tangent gradient — that is the limit going to zero.

### 1. The definition from first principles

The derivative of $f(x)$ at a point $x$ is:

$$f'(x)=\lim_{h\to 0}\frac{f(x+h)-f(x)}{h}$$

Here $h$ is a small change in $x$ and $x+h$ is a point very close to $x$. The fraction is the gradient of the chord joining $(x, f(x))$ to $(x+h, f(x+h))$. Letting $h\to 0$ turns the chord gradient into the tangent gradient.

Two facts are needed for sin and cos, and both are valid only when $x$ is in **radians** (the angle unit where a full turn is $2\pi$ radians):

1. For small $h$, $\sin h \approx h$ and $\cos h \approx 1 - \frac{h^2}{2}$.
2. The compound-angle identities: $\sin(x+h)=\sin x\cos h+\cos x\sin h$ and $\cos(x+h)=\cos x\cos h-\sin x\sin h$.

### 2. First principles for $\sin x$

1. Write $f(x)=\sin x$, so $f(x+h)=\sin(x+h)$.
2. Expand with the compound-angle identity: $f(x+h)=\sin x\cos h+\cos x\sin h$.
3. Subtract $f(x)$: $f(x+h)-f(x)=\sin x(\cos h-1)+\cos x\sin h$.
4. Divide by $h$: $\frac{\sin x(\cos h-1)+\cos x\sin h}{h}$.
5. Let $h\to 0$. Using $\sin h\approx h$ and $\cos h\approx 1$, the first term goes to $\sin x \times 0=0$ and the second goes to $\cos x \times 1$.
6. Therefore $\frac{d}{dx}(\sin x)=\cos x$.

### 3. First principles for $\cos x$

1. Write $f(x)=\cos x$, so $f(x+h)=\cos x\cos h-\sin x\sin h$.
2. Subtract: $f(x+h)-f(x)=\cos x(\cos h-1)-\sin x\sin h$.
3. Divide by $h$ and let $h\to 0$: the first part goes to $0$ and the second goes to $-\sin x$.
4. Therefore $\frac{d}{dx}(\cos x)=-\sin x$.

The minus sign is the classic surprise: going up the cos curve you are going downhill once you pass the peak.

### 4. Why radians matter

If angles were measured in degrees, the small-angle behaviour would contain a factor of $\frac{\pi}{180}$, and the neat results above would be false. All three of these rules hold for angles in radians:

$$\frac{d}{dx}(\sin x)=\cos x \qquad \frac{d}{dx}(\cos x)=-\sin x$$

In an exam, if a trigonometric function is being differentiated and no unit is mentioned, take radians; if the question uses degrees for a calculus part, convert to radians first.

### 5. Link to sin kx and cos kx

Once you know the results for sin x and cos x, differentiating $\sin kx$ uses the chain rule (see note 1-07k): the inner function $kx$ has derivative $k$, so $\frac{d}{dx}(\sin kx)=k\cos kx$ and $\frac{d}{dx}(\cos kx)=-k\sin kx$.

### 6. What first principles can and cannot do

- It proves the result from the definition, which is what "from first principles" asks for.
- It is required by OCR H240 for small positive integer powers of $x$, $\sin x$ and $\cos x$.
- For complicated functions you use the standard rules instead; first principles is a proof technique, not a fast calculator.

## Key terms

| Term | Meaning |
| --- | --- |
| Derivative | Gradient of a curve at a point, written $f'(x)$ or $\frac{dy}{dx}$ |
| First principles | Finding the derivative from the limit definition, without standard rules |
| Chord | Straight line joining two points on a curve |
| Tangent | Straight line touching the curve with the same gradient as the curve there |
| Limit ($h\to 0$) | The value a quantity tends to as a variable gets arbitrarily close to its target |
| Radians | Angle unit in which a full turn is $2\pi$; required for calculus with trig functions |
| Small-angle approximation | For small $h$ in radians, $\sin h\approx h$ and $\cos h\approx 1-\frac{h^2}{2}$ |
| Compound-angle identity | Formula expanding $\sin(x+h)$ or $\cos(x+h)$ |
| $f'(x)$ | Alternative notation for the derivative; $f''(x)$ is the derivative of $f'(x)$ |
| Instantaneous rate of change | Value the average rate of change approaches over a vanishingly small interval |

## Worked examples

### Example 1: prove from first principles that the derivative of $\sin x$ is $\cos x$ (4 marks)

1. State the definition: $f'(x)=\lim_{h\to 0}\frac{\sin(x+h)-\sin x}{h}$ (M1).
2. Use the identity: $\sin(x+h)=\sin x\cos h+\cos x\sin h$ (M1).
3. Rearrange: $\frac{\sin x(\cos h-1)+\cos x\sin h}{h}$ (M1).
4. Let $h\to 0$, using $\cos h\to 1$ and $\frac{\sin h}{h}\to 1$: the limit is $\cos x$ (A1).

### Example 2: prove from first principles that the derivative of $\cos x$ is $-\sin x$ (4 marks)

1. Write $f(x+h)-f(x)=\cos x\cos h-\sin x\sin h-\cos x$ (M1).
2. Group as $\cos x(\cos h-1)-\sin x\sin h$ (M1).
3. Divide by $h$: $\frac{\cos x(\cos h-1)}{h}-\frac{\sin x\sin h}{h}$ (M1).
4. As $h\to 0$, the first term is $0$ and the second is $-\sin x$, so $f'(x)=-\sin x$ (A1).

### Example 3: use the results to find a gradient (2 marks)

Find the gradient of $y=\sin x$ at $x=\frac{\pi}{3}$, giving your answer in exact form.

1. $\frac{dy}{dx}=\cos x$ (M1).
2. At $x=\frac{\pi}{3}$, $\frac{dy}{dx}=\cos\frac{\pi}{3}=\frac{1}{2}$ (A1). This is radians, so the value is exact.

## Exam technique and mark-scheme wording

- "Prove from first principles" means you must start from $\lim_{h\to 0}\frac{f(x+h)-f(x)}{h}$. Quoting the standard result scores zero on its own.
- Write out the compound-angle expansion explicitly. The first mark is almost always for the correct expression for $f(x+h)$.
- State the limiting facts you use: $\cos h\to 1$, $\sin h\to 0$, $\frac{\sin h}{h}\to 1$. On OCR papers this earns the final accuracy mark when the algebra is right.
- Use radians. If a question mixes degrees and calculus, convert: $180^\circ=\pi$ radians, $90^\circ=\frac{\pi}{2}$ radians.
- "Hence" means use the result you just proved. "Show that" means the answer is given; you must still show every step.
- For a "find the exact gradient" question, leave answers as exact values such as $\frac{1}{2}$, $\frac{\sqrt{3}}{2}$, $-\frac{\sqrt{2}}{2}$ rather than rounded decimals.
- Signs matter: the derivative of cos has a minus sign; do not lose it in a longer expression.
- A sketch of the sin or cos graph can justify why the gradient at a peak is zero and at a point of zero height is at its steepest.

## Common examiner mistakes

1. Starting from a standard result instead of the limit definition. Correct: write $f'(x)=\lim_{h\to0}\frac{f(x+h)-f(x)}{h}$ first.
2. Writing $\sin(x+h)=\sin x+\sin h$. Correct: use the compound-angle identity $\sin x\cos h+\cos x\sin h$.
3. Leaving out the minus sign for cos. Correct: $\frac{d}{dx}(\cos x)=-\sin x$.
4. Working in degrees and quoting the neat results. Correct: use radians; the results only hold in radians.
5. Forgetting to state the limits used, so the proof jumps from algebra to the answer with no justification.
6. Claiming $\frac{\sin h}{h}\to 0$. Correct: $\frac{\sin h}{h}\to 1$ as $h\to 0$ with $h$ in radians.
7. Mixing up $f'(x)$ and $f(x)$ in the definition. Correct: the definition uses the difference of function values divided by the difference in $x$.

## Self-check quiz

1. State the limit definition of the derivative of $f(x)$.
2. Which two compound-angle identities are needed for the first-principles proofs of $\sin x$ and $\cos x$?
3. Write down the derivative of $\sin x$ and of $\cos x$.
4. Write down the value of $\sin h$, $\cos h$ and $\frac{\sin h}{h}$ in the limit as $h\to0$.
5. Find the exact gradient of $y=\cos x$ at $x=\frac{\pi}{6}$.
6. Explain why the first-principles results fail if angles are measured in degrees.
7. Give the derivative of $\sin(4x)$ and explain which extra factor appears.

```youtube
id: cmBIyKQleWU
title: Differentiating cos and sin from First Principles
channel: Maths Genie
```

## Self-check answers

1. $f'(x)=\lim_{h\to0}\frac{f(x+h)-f(x)}{h}$ (1 mark).
2. $\sin(x+h)=\sin x\cos h+\cos x\sin h$ and $\cos(x+h)=\cos x\cos h-\sin x\sin h$ (1 mark each).
3. $\frac{d}{dx}(\sin x)=\cos x$ and $\frac{d}{dx}(\cos x)=-\sin x$ (1 mark; keep the minus sign).
4. $\sin h\to0$, $\cos h\to1$, and $\frac{\sin h}{h}\to1$ (1 mark for each; radians).
5. $\frac{dy}{dx}=-\sin x$, so at $x=\frac{\pi}{6}$ the gradient is $-\sin\frac{\pi}{6}=-\frac{1}{2}$ (M1, A1).
6. In degrees the small-angle limits contain a factor of $\frac{\pi}{180}$, so the derivative picks up that factor instead of giving $\cos x$ and $-\sin x$ (1 mark). Radians make $\frac{\sin h}{h}\to1$.
7. $\frac{d}{dx}(\sin 4x)=4\cos 4x$ (M1, A1). The inner function $4x$ differentiates to $4$, so the chain rule brings out that factor.
