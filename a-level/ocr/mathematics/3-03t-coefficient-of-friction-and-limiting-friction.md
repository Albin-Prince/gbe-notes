**Specification:** OCR A Level Mathematics A H240 — 3.03t Coefficient of friction and limiting friction (Forces and Newton's laws).

## What you need to know

**Analogy:** a sticky rubber mat grips the floor up to a point. Lean on it lightly and it grips; push harder and it still grips until your push reaches a limit, and then it slides. The **coefficient of friction** is the number that tells you how large that limit is compared with how hard the mat is pressed down.

### 1. The coefficient of friction

For a body on a rough surface, friction $F$ and normal reaction $R$ (both in newtons) are linked by

$$F\le\mu R$$

where $\mu$ is the **coefficient of friction**. It is a number with no units (0.3, 0.6 and so on) set by the pair of surfaces: rubber on dry tarmac is large, steel on ice is small. The value does not depend on the area of contact or, in this model, on speed.

Rearrangements you may need:

$$\mu=\frac{F}{R},\qquad R=\frac{F}{\mu}$$

### 2. Limiting friction

The largest friction the surface can give is called the **limiting friction**:

$$F_{\text{lim}}=\mu R$$

A body is in **limiting equilibrium** when it is still at rest but **on the point of moving**. Then friction is at its maximum, so you may use the equation

$$F=\mu R$$

For a body at rest and not about to move, $F$ is smaller than $\mu R$; do not use $F=\mu R$ there.

### 3. Where $R$ comes from

- Horizontal floor, only weight pressing down: $R=mg$.
- Slope of angle $\theta$, run the axes along and perpendicular to the slope: $R=mg\cos\theta$ (when no other force acts perpendicular to the slope).
- A pull or push at an angle changes $R$: if a pull of $P$ acts at $\theta$ above the horizontal, then $R=mg-P\sin\theta$; if a push is angled down into the floor, $R=mg+P\sin\theta$.

Always resolve perpendicular to the surface first, then use $F=\mu R$.

### 4. Measuring $\mu$ (practical-style method)

Purpose: find $\mu$ for a block on a bench.

1. Put the block on a horizontal bench and attach a force meter horizontally.
2. Record the force meter reading just as the block starts to move; that is the limiting friction $F_{\text{lim}}$.
3. Record the weight of the block: on a level bench $R$ equals the weight.
4. Repeat with several different weights added to the block.
5. Plot $F_{\text{lim}}$ against $R$; the gradient is $\mu$.
6. Checks and improvements: keep the pull parallel to the bench; take readings at the same instant (just moving); repeat each load and average; use the same surfaces each time.
7. Limitation: it is hard to judge the exact moment of slipping, and real friction can vary with the surface.

### 5. Shortcut on a slope

A block on a rough slope at the point of sliding down is in limiting equilibrium. Resolving along and perpendicular to the slope gives

$$mg\sin\theta=\mu mg\cos\theta\quad\Rightarrow\quad\mu=\tan\theta$$

So if a block just begins to slide on a slope of angle $\theta$, then $\mu=\tan\theta$. The angle $\theta$ is then called the angle of friction.

### 6. Solving a $\mu$ problem: the steps

1. Draw the force diagram ($R$, friction, weight, any pull or push).
2. Resolve perpendicular to the surface to find $R$ in newtons.
3. Decide whether the body is at limiting equilibrium. If yes, write friction $=\mu R$.
4. Resolve along the surface and form the equilibrium equation.
5. Solve for the unknown ($F$, $\mu$, $R$ or the angle) and state the units: $\mu$ has none.

## Key terms

| Term | Meaning |
|---|---|
| Coefficient of friction $\mu$ | Number with no units linking limiting friction to normal reaction: $\mu=\frac{F_{\text{lim}}}{R}$. |
| Limiting friction | The greatest possible friction, $\mu R$, reached at the point of sliding. |
| Normal reaction $R$ | Perpendicular push of the surface on the body, in N. |
| Limiting equilibrium | At rest and on the point of moving; friction $=\mu R$. |
| Rough surface | Surface with $\mu>0$. |
| Angle of friction | The slope angle $\theta$ at which a block just slides; $\mu=\tan\theta$. |
| Static friction | Friction before moving; $0\le F\le\mu R$. |
| Force meter | Instrument that measures the pulling force in newtons. |
| Gradient of a graph | Rise divided by run; here equals $\mu$ when $F_{\text{lim}}$ is plotted against $R$. |
| Resolve | Split forces into perpendicular components. |
| Constant of proportionality | $\mu$ in the model $F_{\text{lim}}=\mu R$. |

## Worked examples

### Example 1 (2 marks)
A body on a rough floor has $R=50$ N and $\mu=0.4$. Find the limiting friction.

$$F_{\text{lim}}=\mu R=0.4\times50=20\ \text{N}$$

(M1 for using $\mu R$, A1 for 20 N.)

### Example 2 (4 marks)
A 5 kg block rests on a rough horizontal floor with $\mu=0.35$. A horizontal force is increased until the block is just about to move. Find the size of the force ($g=9.8$ m/s²).

1. On a level floor with a horizontal push, $R=mg=5\times9.8=49$ N (M1).
2. At the point of moving, the push equals limiting friction (M1).
3. Push $=\mu R=0.35\times49=17.15$ N, so $17.2$ N to 3 s.f. (A1 A1).

### Example 3 (2 marks)
A block on a rough plane just begins to slide when the plane is tilted to $25^\circ$. Find $\mu$.

At limiting equilibrium $\mu=\tan\theta$ (M1), so $\mu=\tan25^\circ=0.466$ (A1).

### Example 4 (5 marks)
A 2 kg block on a rough horizontal floor is pulled by a rope with force 10 N at $30^\circ$ above the horizontal, and the block is on the point of moving. Find $\mu$.

1. Perpendicular: $R+10\sin30^\circ=2\times9.8$, so $R=19.6-5=14.6$ N (M1 A1).
2. Along the floor at limiting equilibrium: friction $F=10\cos30^\circ=8.66$ N (M1).
3. $\mu=\frac{F}{R}=\frac{8.66}{14.6}=0.593$ (M1 A1).

## Exam technique and mark-scheme wording

- Keywords that unlock $F=\mu R$: "limiting equilibrium", "on the point of moving", "just begins to slide", "about to slip". If none is present and the body is at rest, use the balancing value of friction instead.
- Wording to use: "At limiting equilibrium, $F=\mu R$." and "Since the block is about to move, friction takes its maximum value $\mu R$."
- M marks come from a correct resolution for $R$; A marks from $\mu$ to 3 significant figures or from the force with units.
- "Show that $\mu=\tan\theta$" requires both directions: $R=mg\cos\theta$ and $mg\sin\theta=\mu R$.
- When told "the pull is at $30^\circ$ above the horizontal", the normal reaction is $mg-P\sin30^\circ$. Examiners watch for the forgotten $P\sin\theta$.
- Give $\mu$ with no units and forces in N.

## Common examiner mistakes

1. Using $F=\mu R$ for a block sitting still that is not at limiting equilibrium: friction is then just the balancing value.
2. Putting $R=mg$ on a slope: $R=mg\cos\theta$.
3. Forgetting that a pull at an angle reduces $R$: $R=mg-P\sin\theta$.
4. Writing units for $\mu$: $\mu$ has none.
5. Using mass instead of weight: for a 5 kg block, $R=49$ N, not 5.
6. Taking friction the wrong way round in the equation: at limiting, friction opposes the impending motion.
7. Using $\mu=\tan\theta$ for a body held by an extra force: it applies only to a block on a slope with gravity as the only other force.

## Self-check quiz

1. A body on a rough floor has $R=60$ N and $\mu=0.3$. Find the limiting friction.
2. A 4 kg block on a rough horizontal floor is on the point of sliding under a horizontal push of 11.76 N. Find $\mu$.
3. A block just starts to slide on a rough plane when the angle is $35^\circ$. Find $\mu$.
4. A body has limiting friction 9 N and $\mu=0.25$. Find $R$.
5. An 8 kg block rests on a rough horizontal floor with $\mu=0.2$. Find the smallest horizontal force that will just move it ($g=9.8$ m/s²).
6. Describe two steps to make the force-meter method for finding $\mu$ more reliable.
7. A student says "a heavier block always has a bigger $\mu$". Explain why this is wrong.
8. A 3 kg block on a rough horizontal floor is pulled by 15 N at $30^\circ$ above the horizontal and is on the point of moving. Find $\mu$.

```youtube
id: OR4CjWKAKAU
title: Friction and Limiting Equilibrium | ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. $F_{\text{lim}}=0.3\times60=18$ N (M1, A1).
2. At limiting, push $=\mu R$: $R=4\times9.8=39.2$ N (M1), so $\mu=\frac{11.76}{39.2}=0.30$ (M1, A1).
3. $\mu=\tan35^\circ=0.700$ (M1, A1).
4. $\mu=\frac{F}{R}$ gives $R=\frac{F}{\mu}=\frac{9}{0.25}=36$ N (M1, A1).
5. $R=8\times9.8=78.4$ N; $F=\mu R=0.2\times78.4=15.68$ N, so 15.7 N to 3 s.f. (M1, A1, A1).
6. Repeat each reading and average; keep the pull parallel to the bench and measure at the instant the block just moves; add loads and plot $F_{\text{lim}}$ against $R$ (any two sensible points, B1, B1).
7. $\mu$ is a property of the two surfaces only. Adding mass increases both the weight (hence $R$) and the limiting friction in the same proportion, so $\mu=\frac{F_{\text{lim}}}{R}$ stays the same (B1, B1).
8. $R=3\times9.8-15\sin30^\circ=29.4-7.5=21.9$ N (M1, A1); friction at limiting $=15\cos30^\circ=12.99$ N (M1); $\mu=\frac{12.99}{21.9}=0.593$ (M1, A1).
