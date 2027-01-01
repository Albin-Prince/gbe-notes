**Specification:** OCR A Level Mathematics A H240 — 1.02x Combinations of graph transformations (Algebra and functions).

## What you need to know

Most exam graphs combine two or more transformations, such as $y=2f(x-1)+3$ or $y=f(2x+4)$. Transformations in the same direction do not commute, so order matters. The safe rule: **work from the inside out** for the $x$-changes, and use the standard order for the $y$-changes.

**Analogy:** combining transformations is like getting ready in the morning. You cannot swap "put on socks" and "put on shoes": each step happens in order, and the order changes the result. Inside the bracket (the $x$-steps) happens first; outside (the $y$-steps) happens last.

### The order rule

For $y = a\,f(bx + c) + d$, start from $y=f(x)$ and apply:

1. **Inside the bracket**: first rewrite $bx+c$ as $b\left(x+\frac{c}{b}\right)$. Then:
   - translation by $-\frac{c}{b}$ in the $x$-direction (left if $+\frac{c}{b}$, right if $-\frac{c}{b}$);
   - horizontal stretch by factor $\frac{1}{b}$.
   Equivalently on coordinates: $x \mapsto \frac{x-c}{b}$.
2. **Outside**: vertical stretch by factor $a$ (with reflection in the $x$-axis if $a<0$), then translation by $d$ in the $y$-direction.
   Equivalently on coordinates: $y \mapsto ay + d$.

Why the order inside matters: $f(2x+4)$ is **not** "stretch by $\frac12$, then translate left 4". Factorise first: $f(2x+4)=f\left(2(x+2)\right)$, so it is "stretch by factor $\frac12$, **then** translate left 2" (or "translate left 4, then stretch by $\frac12$"). Both orders give the same final graph only if you use the correct amounts.

### Point-mapping method (recommended)

For $y=a\,f(bx+c)+d$, the point $(x,y)$ on $y=f(x)$ moves to

$$\left(\frac{x-c}{b},\ ay+d\right).$$

Steps:

1. Choose two or three key points on $y=f(x)$ (turning points, intercepts, endpoints).
2. Apply the $x$-rule $\frac{x-c}{b}$ to each $x$.
3. Apply the $y$-rule $ay+d$ to each $y$.
4. Plot the new points and join them in the same shape.

This works for any number of combined transformations, including modulus graphs.

### Describing a sequence in words

Always describe transformations **in the order they are applied to the graph**, and say when a change is reversed:

- $y=3f(x-2)+1$: translation right 2, stretch vertically by factor 3, translation up 1. (The translation right happens before the vertical stretch; they affect different axes, so their mutual order is free.)
- $y=f(3x-6)$: write $f(3(x-2))$: stretch horizontally by factor $\frac13$, then translate right 2. (Reversing these gives $f(3x-2)$, the wrong graph.)
- $y=-f(x)+4$: reflect in the $x$-axis, then translate up 4 (equivalently translate down 4, then reflect).

### Trig and modulus combinations

- $y=2\sin(2x)+1$: period $180^\circ$, amplitude 2, vertical shift $+1$; the maximum is $3$ and the minimum is $-1$.
- $y=|f(x-1)|-2$: translate right 1, reflect the negative part up, then translate down 2. Track the vertex and the $x$-intercepts carefully: after $|f(x-1)|$ the minimum becomes $0$.

## Key terms

| Term | Meaning |
| --- | --- |
| Combined transformation | Two or more transformations applied to one graph |
| Inside the bracket | $x$-changes: $f(bx+c)$ |
| Outside the function | $y$-changes: $af(x)+d$ |
| Point mapping | The rule $(x,y)\mapsto\left(\frac{x-c}{b},\,ay+d\right)$ |
| Factorise the bracket | Writing $bx+c=b(x+c/b)$ to see the horizontal translation |
| Non-commutative | Two operations whose order changes the result |
| Horizontal stretch | Factor $\frac{1}{b}$ for $f(bx)$ |
| Vertical stretch | Factor $a$ for $af(x)$ |
| Translation vector | Column vector giving the shift, e.g. $\binom{2}{-1}$ |
| Key points | Turning points, intercepts and endpoints tracked in a sketch |

## Worked examples

### Example 1: describe and sketch a combination (4 marks)

Describe fully a sequence of transformations that maps $y=f(x)$ onto $y=2f(x-3)-5$.

1. Inside: $f(x-3)$ translates right 3: vector $\binom{3}{0}$ (B1).
2. Outside: the factor 2 stretches vertically by factor 2 (B1).
3. Outside: $-5$ translates down 5: vector $\binom{0}{-5}$ (B1).
4. A valid order: translate right 3, stretch vertically by factor 2, translate down 5 (B1).

### Example 2: point mapping with a horizontal combination (4 marks)

The point $(4, 9)$ lies on $y=f(x)$. Find its image on $y=f(2x-6)$.

1. Write the inside as $2(x-3)$; the $x$-rule is $x \mapsto \frac{x-6}{2}$ (M1).
2. Apply to $x=4$: $\frac{4-6}{2}=-1$ (M1).
3. $y$ is unchanged because no outside change (A1).
4. Image: $(-1, 9)$ (A1).

### Example 3: identify the transformation from coordinates (4 marks)

The graph of $y=f(x)$ has a maximum at $(2, 7)$. The graph of $y=g(x)$ has its maximum at $(-2, 11)$ and is the same shape. Given $g(x)=a f(bx+c)+d$, find one possible set of values.

1. Horizontal: the maximum moved from $x=2$ to $x=-2$. If $b=1$ then $c=4$, because $g(x)=f(x+4)$ gives $(2-4, \dots)$ (M1).
2. Vertical: $7a+d=11$; with $a=1$, $d=4$ (M1).
3. Check: $g(x)=f(x+4)+4$ maps $(2,7)$ to $(-2,11)$ (A1).
4. One valid answer: $a=1$, $b=1$, $c=4$, $d=4$ (B1).

### Example 4: trig combination (3 marks)

State the period, amplitude and maximum value of $y=3-2\cos(4x)$.

1. $4x$ gives period $\frac{360^\circ}{4}=90^\circ$ (B1).
2. The coefficient 2 makes the amplitude 2 (B1).
3. $\cos$ ranges from $-1$ to $1$, so $y$ ranges from $3-2=1$ to $3+2=5$: maximum 5 (A1).

## Exam technique and mark-scheme wording

- "Describe fully" requires the **type**, the **factor** or **vector**, and the **order** for each step.
- For "find the coordinates of the image", write the point-mapping rule and show the substitution; M1 for the rule, A1 for coordinates.
- When the question gives the function $g(x)=af(bx+c)+d$ and asks for a possible set of constants, state them clearly and check by substitution.
- For "show that" questions, do not just quote the answer: write the steps in sequence.
- Order statements: say "stretch … then translate …" and make sure each factor is attached to the right step.
- Trig graphs: state degrees/radians carefully; the period is $360^\circ/|b|$ or $2\pi/|b|$; the amplitude is $|a|$ if there is no reflection confusion.
- Accuracy marks are lost if the sketch has no labelled axis or no marked turning point.

## Common examiner mistakes

1. Treating $f(2x+4)$ as a stretch by $\frac12$ followed by a translation left 4. Correct: factorise first — $f(2(x+2))$ — so translate left 2.
2. Applying the vertical stretch before translating inside when describing the order. Correct: describe the inside steps first.
3. Adding instead of multiplying when both act outside: $y=2f(x)+5$ maps $y\mapsto 2y+5$, not $2(y+5)$.
4. Forgetting that a negative outside factor reflects as well as stretches: $y=-3f(x)$ reflects in the $x$-axis and stretches by 3.
5. Taking the amplitude of $y=3-2\cos(4x)$ as 3. Correct: amplitude is 2; 3 is the vertical shift.
6. Mixing radians and degrees in the period formula. Correct: match the unit of the question.
7. Turning a horizontal translate into the wrong sign for $f(x+c)$: $f(x+c)$ moves left by $c$.

## Self-check quiz

1. Describe fully a sequence of transformations mapping $y=f(x)$ to $y=f(x+2)-5$.
2. The point $(1, 6)$ lies on $y=f(x)$. Find its image on $y=3f(x)-2$.
3. Write $f(3x+6)$ in the form $f(a(x+b))$ and describe the horizontal transformations.
4. State the amplitude, period and range of $y=1+4\sin(x)$.
5. The maximum $(0, 2)$ of $y=f(x)$ moves to $(3, 10)$ under $y=kf(x-a)+c$. Find $k$, $a$ and $c$.
6. The point $(2, 5)$ lies on $y=f(x)$. Find the point on $y=f(4x-12)$.
7. The curve $y=f(x)$ has a minimum at $(2,-3)$. Find the minimum of $y=2f(x-1)+4$.

```youtube
id: lokEdLotXT4
title: A-Level Maths: B9-21 Graph Transformations: Combining Transformations - Does the Order Matter?
channel: TLMaths
```

## Self-check answers

1. Translation left 2: $\binom{-2}{0}$, then translation down 5: $\binom{0}{-5}$ (order of the two translations is free) (2 marks).
2. $y\mapsto 3(6)-2=16$; $x$ unchanged: $(1, 16)$ (2 marks).
3. $f(3x+6)=f(3(x+2))$ (1 mark); horizontal stretch by factor $\frac13$, then translation left 2 (2 marks).
4. Amplitude 4, period $360^\circ$, range $1-4=-3$ to $1+4=5$, i.e. $-3 \le y \le 5$ (3 marks).
5. $x$: $0\to3$ gives $a=3$ (1 mark); $y$: $2k+c=10$; shape unchanged implies $k=1$, so $c=8$ (2 marks).
6. $x\mapsto \frac{x-12}{4}=\frac{2-12}{4}=-2.5$ (M1); $y$ unchanged: $(-2.5, 5)$ (A1).
7. $x=2\to2+1=3$; $y=-3\to2(-3)+4=-2$: minimum at $(3,-2)$ (2 marks).
