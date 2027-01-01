**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 1 – mechanics, ME1.

## What you need to know

Every system of particles has a **centre of mass** (also called the centre of gravity for small bodies near the Earth's surface). It is the single point at which the whole mass of the system may be considered to act: if you support the system under that point, it balances; if you throw the system, the centre of mass follows the same path as a single particle of mass equal to the total mass.

**Analogy:** imagine balancing a tray with cups on it on one finger. The finger must go under one particular point, the point where the tray behaves as if all its weight were concentrated. Move a heavy cup and that point moves towards the cup.

### The moment principle (the definition)

A system of particles with masses $m_1,m_2,\dots,m_n$ at positions $x_1,x_2,\dots,x_n$ along a line has its centre of mass at the point $\bar x$ such that the **total moment about $\bar x$ is zero**:

$$\sum m_i(x_i-\bar x)=0.$$

Rearranging gives the formula you use in every question:

$$\bar x=\frac{\sum m_i x_i}{\sum m_i}=\frac{m_1x_1+m_2x_2+\dots+m_nx_n}{m_1+m_2+\dots+m_n}.$$

The numerator is "each mass times its coordinate, added up"; the denominator is the total mass.

### In two or three dimensions

In the plane, apply the same formula to each coordinate separately:

$$\bar x=\frac{\sum m_i x_i}{\sum m_i},\qquad \bar y=\frac{\sum m_i y_i}{\sum m_i}.$$

For particles at position vectors $\mathbf r_1,\dots,\mathbf r_n$,

$$\bar{\mathbf r}=\frac{\sum m_i\mathbf r_i}{\sum m_i}.$$

This is a weighted average: the numerator is the sum of "mass $\times$ position" (the first moment about each axis), and the denominator is the total mass $M=\sum m_i$.

### Consequences and useful facts

1. **Two particles:** $\bar x=\frac{m_1x_1+m_2x_2}{m_1+m_2}$, which lies on the line joining them and divides it in the ratio of the masses taken inversely: the point is $\frac{m_2}{m_1+m_2}$ of the way from particle 1 to particle 2. The bigger mass is nearer the centre of mass.
2. **Between the extreme coordinates:** the centre of mass lies between the smallest and the largest $x$-coordinate, because $\bar x$ is a weighted average of the $x_i$ with positive weights.
3. **Total mass is used only through the weights:** doubling every mass leaves the centre of mass unchanged.
4. **Adding a light connector** (a massless rod or framework) does not change the centre of mass of the particles.
5. **A point where no matter exists:** the centre of mass can be where there is nothing — for example a system of two particles on a ring has its centre of mass at the empty centre.
6. **Balancing on a support:** if a system rests in equilibrium on a single pivot or knife-edge, the centre of mass is vertically above the pivot. Turn this round: a question that asks where a system balances is asking for its centre of mass.

### Standard result for a uniform rod

A uniform rod of mass $m$ and length $L$ has its centre of mass at its midpoint. You can prove it from the formula by placing particles densely along the rod, or accept it as the definition of "uniform". It is used constantly: treat a rod's mass $m$ as a particle at its midpoint.

### Numbered method (table method)

1. Draw axes (or use the given axes) and mark every particle.
2. Make a table with columns: mass $m_i$, $x_i$, $y_i$, $m_i x_i$, $m_i y_i$.
3. Add the columns to get $M=\sum m_i$, $\sum m_i x_i$ and $\sum m_i y_i$.
4. Divide: $\bar x=\sum m_i x_i/M$, $\bar y=\sum m_i y_i/M$.
5. State the centre of mass as the point $(\bar x,\bar y)$ with units (for example $(\bar x,\bar y)=(3.2, 4)$ in metres).
6. Check: the answer lies between the extreme coordinates of the particles; if the system has a line of symmetry, the centre of mass lies on it.

### Working backwards: adding a particle, or finding an unknown mass

- **Add a mass $m$ at $(a,b)$**: new centre of mass $=\dfrac{M(\bar x,\bar y)+m(a,b)}{M+m}$. Just treat the original system as one particle of mass $M$ at its own centre of mass.
- **Remove a mass**: treat the removed mass as negative in the same formula.
- **Unknown position**: set the total moments equal to $(\text{total mass})\times(\text{required centre of mass})$ and solve.

## Key terms

| Term | Meaning |
| --- | --- |
| Centre of mass | The point where the total mass of a system may be regarded as acting |
| Particle | A body treated as having mass but no size, at a single point |
| Moment of a mass about a point | Mass $\times$ distance in a given direction from the point (a signed first moment) |
| Weighted average | Average with masses as the weights; the centre of mass is a weighted average of positions |
| First moment | The quantity $\sum m_i x_i$ about the $y$-axis (or $\sum m_i y_i$ about the $x$-axis) |
| Total mass $M$ | $M=\sum m_i$; the denominator in every centre of mass calculation |
| Position vector $\mathbf r$ | Vector from the origin to the particle, e.g. $\mathbf r_i=x_i\mathbf i+y_i\mathbf j$ |
| Uniform rod | Rod of constant density; its mass acts at its midpoint |
| Light rod | Rod of negligible mass; it only keeps the particles at fixed distances |
| Symmetry | If the system is symmetric about a line, the centre of mass lies on that line |
| Pivot / knife-edge | Point support; a system balances when its centre of mass is vertically above it |
| Negative mass | Book-keeping device for a removed part (a hole) in a composite body |

## Worked examples

### Example 1 (3 marks)
Three particles of masses $2\,\text{kg}$, $3\,\text{kg}$ and $5\,\text{kg}$ are at the points $(1,0)$, $(4,2)$ and $(0,3)$ respectively. Find the centre of mass of the system.

1. Total mass: $M=2+3+5=10\,\text{kg}$. (M1)
2. Moments about the $y$-axis: $\sum mx_i=2(1)+3(4)+5(0)=2+12+0=14$, so $\bar x=\dfrac{14}{10}=1.4$. (A1)
3. Moments about the $x$-axis: $\sum my_i=2(0)+3(2)+5(3)=0+6+15=21$, so $\bar y=\dfrac{21}{10}=2.1$. (A1)
4. The centre of mass is $(1.4,\ 2.1)$ relative to the same axes.

### Example 2 (4 marks)
Two particles of masses $0.3\,\text{kg}$ and $0.6\,\text{kg}$ are at $A(0,0)$ and $B(6,9)$. Show that the centre of mass lies on $AB$ and divides it in the ratio $2:1$ from $A$.

1. $M=0.3+0.6=0.9\,\text{kg}$. (M1)
2. $\bar x=\dfrac{0.3(0)+0.6(6)}{0.9}=\dfrac{3.6}{0.9}=4$; $\bar y=\dfrac{0.3(0)+0.6(9)}{0.9}=\dfrac{5.4}{0.9}=6$. (A1)
3. The centre of mass is $(4,6)$. Since $\frac23\overrightarrow{AB}=\frac23(6,9)=(4,6)$, the point lies on $AB$ and is $\frac23$ of the way from $A$ to $B$, so it divides $AB$ in the ratio $2:1$. (M1, A1)

### Example 3 (4 marks)
A uniform rod $AB$ of length $0.9\,\text{m}$ and mass $3\,\text{kg}$ has a particle of mass $2\,\text{kg}$ attached at $B$. Find the distance of the centre of mass of the combined system from $A$, and the point under the rod where it would balance on a knife-edge.

1. The rod's mass acts at its midpoint, $0.45\,\text{m}$ from $A$. (M1)
2. Take $A$ as the origin: $\bar x=\dfrac{3(0.45)+2(0.9)}{3+2}$. (M1)
3. $\bar x=\dfrac{1.35+1.8}{5}=\dfrac{3.15}{5}=0.63\,\text{m}$ from $A$. (A1)
4. The system balances on a knife-edge placed directly under the centre of mass, $0.63\,\text{m}$ from $A$. (A1)

### Example 4 (5 marks)
A system of total mass $6\,\text{kg}$ has its centre of mass at $(3,4)$. A particle of mass $2\,\text{kg}$ is added and the new centre of mass is at $(2,3)$. Find the position of the added particle.

1. Total mass now $8\,\text{kg}$. Total moments: $8(2,3)=(16,24)$.
2. Original moments: $6(3,4)=(18,24)$. Let the added particle be at $(x,y)$. (M1)
3. $x$-direction: $6(3)+2x=8(2)$, so $18+2x=16$, $x=-1$. (M1, A1)
4. $y$-direction: $6(4)+2y=8(3)$, so $24+2y=24$, $y=0$. (M1)
5. The particle was added at $(-1,\ 0)$. (A1) Check: $\frac{6(3,4)+2(-1,0)}{8}=\frac{(18-2,24+0)}{8}=(2,3)$. ✓

## Exam technique and mark-scheme wording

- **Always state the formula you are using or show the table**: the method mark is for "$\sum m_i x_i$ over $\sum m_i$", so write the sums explicitly.
- **Say what the numbers are**: "taking moments about the $y$-axis" or "with $A$ as origin". Coordinates are only meaningful relative to stated axes.
- **Use one mark for the total mass and one for each coordinate's moment.** Work in a table to avoid slips.
- **"A system rests in equilibrium on a pivot":** quote "the centre of mass lies vertically above the pivot" to earn the explanation mark, then calculate the distance from the pivot to the centre of mass.
- **Unknown mass or position:** set up the moment equation $M_{\text{total}}\bar x=\sum m_i x_i$ and solve. If you are asked to "show that the centre of mass is ...", substitute and check the moment condition; that earns the final mark.
- **The answer is a point in space, not a mass or a distance:** give coordinates, or a distance plus a direction (e.g. "$0.63\,\text{m}$ from $A$ along the rod").
- AO2/AO3 marks appear in questions that **criticise or refine the model**: a real rod has thickness, the particles have size, the pivot and supports are not ideal. Say what effect this has (the true balance point shifts slightly).
- Keep units in the final statement and give exact fractions or 3 significant figures unless told otherwise.

## Common examiner mistakes

1. **Dividing by the number of particles instead of the total mass.** Correct: $\bar x=\frac{\sum m_ix_i}{\sum m_i}$, not $\frac{1}{n}\sum x_i$.
2. **Forgetting the rod's mass for a uniform rod.** Its mass acts at its midpoint; leaving it out treats the rod as light.
3. **Arithmetic slip in the sums.** Add $m_ix_i$ column by column and check that $\bar x$ lies between the extreme $x$-coordinates.
4. **Mixing coordinate systems.** If you take moments about a different origin, all distances must be measured from that origin, and the final position must be stated relative to it.
5. **Giving the centre of mass as a single number in the plane.** In two dimensions give both coordinates; in one dimension state the point of reference and direction.
6. **Subtracting a removed particle without a negative sign.** When a mass is removed, use $-m$ in the formulas and divide by the reduced total mass.
7. **Assuming the centre of mass must be at one of the particles.** It usually lies between them; there need not be any matter there.
8. **Writing "centre of gravity" with a different meaning.** For a particle system near the Earth's surface the centre of gravity and the centre of mass are the same point.

## Self-check quiz

1. Particles of masses $1\,\text{kg}$, $2\,\text{kg}$ and $3\,\text{kg}$ are at $(0,0)$, $(3,0)$ and $(3,6)$. Find the coordinates of the centre of mass.
2. Two particles of masses $2\,\text{kg}$ and $3\,\text{kg}$ are at $A(1,2)$ and $B(6,7)$. Find the centre of mass and verify that it lies on $AB$.
3. A light rod has a mass $0.4\,\text{kg}$ at one end and a mass $0.8\,\text{kg}$ at the other. The rod is $1.2\,\text{m}$ long. Find the distance of the centre of mass from the $0.4\,\text{kg}$ mass.
4. Three particles of masses $2\,\text{kg}$, $3\,\text{kg}$ and $5\,\text{kg}$ are at $(0,1)$, $(4,2)$ and $(2,5)$. Find their centre of mass.
5. A system of total mass $6\,\text{kg}$ has centre of mass $(3,4)$. A particle of mass $2\,\text{kg}$ is added to give a new centre of mass $(2,3)$. Find the position of the added particle.
6. Explain why the $x$-coordinate of the centre of mass of any system of particles must lie between the smallest and the largest $x$-coordinates.
7. A uniform rod $AB$ of length $1\,\text{m}$ and mass $2\,\text{kg}$ has a particle of mass $3\,\text{kg}$ attached at $B$. Where must a pivot be placed for the rod to balance horizontally?
8. Three particles of masses $m$, $2m$ and $3m$ are at $A(0,4)$, $B(4,0)$ and $C(8,8)$. Find the centre of mass of the system.

```youtube
id: 4tqE4m8llD8
title: Centres of Mass : Particles in a plane : ExamSolutions
channel: ExamSolutions
```

```youtube
id: K1bMeEgRfOc
title: OCR MEI Mechanics Minor G: Centre of Mass: 01 Introducing CoM & Weighted Averages
channel: TLMaths
```

## Self-check answers

1. $M=6$; $\sum mx=1(0)+2(3)+3(3)=0+6+9=15$ so $\bar x=2.5$; $\sum my=0+0+3(6)=18$ so $\bar y=3$. Centre of mass $(2.5,\ 3)$.
2. $M=5$; $\bar x=\dfrac{2(1)+3(6)}{5}=\dfrac{20}{5}=4$; $\bar y=\dfrac{2(2)+3(7)}{5}=\dfrac{25}{5}=5$. Centre of mass $(4,5)$. $\frac35\overrightarrow{AB}=\frac35(5,5)=(3,3)$, and $(1,2)+(3,3)=(4,5)$, so it lies on $AB$, $\frac35$ of the way from $A$ to $B$ (ratio $3:2$).
3. With the $0.4\,\text{kg}$ mass at the origin: $\bar x=\dfrac{0.4(0)+0.8(1.2)}{0.4+0.8}=\dfrac{0.96}{1.2}=0.80\,\text{m}$ from the $0.4\,\text{kg}$ mass.
4. $M=10$; $\sum mx=0+12+10=22$, $\bar x=2.2$; $\sum my=2+6+25=33$, $\bar y=3.3$. Centre of mass $(2.2,\ 3.3)$.
5. $8(2,3)=(16,24)$; $6(3,4)=(18,24)$; so $2x=16-18=-2$, $x=-1$; $2y=24-24=0$, $y=0$. The added particle is at $(-1,0)$.
6. $\bar x=\frac{\sum m_i x_i}{\sum m_i}$ is a weighted average of the $x_i$ with positive weights $m_i$: each term $m_i x_i$ lies between $m_i x_{\min}$ and $m_i x_{\max}$, so the total lies between $Mx_{\min}$ and $Mx_{\max}$, and $\bar x$ lies between $x_{\min}$ and $x_{\max}$. (M1 for weighted average, A1 for conclusion)
7. Take $A$ as origin: $\bar x=\dfrac{2(0.5)+3(1)}{2+3}=\dfrac{1+3}{5}=0.8\,\text{m}$. The pivot goes $0.8\,\text{m}$ from $A$ (that is, $0.2\,\text{m}$ from $B$).
8. $M=6m$; $\sum mx=m(0)+2m(4)+3m(8)=8m+24m=32m$, so $\bar x=\dfrac{32m}{6m}=\dfrac{16}{3}$; $\sum my=m(4)+2m(0)+3m(8)=4m+24m=28m$, so $\bar y=\dfrac{28m}{6m}=\dfrac{14}{3}$. Centre of mass $\left(\dfrac{16}{3},\dfrac{14}{3}\right)$.
