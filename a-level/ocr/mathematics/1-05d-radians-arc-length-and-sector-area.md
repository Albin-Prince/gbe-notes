**Specification:** OCR A Level Mathematics A H240 — 1.05d Radians, arc length and sector area (Trigonometry).

## What you need to know

A **radian** is an alternative unit for measuring angles. Imagine walking along the edge of a circle of radius $r$. If you walk a distance equal to $r$ (one radius) along the circumference, the angle you turn through at the centre is **one radian**. Radians are the natural unit for circles and for calculus: the simple arc-length and sector-area formulae below only work when the angle is in radians.

**Analogy:** a degree is an arbitrary slice of a circle (1/360 of a turn), like cutting a pizza into 360 thin slices. A radian is chosen from the pizza itself: the angle whose crust length equals the radius. That is why the arc-length formula is simply $s=r\theta$ — arc length is just "radius times angle in radians".

### 1. Converting between degrees and radians

- $\pi$ radians $=180^\circ$, so $1$ radian $=\dfrac{180^\circ}{\pi}\approx57.3^\circ$.
- Degrees to radians: multiply by $\dfrac{\pi}{180}$.
- Radians to degrees: multiply by $\dfrac{180}{\pi}$.

Common conversions to know:

| Degrees | $30^\circ$ | $45^\circ$ | $60^\circ$ | $90^\circ$ | $180^\circ$ | $270^\circ$ | $360^\circ$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Radians | $\frac{\pi}{6}$ | $\frac{\pi}{4}$ | $\frac{\pi}{3}$ | $\frac{\pi}{2}$ | $\pi$ | $\frac{3\pi}{2}$ | $2\pi$ |

Set the calculator to **radian mode** (OCR expects radians in calculus and in small-angle work). In degree mode, $\sin 90$ gives about $0.894$ instead of $1$.

### 2. Arc length

For a circle of radius $r$ and an angle $\theta$ **in radians** at the centre:

$$s=r\theta$$

where $s$ is the **arc length** (the length of the curved edge of the sector). This follows from the definition: one radian corresponds to arc length $r$, so $\theta$ radians correspond to $r\theta$.

- **Perimeter of a sector** $=2r+s=2r+r\theta$.
- **Perimeter of a segment** $=$ arc length $+$ chord. The chord is $2r\sin\left(\dfrac{\theta}{2}\right)$ (from splitting the isosceles triangle in half).

**Finding a missing quantity:**

1. Rearrange for the unknown: $r=\dfrac{s}{\theta}$ or $\theta=\dfrac{s}{r}$.
2. Check that $\theta$ is in radians (convert first if it is given in degrees).
3. For a major arc (an angle larger than $\pi$), use the reflex angle in the same formula.

### 3. Sector area

For a circle of radius $r$ and angle $\theta$ **in radians**:

$$A=\tfrac12 r^2\theta$$

This is the fraction of the full circle: the full circle has area $\pi r^2$ for angle $2\pi$, so the sector is $\frac{\theta}{2\pi}\times\pi r^2=\frac12r^2\theta$.

- **Area of a segment** $=$ sector area $-$ triangle area $=\frac12 r^2\theta-\frac12 r^2\sin\theta$.
- **Area of a major sector:** use the reflex angle $2\pi-\theta$.
- Rearrangements: $r=\sqrt{\dfrac{2A}{\theta}}$ and $\theta=\dfrac{2A}{r^2}$.

### 4. Choosing the right formula

| Quantity | Formula (θ in radians) | Notes |
| --- | --- | --- |
| Arc length | $s=r\theta$ | Curved edge only |
| Sector perimeter | $2r+r\theta$ | Two radii plus the arc |
| Sector area | $\frac12 r^2\theta$ | Fraction $\frac{\theta}{2\pi}$ of $\pi r^2$ |
| Segment area | $\frac12 r^2\theta-\frac12r^2\sin\theta$ | Sector minus triangle |
| Chord length | $2r\sin\frac{\theta}{2}$ | Half the isosceles triangle |

### 5. Problem-solving steps

1. Sketch the circle, mark the centre and the sector or segment; label $r$ and $\theta$.
2. Convert any angle given in degrees to radians (multiply by $\pi/180$).
3. Decide whether the question needs arc length, sector area, segment area or perimeter.
4. Substitute into the formula and give the answer with the correct unit ($s$ in cm, $A$ in cm$^2$).
5. If an exact answer in terms of $\pi$ is requested, leave $\pi$ in the answer; otherwise round to 3 significant figures.

## Key terms

| Term | Meaning |
| --- | --- |
| Radian | The angle subtended at the centre of a circle by an arc equal to the radius |
| Arc | Part of the circumference of a circle |
| Arc length ($s$) | Length of the arc of a sector: $s=r\theta$ |
| Sector | The region bounded by two radii and an arc |
| Sector area | Area of that region: $\frac12r^2\theta$ |
| Segment | Region between a chord and an arc |
| Chord | Straight line joining two points on a circle |
| Major sector | The larger of the two sectors, with angle greater than $\pi$ |
| Minor sector | The smaller sector, with angle less than $\pi$ |
| Perimeter of a sector | Two radii plus the arc length: $2r+r\theta$ |
| Radian mode | Calculator mode that treats angle input as radians |
| Exact form | An answer left in terms of $\pi$ or surds |

## Worked examples

### Example 1: arc length and sector area (2 marks)

A sector has radius $6$ cm and angle $1.2$ radians. Find its arc length and its area, in exact form and to 3 s.f.

1. Arc length $s=r\theta=6\times1.2=7.2$ cm (A1).
2. Area $=\frac12(6)^2(1.2)=21.6$ cm$^2$ (A1).

### Example 2: converting degrees and finding arc length (3 marks)

A sector of a circle of radius $10$ cm has an angle of $60^\circ$. Find its perimeter.

1. $60^\circ=\dfrac{\pi}{3}$ radians (M1).
2. Arc length $=10\times\dfrac{\pi}{3}=\dfrac{10\pi}{3}$ cm (A1).
3. Perimeter $=2(10)+\dfrac{10\pi}{3}=20+\dfrac{10\pi}{3}=30.5$ cm (3 s.f.) (A1).

### Example 3: finding a radius (3 marks)

A sector of a circle has area $24$ cm$^2$ and angle $1.5$ radians. Find the radius, and hence the arc length.

1. $24=\frac12 r^2(1.5)$, so $r^2=\dfrac{2\times24}{1.5}=32$ (M1, A1).
2. $r=\sqrt{32}=4\sqrt2\approx5.66$ cm (3 s.f.) (A1).
3. Arc length $s=r\theta=\sqrt{32}\times1.5\approx8.49$ cm (3 s.f.).

### Example 4: area of a segment (4 marks)

A chord of a circle of radius $5$ cm subtends an angle of $\frac{2\pi}{3}$ radians at the centre. Find the area of the smaller segment.

1. Sector area $=\frac12(25)\left(\dfrac{2\pi}{3}\right)=\dfrac{25\pi}{3}=26.18$ cm$^2$ (M1, A1).
2. Triangle area $=\frac12(25)\sin\dfrac{2\pi}{3}=\dfrac{25}{2}\times\dfrac{\sqrt3}{2}=\dfrac{25\sqrt3}{4}=10.83$ cm$^2$ (M1, A1).
3. Segment area $=26.18-10.83=15.4$ cm$^2$ (3 s.f.).

## Exam technique and mark-scheme wording

- Write $s=r\theta$ or $A=\frac12r^2\theta$ before substituting; method marks (M1) come from the correct formula with the values put in.
- State that the angle is in radians, or that you have converted it: a conversion line such as "$60^\circ=\frac{\pi}{3}$" can earn a method mark.
- Use radians throughout a question unless told otherwise; keep $\pi$ exact until the final line if an exact answer is requested.
- An accuracy mark (A1) is given for the correct value with the correct unit; "cm" for length, "cm$^2$" for area.
- For a segment, show both the sector area and the triangle area separately before subtracting; each can carry a mark.
- When a question says "in terms of $\pi$" or "exact form", do not round to a decimal; for example $\frac{25\pi}{3}$.
- In "show that" questions, do not round intermediate values; substitute, simplify and reach the given value.
- If a diagram shows a major sector or reflex angle, use the larger angle and say so.

## Common examiner mistakes

1. Using degrees in $s=r\theta$ or $A=\frac12r^2\theta$. Correct: convert the angle to radians first; these formulae hold only in radians.
2. Using $s=r\theta$ but forgetting that a sector's perimeter also includes the two radii. Correct: perimeter $=2r+r\theta$.
3. Using the diameter instead of the radius in the formulae. Correct: check whether the question gives radius or diameter; halve the diameter first.
4. Forgetting the $\frac12$ in the sector area formula: writing $r^2\theta$. Correct: $A=\frac12r^2\theta$.
5. Finding the segment area as sector area alone, or triangle area alone. Correct: segment $=$ sector $-$ triangle.
6. Leaving the calculator in degree mode while working in radians (wrong values for $\sin$, $\cos$ and $\tan$). Correct: set radian mode.
7. Taking the negative root when solving $r^2=32$. Correct: a radius is positive, $r=\sqrt{32}$.
8. Mixing exact and rounded values: rounding the radius to 5.7 before finding the arc length. Correct: keep full accuracy and round only the final answer.

## Self-check quiz

1. Convert $150^\circ$ to radians, in terms of $\pi$.
2. Convert $\frac{5\pi}{6}$ radians to degrees.
3. A sector has radius $4$ cm and angle $\frac{\pi}{4}$ radians. Find its arc length and area, in exact form.
4. A sector has arc length $15$ cm and angle $2.5$ radians. Find its radius.
5. A sector of radius $12$ cm has area $54$ cm$^2$. Find its angle in radians.
6. Find the perimeter of a sector of radius $9$ cm and angle $\frac{2\pi}{3}$ radians, in exact form.
7. A chord of a circle of radius $6$ cm subtends $\frac{\pi}{2}$ radians at the centre. Find the area of the smaller segment, in exact form.
8. Why must angles be in radians when using $s=r\theta$?

```youtube
id: zjla0LCuiCE
title: Arc Length and Area of Sectors (radians) : ExamSolutions Maths Revision
channel: ExamSolutions
```

## Self-check answers

1. $150\times\dfrac{\pi}{180}=\dfrac{5\pi}{6}$ (1 mark).
2. $\dfrac{5\pi}{6}\times\dfrac{180}{\pi}=150^\circ$ (1 mark).
3. $s=4\times\dfrac{\pi}{4}=\pi$ cm (A1); $A=\frac12(16)\left(\dfrac{\pi}{4}\right)=2\pi$ cm$^2$ (A1).
4. $r=\dfrac{s}{\theta}=\dfrac{15}{2.5}=6$ cm (M1, A1).
5. $\theta=\dfrac{2A}{r^2}=\dfrac{2\times54}{144}=0.75$ radians (M1, A1).
6. Arc $=9\times\dfrac{2\pi}{3}=6\pi$ cm; perimeter $=18+6\pi$ cm (M1 for arc, A1 for adding radii).
7. Sector $=\frac12(36)\left(\dfrac{\pi}{2}\right)=9\pi$ cm$^2$; triangle $=\frac12(36)\sin\dfrac{\pi}{2}=18$ cm$^2$ (M1); segment $=9\pi-18$ cm$^2$ (A1).
8. The radian is defined by arc length equal to radius, so arc length is the angle measured in radians times the radius; in degrees the constant $\pi/180$ would be needed, so $s=r\theta$ holds only in radians (1 mark).
