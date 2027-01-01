**Specification:** OCR A Level Mathematics A H240 — 1.09e Failure of iterative methods (Numerical methods).

## What you need to know

An iterative method ($x_{n+1}=g(x_n)$, or Newton–Raphson) only finds a root if the sequence of values settles down to it. Many rearrangements and starting values do not: the values may march away, spiral outwards, or cycle between two or more numbers. This note explains **why** an iteration converges or fails, how to test it, and what to do instead.

**Analogy:** a thermostat set correctly brings the room to the target temperature and holds it there (convergence). A badly tuned air conditioner overshoots: it cools the room too much, switches off, overheats, and swings further each cycle (divergence). And a stuck sensor can flip between "too hot" and "too cold" for ever without settling (a cycle).

### 1. Convergence of $x_{n+1}=g(x_n)$ near a root

Suppose $a$ is a root of $x=g(x)$ (so also a root of the original equation). Near $x=a$, the error $e_n=x_n-a$ behaves roughly like

$$e_{n+1}\approx g'(a)\,e_n,$$

because $g(a)=a$ and $g(x_n)-g(a)\approx g'(a)(x_n-a)$.

- If $|g'(a)|<1$, the error shrinks by the factor $|g'(a)|$ each step: the iteration **converges** (provided the starting value is close enough). The root is an **attracting** fixed point.
- If $|g'(a)|>1$, the error grows each step: the iteration **diverges** (unless $x_0=a$ exactly).
- If $|g'(a)|=1$, the linear test fails; convergence is slow or none (oscillation or divergence).

The size of $g'(a)$ also tells the shape:

- $0<g'(a)<1$: values approach the root from one side, **staircase** diagram, monotonic convergence.
- $-1<g'(a)<0$: values alternate above and below the root, **cobweb** diagram, oscillating convergence.
- $g'(a)>1$ or $g'(a)<-1$: values move away, diverging.

### 2. Testing an iteration for convergence (exam method)

1. Find the root $a$ (given or found) and write down $g(x)$ from the iteration.
2. Differentiate: find $g'(x)$.
3. Evaluate $g'(a)$ (use the given root value) and compare with $1$ and $-1$.
4. If $|g'(a)|<1$, state that the iteration converges near $a$ and say why (error decreases by a factor $|g'(a)|$ each step); if $|g'(a)|>1$, state it diverges.
5. The value of $g'(a)$ can also tell the type: positive gives a staircase, negative gives a cobweb.

**Note:** the test is local: convergence from a given start also needs the start close enough to the root. A large $|g'(x)|$ between the start and the root can send the sequence away even if the root itself attracts.

### 3. Choosing a rearrangement that works

A single equation $f(x)=0$ can be rearranged as $x=g(x)$ in many ways, and the choice decides success. To choose a good rearrangement:

- Aim for a form $g$ that changes slowly near the root: you want $g'(x)$ small in size, so $|g'(a)|<1$.
- Rearrange so the "main" variable appears through a slowly varying operation (a root, a logarithm, a division by a large number) rather than squaring.
- If one rearrangement diverges, try another (for example $x=\sqrt{x+1}$ converges for $x^2-x-1=0$, while $x=x^2-1$ diverges).
- Starting closer to the root also helps; use a sketch or change-of-sign bracket to choose $x_0$.

### 4. Newton–Raphson failures

Newton–Raphson usually converges quickly, but it can fail in these ways:

- **Zero derivative:** if $f'(x_n)=0$, the formula divides by zero. For example $f(x)=x^2$ with $x_0=0$: $f'(0)=0$, so the method fails immediately.
- **Starting value leads to a stationary point:** the next iterate can land where $f'=0$.
- **Cycling:** for $f(x)=x^3-2x+2$ with $x_0=0$: $f(0)=2$, $f'(0)=-2$, so $x_1=1$; then $f(1)=1$, $f'(1)=1$, so $x_2=0$. The sequence is $0,1,0,1,\ldots$ and never converges.
- **Poor starting value / small gradient:** if $f'(x_0)$ is small, the first step $\frac{f}{f'}$ is huge and the iterate can jump far away (possibly towards a different root).
- **Wrong root or extra root:** the method can converge to a different root from the one you wanted, or to a root of the rearranged equation that is not a root of the original if the rearrangement was not reversible.

To repair: pick a better starting value (near the desired root, not near a stationary point), check the sign of the gradient, use a rearrange-and-iterate form with $|g'(a)|<1$, or bracket the root and use bisection.

### 5. Cycles and oscillations

- A **cycle** is a set of values the iteration repeats for ever: for Newton–Raphson on $x^3-2x+2$, $0\to1\to0$.
- An iteration with $-1<g'(a)<0$ oscillates but the amplitude shrinks, so it still converges (cobweb).
- When $|g'(a)|>1$ and $g'(a)<0$, the oscillation grows: diverges.

To show a sequence cycles, evaluate the first few iterates until a value repeats. Once a value repeats, the whole sequence repeats from there and cannot converge.

## Key terms

| Term | Meaning |
| --- | --- |
| Convergence | Iterates approach a single limit (a root) |
| Divergence | Iterates grow or move away without limit |
| $g'(a)$ at the root | Gradient of $g$ at the fixed point; controls convergence: $|g'(a)|<1$ needed |
| Attracting fixed point | Fixed point with $|g'(a)|<1$: nearby sequences converge to it |
| Staircase convergence | Monotonic approach from one side ($0<g'(a)<1$) |
| Cobweb convergence | Oscillating approach from both sides ($-1<g'(a)<0$) |
| Cycle / 2-cycle | Sequence repeats a set of values and does not converge |
| Stationary point | Where $f'(x)=0$; Newton–Raphson denominator becomes zero |
| Local convergence | Convergence from a starting value close enough to the root |
| Rearrangement | Different form $x=g(x)$ of the same equation; affects convergence |
| Oscillation | Values alternate above and below the root |
| Overshoot | An iterate lands beyond the root, perhaps causing a jump or cycle |

## Worked examples

### Example 1: divergence of a simple iteration (3 marks)

The sequence defined by $x_{n+1}=2x_n$ with $x_0=1$ is used to solve an equation. Explain why the iteration does not converge, using $g'(x)$.

1. Here $g(x)=2x$, so $g'(x)=2$ for all $x$ (M1).
2. For any fixed point $a$, $|g'(a)|=2>1$ (M1), so the error grows by a factor of 2 each step: the values $1,2,4,8,\ldots$ diverge (A1).
3. (If $x_0=0$ were chosen, the sequence would stay at 0 for ever, but 0 is a fixed point of the rearranged equation, not a limit found from nearby starts.)

### Example 2: two rearrangements, one converges and one diverges (5 marks)

For $x^2-x-1=0$ the positive root is $a=\frac{1+\sqrt5}{2}\approx1.618$. Compare the iterations (i) $x_{n+1}=\sqrt{x_n+1}$ and (ii) $x_{n+1}=x_n^2-1$ with $x_0=1$.

1. (i) $g(x)=\sqrt{x+1}$, so $g'(x)=\frac{1}{2\sqrt{x+1}}$ (M1). At $a=1.618$, $g'(a)=\frac{1}{2\sqrt{2.618}}\approx0.309$ (M1).
2. $|0.309|<1$ (and $0<g'(a)<1$), so iteration (i) converges with a staircase pattern (A1). Values: $1,\ 1.41421,\ 1.55377,\ 1.59805,\ 1.61185,\ 1.61612,\ldots\to1.618$.
3. (ii) $g(x)=x^2-1$, so $g'(x)=2x$ and $g'(a)=3.236>1$ (M1). The iteration diverges: $1\to0\to-1\to0\to-1\ldots$ (cycle), and with $x_0=2$ it gives $2,3,8,63,\ldots$ (A1).
4. So the rearrangement matters: choose the form with $|g'(a)|<1$.

### Example 3: Newton–Raphson that cycles (4 marks)

Show that Newton–Raphson with $f(x)=x^3-2x+2$ and $x_0=0$ does not converge to the root.

1. $f'(x)=3x^2-2$ (M1).
2. $f(0)=2$, $f'(0)=-2$, so $x_1=0-\dfrac{2}{-2}=1$ (M1).
3. $f(1)=1$, $f'(1)=1$, so $x_2=1-\dfrac{1}{1}=0$ (A1).
4. The sequence is $0,1,0,1,\ldots$, a cycle: the values repeat, so no limit and no root is found. A different $x_0$ is needed (B1).

### Example 4: failure at a stationary point (2 marks)

Explain why Newton–Raphson fails for $f(x)=x^2$ with $x_0=0$.

1. $f'(x)=2x$, so $f'(0)=0$ (M1).
2. The formula involves dividing by $f'(x_0)=0$, which is undefined; the tangent at $x=0$ is horizontal and never cuts the $x$-axis (A1). (The root $x=0$ is exactly at the stationary point, where the method breaks down.)

## Exam technique and mark-scheme wording

- "Show that the iteration does not converge": evaluate $g'(a)$ and show its modulus exceeds 1, or show the sequence cycles or moves away by listing values. One mark is often for the derivative, one for the evaluation, one for the conclusion.
- "Explain why the sequence fails to converge to $\alpha$": a complete answer says what goes wrong: "$|g'(\alpha)|>1$, so errors increase" or "$f'(x_0)=0$ so the method divides by zero" or "the sequence alternates between 0 and 1". Do not accept "it gets bigger" without the condition/value.
- "Suggest a rearrangement of $f(x)=0$ that would converge": give the form and justify it: "$x=\sqrt{x+1}$ because $|g'(\alpha)|=\frac{1}{2\sqrt{\alpha+1}}<1$". A bare suggestion without the test may lose the explanation mark.
- "Give a reason why Newton–Raphson may not work": name one of zero gradient at the start or an iterate, cycling, a poor starting value, or convergence to the wrong root.
- For a "local convergence" question, mention that the starting value must be close enough as well as $|g'(a)|<1$.

## Common examiner mistakes

1. Saying "the iteration diverges because the numbers get larger" without linking this to $|g'(a)|>1$ (or without values).
2. Confusing a root of the equation with the limit: the limit of a converging iteration is the fixed point $a=g(a)$; a cycle has no limit.
3. Using $g'(x)$ at the starting value $x_0$ when the test needs $g'(a)$ at the root (though a rough start can be used to estimate).
4. Thinking $g'(a)>1$ and $g'(a)<-1$ behave the same: both diverge, but the type of divergence differs; $|g'(a)|<1$ is the condition for convergence.
5. Forgetting that a rearrangement that is not reversible can introduce extra fixed points that are not roots of the original equation.
6. In Newton–Raphson, forgetting to differentiate, or differentiating incorrectly (e.g. $f(x)=x^3-2x+2$ gives $f'(x)=3x^2-2$).
7. Stopping a divergence check after one step: divergence is a pattern of moving away or cycling; one wild step can still come back.
8. Claiming Newton–Raphson always converges for "nice" functions; it can cycle as in Example 3.

## Self-check quiz

1. State the condition on $g'(a)$ at a fixed point $a$ for the iteration $x_{n+1}=g(x_n)$ to converge locally.
2. What type of diagram is produced if $-1<g'(a)<0$ and the iteration converges?
3. For $x_{n+1}=x_n^2-1$, find $g'(x)$ and evaluate it at the positive root $a$ of $x^2-x-1=0$ (where $a\approx1.618$). What does this show?
4. Show that Newton–Raphson for $f(x)=x^3-2x+2$ with $x_0=0$ produces a 2-cycle.
5. Why does Newton–Raphson fail at $x_0=0$ for $f(x)=x^2$?
6. For $x^2-x-1=0$, explain why the rearrangement $x=\sqrt{x+1}$ gives convergence while $x=x^2-1$ does not (use $g'$).
7. An iteration is proposed for $f(x)=x^2-3=0$: $x_{n+1}=\frac{3}{x_n}$. Evaluate $|g'(\sqrt3)|$ and say whether it converges.

```youtube
id: hSZfys9_LoU
title: A-Level Maths: I2-05 Locating Roots: Failure of the x=g(x) Method
channel: TLMaths
```

## Self-check answers

1. $|g'(a)|<1$, with the starting value close enough to $a$ (B1 B1).
2. A cobweb diagram: the values alternate on either side of the root and spiral inwards (B1 B1).
3. $g'(x)=2x$ (M1), so $g'(a)=2(1.618)=3.236>1$ (M1): the iteration diverges locally (A1).
4. $f'(x)=3x^2-2$; $x_1=0-\frac{2}{-2}=1$ (M1); $x_2=1-\frac{1}{1}=0$ (M1 A1), so the sequence is $0,1,0,1,\ldots$, a 2-cycle (A1).
5. $f'(x)=2x$ gives $f'(0)=0$ (M1); the formula divides by zero / the tangent is horizontal (B1).
6. For $g(x)=\sqrt{x+1}$, $g'(a)=\frac{1}{2\sqrt{a+1}}=\frac{1}{2a}\approx0.309<1$ so it converges (M1); for $g(x)=x^2-1$, $g'(a)=2a\approx3.236>1$ so it diverges (M1 A1).
7. $g(x)=3/x$, $g'(x)=-3/x^2$ (M1); $g'(\sqrt3)=-1$ (A1); $|g'(\sqrt3)|=1$, so the test is inconclusive and the iteration does not converge: $x_0=1\to3\to1\to3\ldots$ is a 2-cycle (A1).
