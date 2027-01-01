**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, D10.

## What you need to know

**Analogy:** the modulus is a "distance meter". It throws away the direction and keeps only how far you are from zero. So $|x-a|$ is the distance from $x$ to $a$, and $|x-a|+|x-b|$ is the total distance from $x$ to two fixed points. Inequalities on moduli are simply questions about distances on a number line, or about graphs that have been folded upwards.

### 1. Definition of the modulus

For a real number $x$, the **modulus** (or absolute value) is

$$|x| = x \text{ when } x\ge0, \qquad |x| = -x \text{ when } x<0.$$

It is never negative: $|x|\ge0$ always, and $|x|=0$ only when $x=0$. Useful rules: $|xy|=|x|\,|y|$, $\left|\frac{xy}{z}\right|=\frac{|x|\,|y|}{|z|}$ for $z$ nonzero, $|x|^2=x^2$, and $|-x|=|x|$.

Because $|a-b|$ is the distance between $a$ and $b$ on the number line, $|5|=5$ is the distance from $0$ to $5$, and $|2-7|=5$ is the distance from $2$ to $7$.

### 2. Basic modulus inequalities

Let $k>0$ be a constant and let $X$ be any expression.

1. $|X|<k \iff -k<X<k$.
2. $|X|\le k \iff -k\le X\le k$.
3. $|X|>k \iff X<-k$ or $X>k$.
4. $|X|\ge k \iff X\le-k$ or $X\ge k$.

If $k<0$: $|X|<k$ and $|X|\le k$ have **no solution** (a modulus cannot be negative), while $|X|>k$ and $|X|\ge k$ hold for **every** real $X$. If $k=0$: $|X|<0$ has no solution, $|X|\le0$ means $|X|=0$, and $|X|\ge0$ is always true.

### 3. The graph of $y=|f(x)|$

To sketch $y=|f(x)|$: keep the part of $y=f(x)$ that lies above the $x$-axis, and **reflect** any part below the $x$-axis in the $x$-axis. The answer is never below the axis. A root of $f(x)$ becomes a sharp corner on the axis unless the graph already just touches it.

For example, $y=|x-3|$ is the V-shape with vertex at $(3,0)$ and lines of gradient $\pm1$. And $y=|x^2-3x|$ takes the parabola $y=x^2-3x$, keeps the part for $x\le0$ and $x\ge3$, and reflects the dip between $x=0$ and $x=3$ into a hump.

### 4. Inequalities with a modulus on both sides: square it

Since both sides of $|X|\lessgtr|Y|$ are non-negative, squaring does not change the direction of the inequality:

$$|X|<|Y| \iff X^2<Y^2 \iff (X-Y)(X+Y)<0.$$

The last step uses the difference of two squares $X^2-Y^2=(X-Y)(X+Y)$, so you only need a sign table or a sketch of the product. For $\le$, replace $<$ by $\le$.

### 5. $|f(x)|$ compared with $g(x)$

1. $|f(x)|<g(x) \iff g(x)>0$ and $-g(x)<f(x)<g(x)$. Both inequalities must hold, so solve each and take the intersection.
2. $|f(x)|\le g(x) \iff -g(x)\le f(x)\le g(x)$ (this already forces $g(x)\ge0$).
3. $|f(x)|>g(x) \iff f(x)>g(x)$ or $f(x)<-g(x)$.
4. $|f(x)|\ge g(x) \iff f(x)\ge g(x)$ or $f(x)\le-g(x)$.

Do **not** write $|f(x)|<g(x)\iff -g(x)<f(x)<g(x)$ without checking that $g(x)>0$: if $g(x)<0$ the right-hand side is impossible anyway, and if $g(x)$ changes sign the two inequalities can disagree.

### 6. Sums of two moduli: distance method

For $|x-a|+|x-b|\le c$ with $a<b$, the critical points are $a$ and $b$. Split the number line into three parts and drop the moduli using the sign of each expression:

| Interval | Expression | Sum of distances |
| --- | --- | --- |
| $x\le a$ | both expressions are negative or zero | $(a-x)+(b-x)=a+b-2x$ |
| $a\le x\le b$ | first non-negative, second non-positive | $(x-a)+(b-x)=b-a$ (constant) |
| $x\ge b$ | both non-negative | $(x-a)+(x-b)=2x-a-b$ |

On the middle stretch the sum is the constant distance $|b-a|$, which is the **minimum** value of the sum. That is why sums of two distances give answers that are either one interval (for $\le$) or two outer rays (for $\ge$). Solve the inequality on each stretch, then keep the parts that match the stretch, and combine.

### 7. Method summary

1. Sketch the graph, or draw the number line with the critical points where each modulus is zero.
2. Rewrite without moduli using the rules above, or split into cases at the critical points.
3. Solve each resulting inequality.
4. Keep only the solutions that lie in the case you assumed; combine across cases.
5. Check your endpoints in the original inequality.

## Key terms

| Term | Meaning |
| --- | --- |
| Modulus | $\lvert x\rvert$, the non-negative distance from $x$ to $0$ |
| Distance interpretation | $\lvert x-a\rvert$ is the distance between $x$ and $a$ on the number line |
| Critical point | A value of $x$ where the expression inside a modulus is zero |
| Reflection | Folding the part of a graph below the $x$-axis up above it to get $y=\lvert f(x)\rvert$ |
| Squaring rule | $\lvert X\rvert<\lvert Y\rvert$ is equivalent to $X^2<Y^2$ |
| Case split | Dividing the number line at the critical points and removing moduli on each part |
| Intersection | The values that satisfy two or more inequalities at once |
| Union | The values that satisfy at least one of two or more inequalities |
| Open endpoint | A boundary value excluded from the solution (for $<$ or $>$) |
| Closed endpoint | A boundary value included in the solution (for $\le$ or $\ge$) |

## Worked examples

### Example 1 — a linear modulus (3 marks)

Solve $|3x-2|<7$.

1. Use $|X|<k\iff -k<X<k$: $-7<3x-2<7$ (M1).
2. Add $2$ throughout: $-5<3x<9$ (M1).
3. Divide by $3$: $-\frac53<x<3$ (A1).

Check $x=0$: $|-2|=2<7$, true. Check $x=3$: $|7|=7$, not $<7$, so $3$ is open. Correct.

### Example 2 — modulus of a quadratic (4 marks)

Solve $|x^2-3x|<2$.

1. Rewrite: $-2<x^2-3x<2$, so $x^2-3x+2>0$ and $x^2-3x-2<0$ (M1).
2. $x^2-3x+2=(x-1)(x-2)>0$, so $x<1$ or $x>2$ (M1, A1).
3. $x^2-3x-2=0$ gives $x=\frac{3\pm\sqrt{17}}{2}$, so the second inequality holds between the roots: $\frac{3-\sqrt{17}}{2}<x<\frac{3+\sqrt{17}}{2}$ (about $-0.562<x<3.562$) (M1).
4. Intersect the two sets: $\frac{3-\sqrt{17}}{2}<x<1$ or $2<x<\frac{3+\sqrt{17}}{2}$ (A1).

Check $x=0$: $|0|<2$, true, and $0$ is in the first interval. Check $x=1.5$: $|2.25-4.5|=2.25$, not $<2$, and $1.5$ lies between the intervals. Correct.

### Example 3 — modulus on both sides (4 marks)

Solve $|2x-1|<|x+3|$.

1. Both sides are non-negative, so square: $(2x-1)^2<(x+3)^2$ (M1).
2. Bring to one side and use the difference of squares: $(2x-1-(x+3))(2x-1+(x+3))<0$, that is $(x-4)(3x+2)<0$ (M1, A1).
3. Critical values $x=4$ and $x=-\frac23$; the product is negative between them: $-\frac23<x<4$ (A1).

Check $x=0$: $|-1|=1<3$, true. Check $x=5$: $|9|=9<8$ is false. Correct.

### Example 4 — sum of two moduli (5 marks)

Solve $|x-2|+|x+4|\le10$.

1. Critical points: $x=-4$ and $x=2$. Split into three cases (M1).
2. For $x\ge2$: $(x-2)+(x+4)=2x+2\le10$, so $x\le4$. Combined with $x\ge2$: $2\le x\le4$ (M1).
3. For $-4\le x\le2$: $(2-x)+(x+4)=6\le10$, true for all of this stretch: $-4\le x\le2$ (A1).
4. For $x\le-4$: $(2-x)+(-x-4)=-2x-2\le10$, so $-2x\le12$, $x\ge-6$. Combined with $x\le-4$: $-6\le x\le-4$ (M1).
5. Union of the three parts: $-6\le x\le4$ (A1).

Check $x=-6$: $|-8|+|-2|=10$, true and closed. Check $x=5$: $|3|+|9|=12$, false. Correct.

## Exam technique and mark-scheme wording

- "**Solve**" expects the full solution set; "**Find the set of values of $x$ for which**" is the same. "**Sketch**" expects the shape with the vertex or turning point coordinates and the axes marked; a reflected portion below the axis is wrong.
- Method marks (M1) go to: rewriting $|X|<k$ as $-k<X<k$; squaring both sides when both sides are moduli; or a correct case split at the critical points.
- Accuracy marks (A1) go to the simplified inequalities and to the final endpoints. Do not lose them by mixing up open ($<$) and closed ($\le$) ends.
- For $|x-a|+|x-b|\le c$, saying "the minimum of the sum is the distance $|b-a|$ between the points" is worth an explanation mark (E1/B1). If $c<|b-a|$, there is no solution; if $c=|b-a|$, the whole interval $[a,b]$ works.
- For "hence" parts, use the factorised form from the squaring step, or the graph from the previous part.
- AO2/AO3 wording: "because both sides are non-negative, squaring preserves the inequality". Say it in words to earn the reasoning mark.

## Common examiner mistakes

1. **Writing $|X|<k$ as $X<k$ only.** Correct: $-k<X<k$, giving a single interval with two endpoints.
2. **Squaring without noticing a sign.** Correct: $|X|<|Y|$ may be squared because both sides are non-negative; never square $|X|<g(x)$ unless you know $g(x)\ge0$ on the domain.
3. **Forgetting $g(x)>0$ for $|f(x)|<g(x)$.** Correct: solve $g(x)>0$ as well, then intersect.
4. **Dropping a modulus as $|x-b|=b-x$ when $b-x$ is negative.** Correct: check the sign on the case or stretch you are working in.
5. **Giving one interval for $|x-a|+|x-b|\ge c$.** Correct: for large enough $c$ the solution is two outer rays, for example $x\le-6$ or $x\ge10$.
6. **Forgetting to reflect the part below the axis** when sketching $y=|f(x)|$. Correct: keep the x-axis crossings as corners, then mirror the negative dip upward.
7. **Using $\sqrt{X^2}=X$ instead of $|X|$.** Correct: $\sqrt{X^2}=|X|$.
8. **Leaving an answer without checking the boundary values.** Correct: substitute each endpoint into the original inequality to confirm open or closed.

## Self-check quiz

1. Solve $|5-2x|\le9$.
2. Solve $|x+4|>3$.
3. Solve $|x^2-5|<4$.
4. Solve $|x-3|<|x+1|$.
5. Solve $|x+1|+|x-4|\le9$.
6. Solve $|x-2|+|x-6|\ge10$.
7. Solve $|3x+1|>x+2$.
8. Solve $|x^2-2x|\le3$.

```youtube
id: TrQVOLfE3eo
title: AQA A-Level Further Maths D10-01 Modulus: Introducing y = |f(x)|
channel: TLMaths
```

```youtube
id: e0a0gj-rWHw
title: AQA A-Level Further Maths D10-06 Modulus: More Examples of Solving Inequalities
channel: TLMaths
```

## Self-check answers

1. $-9\le5-2x\le9$, so $-14\le-2x\le4$, giving $-2\le x\le7$. (M1 for the double inequality, A1.)
2. $x+4<-3$ or $x+4>3$, so $x<-7$ or $x>-1$. (A1)
3. $-4<x^2-5<4$, so $1<x^2<9$, which means $1<x<3$ or $-3<x<-1$. (M1 for subtracting 5, A1.)
4. Square: $(x-3)^2<(x+1)^2$, so $(x-3)^2-(x+1)^2=-8x+8<0$, giving $x>1$. (M1, A1.)
5. Critical points $-1$ and $4$. For $x>4$: $2x-3\le9$, so $x\le6$. For $-1\le x\le4$: the sum is $5\le9$, all work. For $x<-1$: $-2x+3\le9$, so $x\ge-3$. Solution: $-3\le x\le6$. (A1)
6. The sum is $4$ between $2$ and $6$. For $x>6$: $2x-8\ge10$, so $x\ge9$. For $x<2$: $8-2x\ge10$, so $x\le-1$. Solution: $x\le-1$ or $x\ge9$. (M1 for a correct case, A1 for both rays.)
7. $|f|>g$ means $f>g$ or $f<-g$: $3x+1>x+2$ gives $x>\frac12$; $3x+1<-(x+2)$ gives $4x<-3$, $x<-\frac34$. (Check $x=-1$: $|-2|=2>1$, true.) Solution: $x<-\frac34$ or $x>\frac12$. (M1, A1.)
8. $-3\le x^2-2x\le3$. $x^2-2x+3=(x-1)^2+2\ge0$ is always true. $x^2-2x-3\le0$, so $(x-3)(x+1)\le0$, giving $-1\le x\le3$. (B1 for the first part always true, A1.)
