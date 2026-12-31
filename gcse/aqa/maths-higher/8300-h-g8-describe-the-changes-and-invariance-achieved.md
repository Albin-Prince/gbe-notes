**Specification:** AQA GCSE Mathematics 8300 (Higher tier) · **Sub-point:** G8 Describe the changes and invariance achieved by combinations of rotations, reflections and translations · **Tier:** Higher

## What you need to know

A **transformation** moves a shape. In this sub-point you do **two or more** transformations in a row: the output (image) of the first becomes the input (object) of the second. This is called a **combination** or **sequence** of transformations. The whole chain often has the same effect as one single transformation. You must be able to:

- trace a shape through a combination of rotations, reflections and translations;
- describe the **change** (where the shape ends up and how it is turned or flipped);
- state what is **invariant** (what stays the same);
- replace a combination by one single equivalent transformation.

Only rotations, reflections and translations are in this sub-point. Enlargement is not included here.

### The order matters

Do the transformations in the order you are told. "Reflect in the $x$-axis, then rotate $90^\circ$" usually gives a different image from "rotate $90^\circ$, then reflect in the $x$-axis". Always work on the **latest** position of the shape, not the original.

### The two key reflection results

These results turn a pair of reflections into one simple transformation:

| Combination | Equivalent to | Details |
| --- | --- | --- |
| Two reflections in **parallel** lines | A **translation** | The distance moved is **twice** the gap between the mirror lines, in the direction perpendicular to them |
| Two reflections in **intersecting** lines | A **rotation** | The angle is **twice** the angle between the mirror lines, about the point where the lines cross |

If the two mirror lines are the same, the shape returns to where it started.

### Describing changes to the image

For a combination of rotations, reflections and translations:

- **Size and shape never change** — the image is congruent to the object (side lengths, angles and area are invariant).
- A **rotation** turns the shape about a point. The centre of rotation stays fixed; the orientation (the clockwise order of the vertices) is unchanged.
- A **translation** slides the shape without turning or flipping it. Orientation is unchanged and no point is fixed.
- A **reflection** flips the shape across a mirror line. Orientation is **reversed** (it becomes a mirror image).
- So an **even** number of reflections keeps the orientation the same as the original, and an **odd** number of reflections reverses it. Rotations and translations do not change orientation.

### Invariance

**Invariant** means "does not change". In this topic the invariance to state is:

- **Lengths, angles, shape and area** of the shape are invariant under any combination of rotations, reflections and translations (the image is congruent).
- **Orientation** is invariant when the number of reflections is even; it is reversed when the number of reflections is odd.
- A **point** is invariant if it ends up exactly where it started.
  - Reflection in a line: every point on the mirror line is invariant.
  - Rotation: only the centre is invariant (unless the rotation is a full $360^\circ$).
  - Translation: no point is invariant.
  - A combination of transformations: find the invariant points by solving "image point = original point" (Higher tier), or by looking for the point shared by the mirror lines or the centre of the equivalent rotation.

### Coordinate rules you can use

These rules are about the origin. For a rotation about another centre $C$: subtract $C$, use the origin rule, then add $C$.

| Transformation | Rule for $(x, y)$ |
| --- | --- |
| Reflection in the $x$-axis | $(x, -y)$ |
| Reflection in the $y$-axis | $(-x, y)$ |
| Reflection in $y = x$ | $(y, x)$ |
| Reflection in $y = -x$ | $(-y, -x)$ |
| Rotation $90^\circ$ anticlockwise about the origin | $(-y, x)$ |
| Rotation $90^\circ$ clockwise about the origin | $(y, -x)$ |
| Rotation $180^\circ$ about the origin | $(-x, -y)$ |
| Translation by column vector $\begin{pmatrix} a \\ b \end{pmatrix}$ | $(x + a, y + b)$ |

You can use these rules to test a vertex through both stages of a combination and then to match the result to a single transformation.

### Finding the single equivalent transformation

After tracing the shape (or one vertex through both stages), compare the object and the final image:

- If the image is the **same way up** and **shifted**, it is a **translation**: write the column vector.
- If the image is the **same way up** and **turned**, it is a **rotation**: give the angle, direction and centre.
- If the image is **flipped** (mirror image), it is a **reflection**: give the mirror line.

### Worked check of a chain

Take the point $(2, 1)$ and do: reflect in the $x$-axis, then reflect in the $y$-axis.

$$ (2, 1) \xrightarrow{x\text{-axis}} (2, -1) \xrightarrow{y\text{-axis}} (-2, -1) $$

The rule is $(x, y) \to (-x, -y)$, which is a **rotation of $180^\circ$ about the origin**. The two mirror lines are the $x$-axis and the $y$-axis; they cross at $(0, 0)$ at $90^\circ$, so the rotation angle is $2 \times 90^\circ = 180^\circ$.

## Key terms

| Term | Meaning |
| --- | --- |
| Combination (sequence) of transformations | Two or more transformations done one after another to the same shape |
| Image | The final shape after all the transformations |
| Object | The shape before the transformations |
| Invariant | Something that does not change (for example a length, an angle, an area or a point) |
| Invariant point | A point that ends up in exactly the same place as it began |
| Orientation | Which way round the shape is (the clockwise order of its vertices); a mirror image reverses it |
| Translation | A slide by a column vector; preserves orientation |
| Rotation | A turn about a centre; preserves orientation |
| Reflection | A flip in a mirror line; reverses orientation |
| Mirror line | The line a shape is reflected in; every point on it is invariant |
| Centre of rotation | The fixed point a shape turns about |
| Congruent | Exactly the same shape and size (true of every image in this topic) |

## Worked examples

**Worked example 1 (exam style, 4 marks).** A shape is reflected in the $y$-axis, then its image is reflected in the line $x = 3$. Describe the single transformation equivalent to these two reflections, and give its translation vector.

1. Reflect a test point, say $(2, 1)$: in the $y$-axis (the line $x = 0$) it becomes $(-2, 1)$ (M1).
2. Reflect $(-2, 1)$ in the vertical line $x = 3$: a point's distance from a vertical line is swapped to the other side, so it becomes $(8, 1)$ (A1).
3. The change is $(2, 1) \to (8, 1)$, so the $x$-coordinate increases by $6$ while $y$ stays the same (M1).
4. The mirror lines are parallel, $3$ units apart, so the translation is twice that distance: **translation by $\begin{pmatrix} 6 \\ 0 \end{pmatrix}$** (A1).

**Worked example 2 (exam style, 3 marks).** Triangle $A$ has vertices $(1, 2)$, $(3, 2)$ and $(1, 4)$. It is reflected in the $x$-axis and then reflected in the $y$-axis. Find the final coordinates and state the invariant point.

1. Reflection in the $x$-axis: $(x, y) \to (x, -y)$, giving $(1, -2)$, $(3, -2)$, $(1, -4)$.
2. Reflection in the $y$-axis: $(x, y) \to (-x, y)$, giving $(-1, -2)$, $(-3, -2)$, $(-1, -4)$ (M1 for each stage, A1 for the final coordinates).
3. The combined rule is $(x, y) \to (-x, -y)$, which is a $180^\circ$ rotation about the origin (A1 for the invariant point $(0, 0)$). The origin is the only invariant point.

**Worked example 3 (exam style, 4 marks).** Point $P$ is $(1, 3)$ on a shape of area $10\text{ cm}^2$. The shape is translated by the column vector $\begin{pmatrix} 2 \\ 0 \end{pmatrix}$ and then reflected in the line $y = x$. Find the final image of $P$, describe the change in orientation of the shape, and state the area of the image.

1. Translation: $(1, 3) \to (1 + 2, 3) = (3, 3)$.
2. Reflection in $y = x$ swaps the coordinates: $(3, 3) \to (3, 3)$ (M1, A1). So the final image of $P$ is $(3, 3)$.
3. A translation keeps the orientation; the reflection reverses it. There is one reflection, so the final shape is a mirror image (orientation reversed) (1 mark).
4. A reflection does not change area, so the area is still $10\text{ cm}^2$ (1 mark).

**Worked example 4 (exam style, 3 marks).** A rotation of $90^\circ$ clockwise about the origin is followed by a reflection in the $x$-axis. Find the combined rule and state which properties of the shape are invariant.

- Rotation $90^\circ$ clockwise about the origin: $(x, y) \to (y, -x)$ (M1).
- Reflect in the $x$-axis: $(y, -x) \to (y, x)$ (A1).
- So the combined rule is $(x, y) \to (y, x)$, a reflection in the line $y = x$. Lengths, angles, shape and area are invariant, and the orientation is reversed (one reflection) (A1).

## Exam technique and mark-scheme wording

- **"Describe the changes..."** means say what has happened to the shape: translated (give the vector), turned (give the angle, direction and centre) or flipped (give the mirror line), and say how the orientation has changed.
- **"State the invariance" / "Which properties are invariant?"** means list what did not change: side lengths, angles, area, shape (congruence), and orientation if the number of reflections is even. Use the word **invariant** in your answer.
- **"Describe fully the single transformation that is equivalent to..."** needs the full description of that one transformation, exactly as for G7: 2 marks for a translation vector, 2 for a reflection line, 3 for a rotation (angle, direction and centre).
- For two reflections in parallel lines, say "the lines are parallel, so the result is a translation", double the gap, and state the vector. For intersecting lines, say "the lines cross at ... at ... degrees", so the rotation is twice that angle about the crossing point.
- Do not write "the shape is invariant". The shape has moved. State the **properties** that are invariant (lengths, angles, area) and any **invariant point** separately.
- If you are asked for an invariant point, solve image point = original point. For a $180^\circ$ rotation it is the centre; for a reflection it is every point on the mirror line; for a translation there is none.
- When the question says "show that" or "verify", test one vertex through both transformations and show the result matches the claimed single transformation.
- Check whether the image is the same way up (translation or rotation) or flipped (reflection) before you choose the name of the single equivalent transformation.

## Common examiner mistakes

- **Doing the transformations in the wrong order.** "Reflect then rotate" is not the same as "rotate then reflect". Always start from the shape's latest position.
- **Forgetting to double.** Two reflections in parallel lines translate by **twice** the gap between the lines; two reflections in intersecting lines rotate by **twice** the angle between the lines.
- **Saying two reflections give a translation when the lines cross.** Parallel mirror lines give a translation; intersecting mirror lines give a rotation about the crossing point.
- **Thinking reflection preserves orientation.** A reflection makes a mirror image, so the shape is flipped. Two reflections restore the original orientation.
- **Confusing "invariant" with "unchanged position".** The shape moves; its lengths, angles and area are invariant. Say which property you mean.
- **Calling the shape invariant.** Write that the image is congruent, or list the invariant properties, rather than saying "the shape is invariant".
- **Giving an incomplete single transformation.** A rotation needs the angle, direction **and** centre; a reflection needs the exact line; a translation needs the column vector.
- **Mixing up the axis reflections.** In the $x$-axis, $y$ changes sign; in the $y$-axis, $x$ changes sign. For the line $y = x$, the coordinates swap.
- **Wrong sign in a translation vector.** $\begin{pmatrix} 2 \\ 0 \end{pmatrix}$ means $2$ right; $\begin{pmatrix} -2 \\ 0 \end{pmatrix}$ means $2$ left.

## Self-check quiz

1. Reflect the point $(2, 5)$ in the $x$-axis, then reflect the image in the $y$-axis. Find the final coordinates.
2. Two reflections are made in the lines $x = 1$ and $x = 5$. Describe the single equivalent transformation and give its column vector.
3. Reflect in the $x$-axis and then in the line $y = x$. Describe the single equivalent transformation.
4. State two properties of a shape that are invariant under a rotation.
5. A triangle of area $10\text{ cm}^2$ is reflected in the $y$-axis and then rotated $90^\circ$ clockwise about the origin. State the area of the final image and say whether its orientation is the same as the original.
6. State the invariant points of a reflection in the line $x = 2$.
7. Two reflections in intersecting lines give a rotation of $60^\circ$. What is the angle between the mirror lines?
8. Point $P(1, 3)$ is rotated $90^\circ$ clockwise about $(1, 1)$ and then reflected in the line $y = x$. Find the final image of $P$.

```youtube
id: -5ayULFR-Us
title: Invariant Points - Corbettmaths
channel: corbettmaths
```

```youtube
id: _nju-e7F4RU
title: Mixed Transformations Answers - Corbettmaths
channel: corbettmaths
```

## Self-check answers

1. $(2, 5) \to (2, -5) \to (-2, -5)$ (2 marks).
2. The lines are parallel and $4$ units apart, so the translation is twice that distance: $\begin{pmatrix} 8 \\ 0 \end{pmatrix}$ (2 marks).
3. $(x, y) \to (x, -y) \to (-y, x)$, which is a rotation of $90^\circ$ anticlockwise about the origin (2 marks).
4. Any two of: side lengths, angles, area, shape (congruence) (2 marks).
5. Area $= 10\text{ cm}^2$ (1 mark). Orientation is reversed, because there is one reflection (1 mark).
6. Every point on the line $x = 2$ (1 mark).
7. $30^\circ$, because the rotation angle is twice the angle between the mirror lines (1 mark).
8. Rotate about $(1, 1)$: subtract the centre, $(0, 2) \to (2, 0)$ using $(x, y) \to (y, -x)$, then add the centre: $(3, 1)$ (1 mark). Reflect in $y = x$: $(3, 1) \to (1, 3)$ (1 mark).
