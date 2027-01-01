**Specification:** OCR A Level Mathematics A H240 — 1.09c Simple iterative methods (Numerical methods).

## What you need to know

An **iterative method** finds a root of $f(x)=0$ by starting with a guess and repeatedly feeding the last answer back into a formula. Each answer is called an **iterate**; the process is called **iteration**. If the numbers settle down towards one value, the iteration **converges** to a root.

**Analogy:** estimating the cost of a job is often done by a feedback loop: you guess a price, ring a supplier for a quote based on that guess, use that quote as the new guess, and ring again. If each quote moves a little closer to the same figure, the guesses settle on the true cost; if each quote is wilder than the last, the loop diverges.

### 1. Rearranging $f(x)=0$ as $x=g(x)$

To use iteration, rewrite the equation $f(x)=0$ in the form

$$x = g(x),$$

where $g(x)$ is some expression in $x$. There are usually many ways to do this.

1. Move terms so that one side is $x$ alone (or $x$ appears only once).
2. Take roots, powers, logs or other inverses if needed. For example, $x^3+x-4=0$ gives $x^3=4-x$, so $x=\sqrt[3]{4-x}$.
3. Write down the **iteration formula** $x_{n+1}=g(x_n)$ with a starting value $x_0$ (the question usually gives it).
4. Any value $a$ satisfying $a=g(a)$ is a root of the original equation, provided the rearranging steps are reversible (no squaring that creates extra roots, no division by zero).

Example rearrangements of $x^2-3=0$: $x=\dfrac{3}{x}$; $x=\dfrac{1}{2}\left(x+\dfrac{3}{x}\right)$; $x=\sqrt{x^2+3-x}$... not all of them will converge. The choice of $g$ matters (see 1.09e).

### 2. Carrying out an iteration

1. Write down $x_0$.
2. Substitute into the formula to get $x_1$, then $x_1$ to get $x_2$, and so on.
3. Work to at least one more decimal place than the accuracy you need. Do **not** round intermediate values; store them in the calculator and write them to 5 or 6 d.p. on paper.
4. Keep going until consecutive values agree to the required accuracy (for example, to 3 d.p., both $x_n$ and $x_{n+1}$ round to the same 3 d.p. value).
5. State the root to that accuracy and check that the value satisfies the original equation.

**How many steps?** If the values have agreed to 3 d.p. for two steps running (and the digits are not close to a rounding boundary), give the answer. Write all the successive values clearly; exam marks are given for the correct values and the correctly rounded final answer.

### 3. Staircase and cobweb diagrams

Plot the curve $y=g(x)$ and the line $y=x$ on the same axes. A **fixed point** is where the curve meets the line; its $x$-coordinate solves $x=g(x)$, hence $f(x)=0$.

To draw the iteration:

1. Mark $x_0$ on the $x$-axis, go vertically to the curve $y=g(x)$ to get $x_1$ on the $y$-axis.
2. Move horizontally to the line $y=x$ (which copies $x_1$ across), then vertically to the curve again to get $x_2$.
3. Repeat. The path shows the behaviour of the iteration.

- **Staircase diagram:** the values climb (or step down) towards the root from one side, with no overshooting; this happens when the sequence approaches the root monotonically.
- **Cobweb diagram:** the values alternate on either side of the root and the path spirals inwards (or outwards); this happens when the values overshoot.
- If the path spirals outwards or marches away from the fixed point, the iteration diverges.

The type of convergence relates to the gradient of $g$ at the root: $0<g'(a)<1$ gives a staircase, $-1<g'(a)<0$ gives a cobweb, and $|g'(a)|>1$ gives divergence (seen in detail in 1.09e).

### 4. Convergence: what "settling down" means

If the sequence $x_0, x_1, x_2, \ldots$ converges to a limit $a$, then $a=g(a)$, so $a$ is a root. You can check a limit: take the limit of both sides of $x_{n+1}=g(x_n)$ to get $a=g(a)$, then solve for $a$.

Showing convergence in an exam answer usually means showing successive values approaching the same value and the differences shrinking, or showing that $|g'(a)|<1$ at the root.

### 5. Worked illustration: $x^3+x-4=0$ with $x=\sqrt[3]{4-x}$

Start at $x_0=1.5$.

| $n$ | $x_n$ |
| --- | --- |
| 0 | 1.5 |
| 1 | 1.357209 |
| 2 | 1.382572 |
| 3 | 1.378135 |
| 4 | 1.378913 |
| 5 | 1.378776 |
| 6 | 1.3788 |
| 7 | 1.378796 |
| 8 | 1.378797 |

The values settle to $1.3788$ (4 d.p.), so the root is $1.379$ to 3 d.p. The first iterate overshoots, and the later values alternate round the root: a cobweb pattern.

## Key terms

| Term | Meaning |
| --- | --- |
| Iteration | Repeatedly applying a formula $x_{n+1}=g(x_n)$ to improve an estimate |
| Iterate | One of the values $x_0, x_1, x_2, \ldots$ produced by the iteration |
| Fixed point | Value where $x=g(x)$; gives a root of the original equation |
| Convergence | The iterates approach a single limit |
| Divergence | The iterates move away or grow without limit |
| Staircase diagram | Cobweb-like path on $y=g(x)$ and $y=x$ that steps monotonically to the root |
| Cobweb diagram | Path that spirals inwards, alternating sides of the root |
| Rearrangement | Writing $f(x)=0$ as $x=g(x)$ |
| Starting value $x_0$ | First guess; must be near the root for convergence |
| Limit | Value the sequence approaches; satisfies $L=g(L)$ |
| Monotonic approach | Values increase or decrease towards the root without overshooting |
| Oscillating approach | Values alternate above and below the root |

## Worked examples

### Example 1: iteration with a cube root (6 marks)

$f(x)=x^3+x-4$. Show that $f(x)=0$ can be written as $x=\sqrt[3]{4-x}$, and use the iteration $x_{n+1}=\sqrt[3]{4-x_n}$, $x_0=1.5$, to find the root to 3 decimal places.

1. $x^3+x-4=0\Rightarrow x^3=4-x\Rightarrow x=\sqrt[3]{4-x}$ (M1 A1).
2. $x_1=1.357209$ (M1), $x_2=1.382572$ (A1).
3. Continue: $x_3=1.378135$, $x_4=1.378913$, $x_5=1.378776$, $x_6=1.3788$ (M1).
4. Values from $x_4$ onwards round to $1.379$ to 3 d.p., so the root is $1.379$ (A1). Check: $1.379^3+1.379-4\approx 0.001$.

### Example 2: the square-root iteration (5 marks)

Use the iteration $x_{n+1}=\dfrac{1}{2}\left(x_n+\dfrac{3}{x_n}\right)$ with $x_0=2$ to find $\sqrt3$ to 4 decimal places, and state the equation it solves.

1. The iteration solves $x=\dfrac{1}{2}\left(x+\dfrac{3}{x}\right)$, so $2x^2=x^2+3$, $x^2=3$ (M1): it solves $x^2-3=0$ (A1).
2. $x_1=\dfrac12\left(2+1.5\right)=1.75$; $x_2=\dfrac12\left(1.75+\dfrac{3}{1.75}\right)=1.732142857$ (M1).
3. $x_3=1.73205081$, $x_4=1.73205081$ (A1): they agree to 8 d.p.
4. Root $=1.7321$ to 4 d.p. (A1).

### Example 3: identifying a rearrangement (5 marks)

Show that $x^3-5x+1=0$ has a root near $x=0.2$, and use $x=\dfrac{x^3+1}{5}$ with $x_0=0.2$ to find the root to 3 d.p.

1. $f(0.2)=0.008-1+1=0.008>0$ and $f(0.3)=0.027-1.5+1=-0.473<0$, so a root lies in $(0.2,0.3)$ (M1 A1).
2. Rearranging $5x=x^3+1$ gives $x=\frac{x^3+1}{5}$ (M1).
3. $x_1=\frac{0.008+1}{5}=0.2016$; $x_2=0.201640\ldots$; the values quickly settle at $0.2016$ (M1).
4. Root $=0.202$ to 3 d.p. (A1). (Check: $0.202^3-5(0.202)+1\approx 0.0082-1.01+1\approx -0.0018$: small, consistent.)

### Example 4: explaining a diagram (2 marks)

The iteration $x_{n+1}=g(x_n)$ is illustrated by a cobweb diagram that spirals inwards to the point where $y=g(x)$ meets $y=x$. What does this tell you?

1. The iteration converges to the fixed point, which is the root of $x=g(x)$ (B1).
2. The spiralling shows the iterates alternate above and below the root while getting closer; the gradients at the root satisfy $-1<g'(a)<0$ (B1).

## Exam technique and mark-scheme wording

- "Show that the equation $f(x)=0$ can be written as $x=g(x)$": do the algebra in the direction that gets $x$ alone. One mark for a valid rearrangement, one for the given form. Start from the original equation, not from the printed answer.
- "Use the iteration with $x_0=\ldots$ to find the root to 3 d.p.": M1 for correct $x_1$ or first two values, A1 for continued correct values, A1 for the final answer rounded correctly. Write the values to 5 or 6 d.p. and do not round between steps.
- "Give a reason why the iteration converges": refer to the values approaching a limit, or to $|g'(a)|<1$. "It gets closer each time" alone is usually too vague for the reasoning mark unless supported by numbers or a gradient.
- If asked "explain how a cobweb/staircase diagram shows convergence", describe the path and say what it means about the iterates.
- To show a value is a root: substitute it into the original equation and show the result is (close to) zero, or show that $a=g(a)$.

## Common examiner mistakes

1. Rounding each iterate to 3 d.p. before substituting it into the next step; rounding error accumulates and can change the final digit.
2. Stopping too early: giving the answer after two values that do not yet agree to the required accuracy.
3. Giving too many figures ("1.378796") when asked for 3 d.p., or failing to round ("1.378" when 1.379 is right).
4. Using the wrong rearrangement or forgetting to state it: for example giving $x=\sqrt[3]{4-x}$ but then computing $\sqrt{4-x}$.
5. Writing the sequence without the starting value or first two iterates, so the method cannot be credited.
6. Assuming every rearrangement converges; many do not (see 1.09e).
7. Not checking the final answer in the original equation, or checking in the rearranged equation only.
8. Describing a staircase as a cobweb (or vice versa): a staircase does not overshoot; a cobweb alternates.

## Self-check quiz

1. Write $x^2-3=0$ in two different forms $x=g(x)$.
2. For $x_{n+1}=\sqrt[3]{4-x_n}$ with $x_0=1.5$, give $x_1$ and $x_2$ to 6 d.p.
3. The iteration above gives $x_5=1.378776$, $x_6=1.3788$. What is the root to 3 d.p.?
4. Explain what a fixed point of $x=g(x)$ tells you about the original equation.
5. Describe the difference between a staircase diagram and a cobweb diagram for a convergent iteration.
6. An iteration has $x_{n+1}=\frac{2x_n+3}{x_n+2}$. If the sequence converges to $L$, show that $L$ satisfies $L^2=3$.
7. $x_0=2$ and $x_{n+1}=\frac12\left(x_n+\frac{3}{x_n}\right)$. Why does the value 1.7320508 appear after a few steps?

```youtube
id: KYzK6da04Oo
title: A-Level Maths: I2-01 Locating Roots: Introducing the x=g(x) Method
channel: TLMaths
```

## Self-check answers

1. $x=\dfrac{3}{x}$ and $x=\dfrac12\left(x+\dfrac{3}{x}\right)$ (also $x=\sqrt{x^2-3}$? no; use $x^2=3\Rightarrow x=3/x$) (B1 each).
2. $x_1=1.357209$, $x_2=1.382572$ (M1 A1).
3. Both values round to $1.379$ to 3 d.p. (x-scale: 1.378776 → 1.379, 1.3788 → 1.379), so root $=1.379$ (B1).
4. If $a=g(a)$ then $a$ satisfies the rearranged equation and hence the original $f(x)=0$ (provided steps are reversible); the fixed point gives a root (B1 B1).
5. A staircase approaches the root from one side without overshooting (monotonic), while a cobweb alternates above and below the root and spirals in (B1 each).
6. If the sequence converges to $L$: $L=\dfrac{2L+3}{L+2}\Rightarrow L^2+2L=2L+3\Rightarrow L^2=3$ (M1 A1), so $L=\sqrt3$ for positive $L$ (B1).
7. The iteration solves $x^2=3$ (M1); it converges to the positive root $\sqrt3=1.7320508\ldots$ (A1).
