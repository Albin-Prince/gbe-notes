**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, B4.

## What you need to know

An **Argand diagram** is a plane used to draw complex numbers as points. The horizontal axis is the **real axis** and the vertical axis is the **imaginary axis**. The complex number $z=x+iy$ is plotted as the point with coordinates $(x,y)$: $x$ steps along the real axis and $y$ steps along the imaginary axis. Every complex number has exactly one point, and every point is exactly one complex number.

On the same diagram you can read off two numbers that describe the point:

- the **modulus** $|z|=\sqrt{x^2+y^2}$ is the distance of the point from the origin;
- the **argument** $\arg z$ is the angle from the positive real axis to the line from the origin to the point, measured anticlockwise. At A-level we use radians unless the question says degrees.

**Analogy:** an Argand diagram works like a map with two special directions. "East" is the positive real axis and "north" is the positive imaginary axis. A complex number is a place on the map, the modulus is how far you are from the centre (the origin), and the argument is the angle of your route measured anticlockwise from due east.

### 1. Plotting complex numbers

1. Write the number as $z=x+iy$; read $x=\operatorname{Re}z$ and $y=\operatorname{Im}z$.
2. Mark the point $(x,y)$: go $x$ along the real axis and $y$ along the imaginary axis.
3. Label the point with the letter or the complex number itself.

Example: $3+2i$ is the point $(3,2)$; $-1+4i$ is the point $(-1,4)$; $-3-2i$ is the point $(-3,-2)$; $2i$ is the point $(0,2)$ on the imaginary axis; $5$ is the point $(5,0)$ on the real axis.

### 2. The complex conjugate on the diagram

The **complex conjugate** of $z=x+iy$ is $\bar z=x-iy$. On the Argand diagram, $\bar z$ is the **reflection of $z$ in the real axis**. So $z$ and $\bar z$ always have the same real part, opposite imaginary parts and the same modulus. Their arguments are negatives of each other (as principal values).

### 3. The modulus of a complex number

For $z=x+iy$:

$$|z|=\sqrt{x^2+y^2}.$$

1. Square the real part and the imaginary part separately (both squares are positive, even when $x$ or $y$ is negative).
2. Add the squares.
3. Take the positive square root.

Example: $z=-3+4i$ gives $|z|=\sqrt{(-3)^2+4^2}=\sqrt{9+16}=\sqrt{25}=5$.

**Modulus as a distance.** For two complex numbers $z_1$ and $z_2$, the number $|z_1-z_2|$ is the **distance between their points** on the Argand diagram. This is because $z_1-z_2$ is the vector from $z_2$ to $z_1$, and $|z_1-z_2|$ is its length.

$$|z_1-z_2|=\sqrt{(x_1-x_2)^2+(y_1-y_2)^2}.$$

In particular, $|z-z_0|=r$ describes all points whose distance from $z_0$ is $r$: a **circle** with centre $z_0$ and radius $r$ (full loci are covered in B7).

### 4. The argument and the quadrant rule

The **principal argument** of $z\ne0$ is the angle $\theta$ with $-\pi<\theta\le\pi$. It is measured anticlockwise from the positive real axis. Draw a sketch before you compute it: the same tangent value occurs in two quadrants, so the sketch decides the sign.

Let $\alpha=\arctan\left(\dfrac{|y|}{|x|}\right)$ be the acute angle with the real axis (only when $x\ne0$). Then:

| Position of the point $(x,y)$ | Principal argument $\arg z$ |
| --- | --- |
| first quadrant, $x>0,\ y>0$ | $\alpha$ |
| second quadrant, $x<0,\ y>0$ | $\pi-\alpha$ |
| third quadrant, $x<0,\ y<0$ | $-\pi+\alpha$ |
| fourth quadrant, $x>0,\ y<0$ | $-\alpha$ |
| positive real axis, $y=0,\ x>0$ | $0$ |
| negative real axis, $y=0,\ x<0$ | $\pi$ |
| positive imaginary axis, $x=0,\ y>0$ | $\dfrac{\pi}{2}$ |
| negative imaginary axis, $x=0,\ y<0$ | $-\dfrac{\pi}{2}$ |

1. Sketch the point and decide its quadrant.
2. Find the acute angle $\alpha=\arctan\left(\dfrac{|y|}{|x|}\right)$.
3. Adjust using the table to get the angle in $(-\pi,\pi]$.
4. Give the answer in radians in exact form where possible, or to 3 significant figures.

Example: $z=-1+i$ has $\alpha=\arctan(1)=\dfrac{\pi}{4}$ in the second quadrant, so $\arg z=\pi-\dfrac{\pi}{4}=\dfrac{3\pi}{4}$.

Example: $z=-2-2i$ has $\alpha=\dfrac{\pi}{4}$ in the third quadrant, so $\arg z=-\pi+\dfrac{\pi}{4}=-\dfrac{3\pi}{4}$.

### 5. Geometric effects you can see on the diagram

- **Adding** $w$ to every point moves the whole picture by the vector $w$ (a translation).
- **Multiplying by $i$** sends $z=x+iy$ to $iz=ix+i^2y=-y+ix$, so $(x,y)$ becomes $(-y,x)$: a **rotation of $\dfrac{\pi}{2}$ anticlockwise about the origin** with the modulus unchanged. Check: $|iz|=|z|$ and $\arg(iz)=\arg z+\dfrac{\pi}{2}$ (reduced to the principal range).
- Multiplying by $-1$ is a rotation of $\pi$ (a half-turn about the origin).
- Conjugation reflects the point in the real axis.

### 6. Regions on the Argand diagram

Inequalities describe sets of points. Always draw the boundary first, then decide whether it is included (solid for $\le$ or $\ge$, dashed for $<$ or $>$).

- $\operatorname{Im}z>0$: the open upper half-plane (above the real axis).
- $\operatorname{Re}z\le 2$: the half-plane on and to the left of the vertical line $x=2$.
- $|z|\le3$: the disc of radius 3 centred at the origin, boundary included.
- $|z-1|\le2$: the disc of radius 2 centred at $(1,0)$, boundary included.
- $1<|z|\le2$: the ring (annulus) between circles of radius 1 (not included) and radius 2 (included).

## Key terms

| Term | Meaning |
| --- | --- |
| Argand diagram | A coordinate plane where $z=x+iy$ is drawn as the point $(x,y)$ |
| Real axis | The horizontal axis, where $\operatorname{Im}z=0$ |
| Imaginary axis | The vertical axis, where $\operatorname{Re}z=0$ |
| Modulus | $\lvert z\rvert=\sqrt{x^2+y^2}$, the distance from the origin |
| Argument | The angle from the positive real axis to the point, measured anticlockwise |
| Principal argument | The argument $\theta$ with $-\pi<\theta\le\pi$ |
| Complex conjugate | $\bar z=x-iy$; the reflection of $z$ in the real axis |
| Distance formula | $\lvert z_1-z_2\rvert$, the distance between the points for $z_1$ and $z_2$ |
| Radian | The angle unit where $\pi$ radians $=180^\circ$ |
| Half-plane | One side of a straight line on the Argand diagram, for a condition on $\operatorname{Re}z$ or $\operatorname{Im}z$ |
| Disc | The region inside (or inside and on) a circle |
| Annulus | The ring between two circles with the same centre |

## Worked examples

### Example 1: plot, modulus and argument (2 marks)

The complex number $z=3+2i$ is given. Plot $z$ and its conjugate $\bar z$ on an Argand diagram, and find $|z|$ and $\arg z$ in radians to 3 significant figures.

1. $z$ is the point $(3,2)$ in the first quadrant; $\bar z=3-2i$ is the reflection $(3,-2)$ in the real axis (B1 for both points).
2. $|z|=\sqrt{3^2+2^2}=\sqrt{13}\approx3.61$ (M1 for the square root, A1 for 3.61).
3. The point is in the first quadrant, so $\arg z=\arctan\left(\dfrac{2}{3}\right)=0.588$ rad (M1, A1).

### Example 2: argument in the third quadrant (4 marks)

Find $|z|$ and the principal argument of $z=-2-2\sqrt{3}i$ in exact radians.

1. $|z|=\sqrt{(-2)^2+(-2\sqrt{3})^2}=\sqrt{4+12}=\sqrt{16}=4$ (M1, A1).
2. The point is $( -2,\ -2\sqrt{3})$ in the third quadrant. The acute angle is $\alpha=\arctan\left(\dfrac{2\sqrt{3}}{2}\right)=\arctan\sqrt{3}=\dfrac{\pi}{3}$ (M1).
3. Third quadrant: $\arg z=-\pi+\dfrac{\pi}{3}=-\dfrac{2\pi}{3}$ (A1).

### Example 3: distance between two complex numbers (4 marks)

The points $A$ and $B$ represent $z_1=1+2i$ and $z_2=4+6i$. Find the exact distance $AB$ and the midpoint of $AB$.

1. $z_1-z_2=(1-4)+i(2-6)=-3-4i$ (M1).
2. $AB=|z_1-z_2|=\sqrt{(-3)^2+(-4)^2}=\sqrt{25}=5$ (M1, A1).
3. Midpoint is $\dfrac{z_1+z_2}{2}=\dfrac{5+8i}{2}=2.5+4i$ (B1).

### Example 4: multiplication by $i$ and a region (3 marks)

The point $z=2+i$ is rotated $\dfrac{\pi}{2}$ anticlockwise about the origin. Find the new complex number and its modulus, and sketch the region $|z|\le3,\ \operatorname{Im}z\ge0$.

1. Rotation by $\dfrac{\pi}{2}$ anticlockwise is multiplication by $i$: $iz=2i+i^2=-1+2i$ (M1, A1).
2. $|iz|=\sqrt{(-1)^2+2^2}=\sqrt{5}$, the same as $|2+i|=\sqrt{5}$ (M1).
3. The region is the upper half of the disc of radius 3 centred at the origin, including the diameter along the real axis and the curved boundary (A1 for the correct closed semicircular region).

## Exam technique and mark-scheme wording

- **Always sketch first.** For any argument question, a small sketch decides the quadrant and earns the method mark even if the arithmetic slips.
- **"Find the modulus and argument"** usually means: M1 for $\sqrt{x^2+y^2}$, A1 for the modulus; M1 for $\tan^{-1}$ or $\arctan$ of the ratio, A1 for the correct quadrant value in radians. Wrong quadrant loses the accuracy mark, not the method mark.
- **Command words.** "Plot" means mark the point accurately. "Sketch" means show the correct shape and position with key values labelled. "State" needs no working; "show that" needs full working.
- **Radians.** If the question gives no unit, give radians in exact form (for example $\dfrac{3\pi}{4}$) or to 3 significant figures. Convert from degrees only when asked.
- **Regions.** Mark-scheme wording: "B1 for circle of radius 3 centre $O$, B1 for the half-plane above the real axis, B1 for the correct region shading and included boundary".
- **Distance.** Write $|z_1-z_2|$ as "the distance between the points representing $z_1$ and $z_2$" to earn the explanation mark in AO2 questions.
- **AO2/AO3 wording.** "Because multiplying by $i$ maps $(x,y)$ to $(-y,x)$, the point is rotated by $\dfrac{\pi}{2}$ anticlockwise and the modulus is unchanged."
- **Accuracy.** Unless told otherwise, non-exact answers are given to 3 significant figures; exact surds and multiples of $\pi$ are preferred when they are available.

## Common examiner mistakes

1. **Wrong quadrant for the argument.** Using $\arctan\left(\dfrac{2}{3}\right)$ for $z=-3+2i$ gives an angle in the first quadrant. Correct: $\pi-\arctan\left(\dfrac{2}{3}\right)\approx2.55$ rad.
2. **Negative or zero modulus.** Writing a modulus with a minus sign. The modulus is a distance, so $|z|\ge0$.
3. **Forgetting to take the square root.** Giving $|z|=x^2+y^2$ instead of $\sqrt{x^2+y^2}$.
4. **Dropping signs when squaring.** Writing $(-3)^2+4^2=9+16$ is right, but $(-3)^2=-9$ is wrong: the square of a real number is never negative.
5. **Giving the argument outside $(-\pi,\pi]$.** Answers such as $\dfrac{5\pi}{4}$ for a point in the third quadrant must be reduced to $-\dfrac{3\pi}{4}$ for the principal argument.
6. **Mixing degrees and radians.** A question asking for radians wants a multiple of $\pi$ or a value such as $0.588$, not $33.7$.
7. **Treating $\bar z$ as a change of modulus.** The conjugate keeps the modulus and negates the argument: $\bar z$ is the reflection in the real axis, not in the imaginary axis.
8. **Missing the excluded boundary.** Drawing $|z|<3$ with a solid circle: strict inequalities exclude the boundary and need a dashed circle.

## Self-check quiz

1. State the complex conjugate of $4-3i$ and describe where it lies on the Argand diagram relative to $4-3i$.
2. Find $|5-12i|$.
3. Find the principal argument of $-1+i$ in exact radians.
4. Find the principal argument of $-\sqrt{3}-i$ in exact radians.
5. Given $z_1=3+4i$ and $z_2=1-2i$, find $|z_1-z_2|$ exactly and to 3 significant figures.
6. Describe in words the region defined by $\operatorname{Im}z\le0$ and $|z|\le3$.
7. Write down $iz$ for $z=2+i$ and state the geometric transformation of the point $z$.
8. State the principal argument of $z=-4$.

```youtube
id: 30JAmAVLfGY
title: A-Level Further Maths B4-01 Argand Diagram: Introducing the Argand Diagram
channel: TLMaths
```

## Self-check answers

1. $\overline{4-3i}=4+3i$. It is the reflection of $4-3i$ in the real axis: same real part $4$, opposite imaginary part. (2 marks)
2. $|5-12i|=\sqrt{5^2+(-12)^2}=\sqrt{25+144}=\sqrt{169}=13$. (2 marks: M1 for the squares, A1)
3. $\alpha=\arctan\left(\dfrac{1}{1}\right)=\dfrac{\pi}{4}$. Second quadrant: $\arg(-1+i)=\pi-\dfrac{\pi}{4}=\dfrac{3\pi}{4}$. (3 marks)
4. $\alpha=\arctan\left(\dfrac{1}{\sqrt{3}}\right)=\dfrac{\pi}{6}$. Third quadrant: $\arg(-\sqrt{3}-i)=-\pi+\dfrac{\pi}{6}=-\dfrac{5\pi}{6}$. (3 marks)
5. $z_1-z_2=(3-1)+i(4+2)=2+6i$. $|z_1-z_2|=\sqrt{2^2+6^2}=\sqrt{40}=2\sqrt{10}\approx6.32$. (3 marks: M1 for the difference, M1 for the modulus, A1)
6. The lower half of the disc of radius 3 centred at the origin: all points on or below the real axis and on or inside the circle $|z|=3$, including the boundary. (2 marks)
7. $iz=2i+i^2=-1+2i$. The point $(2,1)$ is rotated $\dfrac{\pi}{2}$ anticlockwise about the origin to $(-1,2)$; the modulus $\sqrt{5}$ is unchanged. (3 marks)
8. $-4$ lies on the negative real axis, so its principal argument is $\pi$ (not $-\pi$, because the principal range is $-\pi<\theta\le\pi$). (2 marks)
