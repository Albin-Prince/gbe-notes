**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, B5.

## What you need to know

**Analogy:** an inequality is a fence, not a gate. An equation names one exact spot on a map; an inequality marks out a whole field of allowed places, and solving it means describing the shape of that field.

### 1. Inequalities and the one rule that changes

An **inequality** compares two expressions using $<$, $\le$, $>$, $\ge$. Its **solution set** is all the values of the variable that make the statement true.

Solve inequalities in the same way as equations, with one extra rule:

**If you multiply or divide both sides by a negative number, reverse the inequality sign.**

For example, $4-2x>10$ gives $-2x>6$, then $x<-3$ after dividing by $-2$ and reversing the sign. Adding or subtracting a number never changes the sign.

### 2. Linear and double inequalities

A linear inequality contains only $x$ (or only $y$), with no powers or roots. A **double inequality** such as $-3\le 2x+5<11$ is two inequalities in one line. Do the same thing to all three parts:

1. Subtract the same number from all three parts.
2. Divide all three parts by the positive coefficient of $x$.
3. Keep the strict ($<$) or inclusive ($\le$) sign at each end exactly as it belongs. For example, $-3\le 2x+5<11$ gives $-8\le 2x<6$, then $-4\le x<3$.
4. Write the answer as an inequality, or in set notation $\{x:-4\le x<3\}$ if the question asks for it.

If the coefficient of $x$ is negative, divide and flip **both** signs.

### 3. Quadratic inequalities

A quadratic inequality such as $x^2-5x+6\le 0$ has a parabola as its graph. Method:

1. Rearrange so all terms are on one side, with $ax^2+bx+c$ compared with $0$.
2. Find the **critical values** where the quadratic equals zero: factorise, complete the square, or use the quadratic formula.
3. Sketch the parabola. The sign of $a$ tells you the direction: $a>0$ opens upwards, $a<0$ opens downwards.
4. Read the solution from the sketch:
   - for $a>0$: the curve is **below** the axis between the roots and **above** the axis outside them;
   - for $a<0$: the curve is above the axis between the roots and below it outside them.
5. Write the answer with the correct signs. Use $\le$ or $\ge$ when the original inequality includes equality, and write "or" for values outside the roots.

| Form ($a>0$) | Solution |
| --- | --- |
| $(x-r_1)(x-r_2)<0$ with $r_1<r_2$ | $r_1<x<r_2$ |
| $(x-r_1)(x-r_2)>0$ with $r_1<r_2$ | $x<r_1$ or $x>r_2$ |

If the quadratic has no real roots and $a>0$, then $ax^2+bx+c>0$ for all $x$ and $ax^2+bx+c<0$ has no solution.

### 4. Fractions and brackets

Do not multiply both sides of an inequality by an expression whose sign can change, such as $(x-1)$: you would have to reverse the sign for negative values. Instead bring everything to one side over a single common denominator, or multiply only by a quantity you know is positive (for example $(x-1)^2$ is positive for $x\ne 1$).

Solve $(x+3)(x-1)\ge 0$ by treating it as a quadratic: critical values $x=-3$ and $x=1$, upward parabola, so $x\le -3$ or $x\ge 1$.

### 5. Inequalities on graphs: regions

A linear inequality in two variables, such as $x+y\le 6$, describes a **region** of the coordinate plane.

1. Draw the **boundary line** by replacing the inequality with $=$: here $x+y=6$.
2. Use a **solid line** if the inequality is $\le$ or $\ge$ (points on the line are included), and a **dashed line** if it is $<$ or $>$ (points on the line are not included).
3. Decide which side to shade: choose a **test point** not on the line, such as $(0,0)$, and substitute it. If the inequality holds, shade the side that contains the test point. If not, shade the other side.
4. Draw all boundary lines and shade the region where every inequality holds at once. Write clearly which region is the answer if the question says "shade the region that satisfies" or "label the region $R$".

A quadratic inequality in two variables, such as $y\ge x^2-2x-3$, has the parabola as its boundary: shade the inside (above) the parabola, including the curve, because of $\ge$.

To find **integer points** in a region, list the boundary equations, sketch or tabulate which lattice points satisfy every inequality, and count them carefully.

## Key terms

| Term | Meaning |
| --- | --- |
| Inequality | A statement comparing two expressions with $<$, $\le$, $>$, $\ge$. |
| Solution set | All the values of the variable that make the inequality true. |
| Linear inequality | An inequality in which the variable appears to the first power only. |
| Quadratic inequality | An inequality containing a squared term, with a parabola as its graph. |
| Critical values | The values where the quadratic or product equals zero; the boundaries of the solution. |
| Double inequality | A single line giving two inequalities at once, such as $-4\le x<3$. |
| Boundary line | The line or curve drawn as the edge of a region, from replacing the inequality with $=$. |
| Solid line | Boundary included in the region ($\le$ or $\ge$). |
| Dashed line | Boundary not included in the region ($<$ or $>$). |
| Test point | A point substituted to find which side of a boundary line satisfies an inequality. |
| Region | The set of points $(x,y)$ satisfying one or more inequalities. |
| Set notation | Writing a solution as $\{x:\text{condition}\}$. |

## Worked examples

### Example 1: a double inequality (3 marks)

Solve $-3\le 2x+5<11$.

1. Subtract $5$ from all three parts: $-8\le 2x<6$. (M1)
2. Divide all three parts by $2$: $-4\le x<3$. (M1)
3. The lower end keeps $\le$ because the original had $\le$, and the upper end keeps $<$ because the original had $<$. (A1)

The solution is $-4\le x<3$.

### Example 2: a quadratic inequality that factorises (4 marks)

Solve $2x^2+x-6\le 0$.

1. Factorise: $(2x-3)(x+2)\le 0$. (M1)
2. Critical values: $2x-3=0$ gives $x=\frac{3}{2}$, and $x+2=0$ gives $x=-2$. (A1)
3. The curve $y=2x^2+x-6$ opens upwards and we want it on or below the $x$-axis, so the solution is between the critical values. (M1)
4. Therefore $-2\le x\le \frac{3}{2}$. (A1)

Check with $x=0$: $2(0)+0-6=-6\le 0$, true. Check with $x=3$: $18+3-6=15$, false.

### Example 3: a quadratic inequality that does not factorise (3 marks)

Solve $x^2+4x-3<0$, giving exact values.

1. Complete the square: $x^2+4x-3=(x+2)^2-4-3=(x+2)^2-7$. So the inequality is $(x+2)^2<7$. (M1)
2. Take square roots, remembering both signs: $-\sqrt7<x+2<\sqrt7$. (M1)
3. Subtract $2$ from all three parts: $-2-\sqrt7<x<-2+\sqrt7$. (A1)

Numerically $\sqrt7\approx 2.646$, so this is about $-4.65<x<0.65$.

### Example 4: vertices of a region and a test point (4 marks)

The region $R$ is defined by $x+y\le 6$, $y\ge x$ and $x\ge 2$. Find the coordinates of the vertices of $R$ and decide whether $(2,4)$ lies in $R$.

1. The boundary lines are $x+y=6$, $y=x$ and $x=2$. All are solid because each inequality includes equality. (M1)
2. Where $x=2$ meets $y=x$: $(2,2)$. Where $x=2$ meets $x+y=6$: $(2,4)$. (A1)
3. Where $y=x$ meets $x+y=6$: $2x=6$, so $x=3$ and $y=3$; the vertex is $(3,3)$. (A1)
4. At $(2,4)$: $2+4=6\le 6$ is true, $4\ge 2$ is true and $2\ge 2$ is true. All three hold, so $(2,4)$ lies on the boundary of $R$ and is included. (A1)

The vertices are $(2,2)$, $(2,4)$ and $(3,3)$.

## Exam technique and mark-scheme wording

- Always quote the critical values before writing the inequality. AQA gives method marks for solving the associated equation and accuracy marks for the final interval with the right signs.
- Show a sketch of the parabola, however rough. It justifies choosing "between the roots" or "outside the roots" and earns the reasoning mark.
- Keep the same inequality signs as the question. If the question uses $\le$, the answer uses $\le$; if it uses $<$, the answer uses $<$ at both ends.
- For "find the values of $k$ for which..." questions, state the discriminant condition first: "$\Delta<0$ for no real roots", then solve.
- On region questions, label each boundary line with its equation and say whether it is solid or dashed. One mark usually comes from the correct line and another from the correct side.
- Use a test point such as $(0,0)$ only when it is not on the line. Write "at $(0,0)$: $0+0\le 6$ is true, so shade the side containing the origin".
- Do not cross-multiply by a variable expression in a fractional inequality. Bring terms to one side, use a common denominator, and make a sign table or sketch.
- Finish with the form the question asks for: inequality, number line, set notation, or integer coordinates.

## Common examiner mistakes

1. Dividing by a negative number without reversing the inequality sign. For example, $4-2x>10$ gives $x<-3$, not $x>-3$.
2. Treating a quadratic inequality like a quadratic equation and giving only the two critical values. The answer is an interval or a pair of rays, such as $-2\le x\le \frac32$ or $x<-3$ or $x>5$.
3. Mixing up inside and outside: writing $x<-2$ or $x>3$ for $(x+2)(x-3)\le 0$. Sketch the upward parabola: it is below the axis **between** the roots.
4. Changing an inclusive sign to a strict one at one end only, for example $-4<x\le 3$ for $-4\le x<3$.
5. Multiplying both sides of an inequality by $(x-1)$ without checking whether $x-1$ is positive or negative.
6. Drawing a solid boundary for $<$ or a dashed boundary for $\le$. Solid means "boundary included", which matches "or equal to".
7. Shading the wrong side of a line because the test point was on the line or the inequality was rearranged wrongly, for example forgetting to make $y$ the subject when needed.
8. Forgetting that a region with $y\ge$ a parabola is the inside (above the curve) and $y\le$ is below it.

## Self-check quiz

1. Solve $3x-7>5x+1$.
2. Solve $x^2+x-12\le 0$.
3. Solve $2x^2-5x-3>0$.
4. Solve $-5\le 4-x<2$.
5. Describe the region $x+y\ge 4$ with $x\ge 0$ and $y\ge 0$. State whether the boundary is included.
6. Find all integer pairs $(x,y)$ with $x+y<5$, $x\ge 1$ and $y\ge 1$.
7. Solve $x^2-6x+5<0$.
8. Explain why the solution of $x^2>9$ is $x<-3$ or $x>3$, and not just $x>3$.

```youtube
id: daxzHLRxrxc
title: A-Level Maths B5-26 [Inequalities: Representing Quadratic Inequalities Graphically]
channel: TLMaths
```

```youtube
id: 3lDUKqp9RFI
title: A-Level Maths B5-27 [Inequalities: Draw and Shade a Region]
channel: TLMaths
```

## Self-check answers

1. $3x-7>5x+1$ gives $-2x>8$. Divide by $-2$ and reverse: $x<-4$. (3 marks)
2. $(x+4)(x-3)\le 0$, critical values $-4$ and $3$, upward parabola below the axis between the roots: $-4\le x\le 3$. (4 marks)
3. $(2x+1)(x-3)>0$, critical values $-\frac12$ and $3$. Upward parabola above the axis outside the roots: $x<-\frac12$ or $x>3$. (4 marks)
4. Subtract $4$: $-9\le -x<-2$. Multiply by $-1$ and reverse both signs: $9\ge x>2$, that is $2<x\le 9$. (3 marks)
5. The boundary is the line through $(4,0)$ and $(0,4)$. Because the inequality is $\ge$, the line is solid and included. Together with $x\ge 0$ and $y\ge 0$, the region is the part of the first quadrant on or above this line. (3 marks)
6. Check $x=1$: $y\ge 1$ and $1+y<5$, so $y=1,2,3$. For $x=2$: $y=1,2$. For $x=3$: $y=1$. For $x\ge 4$ no $y\ge 1$ works. The pairs are $(1,1),(1,2),(1,3),(2,1),(2,2),(3,1)$: six pairs. (4 marks)
7. $(x-1)(x-5)<0$, upward parabola below the axis between the roots: $1<x<5$. (3 marks)
8. $x^2>9$ is equivalent to $x^2-9>0$, so $(x-3)(x+3)>0$ and the critical values are $-3$ and $3$. An upward parabola is above the axis outside the roots, so both $x<-3$ and $x>3$ work. For example $x=-4$ gives $16>9$, which is true. (2 marks)
