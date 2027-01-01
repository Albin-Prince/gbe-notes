**Specification:** OCR A Level Mathematics A H240 — 1.10f Distance between points (Vectors).

## What you need to know

The **distance** between two points is the magnitude of the vector joining them. In coordinates this is the distance formula, which is just Pythagoras applied to the difference vector. In three dimensions it is the same formula with a third squared difference.

**Analogy:** to find the distance between two places on a grid you do not need a ruler on a slant: you work out how far apart they are east–west and north–south (the differences in the coordinates), and then use Pythagoras on those two steps. Each coordinate difference is one leg of a right-angled triangle.

### 1. Distance in two dimensions

For $A(x_1,y_1)$ and $B(x_2,y_2)$:

$$AB=|\overrightarrow{AB}|=\sqrt{(x_2-x_1)^2+(y_2-y_1)^2}.$$

Numbered method:

1. Compute the difference vector $\overrightarrow{AB}=\mathbf{b}-\mathbf{a}=\binom{x_2-x_1}{y_2-y_1}$.
2. Square each component.
3. Add the squares.
4. Take the positive square root and simplify the surd or round as requested.

The order of subtraction does not matter for the distance, because each difference is squared: $(x_2-x_1)^2=(x_1-x_2)^2$.

### 2. Distance in three dimensions

For $A(x_1,y_1,z_1)$ and $B(x_2,y_2,z_2)$:

$$AB=\sqrt{(x_2-x_1)^2+(y_2-y_1)^2+(z_2-z_1)^2}.$$

Every difference is squared. Always give all three differences before simplifying, so that the method is clear.

### 3. Distance from the origin

The distance from the origin $O$ to $P$ is the magnitude of the position vector $\mathbf{p}$:

$$OP=|\mathbf{p}|=\sqrt{x^2+y^2} \quad\text{(2-D)},\qquad \sqrt{x^2+y^2+z^2} \quad\text{(3-D)}.$$

### 4. Lengths of segments and triangles

- The **length** of a line segment $AB$ is $AB=|\overrightarrow{AB}|$.
- To show a triangle is **isosceles**, show two sides have equal length.
- To show a triangle is **equilateral**, show all three sides are equal.
- To show a quadrilateral is a **rhombus**, show all four sides equal; to show a **rectangle**, check both pairs of opposite sides are equal and the diagonals are equal in length (or use a right-angle check from gradients in coordinate geometry).
- To show a **right angle** at $B$, check $\overrightarrow{BA}$ and $\overrightarrow{BC}$: in this part of the specification, right angles are usually checked with gradients or by Pythagoras $AB^2+BC^2=AC^2$.

### 5. Finding an unknown coordinate or constant

If a distance is given, square the equation to remove the root first:

1. Write $|\overrightarrow{AB}|=d$, so $(x_2-x_1)^2+(y_2-y_1)^2=d^2$.
2. Substitute the known values.
3. Solve the resulting equation for the unknown; remember that a square gives two possible signs, and reject any value that contradicts the question's geometry.
4. Check by substituting back.

Example: $A=(1,2)$ and $B=(4,k)$ with $AB=5$. Then $3^2+(k-2)^2=25$, so $(k-2)^2=16$, $k-2=\pm4$, giving $k=6$ or $k=-2$; both are valid unless the diagram or context rules one out.

### 6. Exact answers and rounding

- Simplify square roots: $\sqrt{72}=\sqrt{36\times2}=6\sqrt{2}$.
- Leave the answer as an exact surd unless a decimal is requested; if rounding, give 3 significant figures unless told otherwise.
- Distances are positive. A negative result signals a sign slip.

## Key terms

| Term | Meaning |
| --- | --- |
| Distance | The length of the line segment between two points, the same as the magnitude of the connecting vector |
| Difference vector | $\overrightarrow{AB}=\mathbf b-\mathbf a$, the components of which are the coordinate differences |
| Position vector | The vector from the origin to a point; its magnitude is the distance from the origin |
| Isosceles triangle | A triangle with two equal side lengths |
| Equilateral triangle | A triangle with all three sides equal |
| Rhombus | A quadrilateral with all four sides equal in length |
| Pythagoras' theorem | $a^2+b^2=c^2$ for a right-angled triangle; the basis of the distance formula |
| Surd | An exact square root, simplified if possible, such as $6\sqrt{2}$ |
| Magnitude | The length of a vector, always positive |
| 3-D distance formula | $\sqrt{(x_2-x_1)^2+(y_2-y_1)^2+(z_2-z_1)^2}$ |

## Worked examples

### Example 1: distance between two 2-D points (2 marks)

Find the distance between $A(-1,2)$ and $B(3,5)$.

1. $\overrightarrow{AB}=\binom{3-(-1)}{5-2}=\binom{4}{3}$ (M1).
2. $|\overrightarrow{AB}|=\sqrt{4^2+3^2}=\sqrt{25}=5$ (A1).

### Example 2: distance in 3-D (2 marks)

Find the distance between $P(1,2,3)$ and $Q(4,6,15)$.

1. $PQ=\sqrt{(4-1)^2+(6-2)^2+(15-3)^2}$ (M1).
2. $=\sqrt{9+16+144}=\sqrt{169}=13$ (A1).

### Example 3: showing a triangle is isosceles (3 marks)

The points $A(1,1)$, $B(4,5)$ and $C(7,1)$ are given. Show that triangle $ABC$ is isosceles.

1. $AB=\sqrt{3^2+4^2}=\sqrt{25}=5$ (M1).
2. $BC=\sqrt{(7-4)^2+(1-5)^2}=\sqrt{9+16}=5$ (M1).
3. $AB=BC=5$, so two sides are equal and the triangle is isosceles (A1).

### Example 4: finding an unknown coordinate (3 marks)

$A=(2,1)$ and $B=(k,7)$ with $AB=10$. Find the possible values of $k$.

1. $(k-2)^2+(7-1)^2=100$ (M1).
2. $(k-2)^2=100-36=64$ (M1).
3. $k-2=\pm8$, so $k=10$ or $k=-6$ (A1).

## Exam technique and mark-scheme wording

- Show the difference vector or the three squared differences before taking the root: that working line is the method mark.
- "Show that the distance is $13$" needs a full calculation ending with the value; a labelled diagram alone earns nothing.
- When a distance is given and a coordinate is unknown, square the distance equation immediately. Keep both signs of the square root unless the context (for example a point in the first quadrant) rules one out.
- Simplify surds fully: $\sqrt{50}=5\sqrt{2}$, not $\sqrt{50}$ left un-simplified.
- For "is $ABC$ right-angled at $B$?", use the converse of Pythagoras: check whether $AB^2+BC^2=AC^2$. Write the three squared lengths and the comparison.
- Distances must be positive; if you get a negative or imaginary result, find the arithmetic slip and correct it.
- On a 3-D question, write all three components clearly; leaving out the $z$-difference loses the method mark.

## Common examiner mistakes

1. Forgetting to square the differences: writing $\sqrt{(4-1)+(6-2)}$. Correct: $\sqrt{(4-1)^2+(6-2)^2}$.
2. Subtracting in inconsistent orders: using $x_2-x_1$ but $z_1-z_2$. Correct: consistent end minus start (or start minus end) for every component; the squares make the overall sign irrelevant but consistency avoids slips.
3. Taking the wrong root when finding an unknown coordinate: giving only $k=10$ when $k=-6$ also works. Correct: solve $(k-2)^2=64$ as $k-2=\pm8$.
4. Leaving a surd in an un-simplified form: $\sqrt{32}$ instead of $4\sqrt{2}$. Correct: simplify fully.
5. Finding the squared distance but calling it the distance: writing $AB=25$. Correct: $AB=\sqrt{25}=5$.
6. Using the magnitude of one position vector instead of the difference vector: finding $|\mathbf b|$ rather than $|\mathbf b-\mathbf a|$. Correct: distance between points is the magnitude of the difference vector.
7. Writing a negative distance after a sign slip. Correct: distance is a magnitude and cannot be negative.
8. Checking only one pair of sides when asked to prove a rhombus. Correct: show all four side lengths are equal (or use vector equality of opposite sides and one side length).

## Self-check quiz

1. Find the distance between $A(0,0)$ and $B(5,12)$.
2. Find the distance between $P(-2,3)$ and $Q(4,11)$.
3. Find the distance between $R(1,0,2)$ and $S(4,4,14)$.
4. $A=(3,1)$ and $B=(x,9)$ with $AB=10$. Find the possible values of $x$.
5. Show that the points $A(0,0)$, $B(3,4)$ and $C(3,-4)$ form an isosceles triangle with $AB=AC$.
6. Find the distance from the origin to the point $(2,10,11)$.
7. The vector $\overrightarrow{AB}=5\mathbf{i}-12\mathbf{j}$ km. Find the distance $AB$ in km.
8. A circle has centre $C(2,1)$ and passes through $D(5,5)$. Find the radius of the circle and the length of the diameter.

```youtube
id: x8TuICYvQWU
title: Distance Between Two Points - Corbettmaths
channel: corbettmaths
```

## Self-check answers

1. $\sqrt{25+144}=13$ (M1, A1).
2. $\sqrt{(4-(-2))^2+(11-3)^2}=\sqrt{36+64}=10$ (M1, A1).
3. $\sqrt{3^2+4^2+12^2}=\sqrt{9+16+144}=13$ (M1, A1).
4. $(x-3)^2+(9-1)^2=100$, so $(x-3)^2=36$, $x-3=\pm6$, giving $x=9$ or $x=-3$ (M1, M1, A1).
5. $AB=\sqrt{3^2+4^2}=5$; $AC=\sqrt{3^2+(-4)^2}=5$; so $AB=AC$ and the triangle is isosceles (M1, A1, A1).
6. $\sqrt{4+100+121}=\sqrt{225}=15$ (M1, A1).
7. $\sqrt{5^2+(-12)^2}=\sqrt{169}=13$ km (M1, A1).
8. Radius $CD=\sqrt{3^2+4^2}=5$ (M1, A1); diameter $=2\times5=10$ (1 mark).
