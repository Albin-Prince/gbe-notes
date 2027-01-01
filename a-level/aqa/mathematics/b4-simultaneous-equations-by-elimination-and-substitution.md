**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, B4.

## What you need to know

**Analogy:** two equations are two clues about the same pair of numbers. Each clue on its own has many answers; you need both clues at once to pin the pair down, like two friends each naming a different halfway landmark until only one café can be the meeting place.

### 1. What a simultaneous equation is

A **simultaneous equation** problem gives two equations that must both be true at the same time, using the same values of the variables. A **solution** is a pair of values $(x,y)$ that makes both equations true.

On a graph, each equation draws a line or curve, and each solution is a point where the two graphs meet. Two straight lines meet at most once; a straight line and a quadratic curve can meet twice, once (the line just touches the curve, a **tangent**) or not at all.

There are two main cases in AQA 7357:

- two linear equations (both graphs are straight lines),
- one linear and one quadratic equation (a straight line and a parabola or other curve).

### 2. Elimination (two linear equations)

Elimination removes one variable by making its coefficients match and then adding or subtracting the equations.

1. Write both equations in the form $ax+by=c$.
2. Choose a variable to remove and multiply one or both equations by numbers so that its coefficients are equal in size.
3. If the matched coefficients have opposite signs, **add** the equations. If they have the same sign, **subtract** one from the other.
4. Solve the new equation for the remaining variable.
5. Substitute that value back into one of the original equations and find the other variable.
6. Check both values in both original equations and write the answer as a coordinate pair $(x,y)$.

### 3. Substitution (one linear, one quadratic)

1. Rearrange the linear equation to make one variable the subject, for example $y=3x-1$.
2. Replace that variable in the quadratic equation with the expression. Every term now contains only one variable.
3. Expand and rearrange to the form $ax^2+bx+c=0$.
4. Solve the quadratic: factorise, complete the square, or use the quadratic formula.
5. For each value of $x$, substitute into the **linear** equation to find the matching $y$. The linear equation is simpler and cannot create extra solutions.
6. Pair each $x$ with its own $y$ in the correct order, check in the quadratic, and state the coordinates.

### 4. How many solutions? The discriminant

After substitution you get a quadratic. Its discriminant $\Delta=b^2-4ac$ decides the number of intersections:

| Discriminant | Quadratic | Geometry |
| --- | --- | --- |
| $\Delta>0$ | two distinct real roots | line cuts the curve twice |
| $\Delta=0$ | one repeated root | line touches the curve (tangent) |
| $\Delta<0$ | no real roots | line misses the curve |

When a question has an unknown constant $k$ or $c$, translate the geometry into a condition on $\Delta$: $\Delta=0$ for a tangent, $\Delta>0$ for two points, $\Delta<0$ for none. Solving the discriminant condition gives the values or range of the constant.

### 5. Using simultaneous equations on word problems

1. Define the variables in words, with units.
2. Translate each sentence into an equation.
3. Solve the pair simultaneously.
4. Reject values that make no sense in context (a negative length or a negative number of people) and answer the question that was asked.

## Key terms

| Term | Meaning |
| --- | --- |
| Simultaneous equations | Two or more equations that must hold together with the same values of the variables. |
| Linear equation | An equation whose graph is a straight line, such as $2x+3y=12$. |
| Quadratic equation | An equation containing a squared term, such as $y=x^2-4x+5$. |
| Elimination | Removing a variable by matching coefficients and adding or subtracting equations. |
| Substitution | Replacing a variable by an expression from the other equation. |
| Solution | A pair of values that satisfies every equation at the same time. |
| Intersection point | A point shared by two graphs; its coordinates give a solution. |
| Tangent | A line that touches a curve at exactly one point without crossing it there. |
| Discriminant | The value $b^2-4ac$ of a quadratic, which tells how many real roots it has. |
| Repeated root | The single root that occurs when the discriminant is zero. |
| Coordinates | The ordered pair $(x,y)$ that gives the position of a point. |
| Coefficient | The number in front of a variable in a term. |

## Worked examples

### Example 1: two linear equations by elimination (4 marks)

Solve $3x+2y=12$ and $2x-y=1$.

1. Multiply the second equation by $2$ so the $y$ terms are $+2y$ and $-2y$: $4x-2y=2$. (M1)
2. Add this to the first equation: $(3x+4x)+(2y-2y)=12+2$, so $7x=14$. (M1)
3. Hence $x=2$. (A1)
4. Substitute $x=2$ into $2x-y=1$: $4-y=1$, so $y=3$. (A1)

The solution is $x=2$, $y=3$, that is the point $(2,3)$. Check: $3(2)+2(3)=12$ and $2(2)-3=1$, both true.

### Example 2: a line and a quadratic curve (5 marks)

Solve $y=x^2-4x+5$ and $y=x-1$.

1. Both expressions equal $y$, so $x^2-4x+5=x-1$. (M1)
2. Rearrange to zero: $x^2-5x+6=0$. (M1)
3. Factorise: $(x-2)(x-3)=0$, so $x=2$ or $x=3$. (A1)
4. Find $y$ from the linear equation $y=x-1$: when $x=2$, $y=1$; when $x=3$, $y=2$. (A1)
5. The solutions are the points $(2,1)$ and $(3,2)$. (A1)

Check in the curve: at $x=2$, $4-8+5=1$; at $x=3$, $9-12+5=2$. Both match.

### Example 3: a tangent line with an unknown constant (4 marks)

The line $y=2x+c$ is a tangent to the curve $y=x^2+4x+7$. Find $c$ and the coordinates of the point of contact.

1. Equate the two expressions: $x^2+4x+7=2x+c$, so $x^2+2x+(7-c)=0$. (M1)
2. The line is a tangent, so the quadratic has a repeated root and its discriminant is zero: $2^2-4(1)(7-c)=0$. (M1)
3. $4-28+4c=0$, so $4c=24$ and $c=6$. (A1)
4. The repeated root is $x=-\frac{b}{2a}=-\frac{2}{2}=-1$. Then $y=2(-1)+6=4$, so the point of contact is $(-1,4)$. (A1)

Check on the curve: at $x=-1$, $y=1-4+7=4$.

### Example 4: a word problem with one quadratic (4 marks)

Two numbers have a sum of $13$ and a product of $40$. Find the two numbers.

1. Let the numbers be $m$ and $n$. Then $m+n=13$ and $mn=40$. From the first, $n=13-m$. (M1)
2. Substitute: $m(13-m)=40$, so $13m-m^2=40$ and $m^2-13m+40=0$. (M1)
3. Factorise: $(m-5)(m-8)=0$, so $m=5$ or $m=8$. (A1)
4. If $m=5$ then $n=8$; if $m=8$ then $n=5$. The two numbers are $5$ and $8$. (A1)

Check: $5+8=13$ and $5\times 8=40$.

## Exam technique and mark-scheme wording

- Show the equation you are substituting into. The first method mark is usually for equating or substituting correctly, not for the final values.
- In a line-and-curve question, always use the linear equation to find the second variable. It earns the answer mark quickly and avoids the errors that come from squaring.
- Write the answer as coordinates when the question says "find the points of intersection". Give $x$ and $y$ values only when the question asks for them.
- If the quadratic does not factorise, use the quadratic formula and leave the answers in surd form unless decimals are requested.
- For a tangent question, write "discriminant $=0$" explicitly. AQA awards the method mark for that statement even if the arithmetic that follows slips.
- When a question asks for the number of solutions, quote the value of the discriminant and say what its sign means. "$\Delta=-15<0$, so no real roots and no intersections" earns both marks.
- For AO3 word problems, define the variables in words before solving and finish with a sentence that answers the question in context.
- If both equations give the same line (for example $x+y=3$ and $2x+2y=6$), say there are infinitely many solutions, not "two solutions".

## Common examiner mistakes

1. Finding $x$ and stopping. The second variable must be found and paired with the correct $x$; a bare $x=2$ loses the answer mark for the pair.
2. Pairing the values wrongly, for example writing $(2,2)$ and $(3,1)$ when $x=2$ gives $y=1$. Keep each $x$ with its own $y$.
3. Forgetting to rearrange to $ax^2+bx+c=0$ before finding the discriminant. Using $a$, $b$, $c$ from the wrong form gives the wrong condition.
4. Dividing both sides of a quadratic by $x$ and losing the solution $x=0$. Always factorise, never divide by a variable.
5. Saying "no solutions" when the discriminant is negative and the question is about coordinates. The correct wording is "no real solutions" or "the line does not meet the curve".
6. Using the quadratic equation to find $y$ after solving $x$. This can introduce the wrong pairings; use the linear equation instead.
7. Giving a negative length or a negative count in a word problem without rejecting it. Check each value against the context.
8. Writing the answer as $x=2$ or $3$ when the question asks for points. State $(2,1)$ and $(3,2)$.

## Self-check quiz

1. Solve the simultaneous equations $4x+y=11$ and $2x-y=1$.
2. Solve $y=x^2-1$ and $y=3x-3$.
3. How many points of intersection do the graphs of $y=x^2+2x+5$ and $y=x+1$ have? Give a reason.
4. Solve $x+y=5$ and $x^2+y^2=13$.
5. The line $y=kx+1$ is a tangent to the curve $y=x^2+3x+5$. Find the possible values of $k$.
6. Two numbers have a sum of $14$ and a product of $45$. Find the two numbers.
7. Solve $3x-2y=8$ and $x+4y=-2$.

```youtube
id: Vw5_LV2n-GI
title: A-Level Maths: B4-01 [Simultaneous Equations: Examples of Using the Elimination Method]
channel: TLMaths
```

```youtube
id: aSId_Kgjzfg
title: A-Level Maths: B4-03 [Simultaneous Equations: Examples of One Linear and One Quadratic Equation]
channel: TLMaths
```

## Self-check answers

1. Add the equations: $6x=12$, so $x=2$. Then $2(2)-y=1$ gives $y=3$. Solution $(2,3)$. Check: $4(2)+3=11$. (4 marks)
2. Equate: $x^2-1=3x-3$, so $x^2-3x+2=0$ and $(x-1)(x-2)=0$. Then $x=1$ gives $y=0$ and $x=2$ gives $y=3$. Points $(1,0)$ and $(2,3)$. (5 marks)
3. Equate: $x^2+2x+5=x+1$, so $x^2+x+4=0$. The discriminant is $1-16=-15<0$, so there are no real roots and no intersections. (3 marks)
4. From the first equation $y=5-x$. Substitute: $x^2+(5-x)^2=13$, so $2x^2-10x+25=13$ and $x^2-5x+6=0$. Hence $(x-2)(x-3)=0$, so $x=2$ or $x=3$. The points are $(2,3)$ and $(3,2)$. (5 marks)
5. Equate: $x^2+3x+5=kx+1$, so $x^2+(3-k)x+4=0$. Tangent means $(3-k)^2-16=0$, so $3-k=\pm 4$. Hence $k=-1$ or $k=7$. (4 marks)
6. Let the numbers be $m$ and $n$: $m+n=14$ and $mn=45$, so $m(14-m)=45$ and $m^2-14m+45=0$. Then $(m-5)(m-9)=0$, so the numbers are $5$ and $9$. (4 marks)
7. From the second equation $x=-2-4y$. Substitute into the first: $3(-2-4y)-2y=8$, so $-6-14y=8$ and $y=-1$. Then $x=-2+4=2$. Solution $(2,-1)$. Check: $3(2)-2(-1)=8$. (4 marks)
