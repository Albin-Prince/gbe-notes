**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, H1.

## What you need to know

A **hyperbolic function** is a function built from the exponential $e^x$ and its reciprocal $e^{-x}$. They behave a little like the trigonometric functions near $x=0$ (their values and derivatives match there), but instead of going round and round like a wave, they grow away to infinity. They are the natural functions for hanging chains, hanging cables and the slip curves of belt drives.

**Analogy:** sine and cosine come from a point moving round a circle, so they repeat for ever. Hyperbolic sine and cosine come from a point moving along a hyperbola, so they shoot off to infinity and never come back.

### 1. The three basic definitions

$$\sinh x=\frac{e^x-e^{-x}}{2},\qquad \cosh x=\frac{e^x+e^{-x}}{2},\qquad \tanh x=\frac{\sinh x}{\cosh x}.$$

Read $\sinh x$ as "shine x" (hyperbolic sine), $\cosh x$ as "cosh x", $\tanh x$ as "tanch x". Each is defined for every real $x$.

The third definition simplifies to a single fraction. Multiply top and bottom by $e^x$:

$$\tanh x=\frac{e^x-e^{-x}}{e^x+e^{-x}}=\frac{e^{2x}-1}{e^{2x}+1}.$$

### 2. The three reciprocal functions

$$\operatorname{sech}x=\frac{1}{\cosh x},\qquad \operatorname{cosech}x=\frac{1}{\sinh x},\qquad \coth x=\frac{\cosh x}{\sinh x}=\frac{1}{\tanh x}.$$

They are defined only where the bottom is not zero. Since $\cosh x\ge1$ for every $x$, $\operatorname{sech}x$ is defined for all $x$. Since $\sinh x=0$ only at $x=0$, both $\operatorname{cosech}x$ and $\coth x$ have $x\ne0$ in their domain.

### 3. Domains, ranges and symmetry

| Function | Domain | Range | Symmetry | Key features |
| --- | --- | --- | --- | --- |
| $\sinh x$ | $\mathbb{R}$ | $\mathbb{R}$ | odd, $\sinh(-x)=-\sinh x$ | passes through $(0,0)$; increases for ever |
| $\cosh x$ | $\mathbb{R}$ | $[1,\infty)$ | even, $\cosh(-x)=\cosh x$ | minimum $1$ at $(0,1)$ |
| $\tanh x$ | $\mathbb{R}$ | $(-1,1)$ | odd | asymptotes $y=1$ as $x\to\infty$, $y=-1$ as $x\to-\infty$ |
| $\operatorname{sech}x$ | $\mathbb{R}$ | $(0,1]$ | even | maximum $1$ at $(0,1)$; asymptote $y=0$ |
| $\operatorname{cosech}x$ | $x\ne0$ | $y\ne0$ | odd | asymptotes $x=0$ and $y=0$ |
| $\coth x$ | $x\ne0$ | $(-\infty,-1)\cup(1,\infty)$ | odd | asymptotes $x=0$, $y=1$ and $y=-1$ |

Notice that $0$ and $1$ are never reached on some curves. The round bracket in $(0,1]$ for $\operatorname{sech}x$ says that $0$ is not a value: $\operatorname{sech}x\to0$ as $x\to\pm\infty$ but $\operatorname{sech}x>0$ for every $x$.

### 4. How to sketch the six graphs

1. For $\sinh x$, mark $(0,0)$. The curve leaves the origin with gradient $1$ (like $y=x$) and then rises rapidly; for $x<0$ it is the mirror image in the $y$-axis.
2. For $\cosh x$, mark the minimum $(0,1)$. The curve is U-shaped and symmetric about the $y$-axis; near $x=0$ it is very flat (it looks like $1+x^2/2$), then rises steeply on both sides.
3. For $\tanh x$, mark $(0,0)$, draw the two dashed horizontal asymptotes $y=1$ and $y=-1$, and join the origin to them with an S-shape. The gradient at $x=0$ is $1$.
4. For $\operatorname{sech}x$, start at the top point $(0,1)$ and draw a bell shape that is even and has the $x$-axis as the asymptote on both sides. It never touches the $x$-axis.
5. For $\operatorname{cosech}x$, draw the dashed axes $x=0$ and $y=0$. For $x>0$ the curve falls from $+\infty$ close to the $y$-axis towards the $x$-axis; for $x<0$ it is the mirror image through the origin, below the $x$-axis.
6. For $\coth x$, draw the dashed lines $x=0$, $y=1$ and $y=-1$. For $x>0$ the curve falls from $+\infty$ at the $y$-axis down to the asymptote $y=1$; for $x<0$ it lies below $y=-1$.

### 5. The hyperbolic identities

These come straight from the definitions by expanding brackets (see Example 4 for one):

$$\cosh^2x-\sinh^2x=1,$$

$$1-\tanh^2x=\operatorname{sech}^2x,\qquad \coth^2x-1=\operatorname{cosech}^2x,$$

$$\sinh 2x=2\sinh x\cosh x,\qquad \cosh 2x=\cosh^2x+\sinh^2x=2\cosh^2x-1=1+2\sinh^2x.$$

**Osborn's rule:** take the matching trigonometric identity and change the sign of every term that contains a product of two hyperbolic sines. For example $\cos^2+\sin^2=1$ gives $\cosh^2-\sinh^2=1$, and $1+\tan^2=\sec^2$ gives $1-\tanh^2=\operatorname{sech}^2$.

### 6. Solving equations with hyperbolic functions

1. Replace each hyperbolic function with its definition in terms of $e^x$ (or use the identity if that gives a quadratic in $\sinh x$ or $\cosh x$).
2. Multiply through by a power of $e^x$ to clear the negative powers.
3. Let $y=e^x$. Nearly every equation becomes a quadratic in $y$.
4. Solve for $y$ and keep only positive roots, because $e^x>0$.
5. Take logs: $x=\ln y$.
6. Check every answer against the range of the function. For example $\cosh x=\frac12$ has no solution, because $\cosh x\ge1$.

## Key terms

| Term | Meaning |
| --- | --- |
| Hyperbolic sine | $\sinh x=\frac{e^x-e^{-x}}{2}$, odd, defined for all real $x$ |
| Hyperbolic cosine | $\cosh x=\frac{e^x+e^{-x}}{2}$, even, minimum value $1$ at $x=0$ |
| Hyperbolic tangent | $\tanh x=\frac{\sinh x}{\cosh x}$, range $(-1,1)$ |
| Reciprocal hyperbolic functions | $\operatorname{sech}x=\frac{1}{\cosh x}$, $\operatorname{cosech}x=\frac{1}{\sinh x}$, $\coth x=\frac{\cosh x}{\sinh x}$ |
| Domain | The set of values the input $x$ may take |
| Range | The set of values the output may take |
| Odd function | $f(-x)=-f(x)$ for all $x$; its graph has half-turn symmetry about the origin |
| Even function | $f(-x)=f(x)$ for all $x$; its graph is symmetric in the $y$-axis |
| Asymptote | A line the curve approaches but never reaches |
| Hyperbolic identity | An equation true for all $x$, such as $\cosh^2x-\sinh^2x=1$ |
| Osborn's rule | Convert a trig identity by changing the sign of each product of two $\sinh$ terms |
| Exponential substitution | Writing $y=e^x$ to turn a hyperbolic equation into a quadratic |

## Worked examples

### Example 1: solve an equation exactly (5 marks)

Solve $\cosh x=2$, giving exact answers.

1. Definition: $\frac{e^x+e^{-x}}{2}=2$, so $e^x+e^{-x}=4$. (M1)
2. Put $y=e^x$: $y+\frac1y=4$, so $y^2-4y+1=0$. (M1)
3. Quadratic formula: $y=\frac{4\pm\sqrt{16-4}}{2}=2\pm\sqrt3$. Both roots are positive. (A1)
4. So $e^x=2\pm\sqrt3$ and $x=\ln(2\pm\sqrt3)$. (A1)
5. Since $(2+\sqrt3)(2-\sqrt3)=1$, $\ln(2-\sqrt3)=-\ln(2+\sqrt3)$, so the answers are $x=\pm\ln(2+\sqrt3)\approx\pm1.32$ to 3 s.f. (A1)

### Example 2: range and sketch of a sech curve (4 marks)

Sketch $y=4-3\operatorname{sech}x$ for all real $x$, stating the range and any asymptotes.

1. Start from $\operatorname{sech}x$: it is even, has maximum $1$ at $x=0$, and $0<\operatorname{sech}x\le1$. (B1)
2. Multiply by $-3$: $-3\le-3\operatorname{sech}x<0$. (M1)
3. Add $4$: the range is $[1,4)$. The minimum $1$ occurs at $(0,1)$; the value $4$ is approached but not reached, so $y=4$ is an asymptote. (A1)
4. The curve is even and bell-shaped upside down, maximum at the origin, tending up to the dashed line $y=4$ on both sides. (A1)

### Example 3: solve a tanh equation (3 marks)

Solve $\tanh x=\frac13$, giving $x$ as a natural logarithm.

1. Use $\tanh x=\frac{e^{2x}-1}{e^{2x}+1}=\frac13$. (M1)
2. Cross-multiply: $3e^{2x}-3=e^{2x}+1$, so $2e^{2x}=4$ and $e^{2x}=2$. (A1)
3. Hence $2x=\ln2$ and $x=\frac12\ln2\approx0.347$. (A1)

### Example 4: prove an identity (3 marks)

Show that $\cosh^2x-\sinh^2x=1$.

1. Write $\cosh^2x-\sinh^2x=\frac{(e^x+e^{-x})^2-(e^x-e^{-x})^2}{4}$. (M1)
2. Expand: the numerators are $(e^{2x}+2+e^{-2x})$ and $(e^{2x}-2+e^{-2x})$. Subtracting gives $4$. (M1)
3. So the fraction is $\frac44=1$, as required. (A1)

### Example 5: solve a mixed equation (5 marks)

Solve $\cosh x-2\sinh x=3$, giving the exact solution.

1. Definitions: $\frac{e^x+e^{-x}}{2}-2\cdot\frac{e^x-e^{-x}}{2}=3$, so $\frac{-e^x+3e^{-x}}{2}=3$. (M1)
2. Multiply by $2e^x$: $-e^{2x}+3=6e^x$, so $e^{2x}+6e^x-3=0$. (M1, A1)
3. With $y=e^x$: $y=\frac{-6\pm\sqrt{36+12}}{2}=-3\pm2\sqrt3$. (M1)
4. Since $y>0$ and $2\sqrt3-3\approx0.464>0$, keep $e^x=2\sqrt3-3$. (A1)
5. So $x=\ln(2\sqrt3-3)\approx-0.768$ to 3 s.f. There is one solution, because $\cosh x-2\sinh x$ is one-to-one (its derivative $\sinh x-2\cosh x$ is always negative).

## Exam technique and mark-scheme wording

- **"State"** the range: no working is needed, but the bracket type is marked. Write $[1,\infty)$ or $(-\infty,-1)\cup(1,\infty)$, not $x\ge1$.
- **"Sketch"** the curve: the mark scheme wants the correct shape, the correct position of the key point (such as $(0,1)$ for $\cosh x$), and the asymptotes drawn as dashed lines and labelled. A sketch must be a smooth curve, not a few joined points.
- **"Solve"**: AQA awards M1 for using the definition or the correct identity, M1 for a correct quadratic in $e^x$, then A marks for both roots and both values of $x$. Answers in exact form ($\ln(2+\sqrt3)$) are expected unless the question says "to 3 s.f.".
- **"Show that"**: start from the left-hand side and reach the given expression; do not work from both ends at once.
- When an answer involves $\ln$, simplify by using $\ln\frac{1}{k}=-\ln k$, and say that you have done so.
- **Do not accept** a negative value of $e^x$ as a root. "All roots rejected" cases earn marks only when the rejection is explained (for example "$\cosh x\ge1$, so $\cosh x=\frac12$ has no solution").
- AO2 marks often come from range or symmetry reasoning; write one sentence saying which feature of the basic function gives the answer.

## Common examiner mistakes

1. Writing $\operatorname{cosech}x$ is defined for all real $x$. It is not: $\sinh0=0$, so the domain is $x\ne0$.
2. Writing the range of $\cosh x$ as $(1,\infty)$ or $[1,\infty]$. The minimum value $1$ is included, so the range is $[1,\infty)$.
3. Treating $\operatorname{sech}x$ as reaching $0$. The range is $(0,1]$: $\operatorname{sech}x\to0$ as $x\to\pm\infty$ but it is never $0$.
4. Writing $\cosh(-x)=-\cosh x$. $\cosh$ is even; only $\sinh$, $\tanh$, $\operatorname{cosech}$ and $\coth$ are odd.
5. Sign slips in Osborn's rule, for example writing $\cosh^2x+\sinh^2x=1$. It is a minus: $\cosh^2x-\sinh^2x=1$.
6. Forgetting that $e^x>0$, so a quadratic such as $e^{2x}+e^x-2=0$ gives only $e^x=1$ (not $e^x=-2$).
7. Solving $\cosh x=\frac12$ and giving a real answer. Since $\cosh x\ge1$ for real $x$, there is no solution.
8. Drawing $y=\tanh x$ without its asymptotes, or drawing it crossing $y=\pm1$. The range is $(-1,1)$: the curve never touches the lines $y=\pm1$.

## Self-check quiz

1. State the range of $f(x)=4-3\operatorname{sech}x$.
2. State the domain and range of $\operatorname{cosech}x$.
3. Solve $\cosh x=\frac53$, giving exact answers.
4. Solve $\sinh x=2$, giving an exact answer and its value to 3 s.f.
5. Given $\sinh x=\frac34$ and $x>0$, find the exact values of $\cosh x$ and $\tanh x$.
6. Show that $\tanh x=\frac{e^{2x}-1}{e^{2x}+1}$.
7. State the range of $g(x)=2\tanh x+3$.
8. Prove that $\cosh 2x=2\cosh^2x-1$.

```youtube
id: yMzb-hvjZW4
title: A-Level Further Maths H1-01 Hyperbolic Functions: Introduction
channel: TLMaths
```

```youtube
id: npnMPUIdaEU
title: A-Level Further Maths H1-03 Hyperbolic Functions: Sketching y=cosh(x)
channel: TLMaths
```

## Self-check answers

1. $\operatorname{sech}x\in(0,1]$, so $-3\operatorname{sech}x\in[-3,0)$ and the range is $[1,4)$. (B1, B1)
2. Domain $x\ne0$; range $y\ne0$, that is $(-\infty,0)\cup(0,\infty)$. (B1, B1)
3. $e^x+e^{-x}=\frac{10}{3}$. With $y=e^x$: $y^2-\frac{10}{3}y+1=0$, $3y^2-10y+3=0$, $(3y-1)(y-3)=0$, so $y=3$ or $y=\frac13$. Hence $x=\pm\ln3$. (M1, A1, A1)
4. $e^x-e^{-x}=4$, so with $y=e^x$, $y^2-4y-1=0$ and $y=2\pm\sqrt5$. Only $2+\sqrt5>0$, so $x=\ln(2+\sqrt5)\approx1.44$ to 3 s.f. (M1, A1, A1)
5. $\cosh^2x=1+\sinh^2x=1+\frac{9}{16}=\frac{25}{16}$. Since $\cosh x>0$, $\cosh x=\frac54$. Then $\tanh x=\frac{\sinh x}{\cosh x}=\frac{3/4}{5/4}=\frac35$. (M1, A1, A1)
6. $\tanh x=\frac{\sinh x}{\cosh x}=\frac{(e^x-e^{-x})/2}{(e^x+e^{-x})/2}=\frac{e^x-e^{-x}}{e^x+e^{-x}}$. Multiplying top and bottom by $e^x$ gives $\frac{e^{2x}-1}{e^{2x}+1}$. (M1, M1, A1)
7. $\tanh x\in(-1,1)$, so $2\tanh x\in(-2,2)$ and $g(x)\in(1,5)$. (M1, A1)
8. $\cosh^2x=\frac{(e^x+e^{-x})^2}{4}$, so $2\cosh^2x-1=\frac{e^{2x}+2+e^{-2x}}{2}-1=\frac{e^{2x}+e^{-2x}}{2}=\cosh 2x$. (M1, M1, A1)
