**Specification:** AQA GCSE Mathematics 8300 (Higher tier) · **Sub-point:** A13 Sketch translations and reflections of a given function · **Tier:** Higher

## What you need to know

A **transformation of a graph** is a change to its equation that moves or flips the whole curve. You do not need to plot new points: you change the coordinates of key points using a simple rule.

Think of the graph as a picture printed on a transparent sheet. A **translation** slides the sheet left, right, up or down without turning it. A **reflection** flips the sheet over a mirror line.

We write the original function as $y = f(x)$. The transformed function is written using $f$ with something done to $x$ or to the whole answer.

### Translating up and down: outside the function

Adding a number to the whole function moves the graph **up or down**.

| Equation | Movement | What changes on a point $(x, y)$ |
| --- | --- | --- |
| $y = f(x) + a$ | up by $a$ | $(x, y) \to (x, y + a)$ |
| $y = f(x) - a$ | down by $a$ | $(x, y) \to (x, y - a)$ |

Example: the graph of $y = f(x)$ moves up 3. The new equation is $y = f(x) + 3$.

### Translating left and right: inside the function

Replacing $x$ with $x - a$ or $x + a$ moves the graph **left or right**. The rule feels backwards, so learn it carefully.

| Equation | Movement | What changes on a point $(x, y)$ |
| --- | --- | --- |
| $y = f(x - a)$ | right by $a$ | $(x, y) \to (x + a, y)$ |
| $y = f(x + a)$ | left by $a$ | $(x, y) \to (x - a, y)$ |

Example: $y = f(x - 2)$ moves the graph **right** by 2, because the input must be 2 bigger to give the same output. $y = f(x + 2)$ moves it **left** by 2.

A useful check: pick a key point. If $(1, 4)$ is on $y = f(x)$, then on $y = f(x - 2)$ the point $(3, 4)$ is on the graph, because $f(3 - 2) = f(1) = 4$.

### Reflections

A reflection flips the graph over a line.

| Equation | Reflection | What changes on a point $(x, y)$ |
| --- | --- | --- |
| $y = -f(x)$ | in the $x$-axis | $(x, y) \to (x, -y)$ |
| $y = f(-x)$ | in the $y$-axis | $(x, y) \to (-x, y)$ |

- In $y = -f(x)$, every $y$-value changes sign, so the graph flips upside down over the $x$-axis.
- In $y = f(-x)$, every $x$-value changes sign, so the graph flips left to right over the $y$-axis.

### Comparing the two "minus" rules

This is the most common confusion:
- a minus **outside** the function, $y = -f(x)$, reflects in the **$x$-axis** (flips up and down);
- a minus **inside** the function, $y = f(-x)$, reflects in the **$y$-axis** (flips left and right).

### Combining transformations

If a question asks for more than one change, apply the rules to the coordinates of the key points in a sensible order. For example, for $y = f(x - 2) + 3$: move every point right 2, then up 3.
- A point $(x, y)$ becomes $(x + 2, y + 3)$.
- A point $(0, 0)$ becomes $(2, 3)$.

### Sketching from a given graph

When a sketch is given with labelled key points:
1. Write down the coordinates of the key points (turning points, intercepts).
2. Apply the coordinate rule to each point.
3. Draw the same shape through the new points.
4. Label the new key points.

The shape itself does not change (unless there is also a stretch or reflection). A translation never changes the size or orientation of the graph.

## Key terms

| Term | Meaning |
| --- | --- |
| Function | A rule that turns an input $x$ into exactly one output $f(x)$ |
| Transformation | A change that moves or flips a graph |
| Translation | Sliding a graph up, down, left or right without turning it |
| Reflection | Flipping a graph over a mirror line |
| Image | The new graph or point after a transformation |
| $x$-axis reflection | $y = -f(x)$ flips the graph up and down |
| $y$-axis reflection | $y = f(-x)$ flips the graph left and right |
| Key point | A point that fixes the position of the graph, such as a turning point or intercept |
| $f(x)$ notation | A way of naming a function; $f(x)$ is the output when the input is $x$ |

## Worked examples

**Worked example 1. Translating a point (2 marks).** The point $(3, 5)$ lies on the graph of $y = f(x)$. Write down the coordinates of the image of this point on the graph of $y = f(x) + 2$.

1. $f(x) + 2$ is a translation up by 2: the $y$-coordinate increases by 2 (M1).
2. Image is $(3, 5 + 2) = (3, 7)$ (A1).

**Worked example 2. Inside the bracket (2 marks).** The point $(2, 4)$ is on $y = f(x)$. Find the point on $y = f(x - 3)$.

1. $f(x - 3)$ is a translation to the **right** by 3, so add 3 to the $x$-coordinate (M1).
2. Image is $(2 + 3, 4) = (5, 4)$ (A1).

**Worked example 3. Reflecting a key point (2 marks).** The highest point of a curve is $(1, 3)$. State the coordinates of the turning point of the graph with equation $y = -f(x)$.

1. $y = -f(x)$ reflects the graph in the $x$-axis, so the sign of the $y$-coordinate changes (M1).
2. The highest point becomes the lowest point of the reflected graph: $(1, -3)$ (A1).

**Worked example 4. Sketching a combined transformation (3 marks).** The graph of $y = f(x)$ has a turning point at $(0, 1)$ and $y$-intercept $(0, 1)$. Sketch $y = f(x + 2) - 3$.

1. $f(x + 2)$ is a translation left by 2: $(0, 1) \to (-2, 1)$ (M1).
2. Then $-3$ moves it down by 3: $(-2, 1) \to (-2, -2)$ (M1).
3. Draw the same shape with its turning point at $(-2, -2)$, and label it (A1).

**Worked example 5. Describing a transformation (2 marks).** Describe the transformation that maps $y = f(x)$ onto $y = f(-x)$.

Answer: a reflection in the $y$-axis (2 marks). Every point $(x, y)$ maps to $(-x, y)$.

## Exam technique and mark-scheme wording

- **"Write down"** means the answer should be quick; for coordinate questions, apply the rule to the point and give the new coordinates.
- For **sketch** questions, the mark scheme usually wants: the same correct shape, in the correct position, with key points labelled. Draw axes and label them $x$ and $y$.
- **Describe fully** questions expect the type of transformation and the details: "translation by the vector $\begin{pmatrix} a \\ b \end{pmatrix}$", "reflection in the $x$-axis", "reflection in the $y$-axis".
- Use the phrase **translation by** with a vector, for example $\begin{pmatrix} -2 \\ 3 \end{pmatrix}$ means 2 left and 3 up.
- Show that you know the **inside/outside** rule. On $f(x - 2)$, say "translation right by 2". On $f(x) + 2$, say "translation up by 2".
- A common mark is for **correct coordinates of one key point**; even if the sketch is rough, the transformed point can still score.
- Do not change the shape for a translation. The image is congruent to the original graph.

## Common examiner mistakes

- **Getting the horizontal direction backwards.** $y = f(x - 2)$ moves the graph **right**, not left; $f(x + 2)$ moves it **left**.
- **Confusing $f(x) + 3$ with $f(x + 3)$.** One moves up 3; the other moves left 3.
- **Reflecting in the wrong axis.** $y = -f(x)$ reflects in the $x$-axis (flips up/down); $y = f(-x)$ reflects in the $y$-axis (flips left/right).
- **Changing the shape.** A translation does not stretch or squash the graph; the shape stays the same.
- **Forgetting to apply both transformations.** In $f(x + 2) - 3$, apply the left shift and the downward shift to the coordinates.
- **Writing the wrong sign for a vector.** A translation left by 2 is $\begin{pmatrix} -2 \\ 0 \end{pmatrix}$, not $\begin{pmatrix} 2 \\ 0 \end{pmatrix}$.
- **Not labelling the sketch.** A sketch without key points labelled can lose marks.
- **Mixing up the order of subtracting.** For $f(x - 2)$, add 2 to $x$; do not subtract 2.

## Self-check quiz

1. Describe the transformation $y = f(x) + 4$.
2. Describe the transformation $y = f(x - 5)$.
3. Describe the transformation $y = -f(x)$.
4. Describe the transformation $y = f(-x)$.
5. The point $(2, 6)$ is on $y = f(x)$. Find its image on $y = f(x) + 1$.
6. The point $(4, 1)$ is on $y = f(x)$. Find its image on $y = f(x + 3)$.
7. The turning point of a graph is $(3, -2)$. Find the turning point of $y = -f(x)$.
8. Describe the single transformation that maps $y = f(x)$ to $y = f(x - 2) + 5$.

```youtube
id: ctVr9NpSiL4
title: Transformations of Graphs - GCSE Higher Maths
channel: 1st Class Maths
```

## Self-check answers

1. A translation up by 4 (1 mark).
2. A translation right by 5 (1 mark).
3. A reflection in the $x$-axis (1 mark).
4. A reflection in the $y$-axis (1 mark).
5. $(2, 6) \to (2, 7)$ (1 mark).
6. $f(x + 3)$ is a translation left by 3: $(4, 1) \to (4 - 3, 1) = (1, 1)$ (2 marks).
7. $y = -f(x)$ reflects in the $x$-axis, so $(3, -2) \to (3, 2)$ (2 marks).
8. A translation by the vector $\begin{pmatrix} 2 \\ 5 \end{pmatrix}$, that is 2 right and 5 up (2 marks).
