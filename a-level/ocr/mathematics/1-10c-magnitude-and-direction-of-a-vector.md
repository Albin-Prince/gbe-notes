**Specification:** OCR A Level Mathematics A H240 — 1.10c Magnitude and direction of a vector (Vectors).

## What you need to know

A vector is fixed by two things: its **magnitude** (how long the arrow is) and its **direction** (where it points). In component form $\binom{x}{y}$ (or $x\mathbf{i}+y\mathbf{j}+z\mathbf{k}$ in 3-D), both can be calculated from the components. This note shows how to find the magnitude, the unit vector (direction only) and the angle or bearing of a vector.

**Analogy:** the components are like the sides of a staircase and the magnitude is the straight-line length of the escalator that replaces it. Walking 3 m east and 4 m north is a staircase of two sides; the straight arrow from start to finish is the escalator, 5 m long. Pythagoras is the "escalator formula".

### 1. Magnitude of a 2-D vector

For $\mathbf{a}=\binom{x}{y}=x\mathbf{i}+y\mathbf{j}$:

$$|\mathbf{a}|=\sqrt{x^2+y^2}.$$

Numbered method:

1. Square each component (the squares are always positive).
2. Add the two squares.
3. Take the positive square root.
4. Give the exact surd or the decimal to the requested accuracy.

Example: $\binom{3}{4}$ has magnitude $\sqrt{9+16}=\sqrt{25}=5$.

### 2. Magnitude of a 3-D vector

For $\mathbf{a}=x\mathbf{i}+y\mathbf{j}+z\mathbf{k}$:

$$|\mathbf{a}|=\sqrt{x^2+y^2+z^2}.$$

Example: $2\mathbf{i}-6\mathbf{j}+9\mathbf{k}$ has magnitude $\sqrt{4+36+81}=\sqrt{121}=11$.

The magnitude of a velocity vector is the **speed**. The magnitude of a displacement vector is a **distance**. The magnitude of a force vector is the size of the force.

### 3. Unit vectors

A **unit vector** has magnitude exactly 1 and points in the same direction as the original vector. To find it, divide the vector by its magnitude:

$$\hat{\mathbf{a}}=\frac{\mathbf{a}}{|\mathbf{a}|}.$$

Steps:

1. Find the magnitude $|\mathbf{a}|$.
2. Write the vector with every component divided by that magnitude.
3. Check the result has magnitude 1.

For $\mathbf{a}=3\mathbf{i}-4\mathbf{j}$, $|\mathbf{a}|=5$, so $\hat{\mathbf{a}}=\frac{3}{5}\mathbf{i}-\frac{4}{5}\mathbf{j}$.

### 4. Direction in two dimensions

For $\mathbf{a}=\binom{x}{y}$ with $x\neq0$, the angle $\theta$ between the vector and the positive $x$-axis satisfies

$$\tan\theta=\frac{y}{x}.$$

Take care with the **quadrant** (the sign of $x$ and $y$):

1. Work out the acute angle $\alpha=\tan^{-1}\left|\frac{y}{x}\right|$ from the positive $x$-axis.
2. If $x>0$ and $y>0$, the vector is in the first quadrant, so $\theta=\alpha$.
3. If $x<0$ and $y>0$, it is in the second quadrant, so $\theta=180^\circ-\alpha$.
4. If $x<0$ and $y<0$, it is in the third quadrant, so $\theta=180^\circ+\alpha$.
5. If $x>0$ and $y<0$, it is in the fourth quadrant, so $\theta=360^\circ-\alpha$.

Always state what the angle is measured from (for example "the positive $x$-axis, anticlockwise").

### 5. Bearings

A **bearing** is an angle measured **clockwise from north**. With components $x$ east and $y$ north, the bearing $\beta$ satisfies

$$\tan\beta=\frac{x}{y},$$

with the quadrant chosen so that $0^\circ\le\beta<360^\circ$. A vector $3\mathbf{i}+4\mathbf{j}$ (3 east, 4 north) has $\tan\beta=\frac{3}{4}$, so $\beta=36.9^\circ$ (to 1 d.p.), that is a bearing of $037^\circ$. Bearings are written with three digits, for example $037^\circ$.

### 6. Direction in three dimensions

In 3-D there is no single angle. The direction is given either by the unit vector $\hat{\mathbf{a}}$, or by the angle the vector makes with one of the coordinate axes:

$$\cos\theta_x=\frac{x}{|\mathbf{a}|},\quad \cos\theta_y=\frac{y}{|\mathbf{a}|},\quad \cos\theta_z=\frac{z}{|\mathbf{a}|}.$$

The unit vector carries the same information: each component is the cosine of the angle with that axis.

### 7. Exact values and checking

- Leave magnitudes as exact surds such as $\sqrt{26}$ or $2\sqrt{5}$ unless told to round.
- Check a magnitude is not larger than the sum of the absolute components, and never negative.
- For $\tan\theta=y/x$, a sketch in the correct quadrant prevents sign and quadrant errors.

## Key terms

| Term | Meaning |
| --- | --- |
| Magnitude | The length of a vector, $\sqrt{x^2+y^2}$ in 2-D or $\sqrt{x^2+y^2+z^2}$ in 3-D |
| Unit vector | A vector of magnitude 1 in the same direction as the original, $\mathbf a/\lvert\mathbf a\rvert$ |
| Direction | The angle a vector makes with a stated reference direction |
| Bearing | An angle measured clockwise from north, written with three digits |
| Quadrant | One of the four regions of the $x$–$y$ plane, set by the signs of $x$ and $y$ |
| Speed | The magnitude of a velocity vector |
| Surd | An exact square root such as $\sqrt{26}$ that does not simplify |
| Direction cosine | The component of the unit vector along an axis, the cosine of the angle with that axis |
| Unit coordinate vectors | $\mathbf i,\mathbf j,\mathbf k$, the unit vectors along the positive axes |
| Inverse tangent | $\tan^{-1}$, the angle whose tangent is the given value |

## Worked examples

### Example 1: magnitude and direction of a 2-D vector (3 marks)

Find the magnitude and the direction (angle from the positive $x$-axis, anticlockwise) of $\mathbf{a}=\binom{-3}{4}$.

1. $|\mathbf{a}|=\sqrt{(-3)^2+4^2}=\sqrt{25}=5$ (M1, A1).
2. $\tan\alpha=\frac{4}{3}$, so $\alpha=\tan^{-1}\left(\frac{4}{3}\right)=53.1^\circ$ (M1).
3. The vector is in the second quadrant ($x<0$, $y>0$), so $\theta=180^\circ-53.1^\circ=126.9^\circ$ to 1 d.p. (A1).

### Example 2: unit vector in 3-D (2 marks)

Find a unit vector in the direction of $\mathbf{a}=2\mathbf{i}+3\mathbf{j}-6\mathbf{k}$.

1. $|\mathbf{a}|=\sqrt{4+9+36}=7$ (M1).
2. $\hat{\mathbf{a}}=\frac{2}{7}\mathbf{i}+\frac{3}{7}\mathbf{j}-\frac{6}{7}\mathbf{k}$ (A1).

### Example 3: bearing (3 marks)

A ship travels with velocity $\mathbf{v}=6\mathbf{i}+8\mathbf{j}$ m/s, where $\mathbf{i}$ is due east and $\mathbf{j}$ is due north. Find its speed and its bearing to the nearest degree.

1. Speed $=\sqrt{6^2+8^2}=\sqrt{100}=10$ m/s (M1, A1 for 10).
2. $\tan\beta=\frac{6}{8}$, so $\beta=\tan^{-1}(0.75)=36.87^\circ$ from north (M1).
3. Bearing $=037^\circ$ to the nearest degree (A1).

### Example 4: finding an angle with an axis in 3-D (3 marks)

For $\mathbf{a}=3\mathbf{i}+4\mathbf{j}+12\mathbf{k}$, find the angle the vector makes with the positive $z$-axis, to 1 d.p.

1. $|\mathbf{a}|=\sqrt{9+16+144}=13$ (M1).
2. $\cos\theta_z=\frac{12}{13}$ (M1).
3. $\theta_z=\cos^{-1}\left(\frac{12}{13}\right)=22.6^\circ$ to 1 d.p. (A1).

## Exam technique and mark-scheme wording

- "Find the magnitude" means the square root of the sum of squares; leave exact surds unless told to round, and never write a negative magnitude.
- "Find a unit vector in the direction of …" marks the magnitude and the division separately. Show the magnitude before dividing.
- For "direction", state the reference direction and the sense: "the angle anticlockwise from the positive $x$-axis". A bare number loses the explanation mark.
- For "bearing", check whether the components are given as east/north. Bearings are measured clockwise from north and written with three digits ($037^\circ$, not $37^\circ$).
- When $\tan^{-1}$ gives a negative angle, do not stop: the calculator shoots first and fourth quadrant angles only, so adjust to the correct quadrant.
- In mechanics questions, "speed" = magnitude of velocity and "direction of motion" = direction of the velocity vector. Give both if asked to describe the motion.
- If a question says "give your answer in exact form", write $5\sqrt{2}$ or $\sqrt{50}$; do not give $7.07$.

## Common examiner mistakes

1. Adding the components instead of squaring: writing $\lvert\binom{3}{4}\rvert=7$. Correct: $\sqrt{3^2+4^2}=5$.
2. Dropping the square root or forgetting to square: writing $\sqrt{3^2+4^2}=25$. Correct: 5.
3. Not adjusting the angle for the quadrant: writing $\tan^{-1}(4/(-3))$ and quoting $-53.1^\circ$ as the direction. Correct: the vector is in the second quadrant, so the angle from the positive $x$-axis is $126.9^\circ$.
4. Confusing bearing with the angle from the positive $x$-axis. Correct: angle from the $x$-axis is anticlockwise; bearing is clockwise from north.
5. Writing a bearing as $37^\circ$ or $37.0^\circ$. Correct: $037^\circ$ (three digits).
6. Dividing only one component by the magnitude to make a unit vector. Correct: divide every component: $\hat{\mathbf a}=\mathbf a/\lvert\mathbf a\rvert$.
7. Writing a negative magnitude for a vector with negative components. Correct: the magnitude is a positive length; the signs live in the components.
8. Giving the 3-D direction as a single angle without saying which axis it is measured from. Correct: name the axis (for example "the angle with the positive $z$-axis").

## Self-check quiz

1. Find the magnitude of $\binom{5}{-12}$.
2. Find the magnitude of $2\mathbf{i}+\mathbf{j}-2\mathbf{k}$.
3. Find a unit vector in the direction of $\mathbf{a}=\binom{-8}{6}$.
4. Find the angle $\mathbf{a}=\binom{1}{\sqrt{3}}$ makes with the positive $x$-axis.
5. $\mathbf{a}=\binom{-1}{-1}$. Find the angle it makes with the positive $x$-axis, anticlockwise, in degrees.
6. A plane flies with velocity $40\mathbf{i}+9\mathbf{j}$ m/s (east and north). Find its speed.
7. For $\mathbf{a}=2\mathbf{i}+2\mathbf{j}+\mathbf{k}$, find the angle the vector makes with the positive $x$-axis to 1 d.p.
8. Explain the difference between a direction given as a bearing and a direction given as the angle from the positive $x$-axis.

```youtube
id: X9yb1Sj4HSs
title: Magnitude and Direction of a Vector - Corbettmaths
channel: corbettmaths
```

## Self-check answers

1. $\sqrt{25+144}=13$ (1 mark).
2. $\sqrt{4+1+4}=3$ (M1, A1).
3. $\lvert\mathbf a\rvert=\sqrt{64+36}=10$, so $\hat{\mathbf a}=\binom{-0.8}{0.6}=-\frac{4}{5}\mathbf i+\frac{3}{5}\mathbf j$ (M1 for 10, A1).
4. $\tan\theta=\sqrt{3}$, so $\theta=60^\circ$ (M1, A1).
5. $\tan\alpha=1$ gives $\alpha=45^\circ$; third quadrant, so $\theta=180^\circ+45^\circ=225^\circ$ (M1, A1).
6. $\sqrt{40^2+9^2}=\sqrt{1681}=41$ m/s (M1, A1).
7. $\lvert\mathbf a\rvert=\sqrt{4+4+1}=3$; $\cos\theta_x=2/3$, so $\theta_x=48.2^\circ$ to 1 d.p. (M1, M1, A1).
8. A bearing is measured clockwise from north and written with three digits; the angle from the positive $x$-axis is measured anticlockwise from the $x$-axis. The same direction has different numbers: east is a bearing of $090^\circ$ but an angle of $0^\circ$ from the positive $x$-axis (2 marks).
