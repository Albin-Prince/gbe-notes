**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, F4.

## What you need to know

**Analogy:** think of a door and its frame. The door plane and the wall meet at a right angle, and the hinge pin points straight out of the wall. Testing for perpendicularity is checking whether two arrows "disagree completely" in direction: when they do, their scalar product is zero.

### 1. The test for perpendicular vectors

For two non-zero vectors $\mathbf a$ and $\mathbf b$, with $\theta$ the angle between them, the scalar product is

$$\mathbf a\cdot\mathbf b=a_1b_1+a_2b_2+a_3b_3=|\mathbf a||\mathbf b|\cos\theta.$$

Since $\cos90^\circ=0$ and $|\mathbf a||\mathbf b|\ne0$, the two are perpendicular exactly when

$$\mathbf a\cdot\mathbf b=0.$$

This is the **perpendicularity test**. It is one line of arithmetic: multiply matching components, add, and check whether the answer is $0$.

Two warnings. First, the test needs non-zero vectors; the zero vector gives dot product $0$ with everything but has no direction. Second, a dot product of $0$ means perpendicular, not parallel. Parallel vectors have $\mathbf a\cdot\mathbf b=\pm|\mathbf a||\mathbf b|$ (angle $0^\circ$ or $180^\circ$), and $\mathbf a\times\mathbf b=\mathbf 0$.

### 2. Where the test is used

- **Two vectors:** $\mathbf a\perp\mathbf b\iff\mathbf a\cdot\mathbf b=0$.
- **Two lines:** directions $\mathbf d_1,\mathbf d_2$ are perpendicular when $\mathbf d_1\cdot\mathbf d_2=0$. (A perpendicular direction does not guarantee the lines meet; skew lines can have perpendicular directions too.)
- **Line and plane:** the line is perpendicular to the plane when its direction $\mathbf d$ is parallel to the plane's normal $\mathbf n$, i.e. $\mathbf d=k\mathbf n$ for some $k\ne0$. Equivalently, $\mathbf d\cdot\mathbf u=0$ for every direction $\mathbf u$ lying in the plane.
- **Two planes:** planes with normals $\mathbf n_1,\mathbf n_2$ are perpendicular when $\mathbf n_1\cdot\mathbf n_2=0$. (The angle between the planes equals the angle between their normals.)
- **A vector lying in a plane:** $\mathbf u$ is parallel to the plane (lies in it or parallel to it) when $\mathbf u\cdot\mathbf n=0$, since the normal is perpendicular to every direction in the plane.

### 3. Finding an unknown so that vectors are perpendicular: numbered method

1. Write the two vectors in component form.
2. Form the dot product as an expression in the unknown, e.g. $2k-2-4$.
3. Set it equal to $0$.
4. Solve for the unknown.
5. Check by substituting back: the dot product must come out as exactly $0$.

### 4. Finding a perpendicular vector

In three dimensions a single vector $\mathbf a=(a_1,a_2,a_3)$ has a whole plane of perpendicular directions: any $\mathbf x=(x_1,x_2,x_3)$ with $a_1x_1+a_2x_2+a_3x_3=0$. To pick one, choose values freely and solve for the last, e.g. for $\mathbf a=(1,-1,2)$ choose $x_2=1$, $x_3=0$: $x_1-1=0$, so $x_1=1$ and $\mathbf x=(1,1,0)$ satisfies $\mathbf a\cdot\mathbf x=1-1+0=0$. For a plane with normal $\mathbf n$, a direction in the plane is any non-zero $\mathbf u$ with $\mathbf u\cdot\mathbf n=0$.

### 5. Foot of the perpendicular from a point to a plane

For the plane $\mathbf r\cdot\mathbf n=d$ and a point $P$ with position vector $\mathbf p$, the perpendicular from $P$ meets the plane at the **foot** $F$. Moving from $P$ along the normal changes the value of $\mathbf r\cdot\mathbf n$ at rate $|\mathbf n|^2$ per unit of $\mathbf n$. So:

$$\mathbf f=\mathbf p-\frac{\mathbf p\cdot\mathbf n-d}{|\mathbf n|^2}\mathbf n,\qquad PF=\frac{\lvert\mathbf p\cdot\mathbf n-d\rvert}{|\mathbf n|}.$$

Steps: compute $\mathbf p\cdot\mathbf n$; subtract $d$; divide by $|\mathbf n|^2$ (which is $\mathbf n\cdot\mathbf n$, not $|\mathbf n|$); multiply by $\mathbf n$; subtract that vector from $\mathbf p$. Check the foot lies on the plane by substituting it into the plane equation, and check $\mathbf f-\mathbf p$ is a multiple of $\mathbf n$.

### 6. Component of one vector along another

The **scalar projection** (component) of $\mathbf a$ in the direction of $\mathbf b$ is

$$\mathbf a\cdot\hat{\mathbf b}=\frac{\mathbf a\cdot\mathbf b}{|\mathbf b|},\qquad \hat{\mathbf b}=\frac{\mathbf b}{|\mathbf b|}.$$

The vector projection is $\frac{\mathbf a\cdot\mathbf b}{|\mathbf b|^2}\mathbf b$. This is the perpendicular trick in reverse: the projection removes the part of $\mathbf a$ that is perpendicular to $\mathbf b$ (that part is $\mathbf a-\frac{\mathbf a\cdot\mathbf b}{|\mathbf b|^2}\mathbf b$, and its dot product with $\mathbf b$ is $0$).

### 7. Quick reference

| Situation | Test |
| --- | --- |
| Vectors $\mathbf a,\mathbf b$ perpendicular | $\mathbf a\cdot\mathbf b=0$ |
| Lines with directions $\mathbf d_1,\mathbf d_2$ perpendicular | $\mathbf d_1\cdot\mathbf d_2=0$ |
| Line direction $\mathbf d$ perpendicular to plane normal $\mathbf n$ | $\mathbf d\cdot\mathbf n=0$ (line parallel to plane) |
| Line perpendicular to plane | $\mathbf d=k\mathbf n$ |
| Planes with normals $\mathbf n_1,\mathbf n_2$ perpendicular | $\mathbf n_1\cdot\mathbf n_2=0$ |
| Foot of perpendicular from $P$ to plane | $\mathbf f=\mathbf p-\frac{\mathbf p\cdot\mathbf n-d}{|\mathbf n|^2}\mathbf n$ |
| Distance from $P$ to plane | $\frac{\lvert\mathbf p\cdot\mathbf n-d\rvert}{|\mathbf n|}$ |

## Key terms

| Term | Meaning |
| --- | --- |
| Scalar product $\mathbf a\cdot\mathbf b$ | $a_1b_1+a_2b_2+a_3b_3=|\mathbf a||\mathbf b|\cos\theta$ |
| Perpendicular (orthogonal) | At right angles, $\theta=90^\circ$; non-zero vectors with $\mathbf a\cdot\mathbf b=0$ |
| Parallel | Same or opposite direction, $\mathbf a=k\mathbf b$ |
| Direction vector | Vector giving the slope of a line |
| Normal vector | Vector perpendicular to a plane |
| Foot of the perpendicular | The point where the perpendicular from a point meets a plane or line |
| Scalar projection | $\frac{\mathbf a\cdot\mathbf b}{|\mathbf b|}$, the component of $\mathbf a$ along $\mathbf b$ |
| Unit vector $\hat{\mathbf b}$ | $\frac{\mathbf b}{|\mathbf b|}$, length $1$ in the direction of $\mathbf b$ |
| Skew lines | Lines that are not parallel and do not meet |
| Position vector | Vector from the origin to a point |
| $\mathbf d=k\mathbf n$ | Parallel condition: one vector is a scalar multiple of the other |
| Plane equation | $\mathbf r\cdot\mathbf n=d$, or $n_1x+n_2y+n_3z=d$ |
| Orthogonal directions | Direction vectors whose dot product is zero, whether or not the lines meet |
| Test for perpendicularity | Compute the scalar product; it must be exactly zero |

## Worked examples

### Example 1: show two vectors are perpendicular (2 marks)

Show that $\mathbf a=(2,-1,2)$ and $\mathbf b=(3,2,-2)$ are perpendicular.

1. $\mathbf a\cdot\mathbf b=(2)(3)+(-1)(2)+(2)(-2)=6-2-4=0$. (M1)
2. The scalar product is zero and neither vector is zero, so $\mathbf a$ and $\mathbf b$ are perpendicular. (A1)

Notice that $|\mathbf a|=3$ and $|\mathbf b|=\sqrt{9+4+4}=\sqrt{17}$ are not needed: only the dot product decides perpendicularity.

### Example 2: find an unknown value of $k$ (3 marks)

The vectors $(1,k,3)$ and $(2,-1,2)$ are perpendicular. Find $k$.

1. $(1)(2)+(k)(-1)+(3)(2)=2-k+6=8-k$. (M1)
2. Perpendicular means the dot product is zero: $8-k=0$. (M1)
3. $k=8$. Check: $(1,8,3)\cdot(2,-1,2)=2-8+6=0$. (A1)

### Example 3: foot of the perpendicular and distance from a point to a plane (4 marks)

The plane has equation $2x-y+2z=9$ and $P$ is the point $(4,1,3)$. Find the foot $F$ of the perpendicular from $P$ to the plane, and the distance $PF$.

1. $\mathbf p=(4,1,3)$, $\mathbf n=(2,-1,2)$, $d=9$: $\mathbf p\cdot\mathbf n=8-1+6=13$ and $|\mathbf n|^2=4+1+4=9$. (M1)
2. $\mathbf p\cdot\mathbf n-d=13-9=4$, so $\frac{4}{9}\mathbf n=\frac49(2,-1,2)=\left(\frac89,-\frac49,\frac89\right)$. (M1)
3. $\mathbf f=\mathbf p-\frac49\mathbf n=\left(4-\frac89,\ 1+\frac49,\ 3-\frac89\right)=\left(\frac{28}{9},\frac{13}{9},\frac{19}{9}\right)$. (A1)
4. Distance $PF=\dfrac{\lvert 13-9\rvert}{\lvert\mathbf n\rvert}=\dfrac{4}{3}$. (A1)

Check: $2\left(\frac{28}{9}\right)-\frac{13}{9}+2\left(\frac{19}{9}\right)=\frac{56-13+38}{9}=\frac{81}{9}=9$, so $F$ lies on the plane. Also $\mathbf f-\mathbf p=\left(-\frac89,\frac49,-\frac89\right)=-\frac49\mathbf n$, which is perpendicular to the plane.

### Example 4: perpendicular directions but skew lines, and a projection (6 marks)

(a) Show that the lines $L_1: \mathbf r=(1,2,0)+t(1,-1,2)$ and $L_2: \mathbf r=(0,1,3)+s(3,1,-1)$ have perpendicular directions, and decide whether the lines meet. (b) Find the scalar projection of $\mathbf a=(2,1,2)$ on $\mathbf b=(0,3,4)$.

(a)
1. $\mathbf d_1\cdot\mathbf d_2=(1)(3)+(-1)(1)+(2)(-1)=3-1-2=0$, so the directions are perpendicular. (M1, A1)
2. Equate components: $1+t=3s$, $2-t=1+s$, $2t=3-s$. From the first equation $t=3s-1$; substitute into the second: $2-(3s-1)=1+s$, so $3-3s=1+s$, giving $4s=2$, $s=\frac12$ and $t=\frac12$. (M1)
3. Third component: $2t=1$ but $3-s=\frac52$. These differ, so the lines do not meet; they are skew even though their directions are perpendicular. (A1)

(b)
1. $\mathbf a\cdot\mathbf b=(2)(0)+(1)(3)+(2)(4)=0+3+8=11$ and $|\mathbf b|=\sqrt{0+9+16}=5$. (M1)
2. Scalar projection $=\frac{\mathbf a\cdot\mathbf b}{|\mathbf b|}=\frac{11}{5}=2.2$. (A1)

The vector projection would be $\frac{11}{25}(0,3,4)=\left(0,\frac{33}{25},\frac{44}{25}\right)$; note $(2,1,2)-\left(0,\frac{33}{25},\frac{44}{25}\right)$ has dot product zero with $\mathbf b$.

## Exam technique and mark-scheme wording

- **"Show that the vectors are perpendicular"** expects the dot product calculated in full and a conclusion: "$\mathbf a\cdot\mathbf b=0$, and neither vector is zero, so they are perpendicular." The conclusion earns the final mark.
- **"Find $k$ given that the lines are perpendicular"** means use the directions, not the points: "$(1,-1,2)\cdot(2,k,1)=0\Rightarrow k=\ldots$". A response that dots position vectors gets no marks.
- **"Perpendicular to the plane"** means the direction is parallel to the normal: write "$\mathbf d=(2,-1,2)=\mathbf n$, so the line is perpendicular to the plane". $"Do not accept$" just "dot product is not zero".
- **Line parallel to a plane** is $\mathbf d\cdot\mathbf n=0$; do not confuse it with the line lying in the plane, which also needs a point of the line to satisfy the plane equation.
- **Foot of the perpendicular** questions need the vector $\mathbf f$ (or coordinates), not the distance alone. Show $\mathbf p\cdot\mathbf n-d$ and $|\mathbf n|^2$ separately. The final accuracy mark is for exact coordinates such as $\left(\frac{28}{9},\frac{13}{9},\frac{19}{9}\right)$, or to the accuracy asked.
- **Command words.** "Show that" gives the answer in the question; every step must be visible. "Verify" means substitute back. "Hence" means use the earlier result (for example the normal from part (a)).
- **Accuracy and notation.** Write vectors as column vectors or with $\mathbf i,\mathbf j,\mathbf k$; brackets such as $(2,-1,2)$ are accepted in this specification. Use exact fractions or surds unless a decimal accuracy is requested.

## Common examiner mistakes

1. **Dotting the wrong vectors.** For lines use direction vectors; for planes use normals; for a line and a plane compare the direction with the normal.
2. **Dot product zero taken as "parallel".** Zero means perpendicular. Parallel needs $\mathbf d=k\mathbf n$ or $\mathbf a\times\mathbf b=\mathbf 0$.
3. **Forgetting the zero-vector exception.** The zero vector dots to zero with everything but is not perpendicular to anything. Say "non-zero vectors" when you justify.
4. **Dividing by $|\mathbf n|$ instead of $|\mathbf n|^2$ in the foot formula.** The step along the normal is $\frac{\mathbf p\cdot\mathbf n-d}{|\mathbf n|^2}\mathbf n$. Mixing up $|\mathbf n|$ and $|\mathbf n|^2$ gives the right direction but the wrong length.
5. **Sign slips in the normal.** For $2x-y+2z=9$ the normal is $(2,-1,2)$; a common error is $(2,1,2)$, which changes the dot product from $13$ to $11$. Write the normal out before computing.
6. **Concluding perpendicular from a non-zero dot product that "nearly cancels".** Only exactly $0$ counts. For an unknown, solve the equation and check by substituting back.
7. **Assuming perpendicular directions mean the lines meet.** Perpendicularity is about directions only. Check an intersection with the three component equations if the question asks whether the lines meet.
8. **Mixing vector and scalar projections.** The scalar projection $\frac{\mathbf a\cdot\mathbf b}{|\mathbf b|}$ is a number; the vector projection adds the direction $\mathbf b$ and divides by $|\mathbf b|^2$.

## Self-check quiz

1. Show that $(1,3,-2)$ and $(4,-2,-1)$ are perpendicular.
2. Find $k$ for which $(2,k,3)$ and $(1,-2,4)$ are perpendicular.
3. The line $r=(1,1,1)+t(2,-1,2)$ and the plane $2x-y+2z=3$. State, with a reason, whether the line is perpendicular to the plane.
4. Show that the planes $x+2y+2z=1$ and $2x+2y-3z=4$ are perpendicular.
5. Find the foot of the perpendicular from $P(3,2,1)$ to the plane $x+2y+2z=6$, and the distance $PF$.
6. Find the scalar projection of $\mathbf a=(3,2,6)$ on $\mathbf b=(1,2,2)$.
7. The vectors $(p,1,2)$ and $(3,-1,p)$ are perpendicular. Find $p$.
8. Write down a direction vector of a line perpendicular to the line $r=(1,2,3)+t(1,-1,2)$, and verify it is perpendicular.

```youtube
id: 1cuAllyUrEo
title: A-Level Further Maths F4-02 Scalar Product: Determining whether Vectors are Perpendicular
channel: TLMaths
```

## Self-check answers

1. $(1)(4)+(3)(-2)+(-2)(-1)=4-6+2=0$; neither vector is zero, so they are perpendicular. (M1, A1)
2. $(2)(1)+(k)(-2)+(3)(4)=2-2k+12=14-2k=0$, so $k=7$. Check: $(2,7,3)\cdot(1,-2,4)=2-14+12=0$. (M1, M1, A1)
3. Direction $\mathbf d=(2,-1,2)$ equals the normal $\mathbf n=(2,-1,2)$, so $\mathbf d$ is parallel to $\mathbf n$; the line is perpendicular to the plane. (B1, B1)
4. Normals $(1,2,2)$ and $(2,2,-3)$: dot $=2+4-6=0$, so the normals are perpendicular and therefore the planes are perpendicular. (M1, A1)
5. $\mathbf p\cdot\mathbf n=3+4+2=9$; $9-6=3$; $|\mathbf n|^2=9$; $\frac{3}{9}\mathbf n=\frac13(1,2,2)=\left(\frac13,\frac23,\frac23\right)$; $\mathbf f=(3,2,1)-\left(\frac13,\frac23,\frac23\right)=\left(\frac83,\frac43,\frac13\right)$. Check: $\frac83+\frac83+\frac23=\frac{18}{3}=6$. Distance $=\frac{3}{3}=1$. (M1, M1, A1, A1)
6. $\mathbf a\cdot\mathbf b=3+4+12=19$; $|\mathbf b|=\sqrt{1+4+4}=3$; scalar projection $=\frac{19}{3}$. (M1, M1, A1)
7. $(p)(3)+(1)(-1)+(2)(p)=3p-1+2p=5p-1=0$, so $p=\frac15$. Check: $\left(\frac15,1,2\right)\cdot\left(3,-1,\frac15\right)=\frac35-1+\frac25=0$. (M1, A1)
8. Any non-zero $\mathbf u$ with $(1,-1,2)\cdot\mathbf u=0$, e.g. $\mathbf u=(1,1,0)$: $(1)(1)+(-1)(1)+(2)(0)=1-1+0=0$, so $\mathbf u$ is perpendicular to the direction of the line. (B1, M1)
