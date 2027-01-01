**Specification:** OCR A Level Mathematics A H240 — 1.02c Simultaneous equations (Algebra and functions).

## What you need to know

**Simultaneous equations** are two (or more) equations that must both be true at the same time. Solving them means finding the values of the unknowns that satisfy both. At A level you meet two types: two **linear** equations, solved by elimination or substitution, and one **linear** plus one **quadratic** equation, solved by substituting the linear equation into the quadratic. On a graph, the solution is the point (or points) where the two graphs cross.

**Analogy:** simultaneous equations are like two clues about the same suspect. One clue alone leaves many possibilities; both clues together, used at the same time, narrow the answer down to one (or a few) possibilities.

### 1. Two linear equations

**Method: elimination** — works well when the coefficients are simple or awkward.

1. Number the equations (1) and (2).
2. Multiply one or both equations so that the coefficients of one unknown match.
3. Add or subtract the equations to eliminate that unknown.
4. Solve the remaining equation for the other unknown.
5. Substitute back into the simpler original equation to find the first unknown.
6. State the solution as a pair and check it in the equation you did not use.

Example: solve $2x+3y=12$ (1) and $x-y=1$ (2). Multiply (2) by $2$: $2x-2y=2$ (3). Subtract (3) from (1): $5y=10$, so $y=2$. Then $x=y+1=3$. Check in (1): $2(3)+3(2)=12$. Solution: $(3,2)$.

**Method: substitution** — the same six steps, but rearrange one equation for one unknown and substitute into the other. Use it when one equation is already in the form $y=$ or $x=$, or when the coefficients are not easy to match.

**Special cases:**
- If elimination gives a statement that is always true (like $0=0$), the equations are the same line: infinitely many solutions.
- If it gives a false statement (like $0=5$), the lines are parallel: no solution.

### 2. One linear and one quadratic equation

1. Rearrange the **linear** equation to make one variable the subject, e.g. $y=5-x$ or $x=2y+1$.
2. Substitute this expression into the **quadratic** equation. Every $y$ (or $x$) in it is replaced by the expression.
3. Expand and collect terms to get a quadratic equation in one variable, in the form $ax^2+bx+c=0$.
4. Solve the quadratic by factorising, completing the square or the formula.
5. For each root, substitute back into the **linear** equation to find the matching value of the other variable.
6. Write each solution as a coordinate pair $(x,y)$ and check one pair in the quadratic.

Example: $y=5-x$ and $x^2+y^2=13$. Substituting: $x^2+(5-x)^2=13$, so $2x^2-10x+12=0$, $x^2-5x+6=0$, $(x-2)(x-3)=0$, $x=2$ or $3$. Then $y=3$ or $2$. Solutions: $(2,3)$ and $(3,2)$.

Example from the stub: $y=4-3x$ and $y=x^2+2x-2$. Substituting: $4-3x=x^2+2x-2$, so $x^2+5x-6=0$, $(x-1)(x+6)=0$, $x=1$ or $x=-6$. Then $y=1$ or $y=22$. Solutions: $(1,1)$ and $(-6,22)$.

### 3. What the solutions mean graphically

- A line and a parabola can cross at **two** points, **touch** at one point (one repeated solution; the line is a tangent), or **miss** (no real solutions).
- The quadratic from substitution tells you which: its discriminant $b^2-4ac$ is positive, zero, or negative.
- Two straight lines meet at one point unless they are parallel (none) or identical (infinitely many).

### 4. Setting up simultaneous equations from a context

When a problem gives two pieces of information about two unknowns (for example the cost of two types of ticket and the total number sold):

1. Define the variables clearly, with units.
2. Write one equation for each piece of information.
3. Solve the system by the method that fits.
4. Answer in the context, and check that a sensible answer is possible (for example, a number of tickets cannot be negative or a fraction).

## Key terms

| Term | Meaning |
| --- | --- |
| Simultaneous equations | Equations that must be satisfied together by the same values of the variables |
| Linear equation | An equation in which the unknowns appear only to the first power, giving a straight-line graph |
| Quadratic equation | An equation whose highest power of the unknown is two, giving a curved (parabolic) graph |
| Elimination | Adding or subtracting multiples of equations to remove one unknown |
| Substitution | Replacing one variable by an expression for it from another equation |
| Consistent equations | Equations with at least one solution |
| Inconsistent equations | Equations with no solution, such as two parallel lines |
| Tangent | A line that touches a curve at exactly one point, giving a repeated root |

## Worked examples

### Example 1: elimination (4 marks)

Solve $4x-3y=11$ and $2x+5y=-1$.

1. Multiply the second equation by $2$: $4x+10y=-2$ (M1).
2. Subtract the first from this: $13y=-13$, so $y=-1$ (M1, A1).
3. Substitute into $2x+5y=-1$: $2x-5=-1$, so $x=2$ (A1).
4. Check: $4(2)-3(-1)=11$. Solution $(2,-1)$.

### Example 2: linear and quadratic (5 marks)

Solve $y=x+1$ and $x^2+y^2=25$.

1. Substitute: $x^2+(x+1)^2=25$ (M1).
2. Expand: $2x^2+2x-24=0$, so $x^2+x-12=0$ (M1).
3. Factorise: $(x+4)(x-3)=0$, so $x=-4$ or $x=3$ (A1).
4. When $x=-4$, $y=-3$; when $x=3$, $y=4$ (M1 for both $y$ values).
5. Solutions $(-4,-3)$ and $(3,4)$ (A1).

### Example 3: choosing the method (3 marks)

Solve $y=2x^2-3$ and $y=5x-3$.

1. Set the right sides equal: $2x^2-3=5x-3$, so $2x^2-5x=0$ (M1).
2. $x(2x-5)=0$, so $x=0$ or $x=\frac52$ (A1).
3. The matching $y$ values are $-3$ and $\frac{19}{2}$; solutions $(0,-3)$ and $\left(\frac52,\frac{19}{2}\right)$ (A1).

### Example 4: word problem (4 marks)

A school sells 120 tickets. Adult tickets cost £8 and child tickets cost £5. The total taken is £783. How many of each were sold?
Let $a$ = adult tickets and $c$ = child tickets.
1. $a+c=120$ and $8a+5c=783$ (M1 for both equations).
2. From the first, $c=120-a$; substitute: $8a+5(120-a)=783$ (M1).
3. $3a+600=783$, so $a=61$ and $c=59$ (A1).
4. Check: $8(61)+5(59)=488+295=783$. Answer: 61 adult and 59 child tickets (A1).

## Exam technique and mark-scheme wording

- "Solve the simultaneous equations" means give every solution as a pair, not just the values of $x$.
- For a quadratic system, show the substitution line and the resulting 3-term quadratic; these earn method marks even if the roots are wrong.
- "Show that…" in a simultaneous context usually asks you to derive the quadratic, not to solve it; stop at the required form.
- If a context restricts the variables (for example "numbers of people"), reject a root that is negative or not an integer and say why.
- If the question gives a diagram of a line and a curve, state the coordinates of the intersection points; read them off the graph only as a check.
- Use the discriminant to answer "how many solutions" questions: substitute into the quadratic and evaluate $b^2-4ac$.

## Common examiner mistakes

1. Giving only the $x$ values. Correct: state the full coordinate pairs, with the $y$ (or other variable) found from the linear equation.
2. Substituting into the quadratic and forgetting to expand the bracket correctly: $(5-x)^2=25-x^2$. Correct: $(5-x)^2=25-10x+x^2$.
3. Dividing through an equation by a variable that can be zero: $x^2=5x$ becomes $x=5$ only. Correct: $x^2-5x=0$, so $x(x-5)=0$ and $x=0$ or $x=5$.
4. Sign errors when subtracting one equation from another: subtracting each term of the second equation, including the right side.
5. Using the same equation twice when checking. Correct: check in the equation you did not use for substitution.
6. Assuming a line and a curve always meet twice. Correct: check the discriminant; it could be one (tangent) or no solutions.
7. Adding the two equations when subtraction is needed to eliminate an unknown.
8. Answering a word problem without defining the variables or with an impossible value (negative number of tickets).

## Self-check quiz

1. Solve $3x+y=5$ and $x-y=3$.
2. Solve $2x+3y=16$ and $x-2y=-6$.
3. Solve $y=x-2$ and $y=x^2$.
4. Solve $y=2x$ and $x^2+y^2=20$.
5. Solve $y=x^2-4x+4$ and $y=0$, and state how many solutions there are.
6. Explain how you can tell from the discriminant whether a line meets a curve twice, once or not at all.
7. The sum of two numbers is 20 and their product is 96. Use simultaneous equations to find them.
8. Solve $x+2y=7$ and $x^2+y^2=10$.

```youtube
id: aSId_Kgjzfg
title: A-Level Maths: B4-03 [Simultaneous Equations: Examples of One Linear and One Quadratic Equation]
channel: TLMaths
```

## Self-check answers

1. Add the equations: $4x=8$, $x=2$; $y=-1$. Solution $(2,-1)$ (M1, A1).
2. Double the second: $2x-4y=-12$; subtract from the first: $7y=28$, so $y=4$; $x=2$. Solution $(2,4)$ (M1, A1).
3. $x-2=x^2$, so $x^2-x+2=0$. Discriminant $=1-8=-7<0$, so no real solutions (M1 for quadratic, A1 for discriminant, A1 for no solutions).
4. $x^2+4x^2=20$, so $x^2=4$, $x=\pm2$. Solutions $(2,4)$ and $(-2,-4)$ (M1, A1, A1).
5. $x^2-4x+4=(x-2)^2=0$, so $x=2$ only (a repeated root): one solution, $(2,0)$ (A1, A1).
6. Substitute the line into the curve to get a quadratic; $\Delta>0$ gives two intersections, $\Delta=0$ one (tangent), $\Delta<0$ none (M1, A1).
7. $a+b=20$, $ab=96$; $a(20-a)=96$ gives $a=8$ or $12$, so the numbers are $8$ and $12$ (M1, A1, A1).
8. $x=7-2y$: $(7-2y)^2+y^2=10$, so $5y^2-28y+39=0$, $(5y-13)(y-3)=0$, giving $y=3$ or $y=\frac{13}{5}$; $x=1$ or $x=\frac95$. Solutions $(1,3)$ and $\left(\frac95,\frac{13}{5}\right)$ (M1 for substitution, M1 for quadratic, A1 for both pairs).
