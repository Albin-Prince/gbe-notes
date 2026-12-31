**Specification:** AQA GCSE Mathematics 8300 (Higher tier) · **Sub-point:** R12 Comparing lengths, areas and volumes using ratio notation and scale factors · **Tier:** Higher

## What you need to know

Two shapes are **similar** when one is an exact enlargement of the other. All the angles are the same, and every length in the larger shape is the same number of times the matching length in the smaller shape. That number is called the **linear scale factor**, $k$.

$$k = \frac{\text{length on the new shape}}{\text{length on the original shape}}$$

The key idea is that lengths, areas and volumes do **not** scale by the same number:

| What you compare | Scale factor | Ratio if lengths are $a:b$ |
| --- | --- | --- |
| Lengths (one dimension) | $k$ | $a : b$ |
| Areas (two dimensions) | $k^2$ | $a^2 : b^2$ |
| Volumes (three dimensions) | $k^3$ | $a^3 : b^3$ |

Think of it like a square tile. If you double the side length ($k = 2$), the square is made of $2 \times 2 = 4$ of the old tiles, so the area is $4$ times bigger ($k^2 = 2^2 = 4$). If you double every edge of a cube, it holds $2 \times 2 \times 2 = 8$ of the old cubes, so the volume is $8$ times bigger ($k^3 = 2^3 = 8$).

### Using ratio notation

If two similar shapes have lengths in the ratio $3:5$:

- the ratio of their areas is $3^2 : 5^2 = 9 : 25$;
- the ratio of their volumes is $3^3 : 5^3 = 27 : 125$.

To go **backwards** from areas or volumes to lengths, undo the power:

- length ratio $=$ square root of the area ratio;
- length ratio $=$ cube root of the volume ratio.

For example, an area ratio of $16:49$ means a length ratio of $\sqrt{16}:\sqrt{49} = 4:7$. A volume ratio of $8:27$ means a length ratio of $\sqrt[3]{8}:\sqrt[3]{27} = 2:3$.

### Working out a scale factor

Always find the **linear** scale factor first, then square or cube it:

- length to area: multiply by $k^2$;
- area to length: take the square root of the area scale factor to get $k$;
- length to volume: multiply by $k^3$;
- volume to surface area: take the cube root to get $k$, then use $k^2$;
- area to volume: go area $\to$ length (square root) $\to$ volume (cube).

**Mini example.** Two similar cubes have side lengths 2 cm and 6 cm. Linear scale factor $= 6 \div 2 = 3$. Area scale factor $= 3^2 = 9$. Volume scale factor $= 3^3 = 27$. So the ratio of their lengths is $1:3$, their surface areas is $1:9$, and their volumes is $1:27$.

**Mini example.** The areas of two similar shapes are in the ratio $25:64$. Then the ratio of their lengths is $\sqrt{25}:\sqrt{64} = 5:8$, and the ratio of their volumes is $5^3:8^3 = 125:512$.

### Link to similarity and trigonometric ratios

Similarity is the reason trigonometry works. In a right-angled triangle, $\sin$, $\cos$ and $\tan$ are ratios of two side lengths. If you make a similar triangle with the same acute angle, every side is multiplied by the same scale factor $k$, so the ratios stay the same:

$$\sin \theta = \frac{\text{opposite}}{\text{hypotenuse}} \quad \text{is the same for every size of similar triangle with angle } \theta$$

For example, a 30°-60°-90° triangle has opposite : hypotenuse $= 1:2$ at the 30° angle. A similar triangle with hypotenuse 20 cm has opposite side 10 cm. If one triangle has hypotenuse $8$ cm and the larger similar triangle has hypotenuse $12$ cm, the linear scale factor is $1.5$. Every side, including the opposite side found with $\sin 40^\circ$, is multiplied by $1.5$.

## Key terms

| Term | Meaning |
| --- | --- |
| Similar | Same shape, all angles equal and lengths in the same ratio |
| Linear scale factor ($k$) | The multiplier that takes a length on one shape to the matching length on the other |
| Area scale factor | The multiplier for an area, equal to $k^2$ |
| Volume scale factor | The multiplier for a volume, equal to $k^3$ |
| Ratio notation | Writing a comparison as $a:b$ |
| Corresponding | Matching parts of two similar shapes |
| Enlargement | A transformation that produces a similar shape |
| Pythagorean/trigonometric ratio | A fixed ratio of sides in a right-angled triangle, e.g. $\sin\theta$ |
| Surface area | The total area of all the faces of a solid |
| Capacity | The volume a container can hold, often in litres |

## Worked examples

**Worked example 1 (2 marks).** Two similar rectangles have lengths 4 cm and 7 cm. The area of the smaller rectangle is 24 cm². Work out the area of the larger rectangle.

1. Linear scale factor $= 7 \div 4 = 1.75$ (M1)
2. Area scale factor $= 1.75^2 = 3.0625$
3. Area $= 24 \times 3.0625 = 73.5$ cm² (A1)

**Worked example 2 (3 marks).** Two similar solid shapes have volumes 64 cm³ and 216 cm³. The surface area of the smaller shape is 40 cm². Work out the surface area of the larger shape.

1. Volume scale factor $= 216 \div 64 = 3.375 = 1.5^3$, so the linear scale factor is $1.5$. (M1)
2. Area scale factor $= 1.5^2 = 2.25$. (M1)
3. Surface area $= 40 \times 2.25 = 90$ cm². (A1)

**Worked example 3 (2 marks).** The areas of two similar shapes are in the ratio $25:49$. Write the ratio of their lengths and the ratio of their volumes.

1. Length ratio $= \sqrt{25}:\sqrt{49} = 5:7$. (B1)
2. Volume ratio $= 5^3:7^3 = 125:343$. (B1)

**Worked example 4 (3 marks).** The surface areas of two similar spheres are in the ratio $9:25$. The volume of the smaller sphere is 27 cm³. Work out the volume of the larger sphere.

1. Length ratio $= \sqrt{9}:\sqrt{25} = 3:5$, so the length scale factor from small to large is $\frac{5}{3}$. (M1)
2. Volume scale factor $= \left(\frac{5}{3}\right)^3 = \frac{125}{27}$. (M1)
3. Volume $= 27 \times \frac{125}{27} = 125$ cm³. (A1)

**Worked example 5 (4 marks, trigonometry link).** Two right-angled triangles are similar. The smaller has a hypotenuse of 8 cm and an angle of 40°. The larger has a hypotenuse of 12 cm. (a) Work out the side opposite the 40° angle in the smaller triangle, correct to 1 decimal place. (b) Use the scale factor to find the matching side in the larger triangle.

1. (a) $\sin 40^\circ = \dfrac{\text{opp}}{8}$ (M1)
2. $\text{opp} = 8 \sin 40^\circ = 5.142\ldots = 5.1$ cm (A1)
3. (b) Linear scale factor $= 12 \div 8 = 1.5$ (M1)
4. Opposite side $= 5.142\ldots \times 1.5 = 7.713\ldots = 7.7$ cm (A1). This is the same as $12\sin 40^\circ$, because similar triangles keep the same side ratio.

## Exam technique and mark-scheme wording

- **Decide which "dimension" is involved.** If the question gives lengths and asks for an area, square the scale factor. If it gives lengths and asks for a volume, cube it. Write the scale factor you are using so the examiner can see it.
- **Always find the linear scale factor first.** Even when areas or volumes are given, go through $k$: a volume scale factor is $k^3$, so the linear scale factor is its cube root.
- **Show the power.** Writing "$k^2 = 1.5^2 = 2.25$" earns the method mark even if the final arithmetic is wrong.
- **Keep ratios in the order asked.** "The ratio of their lengths" from smaller to larger stays smaller to larger. State which shape the numbers refer to.
- **Simplify ratio notation.** Write whole numbers in simplest form, for example $9:25$, not $0.36:1$.
- **Use correct units.** Area answers are in cm², m²; volume answers are in cm³, m³. Length answers are in cm, m.
- **Trigonometry link questions.** State the ratio from $\sin$, $\cos$ or $\tan$, then use the scale factor. A good sentence: "Since the triangles are similar, the side ratios are equal, so $\sin 40^\circ = \frac{\text{opp}}{8}$."
- **Model wording:** "Linear scale factor $= 7 \div 4 = 1.75$. Area scale factor $= 1.75^2 = 3.0625$. Area $= 24 \times 3.0625 = 73.5$ cm²."

## Common examiner mistakes

- **Using the linear scale factor for an area or volume.** Area needs $k^2$ and volume needs $k^3$.
- **Squaring instead of cubing for volume.** For $k = 3$, the volume factor is $27$, not $9$.
- **Forgetting to square root or cube root when going backwards.** An area ratio of $16:49$ gives a length ratio of $4:7$, not $16:49$.
- **Applying an area scale factor to a volume.** Areas are two-dimensional and volumes are three-dimensional; convert through the linear scale factor.
- **Mixing the order of the ratio.** If the ratio is $25:49$ and the question asks for the larger : smaller, the answer is $49:25$, not $25:49$.
- **Mixing units before finding the ratio.** Convert both lengths to the same unit first; 1 m = 100 cm.
- **Confusing surface area with volume.** A solid has a surface area in square units and a volume in cubic units.
- **Thinking a bigger similar triangle has different $\sin$, $\cos$ or $\tan$.** The angle is the same, so the ratios are the same; the sides are scaled by $k$.
- **Dividing the lengths the wrong way round.** The scale factor must be (new length) $\div$ (original length).

## Self-check quiz

1. Two similar triangles have corresponding sides 5 cm and 12 cm. Write the ratio of their areas in its simplest form.
2. The areas of two similar shapes are in the ratio $16:49$. Write the ratio of their lengths.
3. Two similar jugs have capacities 250 ml and 2000 ml. Write the ratio of their heights in its simplest form.
4. A small photograph measures 6 cm by 4 cm. It is enlarged so the longer side is 15 cm. Work out the area of the enlarged photograph.
5. Two similar solid shapes have volumes 27 cm³ and 125 cm³. The surface area of the smaller is 36 cm². Work out the surface area of the larger.
6. The volume of a small model car is 40 cm³. A similar model is 3 times as long. Work out the volume of the larger model.
7. The ratio of the surface areas of two similar spheres is $9:25$. Work out the ratio of their volumes.
8. A right-angled triangle has a hypotenuse of 10 cm and an angle of 35°. A similar right-angled triangle has a hypotenuse of 14 cm. Work out the side opposite the 35° angle in the larger triangle, correct to 1 decimal place.

```youtube
id: 0U1T_f5xb98
title: Similar Areas and Volumes - GCSE Higher Maths
channel: 1st Class Maths
```
```youtube
id: QMI90tONvzQ
title: Similar Shapes: Volumes
channel: corbettmaths
```

## Self-check answers

1. Length ratio $= 5:12$, so area ratio $= 5^2:12^2 = 25:144$. (M1, A1)
2. Length ratio $= \sqrt{16}:\sqrt{49} = 4:7$. (B1)
3. Capacities are volumes; volume ratio $= 250:2000 = 1:8$. Height ratio $= \sqrt[3]{1}:\sqrt[3]{8} = 1:2$. (M1, A1)
4. Linear scale factor $= 15 \div 6 = 2.5$. Area scale factor $= 2.5^2 = 6.25$. Original area $= 6 \times 4 = 24$ cm². Enlarged area $= 24 \times 6.25 = 150$ cm². (M1, A1)
5. Volume ratio $27:125 = 3^3:5^3$, so length ratio $= 3:5$ and area scale factor $= \left(\frac{5}{3}\right)^2 = \frac{25}{9}$. Surface area $= 36 \times \frac{25}{9} = 100$ cm². (M1, M1, A1)
6. Linear scale factor $= 3$, so volume scale factor $= 27$. Volume $= 40 \times 27 = 1080$ cm³. (M1, A1)
7. Area ratio $9:25$ gives length ratio $3:5$, so volume ratio $= 3^3:5^3 = 27:125$. (B1, B1)
8. Opposite side $= 14\sin 35^\circ = 8.029\ldots = 8.0$ cm. (M1, A1)
