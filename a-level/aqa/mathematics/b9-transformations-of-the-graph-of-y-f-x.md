**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, B9.

## What you need to know

A **transformation** moves or reshapes the graph of a function. Start from a known graph $y=f(x)$; the new graph is described by changing the formula. Each change has a fixed effect on the coordinates.

**Analogy:** think of the graph drawn on a rubber sheet printed with axes. A translation slides the sheet. A stretch pulls the sheet away from an axis. A reflection flips the sheet over an axis.

### 1. Translations (slides)

| New equation | Effect on the graph | Points move as |
| --- | --- | --- |
| $y=f(x)+a$ | Translate $a$ units up (down if $a<0$) | $(x,y)\to(x,\,y+a)$ |
| $y=f(x+a)$ | Translate $a$ units left (right if $a<0$) | $(x,y)\to(x-a,\,y)$ |

Inside the bracket, the sign does the **opposite** of what you expect: $f(x-3)$ moves the graph $3$ units to the **right**.

### 2. Stretches

| New equation | Effect on the graph | Points move as |
| --- | --- | --- |
| $y=af(x)$ | Vertical stretch, scale factor $a$, away from the $x$-axis | $(x,y)\to(x,\,ay)$ |
| $y=f(ax)$ | Horizontal stretch, scale factor $\frac{1}{a}$, away from the $y$-axis | $(x,y)\to\left(\frac{x}{a},\,y\right)$ |

Outside the bracket multiplies $y$ directly. Inside the bracket divides $x$. A stretch with factor between $0$ and $1$ squashes the graph towards the axis.

### 3. Reflections

| New equation | Effect on the graph | Points move as |
| --- | --- | --- |
| $y=-f(x)$ | Reflection in the $x$-axis | $(x,y)\to(x,\,-y)$ |
| $y=f(-x)$ | Reflection in the $y$-axis | $(x,y)\to(-x,\,y)$ |

### 4. The modulus transformations

- $y=\lvert f(x)\rvert$: keep the parts of $y=f(x)$ above the $x$-axis, and reflect the parts below the $x$-axis up. The result never goes below the $x$-axis.
- $y=f(\lvert x\rvert)$: keep the right-hand side of $y=f(x)$ for $x\ge 0$, then reflect it in the $y$-axis to make the whole graph symmetric about the $y$-axis.

### 5. Order of transformations

The order matters. To change $y=x^2$ into $y=3(x-2)^2+5$:
1. Translate $2$ units right: $(x-2)^2$.
2. Stretch vertically by factor $3$: $3(x-2)^2$.
3. Translate $5$ units up: $3(x-2)^2+5$.

For a horizontal stretch and a horizontal translation, factorise the bracket first. $f(2x+4)=f(2(x+2))$: stretch horizontally by factor $\frac12$, then translate $2$ units **left** (not 4). For $f(2x)+4$ the translation is vertical (4 up) and happens outside the stretch.

### 6. Key points and domain/range

- A **maximum** stays at the top under a vertical stretch or upward translation; under $y=af(x)$ with $a<0$ it becomes a minimum.
- To find the domain of $y=f(ax+b)$: take the domain of $f$, say $\alpha\le x\le \beta$, and solve $\alpha\le ax+b\le\beta$ for the new $x$.
- To find the range of $y=af(x)+c$: apply the transformation to the range of $f$.

## Key terms

| Term | Meaning |
| --- | --- |
| Transformation | A change of position or shape of a graph |
| Translation | A slide; $f(x)+a$ vertical, $f(x+a)$ horizontal |
| Vertical stretch | $af(x)$ multiplies the $y$-coordinates by $a$ |
| Horizontal stretch | $f(ax)$ divides the $x$-coordinates by $a$ |
| Reflection | Flip in an axis: $-f(x)$ in the $x$-axis, $f(-x)$ in the $y$-axis |
| Scale factor | The number that multiplies distances from the axis |
| Modulus $\lvert f(x)\rvert$ | Reflects the part below the $x$-axis upward |
| $f(\lvert x\rvert)$ | Keeps the graph symmetric about the $y$-axis |
| Fixed point | A point that does not move under the transformation |
| Image | The new point or curve after the transformation |

## Worked examples

### Example 1: finding image points (4 marks)

The graph of $y=f(x)$ passes through $(2,5)$ and $(6,-3)$. Find the points on the graph of $y=2f(x-1)+3$.

1. $f(x-1)$ translates $1$ unit right, so $x\to x+1$: $(3,5)$ and $(7,-3)$. (M1)
2. $2f(\cdot)$ multiplies $y$ by $2$: $(3,10)$ and $(7,-6)$. (M1)
3. Adding $3$ moves $3$ units up: $(3,13)$ and $(7,-3)$. (A1)
4. The images are $(3,13)$ and $(7,-3)$. (A1)

### Example 2: describing transformations (4 marks)

Describe a sequence of transformations mapping $y=x^2$ to $y=3(x-2)^2+5$.

1. The bracket $(x-2)$ is inside: translate $2$ units to the right. (M1 A1)
2. The factor $3$ outside is a vertical stretch of scale factor $3$ (y-coordinates multiplied by 3). (M1)
3. The $+5$ is a translation $5$ units up. (A1)
4. Order: translate 2 right, stretch vertically by factor 3, translate 5 up.

### Example 3: domain and range after a stretch (4 marks)

The curve $y=f(x)$ has domain $0\le x\le 4$ and range $0\le y\le 6$. State the domain and range of $y=f(2x)+1$.

1. Domain: for $f(2x)$ solve $0\le 2x\le 4$, giving $0\le x\le 2$. (M1 A1)
2. Range: $y=f(2x)$ still runs from $0$ to $6$; adding $1$ gives $1\le y\le 7$. (M1 A1)

### Example 4: maximum after a translation (4 marks)

The graph of $y=f(x)$ has a maximum point at $(3,7)$. Find the maximum point of $y=f(x+2)-4$.

1. $f(x+2)$ translates the graph $2$ units left, so the maximum moves from $x=3$ to $x=3-2=1$. (M1 A1)
2. The $-4$ translates $4$ units down, so the $y$-coordinate becomes $7-4=3$. (M1 A1)
3. Maximum at $(1,3)$.

## Exam technique and mark-scheme wording

- For "describe the transformation", give the **type** (translation, stretch or reflection), the **direction** or **scale factor**, and the **axis** for a stretch. For example: "translation 3 units to the right", "vertical stretch by scale factor 2", "reflection in the $x$-axis".
- One mark is often for a correct translation direction and one for a correct stretch factor. Write $f(x-3)$ moves **right**; inside the bracket the sign is reversed.
- For "find the coordinates of the maximum/minimum", transform the point step by step and say which transformation gave which change.
- To find domain and range, show the inequality solved, for example $0\le 2x\le4\Rightarrow 0\le x\le 2$.
- When a sequence must produce a given graph, factorise the bracket first and show the order explicitly; $f(2x+4)=f(2(x+2))$ is a stretch of $\frac12$ then a translation 2 left.
- Use the word "image" for the new point. Do not describe $y=|f(x)|$ as "translate"; it is a reflection of the part below the axis.

## Common examiner mistakes

1. Moving the wrong way for $f(x+a)$. Correct: $f(x+a)$ moves $a$ units left.
2. Multiplying the $x$-coordinates by $a$ for $f(ax)$. Correct: $x$-coordinates are divided by $a$ (stretch factor $\frac1a$).
3. Applying transformations in the wrong order, for example translating before stretching when the bracket shows the stretch acts first.
4. Stretching $y$ when the change is inside the bracket (e.g. treating $f(2x)+4$ as a horizontal shift).
5. Forgetting the axis in a description: "stretch by factor 3" is incomplete; say "vertical" or "in the $x$-direction".
6. Reflecting the wrong side in $y=|f(x)|$: keep the part above the axis and reflect the part below it up.
7. Giving the domain of $f$ rather than solving for the new $x$ after a horizontal stretch or translation.

## Self-check quiz

1. Describe the transformation $y=f(x)-4$.
2. Describe the transformation $y=f(x+5)$.
3. The point $(4,2)$ lies on $y=f(x)$. Find its image on $y=f(2x)$.
4. The point $(1,8)$ lies on $y=f(x)$. Find its image on $y=-f(x)+3$.
5. $y=f(x)$ has domain $-2\le x\le 6$. State the domain of $y=f(x-3)$.
6. $y=f(x)$ has range $1\le y\le 9$. State the range of $y=2f(x)-5$.
7. $y=f(x)$ has a minimum at $(-1,4)$. Find the minimum of $y=f(x)-6$.
8. For $y=\lvert f(x)\rvert$, what happens to a point of $y=f(x)$ below the $x$-axis, for example $(2,-5)$?

```youtube
id: OTjQoGD9Zh8
title: A-Level Maths: B9-04 [Graph Transformations: Translations Overview]
channel: TLMaths
```

```youtube
id: eG5swY3-Fro
title: A-Level Maths: B9-10 [Graph Transformations: Reflections Overview]
channel: TLMaths
```

## Self-check answers

1. Translation $4$ units down.
2. Translation $5$ units left.
3. $(2,2)$ (the $x$-coordinate is divided by $2$).
4. $(1,-5)$: reflect in the $x$-axis gives $(1,-8)$, then $+3$ gives $(1,-5)$.
5. Solve $-2\le x-3\le 6$: $-2+3\le x\le 6+3$, so $1\le x\le 9$.
6. $2f(x)$ gives $2\le y\le 18$; subtract 5 gives $-3\le y\le 13$.
7. The $x$-coordinate is unchanged and $y$ drops by 6: $(-1,-2)$.
8. It is reflected in the $x$-axis to $(2,5)$, so the graph never goes below the $x$-axis.
