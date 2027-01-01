**Specification:** OCR A Level Mathematics A H240 — 3.03r Concept of frictional force (Forces and Newton's laws).

## What you need to know

**Analogy:** a heavy wardrobe is easy to lean on without it moving, but once it starts to slide it feels easier to keep it sliding. Before it moves, the floor "matches" your push; once it moves, the floor gives a fixed rub against the motion. That rub is friction.

### 1. What friction is

**Friction** is the force between two surfaces in contact that acts **along the surface** and opposes sliding. It appears only at a **rough** surface. At a **smooth** surface friction is taken as zero (a model, not a real surface).

Friction acts on the body in the direction **opposite to the motion**, or opposite to the direction the body **would slide** if friction were removed. So on a box you are pushing east, friction on the box acts west.

### 2. Static friction: before the body moves

While the body stays at rest, friction is **not** fixed at its maximum. It takes exactly the value needed to keep the body at rest, up to a limit:

$$0\le F\le \mu R$$

Here $F$ is the friction, $\mu$ is the **coefficient of friction** (a number with no units, set by the two surfaces) and $R$ is the **normal reaction** (the perpendicular push of the surface on the body, in newtons).

- If a horizontal push of 8 N does not move a block, friction equals **8 N** (it matches the push).
- The largest friction can be is $\mu R$. This maximum is called the **limiting friction**.
- If the body is **on the point of moving**, friction equals $\mu R$: **limiting equilibrium**.

### 3. Moving friction

Once the body is sliding, friction stays at (or close to) its maximum value $\mu R$, still opposite to the motion. In H240 problems, a moving body on a rough surface has

$$F=\mu R$$

### 4. Friction comes in pairs

If the floor pushes the box backwards with friction, the box pushes the floor forwards with an equal and opposite friction (Newton's third law). Friction is not always "against motion" of the whole vehicle: for a walking person or a driven wheel, the friction of the ground on the foot or tyre points **forwards** and causes the motion. The rule is: friction opposes the **relative sliding of the two surfaces**.

### 5. Method: does the body move?

1. Draw the force diagram: weight, normal reaction, friction, any applied force.
2. Resolve **perpendicular** to the surface to find $R$.
3. Work out the force $F_{\text{needed}}$ that would have to act **along** the surface for equilibrium (ignoring friction).
4. Work out the maximum possible friction $\mu R$.
5. If $F_{\text{needed}}\le\mu R$: the body **stays at rest**, and friction equals $F_{\text{needed}}$. If $F_{\text{needed}}>\mu R$: the body **slides**; put $F=\mu R$ against the motion and use $F=ma$ along the surface.

### 6. Useful consequences

- On a horizontal floor with only weight pressing down, $R=mg$.
- If the applied force is horizontal, $R$ is unchanged by it. If the force has a vertical part, $R$ changes.
- On a slope of angle $\theta$, run the axes along and perpendicular to the slope: $R=mg\cos\theta$ when nothing else pushes on the slope.

## Key terms

| Term | Meaning |
|---|---|
| Friction | Force along a surface between two bodies in contact, opposing relative sliding. |
| Rough surface | A surface that can exert friction ($\mu>0$). |
| Smooth surface | A model surface with no friction ($\mu=0$). |
| Normal reaction $R$ | The perpendicular force a surface pushes on a body with, in N. |
| Coefficient of friction $\mu$ | Ratio of limiting friction to normal reaction; no units. |
| Limiting friction | The maximum friction, $\mu R$, reached when a body is about to slide. |
| Static friction | Friction while the body is at rest; adjusts up to $\mu R$. |
| Kinetic friction | Friction while the body slides; taken as $\mu R$ opposite to motion. |
| Limiting equilibrium | Body at rest and on the point of moving, so $F=\mu R$. |
| Impending motion | The direction the body would slide if friction were removed. |
| Newton's third law pair | Friction of floor on box and friction of box on floor; equal and opposite. |
| Relative motion | Sliding of one surface against the other, which friction opposes. |

## Worked examples

### Example 1 (4 marks)
A 10 kg block is at rest on a rough horizontal floor with $\mu=0.25$. A horizontal push of 30 N is applied. Find the acceleration.

1. Upward: $R=10\times9.8=98$ N (M1).
2. Maximum friction: $\mu R=0.25\times98=24.5$ N (M1).
3. Push 30 N $>24.5$ N, so the block moves and friction is $24.5$ N (A1).
4. Along the floor: $30-24.5=10a$, so $a=0.55\ \text{m/s}^2$ (M1 A1).

### Example 2 (2 marks)
For the same block, the horizontal push is now 15 N. Explain what happens.

$R=98$ N, so $\mu R=24.5$ N. Since $15\le24.5$, the block stays at rest and friction is **15 N** (not 24.5 N), balancing the push exactly (M1, A1).

### Example 3 (5 marks)
A 5 kg block is released from rest on a rough plane inclined at $30^\circ$ with $\mu=0.4$. Show that the block slides and find its acceleration.

1. Perpendicular to the slope: $R=5g\cos30^\circ=42.4$ N (using $g=9.8$ m/s²) (M1).
2. Weight component down the slope: $5g\sin30^\circ=24.5$ N (M1).
3. Maximum friction: $\mu R=0.4\times42.4=16.98$ N $<24.5$ N, so the block slides (A1).
4. Along the slope: $24.5-16.98=5a$, giving $a=1.50\ \text{m/s}^2$ down the slope (M1 A1).

## Exam technique and mark-scheme wording

- "State the direction of the friction" — answer "opposite to the motion", "up the slope" or "to the west", naming the surface the friction acts on.
- Method marks come from a correct force diagram, $R$ resolved perpendicular to the surface and $\mu R$ computed; the accuracy mark comes from the comparison with the driving force ("since $30>24.5$ the block moves").
- Never write "$F=\mu R$" for a body at rest unless the question says limiting equilibrium or "on the point of moving". At rest, say "$F=...$, the balancing value".
- If the body is slowing down, friction is opposite to the velocity, not along the slowing force.
- For "explain" questions, give both parts: the value of $\mu R$ and how the applied force compares with it.
- AO3: "criticise the model" — real friction changes with speed and surface condition; the model takes $\mu$ as constant.

## Common examiner mistakes

1. Using $\mu R$ as the friction when the body is at rest: correct friction is the balancing value, which is less than or equal to $\mu R$.
2. Setting $F=\mu R$ with $R=mg$ on a slope: correct $R=mg\cos\theta$.
3. Pointing friction in the direction of motion: correct is opposite to motion (or impending motion).
4. Saying "friction always opposes the motion of a car": correct is that ground friction on a driven wheel acts forwards.
5. Using mass in place of weight for $R$: $R=mg$ in newtons.
6. Forgetting that a vertical part of an applied force changes $R$.
7. Adding friction and the driving force instead of subtracting when they act in opposite directions.

## Self-check quiz

1. A 6 kg block rests on a rough horizontal floor with $\mu=0.3$. Find the limiting friction.
2. For the block in question 1, a horizontal push of 12 N is applied and the block does not move. Find the friction on the block.
3. A 4 kg block on a rough horizontal floor ($\mu=0.5$) is pushed horizontally with 25 N. Find its acceleration.
4. State the direction of friction on a box sliding up a rough slope.
5. A block is at rest on a rough slope at the point of sliding. Explain the direction of the friction.
6. A car accelerates forwards on a level road. Explain the direction of the friction of the road on the driving wheels.
7. A 2 kg block is on a rough plane at $40^\circ$ with $\mu=0.6$. Determine whether it slides when released from rest ($g=9.8$ m/s²).
8. A 10 kg block is on a rough horizontal floor with $\mu=0.25$. A rope pulls with 50 N at $30^\circ$ above the horizontal. Find the normal reaction and decide whether the block moves.

```youtube
id: LRc30VICcWI
title: Friction
channel: Maths Genie
```

## Self-check answers

1. $R=6\times9.8=58.8$ N; $\mu R=0.3\times58.8=17.64\approx17.6$ N (M1, A1).
2. Since $12\le17.64$ it stays at rest; friction $=12$ N, opposite to the push (A1).
3. $R=39.2$ N; $\mu R=0.5\times39.2=19.6$ N; $25-19.6=4a$, so $a=1.35\ \text{m/s}^2$ (M1, A1, M1, A1).
4. Down the slope, opposite to the motion (A1).
5. The block tends to slide down the slope, so friction acts up the slope and equals $\mu R$ at the point of sliding (B1, B1).
6. The wheels try to slide backwards on the road, so the friction of the road on the wheels acts forwards, in the direction of the car's acceleration (B1, B1).
7. $R=2g\cos40^\circ=15.01$ N; $\mu R=0.6\times15.01=9.01$ N; weight component down the slope $2g\sin40^\circ=12.60$ N (M1, A1). Since $12.60>9.01$, the block slides (A1).
8. Upward: $R+50\sin30^\circ=98$, so $R=98-25=73$ N (M1, A1). $\mu R=0.25\times73=18.25$ N; horizontal pull $=50\cos30^\circ=43.3$ N $>18.25$ N, so the block moves (M1, A1).
