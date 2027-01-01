**Specification:** OCR A Level Mathematics A H240 — 3.03n Equilibrium with vectors, connected particles and smooth pulleys (Forces and Newton's laws).

## What you need to know

**Analogy:** a force vector is like a delivery instruction with two parts: "go 5 steps east and 3 steps north". If two delivery instructions cancel out completely, the east totals must match and the north totals must match. A vector sum of zero treats the east-west and north-south directions separately.

### Vectors in mechanics

A **vector** has both size and direction. In two dimensions a force is written with the unit vectors $\mathbf{i}$ (one unit to the right) and $\mathbf{j}$ (one unit up):

$$\mathbf{F}=F_x\mathbf{i}+F_y\mathbf{j},$$

where the components $F_x$, $F_y$ are in newtons. The **magnitude** (size) of the force is

$$|\mathbf{F}|=\sqrt{F_x^2+F_y^2}.$$

The direction is given by the angle $\alpha$ with the horizontal, where $\tan\alpha=\dfrac{|F_y|}{|F_x|}$, measured from the $x$-axis. Always state the quadrant or the bearing.

### Vector equilibrium

Forces are in equilibrium when their vector sum is zero:

$$\sum \mathbf{F}=\mathbf{0}.$$

Since $\mathbf{i}$ and $\mathbf{j}$ are independent directions, this is the same as two scalar equations:

$$\sum F_x=0 \qquad \text{and} \qquad \sum F_y=0.$$

So a vector equilibrium problem is two ordinary "resolve and equate" equations. The vector form lets you handle slanted forces cleanly: add the components.

### Method: unknown force in equilibrium

1. Write each known force in $\mathbf{i}$, $\mathbf{j}$ form.
2. Add the components: $S_x=\sum F_x$ and $S_y=\sum F_y$.
3. The unknown force that restores equilibrium is $\mathbf{F}=-(S_x\mathbf{i}+S_y\mathbf{j})$.
4. Find its magnitude with $\sqrt{F_x^2+F_y^2}$ and its direction with $\tan\alpha$ and the correct quadrant.

If a force is given as $(p\mathbf{i}+q\mathbf{j})$ N with an unknown component, write the two component equations and solve them separately.

### Connected particles with vectors

The mechanics model is the same as in 3.03k: a light inextensible string over a smooth pulley has one tension $T$, and the two particles share the same magnitude of acceleration $a$.

Use vectors for the motion of hanging particles:

- A particle accelerating downwards has acceleration vector $(0\mathbf{i}-a\mathbf{j})$.
- A particle accelerating upwards has acceleration vector $(0\mathbf{i}+a\mathbf{j})$.
- Newton's second law in vector form: resultant force $=m\times$ acceleration vector. So the $x$ and $y$ components each obey $F=ma$.

For two masses $m_1$ and $m_2$ hanging on either side of a smooth pulley, with $m_1$ moving down:

$$m_1 g-T=m_1 a,\qquad T-m_2 g=m_2 a,$$

so $a=\dfrac{(m_1-m_2)g}{m_1+m_2}$ and $T=\dfrac{2m_1 m_2 g}{m_1+m_2}$.

In vector form, the tension on $m_1$ is $T\mathbf{j}$ (upwards) and the tension on $m_2$ is $-T\mathbf{j}$ (downwards) if positive $y$ is up. The tension pair on the two particles obeys Newton's third law: equal and opposite.

### Equilibrium of connected particles in vector form

If a system of connected particles is in equilibrium, set the vector sum of forces on each particle to zero. For example, a particle on a smooth plane pulled by a string over a smooth pulley at the top: resolve parallel and perpendicular to the plane for the particle on the slope, and use the vertical for the hanging particle. Equilibrium needs the tension to equal the component along the plane and also the hanging weight, which links the two masses.

## Key terms

| Term | Meaning |
|---|---|
| Vector | A quantity with magnitude and direction, such as force or acceleration. |
| Component | The part of a vector along the $\mathbf{i}$ or $\mathbf{j}$ direction. |
| Unit vectors $\mathbf{i},\mathbf{j}$ | Vectors of length 1 along the positive $x$- and $y$-axes. |
| Magnitude | The size of a vector: $\sqrt{F_x^2+F_y^2}$. |
| Bearing | The clockwise angle from north, written as 3 digits (for example 211°). |
| Resultant | The vector sum of several forces. |
| Equilibrium | The vector sum of forces is zero. |
| $\sum F_x=0$, $\sum F_y=0$ | The two scalar equations of vector equilibrium in 2D. |
| Tension $T$ | The shared pull in a light string over a smooth pulley. |
| Connected particles | Particles joined by a string; same acceleration magnitude. |
| Smooth pulley | Tension is the same on both sides. |
| Light inextensible string | No mass, cannot stretch. |
| Newton's third law | Forces come in equal and opposite pairs on different bodies. |

## Worked examples

### Example 1: find the third force

Forces $(3\mathbf{i}+2\mathbf{j})$ N, $(5\mathbf{i}-4\mathbf{j})$ N and $\mathbf{F}$ act on a particle in equilibrium. Find $\mathbf{F}$, its magnitude and the angle it makes with the negative $x$-axis.

1. Sum of the known forces: $(3+5)\mathbf{i}+(2-4)\mathbf{j}=(8\mathbf{i}-2\mathbf{j})$ N. (M1)
2. Equilibrium: $\mathbf{F}=-(8\mathbf{i}-2\mathbf{j})=(-8\mathbf{i}+2\mathbf{j})$ N. (A1)
3. Magnitude: $\sqrt{(-8)^2+2^2}=\sqrt{68}=8.246\ldots$, so $8.25$ N (3 s.f.). (A1)
4. Direction: $\tan\alpha=\dfrac{2}{8}$, so $\alpha=\arctan(0.25)=14.04^\circ$. The vector is $8$ left and $2$ up, so it points $14.0^\circ$ above the negative $x$-axis. (A1)

### Example 2: unknown components

A particle is in equilibrium under forces $(5\mathbf{i}+b\mathbf{j})$ N, $(-7\mathbf{i}+4\mathbf{j})$ N and $(2\mathbf{i}-3\mathbf{j})$ N. Find $b$ and the magnitude of the first force.

1. Resolve in the $\mathbf{i}$ direction: $5-7+2=0$, which is satisfied. (M1)
2. Resolve in the $\mathbf{j}$ direction: $b+4-3=0$. (M1)
3. $b=-1$. (A1)
4. First force is $(5\mathbf{i}-\mathbf{j})$ N, magnitude $\sqrt{5^2+(-1)^2}=\sqrt{26}=5.10$ N (3 s.f.). (A1)

### Example 3: connected particles over a smooth pulley with vectors

Particles $A$ (3 kg) and $B$ (2 kg) hang from a light inextensible string over a smooth pulley. The system is released from rest. Taking $\mathbf{j}$ as vertically upwards, find the acceleration and tension, and write the acceleration vector of each particle.

1. $A$ moves down, $B$ moves up, common acceleration magnitude $a$, same tension $T$. (M1)
2. $A$: $3g-T=3a$; $B$: $T-2g=2a$. (M1)
3. Add: $3g-2g=5a$, so $a=\dfrac{9.8}{5}=1.96\ \text{m/s}^2$. (A1)
4. $T=2(g+a)=2(11.76)=23.52$, so $T=23.5\ \text{N}$ (3 s.f.). (A1)
5. Acceleration vectors: $A$ has $(0\mathbf{i}-1.96\mathbf{j})\ \text{m/s}^2$; $B$ has $(0\mathbf{i}+1.96\mathbf{j})\ \text{m/s}^2$. (A1)
6. Check the vector form for $A$: resultant $=(0\mathbf{i}+(T-3g)\mathbf{j})=(0\mathbf{i}+(23.52-29.4)\mathbf{j})=(0\mathbf{i}-5.88\mathbf{j})$ N $=3(0\mathbf{i}-1.96\mathbf{j})$, correct.

### Example 4: extra force needed for equilibrium with vectors

Forces $(6\mathbf{i}+2\mathbf{j})$ N, $(-2\mathbf{i}+5\mathbf{j})$ N and $(\mathbf{i}-4\mathbf{j})$ N act on a particle. Find the extra force $\mathbf{P}$ needed for equilibrium, its magnitude and its bearing.

1. Sum: $(6-2+1)\mathbf{i}+(2+5-4)\mathbf{j}=(5\mathbf{i}+3\mathbf{j})$ N. (M1)
2. $\mathbf{P}=(-5\mathbf{i}-3\mathbf{j})$ N. (A1)
3. Magnitude: $\sqrt{25+9}=\sqrt{34}=5.83$ N (3 s.f.). (A1)
4. Direction: $\tan\alpha=\dfrac{3}{5}=0.6$, so $\alpha=31.0^\circ$ below the negative $x$-axis. As a bearing from north, the vector points south-west at $180^\circ+31.0^\circ=211^\circ$. (A1)

## Exam technique and mark-scheme wording

- Write the component equations explicitly: "$F_x$: $3+5+p=0$" and "$F_y$: $2-4+q=0$". Each correct component equation earns a method mark.
- "Find the magnitude and direction of the resultant": M1 for adding the $\mathbf{i}$ and $\mathbf{j}$ parts, A1 for the magnitude with its square root, A1 for the angle with a clear statement of the quadrant or a bearing.
- State the direction clearly: "above the negative $x$-axis" or "on a bearing of 211°". A bare angle with no direction loses the accuracy mark.
- For connected particles, show the two $F=ma$ equations and say that $T$ and $a$ are the same for both: light inextensible string over a smooth pulley.
- AO2 wording: "explain why the vector sum of the tension forces on the two particles is zero". Answer: the tension on each particle is the third-law partner of the tension on the other; equal in size, opposite in direction, so the vector sum is zero.
- Keep units: N for forces, $\text{m/s}^2$ for acceleration, and give 3 s.f.

## Common examiner mistakes

1. Adding magnitudes instead of components. Correct: add the $\mathbf{i}$ parts and the $\mathbf{j}$ parts separately.
2. Forgetting the negative signs when the force points left or down. Correct: $-8\mathbf{i}$ means 8 N to the left.
3. Giving only the magnitude and no direction (or vice versa). Correct: answer with both, and state the quadrant or bearing.
4. Using $\tan\alpha=F_x/F_y$ with the angle from the wrong axis. Correct: $\tan\alpha=|F_y|/|F_x|$ gives the angle from the $x$-axis.
5. Writing the unknown force as equal to the sum of the others instead of the negative of the sum. Correct: $\mathbf{F}=-(\sum \mathbf{F})$.
6. Using different accelerations on the two sides of a pulley. Correct: the string is inextensible, so both have the same $a$.
7. Taking $T=mg$ for a hanging particle that is accelerating. Correct: $T=m(g-a)$ if it accelerates down.
8. Mixing a bearing with a standard angle from the axis without saying which one you mean.

## Self-check quiz

1. Forces $(4\mathbf{i}+\mathbf{j})$ N, $(2\mathbf{i}-5\mathbf{j})$ N and $\mathbf{F}$ act on a particle in equilibrium. Find $\mathbf{F}$ and its magnitude.
2. Forces $(3\mathbf{i}+p\mathbf{j})$ N, $(-5\mathbf{i}+2\mathbf{j})$ N and $(2\mathbf{i}-7\mathbf{j})$ N are in equilibrium. Find $p$.
3. Particles of mass 5 kg and 3 kg hang over a smooth pulley on a light inextensible string. Find the acceleration and tension, and write the acceleration vector of the 5 kg particle (taking $\mathbf{j}$ as up).
4. Forces $(6\mathbf{i}+2\mathbf{j})$ N, $(-2\mathbf{i}+5\mathbf{j})$ N and $(\mathbf{i}-4\mathbf{j})$ N act on a particle. Find the extra force for equilibrium and its magnitude.
5. A particle is in equilibrium under forces $(7\mathbf{i}-2\mathbf{j})$ N, $(-3\mathbf{i}+5\mathbf{j})$ N and $(a\mathbf{i}+b\mathbf{j})$ N. Find $a$, $b$ and the magnitude of the third force.
6. Explain why a vector equilibrium can be written as two scalar equations.
7. Particles of mass 4 kg and 1 kg are connected by a light inextensible string over a smooth pulley. Find the acceleration and the tension.
8. Forces $(5\mathbf{i}+12\mathbf{j})$ N, $(-5\mathbf{i}+b\mathbf{j})$ N and $(0\mathbf{i}-13\mathbf{j})$ N are in equilibrium. Find $b$.

```youtube
id: 3y_93tCaBeM
title: Connected Particles - Smooth table with pulley : ExamSolutions Maths Made Easy
channel: ExamSolutions
```

## Self-check answers

1. Known sum: $(4+2)\mathbf{i}+(1-5)\mathbf{j}=(6\mathbf{i}-4\mathbf{j})$ N (M1), so $\mathbf{F}=(-6\mathbf{i}+4\mathbf{j})$ N (A1). Magnitude $\sqrt{36+16}=\sqrt{52}=7.21$ N (A1).
2. $\mathbf{j}$ direction: $p+2-7=0$ (M1), so $p=5$ (A1). Check $\mathbf{i}$: $3-5+2=0$, correct.
3. $5g-T=5a$ and $T-3g=3a$ (M1), so $a=2.45\ \text{m/s}^2$ (A1) and $T=3(12.25)=36.75$, so $36.8\ \text{N}$ (A1). Acceleration vector of the 5 kg particle: $(0\mathbf{i}-2.45\mathbf{j})\ \text{m/s}^2$ (A1).
4. Sum $=(5\mathbf{i}+3\mathbf{j})$ N (M1), so extra force $=(-5\mathbf{i}-3\mathbf{j})$ N (A1), magnitude $\sqrt{34}=5.83$ N (A1).
5. $\mathbf{i}$: $7-3+a=0$, so $a=-4$ (A1). $\mathbf{j}$: $-2+5+b=0$, so $b=-3$ (A1). Third force $=(-4\mathbf{i}-3\mathbf{j})$ N, magnitude $=\sqrt{16+9}=5$ N (A1).
6. $\mathbf{i}$ and $\mathbf{j}$ point in independent perpendicular directions, so a vector can be zero only if its $\mathbf{i}$ part and its $\mathbf{j}$ part are both zero (1). This gives $\sum F_x=0$ and $\sum F_y=0$ (1).
7. $4g-T=4a$ and $T-g=a$ (M1), so $3g=5a$, $a=5.88\ \text{m/s}^2$ (A1) and $T=1(9.8+5.88)=15.68$, so $15.7\ \text{N}$ (A1).
8. $\mathbf{i}$ direction: $5-5=0$, satisfied (M1). $\mathbf{j}$ direction: $12+b-13=0$, so $b=1$ (A1).
