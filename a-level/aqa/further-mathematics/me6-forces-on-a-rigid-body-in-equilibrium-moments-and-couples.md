**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 1 – mechanics, ME6.

## What you need to know

**Analogy:** a see-saw. A small child far from the pivot balances a big child close to it, because what matters is force times distance. A steering wheel turned by two hands is a couple: the forces cancel for pushing, but together they twist.

### 1. Moment of a force

The **moment** of a force $F$ about a point $P$ measures its turning effect:
$$M=Fd,$$
where $d$ is the perpendicular distance from $P$ to the line of action of $F$. Units are newton metres (N m). Anticlockwise moments are taken positive and clockwise negative (or vice versa), consistently.

If the force acts at an angle, either resolve it into components perpendicular and parallel to the line from $P$, or use $M=F\,r\sin\alpha$ where $r$ is the distance from $P$ to the point of application and $\alpha$ is the angle between the force and that line.

### 2. Couples

A **couple** is a pair of equal and opposite parallel forces not acting along the same line. The resultant force of a couple is zero, but its moment is not:
$$M=Fd,$$
where $d$ is the perpendicular distance between the two lines of action. The moment of a couple is the same about every point. A couple produces only a turning effect, with no tendency to push the body in any direction. Example: two hands turning a wheel, or two forces on a bar making it spin.

### 3. Equilibrium of a rigid body

A rigid body is in **equilibrium** when
- the resultant force is zero ($\Sigma F_x=0$ and $\Sigma F_y=0$), and
- the resultant moment about any point is zero.

For a general system in equilibrium, the resultant of all the forces is a single force (or a couple); it must be zero. When solving, use:
1. resolve in two perpendicular directions;
2. take moments about a chosen point, choosing it to eliminate one or more unknown forces;
3. use the remaining equations to find the unknowns;
4. check: the total moment about a different point should also be zero.

### 4. Resultant of a system

For forces on a rigid body, replace the system by a resultant force $R$ and a resultant moment. If $\Sigma F=0$ but $\Sigma M\ne0$ the system reduces to a couple. A couple cannot be balanced by a single force; it needs a couple or a support moment.

### 5. Standard equilibrium problems

- **Beam on two supports:** the weight of a uniform beam acts at its midpoint; a non-uniform beam's weight acts at its centre of mass, which must be found. Take moments about one support to find the other reaction, then use $\Sigma F=0$ for the first. A negative reaction means the support would need to hold the beam down (the beam is about to lift off).
- **Ladder against a smooth wall:** wall force $R_w$ is horizontal, ground force has normal reaction $R_f$ and friction $F$. Moments about the foot give $R_w$; $\Sigma F$ gives $R_f=W$ and $F=R_w$; equilibrium needs $F\le\mu R_f$.
- **Hinged rod:** a hinge provides two unknown force components (no moment); the rod is held by a string or a force at the other end. Take moments about the hinge to find the tension, then resolve for the hinge forces.
- **Couples on bodies:** replace the couple by its moment $Fd$ in the moment equation; it contributes no force to $\Sigma F=0$.

### 6. Method (numbered)

1. Draw a force diagram: all forces, the weight at the centre of mass, and coordinates.
2. Mark unknown forces ($R_A$, $R_B$, $T$, $F$, hinge components $X,Y$).
3. Resolve vertically and horizontally.
4. Take moments about a point that removes unknown forces; include every force with its perpendicular distance and sign.
5. Solve the equations.
6. Check with moments about another point, and check signs and units.

## Key terms

| Term | Meaning |
| --- | --- |
| Moment | Turning effect of a force, $M=Fd$ with $d$ the perpendicular distance to the pivot. |
| Pivot | The point about which moments are taken. |
| Couple | Two equal, opposite and parallel forces not in the same line; moment $Fd$. |
| Resultant force | The single force equivalent to the whole system; zero in equilibrium. |
| Equilibrium | Resultant force zero and resultant moment zero. |
| Support reaction | Force from a support: a normal reaction for a smooth support, or a normal reaction plus friction. |
| Hinge | A joint that supplies unknown force components but no moment. |
| Uniform beam | Weight acts at the midpoint. |
| Non-uniform beam | Weight acts at its centre of mass, not necessarily at the midpoint. |
| Limiting equilibrium | Equilibrium with friction at its maximum, $F=\mu R$. |

## Worked examples

### Example 1: ladder against a smooth wall (6 marks)

A uniform ladder of weight $200$ N and length $5$ m rests with its foot on rough horizontal ground and its top against a smooth vertical wall, at $60^{\circ}$ to the horizontal. Find the normal reaction at the wall, the reaction at the ground and the least value of $\mu$ for equilibrium.

1. Let $R_w$ be the horizontal wall reaction. Ground reactions: normal $R_f$ and friction $F$ towards the wall. (B1)
2. Take moments about the foot: $R_w\cdot5\sin60^{\circ}=200\cdot2.5\cos60^{\circ}$, since the weight acts at the midpoint. (M1 A1)
3. $R_w=\frac{200\times2.5\times0.5}{5\times0.8660}=\frac{250}{4.330}=57.7$ N. (A1)
4. Resolve vertically: $R_f=200$ N. Resolve horizontally: $F=R_w=57.7$ N. Total ground reaction $=\sqrt{200^2+57.7^2}=\sqrt{43333}=208$ N at $\arctan(57.7/200)=16.1^{\circ}$ to the vertical. (M1)
5. Equilibrium needs $F\le\mu R_f$: $57.7\le200\mu$, so $\mu\ge0.289$. Least $\mu=0.289$. (A1)

### Example 2: beam on two supports (5 marks)

A uniform beam $AB$ of length $4$ m and weight $120$ N rests horizontally on supports at $A$ and $B$. A load of $100$ N hangs $1$ m beyond $A$. Find the reactions.

1. The beam's weight $120$ N acts at its midpoint, $2$ m from $A$. The load of $100$ N hangs $1$ m beyond $B$, so it is $5$ m from $A$. Set $A$ at $x=0$ and $B$ at $x=4$. (M1)
2. Moments about $A$: $R_B\times4=120\times2+100\times5=240+500=740$. (M1 A1)
3. $R_B=185$ N. (A1)
4. Vertically: $R_A+R_B=220$, so $R_A=220-185=35$ N. Both positive, so the beam stays on both supports. (A1)
5. Check about $B$: $R_A\times4+100\times1=140+100=240$ and $120\times2=240$. Consistent.

### Example 3: hinged rod held by a string (5 marks)

A uniform rod $AB$ of length $2$ m and weight $30$ N is hinged at $A$ and held in equilibrium by a light string attached at $B$ that pulls at $30^{\circ}$ to the horizontal. The rod is horizontal. Find the tension $T$ and the hinge force components.

1. Moments about $A$: the weight acts at $1$ m with moment $30\times1$ clockwise; the tension's vertical component $T\sin30^{\circ}$ acts at $2$ m. (M1)
2. $T\sin30^{\circ}\times2=30\times1$, so $T\times1=30$ and $T=30$ N. (A1)
3. Horizontal: $X=T\cos30^{\circ}=30\times0.8660=26.0$ N acting on the rod. (M1 A1)
4. Vertical: $Y+T\sin30^{\circ}=30$, so $Y=30-15=15$ N upwards. (A1)

### Example 4: non-uniform beam, centre of mass (5 marks)

A non-uniform beam $AB$ of length $4$ m rests on supports at $A$ and $B$. A child of weight $240$ N sits $1$ m from $A$. The reactions are $300$ N at $A$ and $140$ N at $B$. Find the weight of the beam and the distance of its centre of mass from $A$.

1. Vertically: $W+240=300+140=440$, so $W=200$ N. (M1 A1)
2. Let the centre of mass be $x_G$ from $A$. Moments about $A$: $240\times1+200\,x_G=140\times4$. (M1)
3. $240+200x_G=560$, so $200x_G=320$ and $x_G=1.6$ m. (A1 A1)
4. Check about $B$: clockwise moments $300\times4$; anticlockwise $240\times3+200\times2.4=720+480=1200=300\times4$. Consistent. The beam is heavier towards $A$.

## Exam technique and mark-scheme wording

- "Find the reaction at the support" means the full force; for a rough support give the total force $\sqrt{R^2+F^2}$ or state both components.
- Write "Taking moments about $A$" and show each term with its perpendicular distance; marks are given for a correct moment equation (M1) and a correct answer (A1).
- Choose the pivot to eliminate unknowns: a moment equation about one support gives the other's reaction directly.
- For couples, state "the resultant force is zero but the moment is $Fd$"; questions often ask for the resulting motion or the balancing moment.
- A uniform beam's weight acts at its centre; for a non-uniform beam, use the reactions to find its centre of mass (Example 4).
- Check whether the question asks for "the least $\mu$" (use $F=\mu R$) or "the coefficient of friction" for limiting equilibrium.
- In hinge problems, remember the hinge supplies two components but no moment; take moments about the hinge at once.
- Check signs: anticlockwise positive throughout, and state the direction (upwards, towards the wall) of every reaction.

## Common examiner mistakes

1. Using the full length from the pivot instead of the perpendicular distance $d$ in $M=Fd$.
2. Forgetting the moment of a force whose line passes through the pivot: that moment is zero, but the force still appears in $\Sigma F=0$.
3. Mixing units: cm with N, or forgetting to convert to metres.
4. Treating a couple as having a non-zero resultant force; a couple's resultant force is zero.
5. Assuming a uniform beam's weight acts at one end, or forgetting the beam's own weight.
6. Forgetting that a non-uniform beam's weight acts at its centre of mass, not at its midpoint.
7. Ignoring the horizontal wall force in a ladder problem when finding the ground reaction or $\mu$.
8. A negative reaction: meaning the support would need to pull downwards. State that the beam lifts off or is just about to tip.
9. Taking moments about the centre of mass when the unknown reactions both act elsewhere and could have been eliminated.

## Self-check quiz

1. Find the moment of a force of $15$ N acting at perpendicular distance $0.4$ m from a pivot.
2. Two opposite parallel forces of $25$ N each act $0.12$ m apart. Find the moment of the couple and its resultant force.
3. A uniform beam $AB$ of length $5$ m and weight $80$ N rests on supports at $A$ and $B$. A load of $120$ N hangs $1$ m from $B$ (that is $4$ m from $A$). Find the reactions.
4. A uniform ladder of weight $300$ N and length $4$ m rests at $65^{\circ}$ to the horizontal against a smooth wall, on rough ground. Find the wall reaction and the least $\mu$.
5. A uniform rod $AB$ of length $2$ m and weight $20$ N is hinged at $A$ and held horizontally by a vertical force at $B$. Find that force and the vertical hinge reaction.
6. A system of forces on a rigid body has resultant force zero and resultant moment $6$ N m about every point. What kind of system is this?
7. Why is it sensible to take moments about a support point?
8. State the two conditions for equilibrium of a rigid body.

```youtube
id: ME5wb1VVPlE
title: A-Level Maths: S1-13 Equilibrium of a Rigid Body: An Introduction
channel: TLMaths
```

```youtube
id: tf8Xg6n9AsQ
title: OCR MEI Mechanics Minor F: Moments: 09 Introducing a Couple
channel: TLMaths
```

## Self-check answers

1. $M=15\times0.4=6$ N m. (B1)
2. Moment $=25\times0.12=3$ N m; resultant force $=0$ because the forces are equal and opposite. (B1 B1)
3. Moments about $A$: $R_B\times5=80\times2.5+120\times4=200+480=680$, so $R_B=136$ N. Vertically $R_A=200-136=64$ N. (M1 A1 A1)
4. Moments about the foot: $R_w\times4\sin65^{\circ}=300\times2\cos65^{\circ}$, so $R_w=\frac{600\cos65^{\circ}}{4\sin65^{\circ}}=\frac{300}{2\tan65^{\circ}}=\frac{150}{2.145}=69.9$ N. Vertical: $R_f=300$ N, friction $F=R_w=69.9$ N. $\mu\ge\frac{69.9}{300}=0.233$. (M1 A1 M1 A1 A1)
5. Moments about $A$: $F\times2=20\times1$, so $F=10$ N. Vertically: hinge reaction $=20-10=10$ N upwards. (M1 A1 A1)
6. It is a couple (a pure turning effect) with moment $6$ N m. (B1)
7. Because the unknown reaction (and friction) at the support then have zero moment, so the moment equation gives the other unknown directly; it reduces the number of unknowns per equation. (B1)
8. Resultant force is zero (resolved forces sum to zero in two perpendicular directions) and the resultant moment about any point is zero. (B1 B1)
