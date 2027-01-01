**Specification:** OCR A Level Mathematics A H240 — 1.05c Area of a triangle (Trigonometry).

## What you need to know

The usual formula for the area of a triangle is $\frac12\times\text{base}\times\text{perpendicular height}$. That needs a right angle, because the height must be measured at $90^\circ$ to the base. When a triangle has no right angle and you know two sides and the angle between them, the **sine area formula** gives the area directly:

$$\text{Area}=\tfrac12 ab\sin C$$

Here $a$ and $b$ are two sides of the triangle and $C$ is the **included angle** — the angle between those two sides. Any pair of sides with the angle between them works, for example $\frac12 bc\sin A$ or $\frac12 ac\sin B$.

**Analogy:** the formula is the right-angled area rule with the height replaced. If you take side $b$ as the base, the perpendicular height is $a\sin C$ (opposite over hypotenuse in the small right-angled triangle you can draw). So area $=\frac12\times b\times a\sin C$. The $\sin C$ is standing in for "vertical height".

### 1. Why the formula works

1. Take sides $a$ and $b$ meeting at angle $C$, and treat side $b$ as the base.
2. Drop a perpendicular from the opposite vertex to the line of side $b$. Its length is the height $h$.
3. In the right-angled triangle formed, $\sin C=\dfrac{h}{a}$, so $h=a\sin C$.
4. Substitute into the basic area formula: Area $=\frac12\times b\times h=\frac12 ab\sin C$.

### 2. Using the formula

1. Find the two sides that are given (or that you can work out) and check that the angle you know is **between** them.
2. If you have two sides and an angle that is not between them, first use the sine or cosine rule to find an included angle.
3. Substitute into Area $=\frac12 ab\sin C$. Keep the units squared, for example cm$^2$.
4. If the question asks for a maximum area (for example a triangle with fixed sides $a$ and $b$), note that area is greatest when $\sin C=1$, that is $C=90^\circ$, giving $\frac12 ab$.

### 3. Rearranging to find a side or an angle

The formula can be rearranged to find a missing quantity when the area is known:

- $\sin C=\dfrac{2A}{ab}$, so $C=\sin^{-1}\left(\dfrac{2A}{ab}\right)$ (or $180^\circ-C$ if the triangle is known to be obtuse).
- $a=\dfrac{2A}{b\sin C}$ and $b=\dfrac{2A}{a\sin C}$.

If the angle $C$ could be acute or obtuse, read the question: a triangle with the two possible angles has the **same area** because $\sin C=\sin(180^\circ-C)$, so extra information (a diagram, the largest angle, a length) is needed to decide.

### 4. Degrees and radians

The formula is the same in both measures: $\text{Area}=\frac12 ab\sin C$ with $C$ in degrees or in radians, as long as the calculator is in the matching mode. In radians, $\sin\frac{\pi}{6}=\frac12$ and $\sin\frac{\pi}{2}=1$.

### 5. Combinations you will meet

- **Area of a quadrilateral** split into two triangles: find the diagonal with the cosine rule, then add the two triangle areas. Alternatively use Area $=\frac12 d_1 d_2\sin\theta$ for a quadrilateral whose diagonals $d_1$, $d_2$ cross at angle $\theta$.
- **Area of a segment** (a chord cuts a circle): sector area minus triangle area, $\frac12 r^2\theta-\frac12 r^2\sin\theta$, with $\theta$ in radians.
- **Triangle from coordinates or vectors:** find two side lengths and the included angle, or use vectors if they are given.

## Key terms

| Term | Meaning |
| --- | --- |
| Included angle | The angle between two given sides |
| Sine area formula | Area $=\frac12 ab\sin C$ for two sides and the included angle |
| Perpendicular height | The height measured at right angles to the base |
| Quadrilateral | A four-sided shape; split it into two triangles to find its area |
| Segment | The region between a chord and an arc of a circle |
| Sector | The region between two radii and an arc |
| Radian | The angle unit where $\pi$ rad $=180^\circ$ |
| Acute angle | An angle between $0^\circ$ and $90^\circ$ |
| Obtuse angle | An angle between $90^\circ$ and $180^\circ$ |
| Exact value | A value written as a surd or fraction rather than a decimal |

## Worked examples

### Example 1: area from two sides and the included angle (2 marks)

A triangle has sides $8.0$ cm and $5.0$ cm with an included angle of $30^\circ$. Find its area.

1. Area $=\frac12\times8.0\times5.0\times\sin30^\circ$ (M1 for correct substitution).
2. Area $=20\times0.5=10$ cm$^2$ (A1).

### Example 2: finding an angle from the area (3 marks)

A triangle has area $12$ cm$^2$, side $a=6.0$ cm and side $b=8.0$ cm. Find the possible values of the included angle $C$.

1. $\sin C=\dfrac{2A}{ab}=\dfrac{2\times12}{6.0\times8.0}$ (M1).
2. $\sin C=0.5$, so $C=\sin^{-1}(0.5)=30^\circ$ (A1).
3. The obtuse value is $180^\circ-30^\circ=150^\circ$; both give the same area, so $C=30^\circ$ or $150^\circ$ (A1).

### Example 3: area in radians (2 marks)

A triangle has two sides of length $6$ cm and $4$ cm with included angle $\frac{\pi}{3}$ radians. Find the area.

1. Area $=\frac12(6)(4)\sin\frac{\pi}{3}$ (M1).
2. $\sin\frac{\pi}{3}=\frac{\sqrt3}{2}$, so Area $=12\times\dfrac{\sqrt3}{2}=6\sqrt3$ cm$^2\approx10.4$ cm$^2$ (A1).

### Example 4: area of a segment (3 marks)

A circle has radius $5$ cm. A chord subtends an angle of $1.2$ radians at the centre. Find the area of the smaller segment.

1. Sector area $=\frac12 r^2\theta=\frac12(25)(1.2)=15$ cm$^2$ (M1).
2. Triangle area $=\frac12 r^2\sin\theta=\frac12(25)\sin1.2=25\times0.4660=11.65$ cm$^2$ (M1).
3. Segment area $=15-11.65=3.35$ cm$^2$ (3 s.f.) (A1).

## Exam technique and mark-scheme wording

- A method mark (M1) is earned for substituting the correct two sides and the angle **between** them into $\frac12 ab\sin C$; an accuracy mark (A1) for the value with units.
- "Show that the area is ..." means you must show the substitution and the evaluation to the given value; do not round early.
- If the question says "exact form", leave surds and $\sqrt3$ in the answer instead of a decimal.
- When the area is given and you must find an angle, write the rearrangement $\sin C=\frac{2A}{ab}$ (M1) and then find $\sin^{-1}$ (A1); mention the obtuse possibility if the question allows it (A1).
- Areas have units squared ($\text{cm}^2$, $\text{m}^2$). Marks are not given for an answer with the wrong or missing unit where units are required.
- In radians questions, check the calculator mode. OCR expects you to work in radians in calculus, arc/sector and small-angle questions, so answers in $\pi$ form are accepted and often expected.
- If a question says "largest possible area", quote $C=90^\circ$ (a right angle) and show the maximum $\frac12 ab$.

## Common examiner mistakes

1. Using two sides and an angle that is **not** between them in $\frac12 ab\sin C$. Correct: the angle must be included; otherwise find the included angle first.
2. Using the wrong angle: writing $\frac12 ab\sin A$ when $a$ and $b$ meet at $C$. Correct: match the angle to the vertex where the two sides meet.
3. Forgetting the $\frac12$. Correct: Area $=\frac12 ab\sin C$.
4. Using degrees in a radians question (or the reverse) and getting a wrong value. Correct: check the mode; $\sin\frac{\pi}{6}=\frac12$.
5. Giving only the acute angle when finding an angle from the area. Correct: the obtuse partner $180^\circ-\theta$ gives the same sine, so consider both unless the question rules one out.
6. Rounding the area to 1 s.f. or to an inappropriate degree of accuracy. Correct: 3 significant figures unless told otherwise.
7. Confusing segment area with sector area: using sector area alone. Correct: segment $=$ sector $-$ triangle ($\frac12r^2\theta-\frac12r^2\sin\theta$).
8. Forgetting units squared on the final area. Correct: write cm$^2$ or m$^2$.

## Self-check quiz

1. Find the area of a triangle with sides $7$ cm and $9$ cm including an angle of $40^\circ$.
2. Find the area of an equilateral triangle of side $6$ cm, using the sine formula.
3. A triangle has area $15$ cm$^2$, $a=5$ cm and $b=12$ cm. Find the possible values of the included angle.
4. Find the area of a triangle with sides $4$ cm and $5$ cm and included angle $\frac{\pi}{4}$ radians, in exact form.
5. A triangle has sides $6$ cm and $8$ cm. What angle between them gives the largest area, and what is that area?
6. Find the area of the smaller segment of a circle of radius $8$ cm cut off by a chord subtending $1.5$ radians at the centre.
7. In $\frac12 ab\sin C$, if $a$ is doubled and $C$ is $30^\circ$, how does the area change?
8. Explain why two different angles can give the same triangle area when $a$ and $b$ are fixed.

```youtube
id: eUJdseG2j40
title: Area of a Triangle - 1/2 absin(C) - GCSE Higher Maths
channel: 1st Class Maths
```

## Self-check answers

1. Area $=\frac12(7)(9)\sin40^\circ=31.5\times0.6428=20.2$ cm$^2$ (3 s.f.) (M1, A1).
2. Area $=\frac12(6)(6)\sin60^\circ=18\times\frac{\sqrt3}{2}=9\sqrt3\approx15.6$ cm$^2$ (M1, A1).
3. $\sin C=\frac{2\times15}{5\times12}=0.5$ (M1), so $C=30^\circ$ or $150^\circ$ (A1 for both).
4. Area $=\frac12(4)(5)\sin\frac{\pi}{4}=10\times\frac{\sqrt2}{2}=5\sqrt2$ cm$^2$ (M1, A1).
5. Largest area when $\sin C=1$, so $C=90^\circ$ (1 mark); Area $=\frac12(6)(8)(1)=24$ cm$^2$ (1 mark).
6. Sector $=\frac12(64)(1.5)=48$ cm$^2$; triangle $=\frac12(64)\sin1.5=32\times0.9975=31.92$ cm$^2$ (M1); segment $=16.1$ cm$^2$ (3 s.f.) (A1).
7. Area doubles, because the area is proportional to $a$; $\sin30^\circ=\frac12$ is unchanged (1 mark).
8. Because $\sin\theta=\sin(180^\circ-\theta)$: an acute angle and its obtuse partner have the same sine, so they give the same area for the same pair of sides (1 mark).
