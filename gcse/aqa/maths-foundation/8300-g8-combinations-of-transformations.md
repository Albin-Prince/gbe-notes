**Specification:** AQA GCSE Mathematics 8300 (Foundation tier) · **Sub-point:** G8 Combinations of transformations · **Tier:** Foundation

> **Higher tier only.** This sub-point is assessed on the Higher tier. It is included here for reference. Check your entry tier with your teacher.

## What you need to know

A **combination of transformations** means two or more transformations are applied to a shape, one after the other. The order matters: applying transformation A then B is not usually the same as B then A.

You need to be able to:

- apply a sequence of transformations to a shape,
- work out the final coordinates of a point after a sequence,
- describe a single transformation that is equivalent to a sequence,
- identify what stays the **same** (invariance) after a transformation.

### Combining transformations step by step

Do one transformation at a time and draw the intermediate shape. Take each vertex of the shape through the first transformation, then take the result through the second.

Example: translate point $(2, 3)$ by $\begin{pmatrix} 1 \\ -2 \end{pmatrix}$ and then reflect in the $y$-axis.

1. Translation: $(2 + 1,\ 3 - 2) = (3, 1)$.
2. Reflection in the $y$-axis ($x = 0$) sends $(x, y)$ to $(-x, y)$: $(3, 1) \to (-3, 1)$.

So the final point is $(-3, 1)$.

If the order is reversed: reflect $(2, 3)$ in the $y$-axis to $(-2, 3)$, then translate by $\begin{pmatrix} 1 \\ -2 \end{pmatrix}$ to $(-1, 1)$. This is a different result, which shows that order matters.

### Equivalent single transformations

Some pairs of transformations have the same effect as one transformation:

- Two **reflections** in parallel lines give a **translation** in the direction perpendicular to the lines, through twice the distance between them.
- Two **reflections** in intersecting lines give a **rotation** about the point where the lines meet, through twice the angle between the lines.
- Two **translations** always combine to give one **translation** (add the vectors).
- Two **rotations** about the same centre combine to give a rotation about that centre (add the angles).
- A combination of a translation and a reflection in a line parallel to the translation gives a reflection (a "glide" reflection).

### Invariance

A point or property is **invariant** if it does not change under the transformation.

- Under a translation, the **shape, size and orientation** of the object do not change. The vector of the translation is the only change.
- Under a reflection, the mirror line is invariant: every point on the mirror line stays where it is.
- Under a rotation, the centre is invariant: it does not move.
- Under an enlargement, the centre is invariant and all **angles** stay the same.
- Some points may map onto themselves even if the shape moves. A point on the mirror line is its own image under reflection; the centre of rotation is its own image.

## Key terms

| Term | Meaning |
| --- | --- |
| Combination of transformations | Two or more transformations applied in order to a shape |
| Sequence | The order in which transformations are applied |
| Invariant | A point or property that does not change |
| Invariance | The property of staying the same under a transformation |
| Intermediate image | The shape after the first transformation, before the next one |
| Equivalent transformation | A single transformation with the same overall effect as a combination |
| Orientation | The clockwise or anticlockwise order of the vertices |
| Column vector | $\begin{pmatrix} x \\ y \end{pmatrix}$ describing a translation |
| Reflection | A flip in a mirror line |
| Rotation | A turn about a centre |

## Worked examples

**Worked example 1 (2 marks).** Point $P$ is at $(4, -1)$. It is reflected in the $x$-axis and then translated by $\begin{pmatrix} -3 \\ 5 \end{pmatrix}$. Work out the final coordinates of $P$.

- Reflection in the $x$-axis ($y = 0$) sends $(x, y)$ to $(x, -y)$: $(4, -1) \to (4, 1)$ (1 mark).
- Translation: $(4 - 3,\ 1 + 5) = (1, 6)$ (1 mark).

**Worked example 2 (3 marks).** Shape $A$ is rotated $90^\circ$ clockwise about the origin and then enlarged by scale factor $2$ from the origin. Point $(1, 2)$ is a vertex of $A$. Work out its final position.

- $90^\circ$ clockwise about the origin sends $(x, y)$ to $(y, -x)$: $(1, 2) \to (2, -1)$ (1 mark).
- Enlargement by scale factor $2$ from the origin doubles each coordinate: $(2, -1) \to (4, -2)$ (1 mark).
- The final position is $(4, -2)$ (1 mark).

**Worked example 3 (2 marks).** A shape is reflected in the line $x = 1$ and then reflected in the line $x = 5$. Describe the single transformation equivalent to these two reflections.

- The lines are parallel, so the combination is a **translation** (1 mark).
- The distance between the lines is $5 - 1 = 4$, so the translation is twice this distance in the perpendicular direction: a translation of $\begin{pmatrix} 8 \\ 0 \end{pmatrix}$ (1 mark).

**Worked example 4 (2 marks).** A shape is rotated $90^\circ$ clockwise about the origin. Which point is invariant under this rotation?

- The **origin** $(0, 0)$ is the centre of rotation (1 mark), and it maps to itself: $(0, 0) \to (0, 0)$ (1 mark).

## Exam technique and mark-scheme wording

- **Do the transformations in the order written.** Write a label (such as $A'$, $A''$) for each intermediate image so you do not lose track.
- **Show the intermediate step.** Even if you only need the final coordinates, writing the first result earns method marks.
- **Coordinates are written $(x, y)$**: horizontal first, then vertical.
- **Check the sign** after a reflection or rotation. A negative sign often marks the difference between a correct and incorrect answer.
- **Read "invariant" carefully.** It may ask for a point that stays fixed or a property (such as area or orientation) that stays the same.
- If asked to **describe the single transformation**, name the type and give its full description (vector, mirror line, or centre, angle and direction).
- For two reflections in parallel lines, the translation vector is **twice** the distance between the lines.

## Common examiner mistakes

- **Doing the transformations in the wrong order.** Always check which comes first.
- **Forgetting the intermediate image** and trying to do both in one step, then slipping.
- **Using the wrong sign** in a reflection or rotation.
- **Thinking the order never matters.** In general, combinations do not commute.
- **Describing an equivalent transformation vaguely** (for example "a translation right") without the distance or vector.
- **Saying the shape is invariant** when only a point or property is invariant.
- **Mixing up "invariant" with "unchanged" for shape position**: the shape moves, but its size and angles may be invariant.
- **Reflection in the $x$-axis changes the $x$-coordinate.** It changes the $y$-coordinate to its negative.

## Self-check quiz

1. Translate $(1, 4)$ by $\begin{pmatrix} 2 \\ -3 \end{pmatrix}$ and then reflect in the $y$-axis. Find the final point.
2. Reflect $(3, 2)$ in the $x$-axis. What are the new coordinates?
3. Which point is invariant under a rotation about the origin?
4. A shape is translated by $\begin{pmatrix} 4 \\ 1 \end{pmatrix}$ and then by $\begin{pmatrix} -1 \\ 3 \end{pmatrix}$. Write the single equivalent translation.
5. Are two reflections in parallel lines always equivalent to a translation? Explain.
6. Rotate $(2, 1)$ $90^\circ$ clockwise about the origin.
7. Enlarge $(2, 3)$ by scale factor $3$ from the origin and then translate by $\begin{pmatrix} 1 \\ -1 \end{pmatrix}$. Give the final point.
8. Under a reflection, what is invariant? Give one point and one property.

```youtube
id: f_o9UvTYVwM
title: Combining Transformations: how do I do them in order? | GCSE Maths Higher
channel: Study Slices
```

```youtube
id: _nju-e7F4RU
title: Mixed Transformations Answers - Corbettmaths
channel: corbettmaths
```

## Self-check answers

1. Translation: $(3, 1)$. Reflection in the $y$-axis: $(-3, 1)$ (1 mark each).
2. $(3, -2)$ (1 mark).
3. The **origin** $(0, 0)$ (1 mark).
4. $\begin{pmatrix} 4 + (-1) \\ 1 + 3 \end{pmatrix} = \begin{pmatrix} 3 \\ 4 \end{pmatrix}$ (1 mark).
5. **Yes** — the combination is a translation perpendicular to the lines through twice the distance between them (1 mark).
6. $(x, y) \to (y, -x)$: $(2, 1) \to (1, -2)$ (1 mark).
7. Enlargement: $(6, 9)$. Translation: $(7, 8)$ (1 mark each).
8. Any point on the mirror line is invariant (for example $(1, 1)$ on the line $y = x$) (1 mark); shape, size, angles or area are invariant properties (1 mark).
