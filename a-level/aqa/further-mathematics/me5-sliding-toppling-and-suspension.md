**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 1 – mechanics, ME5.

## What you need to know

**Analogy:** pushing a tall cereal box across a table. Push low and it slides; push high and it tips over its front edge. Suspending a shape from a string is the same balance idea: it hangs with its balance point straight under the peg.

### 1. Equilibrium of a rigid body

A **rigid body** keeps its shape. It is in **equilibrium** when
- the resultant force is zero, and
- the resultant moment about any point is zero.

The forces on a body resting on a surface are the weight $W$ acting through the centre of mass, the normal reaction $R$ from the surface, friction $F$ along the surface, and any applied force. Friction obeys
$$F\le \mu R,$$
where $\mu$ is the coefficient of friction. Equality holds at **limiting equilibrium**, the point of sliding.

### 2. Sliding

A block on a rough horizontal plane with weight $W$ and normal reaction $R=W$ (no vertical applied forces) slides when the horizontal push $F$ exceeds the limiting friction:
$$F>\mu R=\mu W.$$
On a plane inclined at $\theta$ to the horizontal, resolve the weight along and perpendicular to the plane: $W\sin\theta$ down the slope and $W\cos\theta$ into the plane, so $R=W\cos\theta$. The block slides when
$$W\sin\theta>\mu W\cos\theta\quad\Longleftrightarrow\quad \tan\theta>\mu.$$

### 3. Toppling

A body **topples** when it turns about a pivot or edge and its centre of mass moves beyond the edge. At the critical point the normal reaction acts at the pivot edge $P$ and is about to leave the rest of the base; the body is in limiting equilibrium about $P$.

For a block of weight $W$ with the centre of mass a horizontal distance $d$ behind the front edge, and a horizontal force $F$ applied at height $h$ above the ground in the direction of that edge, take moments about the front edge:
$$Fh=Wd\quad\text{at the point of toppling},$$
so toppling starts when $F=\frac{Wd}{h}$. For a uniform block of base width $b$, $d=\frac b2$ and toppling starts when $F=\frac{Wb}{2h}$.

**Which happens first?** Compare the force needed to slide, $F_{\text{slide}}=\mu W$, with the force needed to topple, $F_{\text{topple}}=\frac{Wb}{2h}$ (a horizontal push at ground level has no toppling effect; the height of the push matters). The smaller value happens first.

On an incline, taking moments about the downhill edge for a uniform block of base $b$ and centre of mass height $h$ gives toppling when
$$W\sin\theta\cdot h=W\cos\theta\cdot\frac b2\quad\Longleftrightarrow\quad \tan\theta=\frac{b}{2h}.$$
So on a slope: slide if $\tan\theta>\mu$, topple if $\tan\theta>\frac{b}{2h}$; whichever needs the smaller angle happens first.

### 4. Suspension

When a body hangs freely from a point $P$, the only forces are the tension at $P$ and the weight at the centre of mass $G$. For the moments about $P$ to be zero, the line of action of the weight must pass through $P$, so
$$G\text{ lies vertically below the point of suspension }P.$$
A body always settles in the position with its centre of mass as low as possible. Suspending a shape from two different points and drawing the vertical lines is the **plumbing method** for finding $G$ experimentally.

### 5. Method (numbered)

1. Draw a force diagram with $W$ at the centre of mass, $R$ at the contact or pivot edge, friction along the contact and any applied force.
2. For sliding, resolve perpendicular to the surface to find $R$, then compare the driving force with $\mu R$.
3. For toppling, take moments about the potential pivot edge. At the critical position the normal reaction acts there, so it has zero moment; other forces at the pivot have zero moment too.
4. For "which happens first", calculate the value (force or angle) for each mode and compare.
5. For suspension, mark $G$ and draw the vertical through the suspension point; use geometry to find the required angle.
6. State the conclusion in words: "it slides before it topples" or "the block topples at $F=...$".

## Key terms

| Term | Meaning |
| --- | --- |
| Rigid body | A body whose shape does not change under the forces acting on it. |
| Equilibrium | Resultant force zero and resultant moment zero. |
| Normal reaction $R$ | The push of a surface on a body, perpendicular to the surface. |
| Limiting friction | The maximum friction $\mu R$, reached when sliding is about to start. |
| Coefficient of friction $\mu$ | Ratio of limiting friction to the normal reaction. |
| Toppling | Turning of a body about an edge when the centre of mass passes beyond that edge. |
| Pivot edge | The edge about which a body would topple; the normal reaction acts there at the critical point. |
| Critical position | The position in which the body is about to slide or topple. |
| Suspension | Hanging a body freely from a point; it settles with the centre of mass vertically below that point. |
| Plumb line | A vertical line used to locate the centre of mass of a suspended shape. |

## Worked examples

### Example 1: block, push at height $h$ (3 marks)

A uniform block has weight $200$ N, base width $0.6$ m and its centre of mass $0.4$ m above the base. A horizontal force $F=60$ N is applied at height $h$ above the ground. Find the height at which it is about to topple, and the condition on $\mu$ for it to slide instead.

1. At toppling the normal reaction acts at the front edge, with the centre of mass $0.3$ m behind that edge. (B1)
2. Moments about the front edge: $Fh=W\cdot\frac b2$, so $60h=200\times0.3=60$. (M1 A1)
3. $h=1.0$ m. Below that height the block does not topple. (A1)
4. Sliding needs $F>\mu W$, that is $60>200\mu$, so $\mu<0.3$. If $\mu<0.3$ the block slides first; if $\mu\ge0.3$ it topples first at $h=1.0$ m. (A1)

### Example 2: block on an incline (1 marks)

A uniform block has base $0.5$ m and its centre of mass $0.4$ m above the base. The slope is increased slowly. The coefficient of friction is $0.5$. Which happens first, sliding or toppling, and at what angle?

1. Sliding when $\tan\theta=\mu=0.5$, so $\theta=\arctan0.5=26.6^{\circ}$. (M1 A1)
2. Toppling when $\tan\theta=\frac{b}{2h}=\frac{0.25}{0.4}=0.625$, so $\theta=\arctan0.625=32.0^{\circ}$. (M1 A1)
3. Since $26.6^{\circ}<32.0^{\circ}$, the block slides first at $\theta=26.6^{\circ}$. (A1)

### Example 3: uniform ladder against a smooth wall (4 marks)

A uniform ladder of length $L$ and weight $W$ rests on rough horizontal ground at $\theta$ to the horizontal, with its top against a smooth vertical wall. Find the smallest $\theta$ at which it can rest without slipping, given $\mu=0.4$.

1. The wall is smooth, so its force $R_w$ is horizontal. The ground force has normal reaction $R_f$ and friction $F$ towards the wall. (B1)
2. Vertically: $R_f=W$. Horizontally: $F=R_w$. (M1)
3. Moments about the foot: $R_w\cdot L\sin\theta=W\cdot\frac L2\cos\theta$, so $R_w=\frac{W\cos\theta}{2\sin\theta}=\frac{W}{2\tan\theta}$. (M1 A1)
4. No slipping needs $F\le\mu R_f$, so $\frac{W}{2\tan\theta}\le\mu W$, giving $\tan\theta\ge\frac{1}{2\mu}=\frac{1}{0.8}=1.25$. (M1)
5. $\theta\ge\arctan1.25=51.3^{\circ}$. Smallest angle $51.3^{\circ}$. (A1)

### Example 4: a suspended square lamina (2 marks)

A uniform square lamina $ABCD$ of side $0.4$ m is suspended freely from the corner $A$. Find the angle that the side $AB$ makes with the vertical.

1. The centre of mass $G$ is at the centre of the square, on the diagonal $AC$. (B1)
2. In the hanging position $AG$ is vertical. In the square, $AC$ bisects the angle $DAB$, so $AG$ makes $45^{\circ}$ with $AB$. (M1 A1)
3. Therefore $AB$ makes $45^{\circ}$ with the vertical, and $AD$ also makes $45^{\circ}$ with the vertical on the other side. (A1)

## Exam technique and mark-scheme wording

- "State the condition for equilibrium" means both $\Sigma F=0$ and "moments about any point sum to zero"; write both.
- For toppling questions, say "At the point of toppling the normal reaction acts at the edge" to justify taking moments there.
- Choose the pivot to eliminate unknown forces: taking moments about the foot or edge removes $R$ and $F$ from the equation.
- "Find the least force" or "smallest angle" means limiting equilibrium: use $F=\mu R$ and equality in the toppling condition.
- For "which happens first", show both critical values (force or angle) and compare them explicitly; a bare answer earns only the final mark.
- For sliding compare driving force with $\mu R$; do not forget to resolve to find $R$ first when the push is at an angle or the surface is inclined.
- In suspension problems, state "$G$ is vertically below the point of suspension" and then use simple geometry (diagonals, medians, centroids).
- Answers on inclines: state "slide at $\theta=\dots$, topple at $\theta=\dots$, so slides first".

## Common examiner mistakes

1. Forgetting $R$ in $F\le\mu R$ and using $F\le\mu W$ on a slope where $R=W\cos\theta$.
2. Taking moments about the centre of mass for a toppling question; the pivot must be the edge where the reaction acts.
3. Assuming a push at ground level can topple a block; only the moment $Fh$ matters.
4. Using the full base width $b$ instead of $\frac b2$ for the distance from the edge to the line of the weight of a uniform block.
5. Adding the horizontal push to $R$ when it acts horizontally; only the vertical component of an applied force changes $R$ on a horizontal plane.
6. Treating a smooth wall as having friction; the ladder problem with a smooth wall has only a horizontal wall force.
7. Writing $\tan\theta<\mu$ for sliding; a block slides when $\tan\theta>\mu$ (the slope is steep enough).
8. In suspension, drawing $G$ above the point of suspension; the centre of mass is always vertically below the support.

## Self-check quiz

1. A uniform block has weight $300$ N, base $0.5$ m and centre of mass height $0.3$ m. A horizontal force acts at height $0.5$ m. Find the force that is about to topple it.
2. For the same block, with $\mu=0.4$, does it slide or topple first as the horizontal force at height $0.5$ m grows?
3. A uniform block has base $0.6$ m and centre of mass height $0.5$ m. At what angle of slope is it about to topple?
4. A block on a rough slope has $\mu=0.45$. At what angle does it slide?
5. A uniform ladder with $\mu=0.25$ on rough ground leans against a smooth wall. Find the smallest angle to the horizontal for equilibrium.
6. A uniform square lamina $PQRS$ is suspended from $P$. State the angle that the diagonal $PR$ makes with the vertical.
7. How do you find the centre of mass of a lamina experimentally by suspension?
8. A uniform block has base $0.4$ m, centre of mass height $0.6$ m and $\mu=0.6$. On a slope, which happens first?

```youtube
id: B2nR54erleY
title: OCR MEI Mechanics Minor F: Moments: 24 Introducing Sliding & Toppling
channel: TLMaths
```

```youtube
id: oo53zcNahmY
title: OCR MEI Mechanics Minor G: Centre of Mass: 09 Introducing Suspending a Lamina
channel: TLMaths
```

## Self-check answers

1. Moments about the front edge: $F\times0.5=300\times0.25=75$, so $F=150$ N. (M1 A1)
2. Sliding needs $F=\mu W=0.4\times300=120$ N; toppling needs $150$ N. Since $120<150$ it slides first. (M1 A1)
3. $\tan\theta=\frac{b}{2h}=\frac{0.3}{0.5}=0.6$, so $\theta=\arctan0.6=31.0^{\circ}$. (M1 A1)
4. $\tan\theta=\mu=0.45$, so $\theta=24.2^{\circ}$. (M1 A1)
5. $\tan\theta\ge\frac{1}{2\mu}=\frac{1}{0.5}=2$, so $\theta\ge63.4^{\circ}$. (M1 A1)
6. The centre of mass is on the diagonal $PR$ at the centre, so $PR$ is vertical: the angle is $0^{\circ}$. (B1)
7. Suspend the lamina from a point and draw a vertical plumb line through that point; repeat from another point. The intersection of the two lines is the centre of mass. (B1 B1)
8. Sliding at $\tan\theta=0.6$, $\theta=31.0^{\circ}$; toppling at $\tan\theta=\frac{0.2}{0.6}=0.333$, $\theta=18.4^{\circ}$. Since $18.4^{\circ}<31.0^{\circ}$ it topples first. (M1 A1 A1)
