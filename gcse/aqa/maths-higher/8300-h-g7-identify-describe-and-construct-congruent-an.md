**Specification:** AQA GCSE Mathematics 8300 (Higher tier) · **Sub-point:** G7 Identify, describe and construct congruent and similar shapes, including on coordinate axes · **Tier:** Higher

## What you need to know

A **transformation** is a way of moving or changing a shape on a grid. The starting shape is called the **object** and the shape after the transformation is called the **image**. This sub-point asks you to do three things with the four transformations (translation, reflection, rotation and enlargement):

- **identify** congruent and similar shapes;
- **describe** the transformation that maps one shape onto another;
- **construct** (draw) the image of a shape, including on coordinate axes.

### Congruent and similar shapes

Two shapes are **congruent** if they are exactly the same shape **and** the same size. Their matching sides are equal in length and their matching angles are equal. They may be turned over (reflected) or turned round (rotated) and still be congruent.

Two shapes are **similar** if they are the same shape but may be different sizes. Their matching angles are equal, and every matching pair of sides is multiplied by the same number called the **scale factor**.

$$ \text{similar: all angles equal, all sides multiplied by the same scale factor} $$

For example, a triangle with sides $3, 4, 5$ cm and a triangle with sides $6, 8, 10$ cm are similar (scale factor 2) but they are **not** congruent.

All congruent shapes are similar, but similar shapes are only congruent when the scale factor is 1.

| Transformation | Size changes? | Angles and shape change? | Image is... |
| --- | --- | --- | --- |
| Translation | No | No | Congruent |
| Reflection | No | No (but it is mirrored) | Congruent |
| Rotation | No | No | Congruent |
| Enlargement, scale factor $k \ne 1$ | Yes | No | Similar |

### The four transformations on coordinate axes

You must be able to give a **complete description** of each transformation. A partial description loses marks.

| Transformation | What a complete description must include |
| --- | --- |
| Translation | the column vector $\begin{pmatrix} a \\ b \end{pmatrix}$ |
| Reflection | the equation of the mirror line |
| Rotation | the angle, the direction (clockwise or anticlockwise) and the centre |
| Enlargement | the scale factor and the centre of enlargement |

### Translation

A translation slides the shape without turning or flipping it. It is described by a **column vector** $\begin{pmatrix} a \\ b \end{pmatrix}$: $a$ units right (negative means left) and $b$ units up (negative means down). Every point moves with the rule

$$ (x, y) \to (x + a,\ y + b) $$

Example: the point $(2, 7)$ translated by $\begin{pmatrix} 3 \\ -4 \end{pmatrix}$ goes to $(2 + 3, 7 - 4) = (5, 3)$.

### Reflection

A reflection flips the shape over a mirror line. The image is the mirror image of the object: it faces the opposite way. Useful mirror lines and their rules (for points):

| Mirror line | Rule for $(x, y)$ |
| --- | --- |
| $x$-axis | $(x, -y)$ |
| $y$-axis | $(-x, y)$ |
| $y = x$ | $(y, x)$ |
| $y = -x$ | $(-y, -x)$ |
| $x = a$ (vertical line) | $(2a - x, y)$ |
| $y = b$ (horizontal line) | $(x, 2b - y)$ |

Points on the mirror line do not move. The rule always uses a vertical, horizontal or $45^\circ$ diagonal mirror line at GCSE.

### Rotation

A rotation turns the shape about a fixed point called the **centre of rotation**. To describe a rotation completely, give:

1. the angle ($90^\circ$, $180^\circ$ or $270^\circ$);
2. the direction (clockwise or anticlockwise);
3. the centre (a point, often the origin).

For rotations about the origin, use these rules (Higher tier must know them):

| Rotation about $(0, 0)$ | Rule for $(x, y)$ |
| --- | --- |
| $90^\circ$ anticlockwise | $(-y, x)$ |
| $90^\circ$ clockwise | $(y, -x)$ |
| $180^\circ$ (clockwise or anticlockwise is the same) | $(-x, -y)$ |

For a rotation about another centre $C$: subtract $C$ from the point, apply the origin rule, then add $C$ back. You can also trace the shape on tracing paper, put the pencil on the centre and turn it.

### Enlargement

An enlargement makes a shape larger or smaller from a fixed **centre of enlargement**. Every point moves along a line from the centre. For a scale factor $k$:

$$ \text{image point} = C + k \,(\text{object point} - C) $$

- **Scale factor greater than 1**: the image is larger.
- **Fractional scale factor between 0 and 1** (for example $\tfrac12$): the image is smaller. Fractional scale factors are assessed at both tiers.
- **Negative scale factor (Higher tier only)**: the image appears on the **opposite side** of the centre of enlargement and is turned upside down (rotated $180^\circ$). The distance from the centre is $|k|$ times the object distance, but in the opposite direction.

For an enlargement, each length of the image is $|k|$ times the matching length of the object. Angles stay the same. The area of the image is $k^2$ times the area of the object.

### Constructing the image on a grid

1. Write down the coordinates of each vertex of the object, and label them $A, B, C, \dots$
2. Work out the new coordinates of each vertex using the rules above (or count squares along the vector, mirror line, turn or enlargement rays).
3. Plot the new vertices carefully and label them $A', B', C', \dots$
4. Join them in the same order and check the shape is the right way round (orientation).

For an enlargement, join each object vertex to the centre with a straight line and extend (or shorten) it by the scale factor. For a negative scale factor, extend the line in the other direction past the centre.

## Key terms

| Term | Meaning |
| --- | --- |
| Transformation | A rule that moves or changes a shape, such as translation, reflection, rotation or enlargement |
| Object | The starting shape before the transformation |
| Image | The shape after the transformation, usually labelled with dashes, e.g. $A'$ |
| Congruent | Exactly the same shape and size; matching sides and angles are equal |
| Similar | The same shape but a different size; angles are equal and sides share a scale factor |
| Scale factor | The multiplier between matching lengths of similar shapes or an enlargement |
| Translation | A slide by a column vector; the image is congruent and the same way up |
| Reflection | A flip in a mirror line; the image is congruent but faces the opposite way |
| Rotation | A turn about a centre; the image is congruent and the same way up |
| Enlargement | A size change from a centre by a scale factor; the image is similar |
| Centre of enlargement | The fixed point from which an enlargement is measured |
| Fractional / negative scale factor | A scale factor between $0$ and $1$ (smaller image) or less than $0$ (opposite side, upside down) |

## Worked examples

**Worked example 1 (exam style, 3 marks).** Triangle $A$ has vertices $(1, 0)$, $(3, 0)$ and $(1, 2)$. Triangle $B$ has vertices $(0, -1)$, $(0, -3)$ and $(2, -1)$. Describe fully the single transformation that maps $A$ onto $B$.

- Take one vertex: $(1, 0) \to (0, -1)$. Using the rule $(x, y) \to (y, -x)$ gives $(0, -1)$, so this is a rotation of $90^\circ$ clockwise about the origin (M1). Check a second vertex: $(3, 0) \to (0, -3)$ and $(1, 2) \to (2, -1)$ both fit (A1).
- Full description: **rotation, $90^\circ$ clockwise, centre $(0, 0)$** (A1 for the angle, direction and centre).

**Worked example 2 (exam style, 3 marks).** Rectangle $R$ has vertices $(0, 0)$, $(4, 0)$, $(4, 2)$ and $(0, 2)$. Construct the image of $R$ after an enlargement with scale factor $\tfrac12$ and centre $(0, 0)$.

- Each point is $\tfrac12$ of the way from the centre: multiply each coordinate by $\tfrac12$ (M1).
- Image vertices: $(0, 0)$, $(2, 0)$, $(2, 1)$ and $(0, 1)$ (A1).
- Plot and join them in the same order. The image is a rectangle $2$ units wide and $1$ unit high (the lengths are halved, area is $\tfrac14$ of the original) (A1).

**Worked example 3 (Higher tier, exam style, 3 marks).** Triangle $T$ has vertices $(2, 2)$, $(4, 2)$ and $(4, 3)$. Enlarge $T$ by scale factor $-2$ with centre $(1, 1)$. Find the coordinates of the image.

1. Use the rule image $= C + k(P - C)$ with $C = (1, 1)$ and $k = -2$ (M1).
2. For $(2, 2)$: $(2, 2) - (1, 1) = (1, 1)$; multiply by $-2$: $(-2, -2)$; add $(1, 1)$: $(-1, -1)$ (A1).
3. For $(4, 2)$: $(3, 1) \to (-6, -2) \to (-5, -1)$.
4. For $(4, 3)$: $(3, 2) \to (-6, -4) \to (-5, -3)$.
5. The image vertices are $(-1, -1)$, $(-5, -1)$ and $(-5, -3)$. The image is on the opposite side of the centre and is turned $180^\circ$ (upside down). Lengths are $2$ times as long, so the area is $4$ times as large.

**Worked example 4 (exam style, 2 marks).** Explain why triangle $P$ with sides $6$ cm, $8$ cm and $10$ cm is similar but not congruent to triangle $Q$ with sides $9$ cm, $12$ cm and $15$ cm.

- The sides of $Q$ are each $1.5$ times the matching sides of $P$: $6 \times 1.5 = 9$, $8 \times 1.5 = 12$, $10 \times 1.5 = 15$, so all sides share the same scale factor and the angles are equal (1 mark for similar).
- The shapes are not the same size, so they are not congruent (1 mark).

## Exam technique and mark-scheme wording

- **"Describe fully the single transformation..."** means give every detail. Typical mark split: translation 2 marks (vector, and that it is a translation); reflection 2 marks (line); rotation 3 marks (rotation, angle and direction, centre); enlargement 3 marks (scale factor, centre, and the word enlargement).
- Always start with the **name** of the transformation ("It is a rotation..."). A correct angle with no centre earns only part of the marks.
- For rotation, the direction matters: $90^\circ$ clockwise is not the same as $90^\circ$ anticlockwise. Use $270^\circ$ clockwise only if you also say it is $90^\circ$ anticlockwise.
- For enlargement, write the **scale factor and the centre** as coordinates: "enlargement, scale factor $-2$, centre $(1, 1)$".
- For **construct** questions, draw with a sharp pencil and a ruler. Label the image vertices $A'$, $B'$, $C'$ and leave your construction lines visible if they help.
- To **check** your transformation, test two vertices (or one vertex and the orientation). If the image faces the wrong way, it cannot be a translation or rotation alone.
- When explaining why two shapes are similar, state the **scale factor** and that the angles are equal. For congruence, give the matching equal sides and angles (or a congruence criterion such as SSS, SAS, ASA, RHS).
- For negative enlargement, describe the image as being on the **opposite side of the centre** and **inverted** (turned $180^\circ$). Do not forget the sign.
- The area of an enlarged shape scales by $(\text{scale factor})^2$, and the volume (for 3D shapes) by $(\text{scale factor})^3$.

## Common examiner mistakes

- **Giving an incomplete description.** "Rotated $90^\circ$" without the direction and centre, or "enlarged by 2" without the centre, loses marks. Give every detail.
- **Wrong rotation direction.** Check by testing one vertex: $(1, 0)$ rotated $90^\circ$ anticlockwise is $(0, 1)$, while $90^\circ$ clockwise is $(0, -1)$.
- **Forgetting that a reflection reverses orientation.** A reflected shape is congruent but is a mirror image; a translation or rotation is the same way round.
- **Treating similar shapes as congruent.** Congruent means the same size as well as the same shape. An enlargement gives a similar image unless the scale factor is $1$ or $-1$.
- **Multiplying by a fractional scale factor incorrectly.** A scale factor of $\tfrac12$ halves distances from the centre; do not double them. The area becomes $\tfrac14$, not $\tfrac12$.
- **Putting a negative enlargement on the same side of the centre.** A negative scale factor moves each point to the opposite side of the centre and turns the shape $180^\circ$.
- **Using the scale factor for area.** Lengths multiply by $k$, angles stay the same, and area multiplies by $k^2$.
- **Wrong sign in a translation vector.** $\begin{pmatrix} -3 \\ 2 \end{pmatrix}$ means $3$ left and $2$ up. Read the vector signs carefully.
- **Reflecting in the wrong line.** For the line $y = x$, swap the coordinates: $(x, y) \to (y, x)$. For the $x$-axis, negate $y$ only.

## Self-check quiz

1. State one transformation that always gives a congruent image and one that usually gives a similar (not congruent) image.
2. The point $A(4, 5)$ is translated by the column vector $\begin{pmatrix} -3 \\ 2 \end{pmatrix}$. Find the coordinates of the image.
3. Reflect the triangle with vertices $(1, 1)$, $(3, 1)$ and $(1, 4)$ in the $y$-axis. Write the coordinates of the image.
4. Rotate the point $(4, 1)$ by $90^\circ$ anticlockwise about the origin. Find the image.
5. Triangle $P$ has vertices $(2, 2)$, $(4, 2)$ and $(2, 3)$. Enlarge $P$ by scale factor $\tfrac12$ with centre $(0, 0)$. Write the vertices of the image.
6. Enlarge the point $(2, 3)$ by scale factor $-2$ with centre $(1, 1)$. Find the image.
7. Shape $A$ is enlarged by scale factor $3$. A side of $A$ is $4$ cm and the area of $A$ is $12\text{ cm}^2$. Find the matching side and the area of the image.
8. Explain why a reflection changes the orientation of a shape but a rotation does not.

```youtube
id: 0_hclyERGAw
title: Enlargements (Negative Scale Factor) - GCSE Higher Maths
channel: 1st Class Maths
```

```youtube
id: 22zNVcV_iKQ
title: Enlargement with fractional scale factors - Corbettmaths
channel: corbettmaths
```

## Self-check answers

1. Translation, reflection or rotation gives a congruent image (1 mark). Enlargement (with scale factor not 1 or $-1$) gives a similar image (1 mark).
2. $(4 - 3,\ 5 + 2) = (1, 7)$ (2 marks).
3. Apply $(x, y) \to (-x, y)$: $(-1, 1)$, $(-3, 1)$, $(-1, 4)$ (2 marks). The image is congruent and mirrored.
4. $90^\circ$ anticlockwise about the origin: $(x, y) \to (-y, x)$, so $(4, 1) \to (-1, 4)$ (1 mark).
5. Halve each coordinate: $(1, 1)$, $(2, 1)$ and $(1, 1.5)$ (2 marks). The image is similar and smaller.
6. $C + k(P - C) = (1, 1) + (-2)(1, 2) = (1, 1) + (-2, -4) = (-1, -3)$ (2 marks).
7. Matching side $= 4 \times 3 = 12$ cm (1 mark). Area $= 12 \times 3^2 = 12 \times 9 = 108\text{ cm}^2$ (1 mark).
8. A reflection flips the shape across a mirror line, so its handedness (the clockwise order of the vertices) is reversed (1 mark). A rotation turns the shape about a point without flipping it, so the clockwise order of the vertices stays the same (1 mark).
