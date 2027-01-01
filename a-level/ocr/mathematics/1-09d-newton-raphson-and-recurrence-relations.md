**Specification:** OCR A Level Mathematics A H240 — 1.09d Newton-Raphson and recurrence relations (Numerical methods).

## What you need to know

**Newton–Raphson** is a fast numerical method for solving $f(x)=0$. It uses the **tangent** to the curve at a guess to produce a better guess: follow the tangent down to the $x$-axis, and where it cuts the axis becomes the next guess. Because a tangent follows the curve's slope, each step usually improves the estimate by many decimal places at once.

**Analogy:** Newton–Raphson is like a satnav that only knows the slope of the road under your wheels. "The hill goes down steeply this way", so you roll in that direction and stop where the ground levels off at the target line. If the slope is flat (gradient zero), the satnav has no direction and fails; if you start on the wrong hill, you may roll into a different valley.

### 1. The Newton–Raphson formula

For a root of $f(x)=0$, the iteration is

$$x_{n+1}=x_n-\frac{f(x_n)}{f'(x_n)}.$$

The **tangent** at $x_n$ has equation $y-f(x_n)=f'(x_n)(x-x_n)$; setting $y=0$ and solving for $x$ gives $x=x_n-\dfrac{f(x_n)}{f'(x_n)}$, the next iterate.

Conditions: $f'(x_n)\neq 0$ (the tangent must not be horizontal), the starting value must be reasonably close to the root, and $f$ must be differentiable at the iterates.

### 2. Method steps

1. Write $f(x)$ and check the equation is in the form $f(x)=0$.
2. Differentiate: find $f'(x)$.
3. Choose a starting value $x_0$ close to the root (use a sketch or a change-of-sign check).
4. Substitute into the formula to get $x_1$, then repeat.
5. Write each iterate to 6 or 7 d.p. (more than the accuracy you need) and do not round intermediate values.
6. Stop when consecutive iterates agree to the required family of decimal places (or better); state the root to that accuracy.
7. Check by substituting into the original equation.

**Convergence:** near the root, Newton–Raphson usually converges very fast (roughly the number of correct decimal places doubles each step). It can fail or converge slowly if $f'(x)$ is zero or very small near the root or start, or if the start is poor (see 1.09e).

### 3. Recurrence relations in general

Any rule of the form $x_{n+1}=g(x_n)$, together with a starting value $x_0$, defines a sequence by a **recurrence relation**. Newton–Raphson is a particular recurrence, with $g(x)=x-\dfrac{f(x)}{f'(x)}$.

If the sequence converges to a limit $L$, put $x_n\to L$ and $x_{n+1}\to L$ in the recurrence:

$$L=g(L).$$

Solve this equation for $L$ (choose the root consistent with the starting value and the iterates) to find the limit of the sequence.

- A sequence may converge, diverge or oscillate depending on $g$ and $x_0$.
- Some recurrences alternate between two values (a 2-cycle): then no limit exists.
- A recurrence can be given in a disguised form, for example a Newton–Raphson recurrence like $x_{n+1}=\dfrac{2x_n^3+1}{3x_n^2-1}$; to show it comes from Newton–Raphson, simplify $x-\frac{f(x)}{f'(x)}$.

### 4. Writing Newton–Raphson as a given recurrence

Example: show that the Newton–Raphson recurrence for $f(x)=x^3-x-1$ is $x_{n+1}=\dfrac{2x_n^3+1}{3x_n^2-1}$.

$$x_{n+1}=x_n-\frac{x_n^3-x_n-1}{3x_n^2-1}=\frac{x_n(3x_n^2-1)-x_n^3+x_n+1}{3x_n^2-1}=\frac{2x_n^3+1}{3x_n^2-1}.$$

Both forms give the same iterates; use whichever the question asks for.

## Key terms

| Term | Meaning |
| --- | --- |
| Newton–Raphson | Iteration $x_{n+1}=x_n-\frac{f(x_n)}{f'(x_n)}$ using tangents |
| Tangent | Straight line touching the curve with the same gradient |
| Recurrence relation | Rule giving each term from the previous one |
| Starting value $x_0$ | First guess; must be close to the root |
| Iterate | A value $x_n$ produced by the recurrence |
| Limit $L$ | Value the sequence approaches; satisfies $L=g(L)$ |
| Divergence | Sequence grows or moves away instead of settling |
| Convergence condition | $|g'(L)|<1$ near the root |
| Derivative | Gradient function $f'(x)$, needed in the formula |
| 2-cycle | The sequence alternates between two values and has no limit |
| Accuracy | Required number of decimal places or significant figures |
| Stationary point | Point where $f'(x)=0$; Newton–Raphson fails there |

## Worked examples

### Example 1: Newton–Raphson for a cube root (6 marks)

Use Newton–Raphson with $x_0=1.5$ to find the root of $x^3-2=0$ to 3 decimal places.

1. $f(x)=x^3-2$, $f'(x)=3x^2$ (B1).
2. $x_{n+1}=x_n-\dfrac{x_n^3-2}{3x_n^2}$ (M1).
3. $x_1=1.5-\dfrac{1.375}{6.75}=1.2962963$ (M1 A1).
4. $x_2=1.2609322$, $x_3=1.2599219$, $x_4=1.2599210$ (M1).
5. $x_3$ and $x_4$ both round to $1.260$ to 3 d.p., so the root is $1.260$ (A1).

### Example 2: Newton–Raphson for a cubic (6 marks)

$f(x)=x^3-x-1$. Starting at $x_0=1$, find the root to 3 decimal places.

1. $f'(x)=3x^2-1$ (B1).
2. $x_1=1-\dfrac{1-1-1}{3-1}=1-\dfrac{-1}{2}=1.5$ (M1).
3. $x_2=1.5-\dfrac{3.375-1.5-1}{6.75-1}=1.5-\dfrac{0.875}{5.75}=1.3478261$ (M1 A1).
4. $x_3=1.3252004$, $x_4=1.3247182$, $x_5=1.3247180$ (M1).
5. $x_4$ and $x_5$ agree to 6 d.p., so the root is $1.325$ to 3 d.p. (A1).

### Example 3: solving $x=\cos x$ in radians (5 marks)

Use Newton–Raphson with $x_0=0.75$ to solve $\cos x=x$, giving the root to 4 decimal places. Explain why radians must be used.

1. Let $f(x)=\cos x-x$, so $f'(x)=-\sin x-1$ (M1). The equation has the form $\cos x=x$; the root is a solution.
2. In calculus the derivative of $\cos x$ is $-\sin x$ only when $x$ is in radians (B1). So the calculator must be in radians.
3. $x_1=0.75-\dfrac{\cos 0.75-0.75}{-\sin 0.75-1}=0.75-\dfrac{0.731689-0.75}{-0.681639-1}=0.7391111$ (M1).
4. $x_2=0.7390851$, $x_3=0.7390851$ (A1): the values agree to 7 d.p.
5. The root is $0.7391$ to 4 d.p. (A1).

### Example 4: limit of a recurrence sequence (4 marks)

A sequence is defined by $x_{n+1}=\dfrac{x_n+6}{x_n+2}$ with $x_0=1$. The sequence converges. Find its limit $L$.

1. If the sequence converges, $L=\dfrac{L+6}{L+2}$ (M1).
2. Multiply out: $L(L+2)=L+6$, so $L^2+2L=L+6$, $L^2+L-6=0$ (M1).
3. Factorise: $(L+3)(L-2)=0$, so $L=2$ or $L=-3$ (A1). Since $x_0=1>0$ the iterates stay positive, so $L=2$ (A1).

**Check the numbers:** $x_1=\frac{1+6}{1+2}=\frac73=2.333\ldots$, $x_2=\frac{2.333+6}{2.333+2}=1.923\ldots$, approaching 2.

## Exam technique and mark-scheme wording

- "Use Newton–Raphson with $x_0=\ldots$ to find the root to 3 d.p.": M1 for $f'(x)$ (or correct formula), A1 for the first correct iterate, M1/A1 for further correct iterates, A1 for the correctly rounded final answer. Show $f'(x)$ explicitly; it earns a mark and prevents errors.
- "Show that the equation $x=g(x)$ is the Newton–Raphson recurrence for $f(x)=0$": start from $x-\frac{f(x)}{f'(x)}$ and simplify to the given form; do not go the other way unless you verify equality.
- "Use a recurrence to find the limit": always write $L=g(L)$ with the limit in both places, solve, and choose the value consistent with the iterates (state why: "since all iterates are positive").
- "Explain why the iteration may fail": name a concrete reason: $f'(x_n)=0$, or the start is at/near a stationary point, or the sequence cycles.
- Work in radians for any trigonometric function in Newton–Raphson; mention the mode if the question includes a trig function.
- Give iterates to more decimal places than the final accuracy and write enough of them to show convergence.

## Common examiner mistakes

1. Writing the formula with a plus sign: $x_n+\frac{f(x_n)}{f'(x_n)}$ instead of $x_n-\frac{f(x_n)}{f'(x_n)}$.
2. Using degrees for a trigonometric function in $f$ or $f'$; calculus derivatives of $\sin,\cos,\tan$ require radians.
3. Rounding iterates too early, e.g. using 1.30 instead of 1.2962963 to get $x_2$.
4. Forgetting to differentiate $f$: using $f$ itself in the denominator.
5. Choosing the wrong root of $L=g(L)$ when finding a limit: the limit must fit the iterates (positive start with positive iterates gives the positive limit).
6. Convergence: stopping after one iteration and claiming accuracy, or not checking whether the values settle.
7. Not showing the $x_0$ value or the first iterate; method marks need a visible formula and substitution.
8. For a recurrence given in the question, evaluating $g(x)$ with a wrong rearrangement, e.g. using $x_n=\frac{2x_n^3+1}{3x_n^2-1}$ without $n+1$.

## Self-check quiz

1. State the Newton–Raphson formula and the condition on $f'(x_n)$ for it to be valid.
2. For $f(x)=x^3-2$, write down $f'(x)$ and the Newton–Raphson recurrence.
3. With $x_0=1.5$ and $f(x)=x^3-2$, find $x_1$ to 6 d.p.
4. $f(x)=x^3-x-1$, $x_0=1$. Find $x_1$ and $x_2$, and state the root to 3 d.p. after further iterations.
5. A sequence $x_{n+1}=\frac{2x_n+3}{x_n+2}$ converges. Show that its limit satisfies $L^2=3$.
6. Why must a calculator be in radians when solving $\cos x=x$ by Newton–Raphson?
7. The Newton–Raphson recurrence for $f(x)=x^3-x-1$ can be written $\frac{2x_n^3+1}{3x_n^2-1}$. Show this agrees with $x-\frac{f(x)}{f'(x)}$.

```youtube
id: GNj985OdKZM
title: The Newton Raphson Method
channel: Maths Genie
```

## Self-check answers

1. $x_{n+1}=x_n-\dfrac{f(x_n)}{f'(x_n)}$ (B1); need $f'(x_n)\neq 0$ at every iterate (B1).
2. $f'(x)=3x^2$ (B1); $x_{n+1}=x_n-\dfrac{x_n^3-2}{3x_n^2}$ (B1).
3. $x_1=1.5-\dfrac{1.375}{6.75}=1.296296$ (M1 A1).
4. $x_1=1.5$ (M1); $x_2=1.347826$ (M1 A1); continuing: $x_3=1.325200$, $x_4=1.324718$, so root $=1.325$ to 3 d.p. (A1).
5. Limit $L$ satisfies $L=\dfrac{2L+3}{L+2}$ (M1); $L^2+2L=2L+3$, so $L^2=3$ (A1); $L=\sqrt3$ since iterates are positive (B1).
6. The derivative of $\cos x$ in calculus is $-\sin x$ only in radians; in degrees the derivative picks up a factor $\pi/180$ (B1), so using degrees gives the wrong recurrence and a wrong root (B1).
7. $x-\dfrac{x^3-x-1}{3x^2-1}=\dfrac{x(3x^2-1)-(x^3-x-1)}{3x^2-1}=\dfrac{3x^3-x-x^3+x+1}{3x^2-1}=\dfrac{2x^3+1}{3x^2-1}$ (M1 A1).
