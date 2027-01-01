**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 1 – mechanics, ME2.

## What you need to know

A **composite body** is made by joining or cutting simple shapes: rectangles, triangles, circles, semicircles, rods, wires and solids. If the body is **uniform** (same density everywhere), mass is proportional to **area** for a flat plate (a **lamina**), to **length** for a wire or framework, and to **volume** for a solid. So you can replace each part by a point mass at the part's own centre of mass, with mass proportional to its area, length or volume, and then use the particle formula from ME1:

$$\bar x=\frac{\sum m_i x_i}{\sum m_i},\qquad \bar y=\frac{\sum m_i y_i}{\sum m_i}.$$

**Analogy:** a flat cardboard letter cut from a big rectangle and a small square. You can think of the letter as the big rectangle plus the square, or as the whole rectangle minus the square you cut away. Both routes must give the same balance point.

### The method for any composite lamina, wire or solid

1. **Split** the body into simple standard parts (rectangles, triangles, circles, semicircles, or named solids).
2. **Make a table** with one row per part: its area (or length or volume) $A_i$, and the coordinates $(x_i,y_i)$ of that part's centre of mass.
3. **Symmetry first:** if the shape has a line of symmetry, the centre of mass lies on it — put the origin and axes on the line of symmetry to make one coordinate obvious.
4. **Holes** are entered as **negative area**: subtract both the area and the moment of the removed part.
5. **Add** the areas and the moments $A_i x_i$, $A_i y_i$.
6. **Divide:** $\bar x=\dfrac{\sum A_i x_i}{\sum A_i}$ and $\bar y=\dfrac{\sum A_i y_i}{\sum A_i}$. (For uniform bodies the common density cancels, so areas, lengths or volumes can be used in place of masses.)
7. **Check** the result lies inside the body's outline, between the extreme coordinates of the parts, and on any axis of symmetry.

### Standard centres of mass (given in the AQA formulae booklet)

| Shape (uniform) | Centre of mass | Notes |
| --- | --- | --- |
| Rod, length $L$ | Midpoint | Distance $L/2$ from each end |
| Rectangle $a\times b$ | Centre | At $(a/2,b/2)$ from a corner |
| Right-angled triangle, legs $a$ and $b$ | $\frac13$ along each leg from the right angle | In general the centroid is the average of the three vertices |
| Triangle with vertices $V_1,V_2,V_3$ | $(\bar x,\bar y)=\frac13(V_1+V_2+V_3)$ | Intersection of the medians; $\frac13$ of the median from the base (or $\frac23$ from the vertex) |
| Circular lamina, radius $r$ | Centre of the circle | — |
| Semicircular lamina, radius $r$ | $\dfrac{4r}{3\pi}$ from the diameter, on the axis of symmetry | From the formulae booklet |
| Semicircular arc, radius $r$ | $\dfrac{2r}{\pi}$ from the centre along the axis of symmetry | From the formulae booklet |
| Solid hemisphere, radius $r$ | $\dfrac{3r}{8}$ from the flat face, on the axis | From the formulae booklet |
| Solid cone, height $h$ | $\dfrac{h}{4}$ from the base, on the axis | From the formulae booklet |

**Reminder for triangles:** the centroid of a triangle is at the mean of its three vertices, so for vertices $(0,0)$, $(a,0)$ and $(0,b)$ it is $(a/3,\ b/3)$.

### Frameworks and wires

For a framework of thin uniform rods, mass is proportional to **length**. Treat each rod as a particle at its midpoint with "mass" equal to its length:

$$\bar x=\frac{\sum L_i x_i}{\sum L_i},\qquad \bar y=\frac{\sum L_i y_i}{\sum L_i}.$$

A **light** rod or string in a composite problem has no mass and is not included.

### Bodies made by removing a part

Enter the removed part with a negative area (or length or volume):

$$\bar x=\frac{A_1x_1-A_2x_2}{A_1-A_2}.$$

This works because "body $=$ whole shape minus the hole", and the limit of balance must still be at the centre of mass of what is left.

### Equilibrium link

The centre of mass of a composite body is the point above which the body balances. A body hung freely from a point rests with its centre of mass vertically below the point of suspension; a body on a plane will not topple while the vertical through its centre of mass lies inside its base. (Those consequences are developed in ME5–ME6.)

## Key terms

| Term | Meaning |
| --- | --- |
| Composite body | Body built from, or cut down from, simple standard shapes |
| Lamina | Flat plate of negligible thickness; mass proportional to area |
| Uniform | Constant density, so mass is proportional to area, length or volume |
| Centroid | Centre of mass of a uniform lamina, wire or solid (same point as the centre of mass) |
| Standard shapes | Rectangle, triangle, circle, semicircle, rod and named solids whose centres of mass are known |
| Hole (negative mass) | A removed region entered with negative area/length/volume in the table |
| Framework | Collection of thin uniform rods; mass proportional to length, each rod acting at its midpoint |
| Axis of symmetry | Line on which the centre of mass of a symmetric body must lie |
| Median of a triangle | Line from a vertex to the midpoint of the opposite side; the centroid lies on the medians |
| Moment about an axis | Area (or length or volume) $\times$ distance in a given direction |
| Semicircular lamina | Flat half-disc; centre of mass $\frac{4r}{3\pi}$ from the diameter |
| Balance point | Point under which the body rests in equilibrium; directly below the suspension point if hung freely |

## Worked examples

### Example 1 (5 marks)
A uniform lamina is made of a rectangle $6\,\text{cm}$ wide and $2\,\text{cm}$ high with a second rectangle $2\,\text{cm}$ wide and $4\,\text{cm}$ high standing on top of its left-hand end. Find the centre of mass of the L-shaped lamina.

1. Take the lower-left corner as $(0,0)$. The lower rectangle $A$ has area $6\times2=12$ and centre $(3,1)$. (M1, A1)
2. The upper rectangle $B$ has area $2\times4=8$ and centre $(1,\ 2+2)=(1,4)$. (A1)
3. Totals: area $=20$; $\sum Ax=12(3)+8(1)=36+8=44$; $\sum Ay=12(1)+8(4)=12+32=44$. (M1)
4. $\bar x=\dfrac{44}{20}=2.2\,\text{cm}$, $\bar y=\dfrac{44}{20}=2.2\,\text{cm}$. (A1)
5. Centre of mass is $(2.2,\ 2.2)\,\text{cm}$ from the lower-left corner; it lies inside the shape. ✓

### Example 2 (5 marks)
A square lamina of side $10\,\text{cm}$ has a square hole of side $4\,\text{cm}$ cut from it. The hole has its centre at $(8,2)$ when the lower-left corner of the square is $(0,0)$. Find the centre of mass of the plate that remains.

1. Original square: area $100$, centre $(5,5)$. Hole: area $16$, centre $(8,2)$; treat as negative. (M1, A1)
2. Remaining area $=100-16=84\,\text{cm}^2$. (A1)
3. $\bar x=\dfrac{100(5)-16(8)}{84}=\dfrac{500-128}{84}=\dfrac{372}{84}=\dfrac{31}{7}=4.43\,\text{cm}$. (M1, A1)
4. $\bar y=\dfrac{100(5)-16(2)}{84}=\dfrac{500-32}{84}=\dfrac{468}{84}=\dfrac{39}{7}=5.57\,\text{cm}$.
5. The centre of mass is $\left(\dfrac{31}{7},\ \dfrac{39}{7}\right)\text{cm}\approx(4.43,\ 5.57)\,\text{cm}$: it moves away from the hole, as expected.

### Example 3 (5 marks)
A uniform wire is bent into a shape consisting of a straight piece from $O(0,0)$ to $P(8,0)$ of length $8\,\text{cm}$ and a straight piece from $P(8,0)$ to $Q(8,6)$ of length $6\,\text{cm}$. Find the position of the centre of mass of the wire.

1. Mass is proportional to length. The horizontal piece has length $8$ and midpoint $(4,0)$; the vertical piece has length $6$ and midpoint $(8,3)$. (M1, A1)
2. Total length $=14$. (A1)
3. $\bar x=\dfrac{8(4)+6(8)}{14}=\dfrac{32+48}{14}=\dfrac{80}{14}=\dfrac{40}{7}\approx5.71\,\text{cm}$. (M1, A1)
4. $\bar y=\dfrac{8(0)+6(3)}{14}=\dfrac{18}{14}=\dfrac{9}{7}\approx1.29\,\text{cm}$.
5. Centre of mass is $\left(\dfrac{40}{7},\ \dfrac97\right)\text{cm}$ from $O$. Note it is not on the wire.

### Example 4 (6 marks)
A uniform lamina consists of a rectangle with vertices $(0,0)$, $(6,0)$, $(6,4)$, $(0,4)$ and a right-angled triangle with vertices $(0,4)$, $(6,4)$, $(0,7)$ attached above it. Find the centre of mass of the lamina.

1. Rectangle: area $24$, centre $(3,2)$. (M1, A1)
2. Triangle: area $\frac12\times6\times3=9$; its centroid is the mean of its vertices: $\left(\dfrac{0+6+0}{3},\ \dfrac{4+4+7}{3}\right)=(2,5)$. (M1, A1)
3. Total area $=33$; $\sum Ax=24(3)+9(2)=72+18=90$; $\sum Ay=24(2)+9(5)=48+45=93$. (M1)
4. $\bar x=\dfrac{90}{33}=\dfrac{30}{11}\approx2.73\,\text{cm}$, $\bar y=\dfrac{93}{33}=\dfrac{31}{11}\approx2.82\,\text{cm}$. (A1)
5. Centre of mass $\left(\dfrac{30}{11},\dfrac{31}{11}\right)\text{cm}$: inside the rectangle, pulled up and left by the triangle. ✓

## Exam technique and mark-scheme wording

- **Draw a diagram with axes** and write the coordinates of the centre of mass of each part on it. Marks are given for using the **correct standard centre of mass** of each part (for example the centroid of a triangle, or the midpoint of a rod).
- **Say which measure you are using**: "for a uniform lamina, mass is proportional to area, so areas may replace masses"; the marks accept this statement and then area arithmetic.
- **Show the table totals** $\sum A_i$, $\sum A_ix_i$, $\sum A_iy_i$; the method marks attach to these sums.
- **Holes**: write the hole's area as negative explicitly ("area $=-16$"), not just subtract at the end. Examiners report that an omitted hole is the most common error.
- **For frameworks**: state "length is proportional to mass for a uniform wire" and list the midpoint and length of each rod.
- **Give the final answer with a reference point and units**: "$(\bar x,\bar y)=(2.2,\ 2.2)\,\text{cm}$ from the lower-left corner" (or give the exact fractions).
- **"Show that the centre of mass is at ..."**: substitute your totals into $\bar x=\sum A_ix_i/\sum A_i$ and show the value; the last mark is for the correct conclusion, so keep exact fractions until the end.
- AO2/AO3 marks appear in **modelling** parts: uniform thickness and density are assumptions; a real plate has a finite thickness and the hole changes the balance; say how the centre of mass shifts when a part is moved or a mass is added ("the centre of mass moves towards the added or heavier part, and away from a hole").

## Common examiner mistakes

1. **Forgetting to subtract the hole's moment.** Entering the hole as negative area means both its area and its moments are negative: $\sum Ax$ must include $-A_{\text{hole}}x_{\text{hole}}$.
2. **Using the wrong coordinate for a triangle.** The centroid is the mean of the three vertices (equivalently $\frac13$ of the way across from each side), not the right-angle corner or the midpoint of the hypotenuse.
3. **Using area for a wire.** For a wire or framework, mass is proportional to **length**; use lengths and midpoints of the pieces.
4. **Using the wrong semicircle formula.** A semicircular **lamina** has its centre of mass $\frac{4r}{3\pi}$ from the diameter; a semicircular **wire arc** has it $\frac{2r}{\pi}$ from the centre. Use the formula booklet value for the shape in the question.
5. **Dividing by the wrong total.** Divide by the area (or length) of the **remaining** body, not the original shape including the hole.
6. **Forgetting the origin.** Coordinates must be given relative to stated axes; check the answer lies inside the outline.
7. **Using diameters instead of radii, or forgetting to add the rectangle's top to a triangle's centroid.** Add the $y$-coordinate of the join to the centroid measured from the join.
8. **Treating a light rod as having mass.** Light means negligible mass; only the attached masses count.

## Self-check quiz

1. A uniform lamina is made of a rectangle $4\,\text{cm}$ by $2\,\text{cm}$ and a rectangle $2\,\text{cm}$ wide by $6\,\text{cm}$ high attached to its right-hand side. Taking the lower-left corner of the first rectangle as $(0,0)$, find the centre of mass.
2. A square lamina of side $6\,\text{cm}$ has a square hole of side $2\,\text{cm}$ cut from its middle. State the centre of mass and explain your answer.
3. A rectangular plate $12\,\text{cm}$ by $4\,\text{cm}$ has a square hole $4\,\text{cm}$ by $4\,\text{cm}$ cut from its right-hand end (so the hole occupies the right-hand end of the plate). Taking the lower-left corner as $(0,0)$, find the centre of mass of the remaining plate.
4. A triangular lamina has vertices $(0,0)$, $(9,0)$ and $(0,6)$. Find its centroid.
5. A uniform wire consists of a horizontal piece from $(0,0)$ to $(10,0)$ and a vertical piece from $(10,0)$ to $(10,10)$ (both in cm). Find the centre of mass of the wire.
6. A semicircular lamina has radius $6\,\text{cm}$. State the distance of its centre of mass from the diameter. Use the formula booklet value.
7. A uniform lamina consists of a rectangle $6\,\text{cm}$ by $4\,\text{cm}$ with a semicircle of diameter $4\,\text{cm}$ attached above it. The semicircle's diameter lies along the top edge of the rectangle, centred on it. Find the height of the centre of mass above the base of the rectangle, and state its distance from the left edge.
8. Explain why a hole is entered into the table as negative area.

```youtube
id: Zl22EWezJT4
title: OCR MEI Mechanics Minor G: Centre of Mass: 07 Compound Shape of Rectangles Example 1
channel: TLMaths
```

```youtube
id: T8pvFN572yQ
title: Centres of Mass : Composite Laminas (1): ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. Part A: $4\times2=8$, centre $(2,1)$; part B: $2\times6=12$, centre $(4+1,\ 3)=(5,3)$. Total $20$; $\sum Ax=8(2)+12(5)=16+60=76$, $\bar x=3.8$; $\sum Ay=8(1)+12(3)=8+36=44$, $\bar y=2.2$. Centre of mass $(3.8,\ 2.2)\,\text{cm}$.
2. By symmetry about both the horizontal and vertical lines through the middle, the centre of mass is at the centre of the square, $(3,3)\,\text{cm}$ from a corner. Removing a central square does not move the balance point.
3. Rectangle: area $48$, centre $(6,2)$. Hole: area $16$, centre $(10,2)$, taken negative. Remaining area $32$. $\bar x=\dfrac{48(6)-16(10)}{32}=\dfrac{288-160}{32}=\dfrac{128}{32}=4\,\text{cm}$; $\bar y=2\,\text{cm}$ by symmetry about the horizontal midline. Centre of mass $(4,2)\,\text{cm}$.
4. Centroid $=\left(\dfrac{0+9+0}{3},\dfrac{0+0+6}{3}\right)=(3,2)$.
5. Horizontal piece: length $10$, midpoint $(5,0)$; vertical piece: length $10$, midpoint $(10,5)$. Total $20$; $\bar x=\dfrac{10(5)+10(10)}{20}=\dfrac{150}{20}=7.5$; $\bar y=\dfrac{10(0)+10(5)}{20}=\dfrac{50}{20}=2.5$. Centre of mass $(7.5,\ 2.5)\,\text{cm}$.
6. Distance from the diameter $=\dfrac{4r}{3\pi}=\dfrac{24}{3\pi}=\dfrac{8}{\pi}\approx2.55\,\text{cm}$ (3 s.f.), on the axis of symmetry.
7. Rectangle: area $24$, centre height $2$. Semicircle: radius $2$, area $\frac12\pi(2)^2=2\pi=6.283$, centre height $4+\dfrac{4(2)}{3\pi}=4+\dfrac{8}{3\pi}=4.849$. Total area $24+2\pi=30.283$. $\bar y=\dfrac{24(2)+2\pi(4.849)}{30.283}=\dfrac{48+30.466}{30.283}=\dfrac{78.466}{30.283}=2.59\,\text{cm}$ (3 s.f.). The $x$-coordinate is $3\,\text{cm}$ from the left edge by symmetry.
8. The remaining body is the original shape **minus** the material removed. Its moment about any axis is (moment of the whole) $-$ (moment of the removed part), and its area is (area of whole) $-$ (area removed). Using negative area for the hole does both subtractions in the same sum, and gives the centre of mass of what is left.
