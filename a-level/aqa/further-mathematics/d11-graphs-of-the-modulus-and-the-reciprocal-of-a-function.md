**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, D11.

## What you need to know

**Analogy:** the graph of $f(x)$ is a mountain range with a lake at sea level. Drawing $|f(x)|$ lifts everything below sea level up by reflection, and drawing $1/f(x)$ turns deep valleys into high peaks and mountain tops into valleys, with the shoreline ($f(x)=0$) becoming cliffs you cannot cross.

### 1. The three related graphs

You are given the graph of $y=f(x)$ and asked to sketch a graph built from it. Learn the rule for each one.

1. **$y=|f(x)|$**: keep every part of the graph that is above or on the $x$-axis, and reflect every part that is below the $x$-axis in the $x$-axis. A point $(a,b)$ with $b<0$ becomes $(a,-b)$.
   - A root of $f$ where the curve crosses the axis becomes a **sharp corner** (a V) on the axis.
   - A root where the curve just touches the axis stays as it is.
   - Horizontal asymptotes that were at $y=-k$ become asymptotes at $y=k$.
2. **$y=f(|x|)$**: keep the part for $x\ge 0$ and reflect it in the $y$-axis; the part for $x<0$ is replaced. The result is always **even** ($f(|-x|)=f(|x|)$), so it is symmetric about the $y$-axis. The point where the retained right-hand part meets the axis sits on the axis (often a corner).
3. **$y=\dfrac{1}{f(x)}$**: build it from the key features of $f$:
   - Every value of $x$ with $f(x)=0$ gives a **vertical asymptote** (the graph shoots to $\pm\infty$ on at least one side).
   - Every horizontal asymptote $y=k$ with $k\ne 0$ of the graph of $f$ gives a horizontal asymptote $y=\dfrac{1}{k}$ of $1/f$. Where $f(x)\to\pm\infty$ (for example at a vertical asymptote of $f$), the reciprocal tends to $0$, so $y=0$ becomes an asymptote.
   - A **local maximum** of $f$ at $(a,M)$, with $M\ne 0$, becomes a **local minimum** of $1/f$ at $\left(a,\dfrac{1}{M}\right)$. A local minimum becomes a local maximum. Division reverses the order of positive sizes.
   - The sign never changes: if $f(x)>0$ then $\frac{1}{f(x)}>0$; if $f(x)<0$ then $\frac{1}{f(x)}<0$. So each branch of $1/f$ stays on the same side of the $x$-axis as the branch of $f$ it came from.

### 2. Where the graphs of $f$ and $1/f$ meet

$\dfrac{1}{f(x)}=f(x)$ means $f(x)^2=1$, so $f(x)=1$ or $f(x)=-1$.

- Where the graph of $f$ crosses or touches the line $y=1$, the graph of $1/f$ passes through the same point of $y=1$.
- Where $f(x)=-1$, the graph of $1/f$ passes through the same point of the line $y=-1$ (the line is $y=f(x)$ reflected in the $x$-axis).
- This gives easy check points: the curve and its reciprocal always intersect on the lines $y=1$ and $y=-1$.

### 3. Numbered method for sketching $y=\dfrac{1}{f(x)}$

1. Mark every $x$-intercept of $f$: these become vertical asymptotes, dashed.
2. Mark every horizontal asymptote $y=k$ ($k\ne0$) of $f$: draw $y=\frac1k$. If $f$ has a vertical asymptote, $y=0$ is an asymptote of $1/f$.
3. Mark the turning points of $f$ at $(a,M)$: plot $\left(a,\frac1M\right)$, swapping maxima and minima (keep $M\ne0$).
4. Split the $x$-axis at the vertical asymptotes. On each interval, $1/f$ has the same sign as $f$, goes to $\pm\infty$ at the asymptote ends, and tends to the horizontal asymptote at the far ends.
5. Join the marked points with smooth curves that never cross a vertical asymptote, and label each asymptote, intercept and turning point.

### 4. Method for sketching $y=|f(x)|$ and $y=f(|x|)$

1. For $|f(x)|$: keep the above-axis part; reflect the below-axis part up; make each crossing of the $x$-axis a sharp V; relabel any negative horizontal asymptote as positive.
2. For $f(|x|)$: wipe everything left of the $y$-axis; copy the right-hand part across the $y$-axis as its mirror image; check the shape at $x=0$ (usually a corner or a flat top).

### 5. From a formula: checking with points

When $f$ is given by a formula, always compute a few points to confirm the sketch.

- For $y=\lvert f(x)\rvert$, the points where the graph touches the $x$-axis come from solving $f(x)=0$; between roots, $\lvert f\rvert=-f$.
- For $y=f(\lvert x\rvert)$, evaluate at $x=1$ and $x=-1$: the values are equal, and the point $(1,f(1))$ and its mirror $(-1,f(1))$ both lie on the graph. At $x=0$ the value is $f(0)$.
- For $y=\frac{1}{f(x)}$, the sign of each branch comes from the sign of $f$ on that interval; a quick test point on each branch fixes which side of the axis and which side of the horizontal asymptote the curve lies.

## Key terms

| Term | Meaning |
| --- | --- |
| Modulus function | $\lvert x\rvert$, the non-negative size of $x$; $\lvert f(x)\rvert$ makes every output non-negative |
| Reflection in the $x$-axis | Map $(x,y)\mapsto(x,-y)$; used to build $\lvert f(x)\rvert$ from the negative part |
| Even function | A function with $f(-x)=f(x)$ for all $x$; its graph is symmetric about the $y$-axis |
| Reciprocal function $\frac{1}{f(x)}$ | The function obtained by dividing $1$ by the output of $f$ |
| Vertical asymptote | A line $x=a$ the curve approaches without meeting; for $1/f$ these occur where $f(a)=0$ |
| Horizontal asymptote | A line $y=k$ the curve approaches as $x\to\pm\infty$ or as the curve runs to infinity |
| Turning point | A local maximum or local minimum of a graph |
| Sharp corner | A point where two parts of a curve meet at a point (not smooth), created at a root when reflecting |
| Sign of a function | Whether the output is positive or negative; unchanged by taking the reciprocal |
| Asymptote behaviour | The limit the curve reaches: $\pm\infty$, or a finite value $k$ |
| One-to-one | A function whose graph passes the horizontal-line test; used when finding ranges and inverses |

## Worked examples

### Example 1: sketching $\lvert f(x)\rvert$ (3 marks)

The curve $y=f(x)=x^2-2x-3$ is a valley with roots at $x=-1$ and $x=3$ and minimum at $(1,-4)$. Sketch $y=\lvert f(x)\rvert$ and state the coordinates of the minimum of the new graph.

1. Factorise: $f(x)=(x+1)(x-3)$, so the curve is below the $x$-axis between $x=-1$ and $x=3$, and above outside it (M1).
2. Reflect the part between $-1$ and $3$ in the $x$-axis: the minimum $(1,-4)$ becomes $(1,4)$. Keep the arms for $x<-1$ and $x>3$ unchanged (M1, A1).
3. At $x=-1$ and $x=3$ the graph has sharp corners on the $x$-axis. The minimum of $\lvert f(x)\rvert$ is $(1,4)$ (A1).

Check: $\lvert f(1)\rvert=\lvert 1-2-3\rvert=4$.

### Example 2: sketching $y=\dfrac{1}{f(x)}$ (4 marks)

For $f(x)=x^2-4$, sketch $y=\dfrac{1}{f(x)}$ showing asymptotes, the turning point and the intersections with the graph of $y=f(x)$.

1. Roots: $x^2-4=0$ gives $x=\pm2$, so the vertical asymptotes are $x=-2$ and $x=2$ (B1).
2. Minimum of $f$ is at $(0,-4)$, so $1/f$ has a local maximum at $\left(0,-\frac14\right)$ (M1, A1). Check: $\frac{1}{0^2-4}=-\frac14$.
3. As $x\to\pm\infty$, $f(x)\to+\infty$, so $\frac{1}{f(x)}\to0$: the $x$-axis ($y=0$) is an asymptote. For $\lvert x\rvert<2$ we have $f<0$, so $1/f<0$ there: the middle branch lies below the axis with top $\left(0,-\frac14\right)$ and drops to $-\infty$ beside each asymptote. For $\lvert x\rvert>2$, $f>0$, so $1/f>0$: two outer branches come down from $+\infty$ towards $0$ (M1, A1).
4. Intersections: $f(x)=\pm1$. From $x^2-4=1$, $x=\pm\sqrt5$ and $y=1$; from $x^2-4=-1$, $x=\pm\sqrt3$ and $y=-1$. Plot $(\pm\sqrt5,1)$ and $(\pm\sqrt3,-1)$ (A1).

Sketch: dashed lines at $x=\pm2$; middle branch below the axis, outer branches above; label all five points.

### Example 3: reciprocal from a description of $f$ (3 marks)

The graph of $y=f(x)$ has a maximum at $(1,4)$, crosses the $x$-axis at $x=0$ and $x=2$, and $f(x)\to0$ as $x\to\pm\infty$, with $f(x)>0$ for $0<x<2$ and $f(x)<0$ outside. Sketch $y=\dfrac{1}{f(x)}$.

1. $f(x)=0$ at $x=0$ and $x=2$, so $x=0$ and $x=2$ are vertical asymptotes (B1).
2. The maximum $(1,4)$ of $f$ becomes a local minimum $\left(1,\frac14\right)$ of $1/f$ (M1, A1).
3. Sign: for $0<x<2$, $f>0$ so $1/f>0$: the middle branch sits above the axis with minimum $\left(1,\frac14\right)$ and rises to $+\infty$ at both asymptotes.
4. For $x<0$ and $x>2$, $f<0$ so $1/f<0$: those branches are negative and go to $-\infty$ beside the asymptotes. As $x\to\pm\infty$, $f\to0$ through negative values, so $\frac{1}{f}\to-\infty$: the outer branches fall without bound and do not approach $y=0$.
5. Label asymptotes $x=0$, $x=2$ and the minimum $\left(1,\frac14\right)$.

### Example 4: $\lvert f(x)\rvert$ and $f(\lvert x\rvert)$ compared (4 marks)

The line $y=f(x)=2x-1$ passes through $(0,-1)$ and $(\frac12,0)$. Sketch $y=\lvert f(x)\rvert$ and $y=f(\lvert x\rvert)$ on separate axes.

1. $\lvert f(x)\rvert=\lvert2x-1\rvert$. For $x\ge\frac12$, $2x-1\ge0$ so the graph is unchanged; for $x<\frac12$ it is $1-2x$, the reflection of the line in the $x$-axis. The result is a V with its corner at $(\frac12,0)$ and arms $y=2x-1$ (right) and $y=1-2x$ (left) (M1, A1).
2. Check points: $\lvert f(0)\rvert=1$ and $\lvert f(-1)\rvert=3$; both on the left arm (A1).
3. $f(\lvert x\rvert)=2\lvert x\rvert-1$. For $x\ge0$ this is the original line; reflect that right-hand part in the $y$-axis. The graph is a V with its corner at $(0,-1)$, arms $y=2x-1$ to the right and $y=-2x-1$ to the left, crossing the axis at $(\pm\frac12,0)$ (M1, A1).
4. The two graphs differ: $\lvert f\rvert$ has its corner on the axis at $(\frac12,0)$ and is not even; $f(\lvert x\rvert)$ is symmetric about the $y$-axis with its corner at $(0,-1)$.

## Exam technique and mark-scheme wording

- "Sketch" means: show the **shape**, the asymptotes (as dashed lines with equations), the intercepts with coordinates, and any turning points with coordinates. A tidy freehand curve with these labels is enough; plotted points are not needed.
- In $f(|x|)$ questions, the command "show that the resulting curve is even" needs the reason "$x$ appears only as $\lvert x\rvert$, so $f(\lvert-x\rvert)=f(\lvert x\rvert)$" (B1).
- For $y=\lvert f(x)\rvert$, examiners award the reflection mark only if the negative part is reflected, not deleted, and the positive part is left alone. Keeping the part below the axis loses the A1.
- For $y=1/f(x)$, method marks come from correct asymptotes (roots of $f$) and correct turning points $\left(a,\frac1M\right)$. Accuracy marks come from the correct side of the axis and the correct end behaviour.
- For "state the equations of the asymptotes", give the full equations: $x=2$, not $2$, and $y=0$, not $0$.
- For intersections of $f$ and $1/f$, quote the line $y=\pm1$ and solve $f(x)=\pm1$; show $\left(0,-\frac14\right)$-style values exactly or to 3 significant figures as asked.
- AO2 questions ask you to "explain" or "justify" a feature: say what $\lvert f\rvert$ does to sign (non-negative) and what $1/f$ does to size (big becomes small, small becomes big), with the direction of the change.

## Common examiner mistakes

1. **Deleting the negative part for $\lvert f(x)\rvert$ instead of reflecting it.** Correct: keep the above-axis part and reflect the below-axis part in the $x$-axis.
2. **Drawing $1/f$ crossing a vertical asymptote.** Correct: the curve runs to $\pm\infty$ on each side and never crosses $x=a$ where $f(a)=0$.
3. **Forgetting that $y=0$ becomes an asymptote.** If $f$ has a horizontal asymptote $y=k\ne0$, then $1/f$ has $y=1/k$; if $f$ has a vertical asymptote, $1/f$ has $y=0$. There is no $y=0$ asymptote where $f\to\infty$ only at a vertical asymptote; state where it applies.
4. **Keeping maxima as maxima of $1/f$.** Correct: a maximum $(a,M)$ of $f$ gives a minimum $\left(a,\frac1M\right)$ of $1/f$, and a minimum gives a maximum.
5. **Getting the sign wrong.** Correct: $1/f$ has the same sign as $f$ on every interval between roots.
6. **For $\lvert f(x)\rvert$: giving the minimum as $(1,-4)$.** The modulus makes it $(1,4)$; check $y\ge0$ for every point.
7. **For $f(\lvert x\rvert)$: writing $f(|x|)=|f(x)|$.** They are different: $f(|x|)$ replaces $x$ by $\lvert x\rvert$ (and is even), while $\lvert f(x)\rvert$ replaces the output by its modulus.
8. **Missing the sharp corners.** At a root where $f$ crosses the axis, $\lvert f(x)\rvert$ has a V-shaped corner on the axis; say so or draw it.

## Self-check quiz

1. State the equations of the asymptotes of $y=\dfrac{1}{x-3}$.
2. For $f(x)=x^2-1$, find the coordinates of the points where $y=\dfrac{1}{f(x)}$ meets $y=f(x)$.
3. The graph of $f$ has a local maximum at $(-2,5)$. State the coordinates and type of the corresponding turning point of $y=\dfrac{1}{f(x)}$.
4. On the interval $-1<x<1$ the graph of $f$ is one branch with minimum $(0,3)$, and $f(x)\to+\infty$ as $x\to-1^+$ and as $x\to1^-$. State the asymptotes of $y=\dfrac{1}{f(x)}$, its turning point, and the limit of $\dfrac{1}{f(x)}$ as $x\to1^-$.
5. For $f(x)=\dfrac{1}{x}$ ($x\ne0$), what is the graph of $y=\dfrac{1}{f(x)}$?
6. Which of $y=\lvert f(x)\rvert$ and $y=f(\lvert x\rvert)$ is always an even function? Explain in one line.
7. For $f(x)=x^2-6x+5$, state the vertical asymptotes of $y=\dfrac{1}{f(x)}$ and the coordinates of its local maximum.
8. As $x\to\infty$ the graph of $f$ approaches the line $y=3$. What asymptote does $y=\dfrac{1}{f(x)}$ have?

```youtube
id: OWWtZ1vT0Ik
title: A-Level Maths B7-06 Graphs: Sketching the Modulus of a Linear Function
channel: TLMaths
```

```youtube
id: knDc3zFgsJw
title: AQA A-Level Further Maths D11-02 Reciprocal Graphs: Sketching y = 1/f(x)
channel: TLMaths
```

## Self-check answers

1. $f(x)=x-3=0$ at $x=3$ gives the vertical asymptote $x=3$ (B1). As $x\to\pm\infty$, $\frac{1}{x-3}\to0$, so $y=0$ is a horizontal asymptote (B1).
2. Solve $f(x)=\pm1$ (M1). $x^2-1=1$ gives $x=\pm\sqrt2$, $y=1$: points $(\sqrt2,1)$ and $(-\sqrt2,1)$. $x^2-1=-1$ gives $x=0$, $y=-1$: point $(0,-1)$ (A1, A1).
3. A maximum of $f$ at $(-2,5)$ becomes a local minimum of $1/f$ at $\left(-2,\frac15\right)$ (M1, A1).
4. Since $f>0$ on $-1<x<1$, $\frac{1}{f}>0$ too. Because $f\to+\infty$ at both ends, $\frac{1}{f}\to0$ as $x\to-1^+$ and as $x\to1^-$ (there is no vertical asymptote of $1/f$). The minimum $(0,3)$ of $f$ becomes a maximum $\left(0,\frac13\right)$ of $1/f$ (A1, A1).
5. $\frac{1}{1/x}=x$ for $x\ne0$, so the graph is the line $y=x$ with the point $(0,0)$ removed (the point where $x=0$ is not in the domain) (M1, A1).
6. $y=f(\lvert x\rvert)$ is even, because $f(\lvert-x\rvert)=f(\lvert x\rvert)$ (B1). $\lvert f(x)\rvert$ need not be: for example $f(x)=x+1$ gives $\lvert x+1\rvert\ne\lvert-x+1\rvert$ in general.
7. $f(x)=(x-1)(x-5)$, so $x=1$ and $x=5$ are vertical asymptotes (M1, A1). The minimum of $f$ is at $x=3$ with $f(3)=9-18+5=-4$, so $1/f$ has a local maximum $\left(3,-\frac14\right)$ (B1, B1).
8. Since $f(x)\to3$, $\frac{1}{f(x)}\to\frac13$, so $y=\frac13$ is a horizontal asymptote (B1).
