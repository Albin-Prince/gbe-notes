**Specification:** OCR A Level Mathematics A H240 — 1.07k Differentiating sine, cosine and tangent (Differentiation).

## What you need to know

The sine, cosine and tangent functions are periodic and smooth, so each has a derivative that is itself a trigonometric function. This note gives the standard derivatives for $\sin kx$, $\cos kx$ and $\tan kx$, justifies them, and shows how to use them. All angles must be in radians.

**Analogy:** think of a swing moving back and forth. Its height follows a sine wave; its speed (the derivative) is largest as it passes the middle and zero at the top of each swing, which is exactly what a cosine curve does. The two graphs describe the same motion, one as position and one as steepness.

### 1. The standard results

For a constant $k$ and $x$ in radians:

$$\frac{d}{dx}(\sin kx)=k\cos kx \qquad \frac{d}{dx}(\cos kx)=-k\sin kx$$

$$\frac{d}{dx}(\tan kx)=k\sec^2 kx$$

Here $\sec kx=\frac{1}{\cos kx}$, and an equivalent form is $k(1+\tan^2 kx)$. When $k=1$ these reduce to $\frac{d}{dx}(\sin x)=\cos x$, $\frac{d}{dx}(\cos x)=-\sin x$ and $\frac{d}{dx}(\tan x)=\sec^2 x$.

### 2. Why the factor $k$ appears

$\sin kx$ is a function of a function: the inner function is $kx$ and the outer function is $\sin$. By the chain rule, multiply the derivative of the outer function by the derivative of the inner function ($k$). So $\sin 3x$ differentiates to $3\cos 3x$.

### 3. Where the tangent result comes from

Write $\tan x=\frac{\sin x}{\cos x}$ and use the quotient rule (differentiate top times bottom minus bottom times top, over bottom squared):

$$\frac{d}{dx}(\tan x)=\frac{\cos x\cdot\cos x-\sin x\cdot(-\sin x)}{\cos^2 x}$$

The numerator is $\cos^2 x+\sin^2 x=1$, using the identity $\sin^2 x+\cos^2 x=1$. So the derivative is $\frac{1}{\cos^2 x}=\sec^2 x$. With $kx$ inside, the chain rule adds the factor $k$.

### 4. Using the results

1. Spot each trigonometric term and its inner function.
2. Differentiate the outer function, keeping the inner function unchanged.
3. Multiply by the derivative of the inner function.
4. For $\tan kx$, write the answer as $k\sec^2 kx$ or $k(1+\tan^2 kx)$.
5. Simplify and give exact values where asked.

The first-principles proofs for $\sin x$ and $\cos x$ are in note 1-07h.

### 5. Solving equations with these derivatives

- To find where the gradient of $y=\sin 2x$ is zero, set $2\cos 2x=0$, so $\cos 2x=0$ and $2x=\frac{\pi}{2}+n\pi$; give answers in the interval asked, usually in radians.
- To find where $y=\cos x$ is increasing, solve $-\sin x>0$, that is $\sin x<0$, which holds for $\pi<x<2\pi$ in the interval $[0,2\pi]$.
- For $y=\tan x$, the gradient $\sec^2 x$ is always at least $1$, so the curve is always increasing between its asymptotes.

### 6. Reminders on accuracy and notation

- Derivatives can be written $\frac{dy}{dx}$ or $y'$; for a function, $f'(x)$.
- Give answers in exact surd form when the angle is a standard one: $\cos\frac{\pi}{6}=\frac{\sqrt{3}}{2}$, $\sin\frac{\pi}{4}=\frac{\sqrt{2}}{2}$.
- If the question gives degrees in an applied context, convert before differentiating: multiply degrees by $\frac{\pi}{180}$.

## Key terms

| Term | Meaning |
| --- | --- |
| Radian | Angle measure where a full turn is $2\pi$ radians; required for trig calculus |
| Secant ($\sec x$) | Reciprocal of cosine: $\sec x=\frac{1}{\cos x}$ |
| Quotient rule | Rule for differentiating a fraction $\frac{u}{v}$ |
| Chain rule | Rule for differentiating a function of a function |
| Periodic function | Function repeating at regular intervals; sin, cos and tan are periodic |
| Asymptote | Line the curve approaches but never reaches; $\tan x$ has vertical asymptotes |
| Standard angle | Angles such as $\frac{\pi}{6}$, $\frac{\pi}{4}$, $\frac{\pi}{3}$ with exact trig values |
| Gradient function | The derivative; here a trig function giving the slope at each angle |
| Exact form | An answer left as a fraction or surd, not rounded |
| Identity | An equation true for all values of the variable, e.g. $\sin^2x+\cos^2x=1$ |

## Worked examples

### Example 1: differentiate a combination (3 marks)

Differentiate $y=\sin 3x-\cos 2x$.

1. $\frac{d}{dx}(\sin 3x)=3\cos 3x$ (M1, A1).
2. $\frac{d}{dx}(-\cos 2x)=+2\sin 2x$ (M1, A1; note the two minus signs give plus).
3. $\frac{dy}{dx}=3\cos 3x+2\sin 2x$ (A1).

### Example 2: tangent gradient (3 marks)

Find the gradient of $y=\tan 2x$ at $x=\frac{\pi}{8}$, in exact form.

1. $\frac{dy}{dx}=2\sec^2 2x$ (M1, A1).
2. At $x=\frac{\pi}{8}$, $2x=\frac{\pi}{4}$ and $\cos\frac{\pi}{4}=\frac{\sqrt{2}}{2}$ (1 mark) so $\sec^2\frac{\pi}{4}=\frac{1}{(\sqrt{2}/2)^2}=2$.
3. Gradient $=2\times2=4$ (A1).

### Example 3: show the tan result (4 marks)

Show that $\frac{d}{dx}(\tan x)=\sec^2 x$.

1. Write $\tan x=\frac{\sin x}{\cos x}$ (M1).
2. Quotient rule: $\frac{\cos x\cdot\cos x-\sin x(-\sin x)}{\cos^2 x}$ (M1).
3. Use $\cos^2 x+\sin^2 x=1$ to get $\frac{1}{\cos^2 x}$ (M1).
4. Write as $\sec^2 x$ (A1).

## Exam technique and mark-scheme wording

- State the standard derivatives you use; method marks come from correct application to each term with its sign and the factor $k$.
- The minus sign in the derivative of cos is a common accuracy mark: $-\cos kx$ differentiates to $+k\sin kx$.
- For $\tan kx$, give the result as $k\sec^2 kx$ or $k(1+\tan^2 kx)$; both are accepted by OCR.
- "Show that the gradient is zero when..." means set the derivative to zero and solve; state the interval and give all solutions in it.
- When the answer is a number, give it in exact form (for example $4$ or $\frac{\sqrt{3}}{2}$) unless told to round.
- If a question asks for a proof of the $\tan$ derivative, show the quotient rule and the use of $\sin^2x+\cos^2x=1$; quoting the result earns nothing.
- Check the radian mode of your calculator: a degree-mode evaluation of $\cos 3x$ in a calculus question gives the wrong value.
- Link gradients to meaning: $\frac{dy}{dx}$ for a displacement–time trig model is the velocity; zero gradient means momentary rest.

## Common examiner mistakes

1. Differentiating $\cos kx$ to $k\sin kx$ without the minus sign. Correct: $-k\sin kx$.
2. Forgetting the factor $k$ from the inner function. Correct: $\sin 5x\to 5\cos 5x$.
3. Using degrees. Correct: work in radians; $k$ in $\sin kx$ takes radians.
4. Writing $\frac{d}{dx}(\tan x)=\sec x$ or $\tan^2 x$. Correct: $\sec^2 x$.
5. Losing a sign when the term starts negative: $-\cos 3x$ gives $+3\sin 3x$. Correct: handle both minus signs.
6. Quoting a rounded value for a standard-angle gradient. Correct: use exact values.
7. Solving $\cos 2x=0$ with only one solution when an interval such as $0\le x\le\pi$ is given. Correct: solve $2x=\frac{\pi}{2}+n\pi$ for $x$ and list every solution in the interval.
8. Treating $\sec^2 x$ as $\frac{1}{\cos 2x}$. Correct: $\sec^2 x=\frac{1}{\cos^2 x}$.

## Self-check quiz

1. Write down $\frac{d}{dx}(\sin kx)$, $\frac{d}{dx}(\cos kx)$ and $\frac{d}{dx}(\tan kx)$.
2. Differentiate $y=4\sin 2x+\cos 3x$.
3. Differentiate $y=\tan 5x$.
4. Find the exact gradient of $y=\sin x$ at $x=\frac{\pi}{4}$.
5. Show that $\frac{d}{dx}(\cos 2x)=-2\sin 2x$ by quoting the rule used.
6. For $y=\cos x$, find the values of $x$ in $[0,2\pi]$ where the gradient is positive.
7. Find the gradient of $y=\cos x$ at $x=\pi$.

```youtube
id: fwlOZfl0Ezc
title: Differentiation - Trig. functions sin(x), cos(x) and tan(x) : ExamSolutions Maths Revision
channel: ExamSolutions
```

## Self-check answers

1. $\frac{d}{dx}(\sin kx)=k\cos kx$; $\frac{d}{dx}(\cos kx)=-k\sin kx$; $\frac{d}{dx}(\tan kx)=k\sec^2 kx$ (1 mark each).
2. $\frac{dy}{dx}=8\cos 2x-3\sin 3x$ (M1 for each term, A1 for the signs).
3. $\frac{dy}{dx}=5\sec^2 5x$ (M1, A1).
4. $\frac{dy}{dx}=\cos x$; at $x=\frac{\pi}{4}$ the gradient is $\frac{\sqrt{2}}{2}$ (M1, A1).
5. Outer function cos, inner function $2x$ with derivative $2$; so $\frac{d}{dx}(\cos 2x)=-2\sin 2x$ by the chain rule (M1, A1).
6. $\frac{dy}{dx}=-\sin x>0$ when $\sin x<0$, which is $\pi<x<2\pi$ (M1, A1).
7. $\frac{dy}{dx}=-\sin x$; at $x=\pi$, $-\sin\pi=0$ (M1, A1).
