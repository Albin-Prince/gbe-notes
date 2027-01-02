**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, I2.

## What you need to know

**Analogy:** finding a root by iteration is like guessing the answer to a sum and then improving your guess again and again. Each guess is fed into the same rule to make the next guess. Sometimes the guesses creep closer to the truth; sometimes they bounce about or run away.

### 1. Rearranging and iterating

To solve $f(x)=0$ by **iteration**, rearrange the equation into the form $x=g(x)$. Then use the **recurrence relation**

$$x_{n+1}=g(x_n).$$

Start with a value $x_0$ close to the root. Substitute it to get $x_1$, substitute $x_1$ to get $x_2$, and so on. Each value is called an **iterate**.

1. Find a starting interval that contains the root (often by change of sign).
2. Rearrange $f(x)=0$ into $x=g(x)$.
3. Choose $x_0$ in the interval.
4. Calculate $x_1,x_2,x_3,\dots$ to at least one more decimal place than the final accuracy.
5. Stop when the values agree to the required number of decimal places, and state the root.

One equation can be rearranged in many ways, for example $x^3+x-1=0$ gives $x=\sqrt[3]{1-x}$ or $x=\frac{1}{x^2+1}$. Some rearrangements converge and some do not.

### 2. Staircase and cobweb diagrams

A **staircase (or cobweb) diagram** shows the iteration on a graph. Draw $y=x$ and $y=g(x)$, start at $x_0$ on the $x$-axis, go up to the curve, then across to the line $y=x$, then up to the curve again, and so on.

- If the steps move steadily towards the crossing point $y=x=g(x)$, the sequence converges and the diagram looks like a staircase or a spiral web closing on the point.
- If the steps move away from the crossing point, the sequence diverges.
- If the steps go round a closed loop, the sequence cycles and never settles.

A useful test: if $\lvert g'(x)\rvert<1$ near the root, the iteration converges; if $\lvert g'(x)\rvert>1$ near the root, it usually diverges.

### 3. Newton–Raphson method

The Newton–Raphson iteration solves $f(x)=0$ using the tangent to the curve:

$$x_{n+1}=x_n-\frac{f(x_n)}{f'(x_n)}.$$

It comes from the tangent at $(x_n,f(x_n))$: the tangent has gradient $f'(x_n)$, and its $x$-intercept is the next estimate $x_{n+1}$.

1. Write $f(x)$ and find $f'(x)$.
2. Choose a starting value $x_0$ near the root.
3. Substitute $x_n$ into the formula to get $x_{n+1}$.
4. Repeat until the values agree to the accuracy asked for.
5. State the root to that accuracy.

Newton–Raphson is usually much faster than simple iteration, but each step needs a derivative. It is recalled for 7357; it is not given in the exam.

### 4. Why the methods fail

- **For iteration:** $\lvert g'(x)\rvert>1$ near the root (the sequence diverges), or the sequence falls into a cycle such as $1,3,1,3,\dots$.
- **For Newton–Raphson:** $f'(x_n)=0$ at some step, so the formula divides by zero (the tangent is horizontal and has no $x$-intercept).
- **Poor starting value:** the sequence may diverge, cycle, or converge to a different root from the one wanted.
- **Repeated root or point of inflection:** Newton–Raphson converges slowly or overshoots near a repeated root.
- **Accuracy:** stopping too early gives an answer that is not correct to the required number of decimal places.

## Key terms

| Term | Meaning |
| --- | --- |
| Iteration | Repeating a rule to get better and better approximations to a root. |
| Recurrence relation | A rule giving the next value from the previous one, $x_{n+1}=g(x_n)$. |
| Iterate | One value in the sequence $x_0,x_1,x_2,\dots$ |
| Converge | The values settle down to a limiting value, the root. |
| Diverge | The values move further and further away from the root. |
| Cycle | The values repeat in a loop instead of settling, for example $a,b,a,b,\dots$ |
| Staircase / cobweb diagram | A graph of $y=x$ and $y=g(x)$ showing the iteration steps. |
| Fixed point | A value where $g(x)=x$, which is a root of $f(x)=0$. |
| Newton–Raphson method | The iteration $x_{n+1}=x_n-\frac{f(x_n)}{f'(x_n)}$ using tangents. |
| Tangent | A line touching the curve at a point with the same gradient as the curve there. |
| Starting value $x_0$ | The first estimate used to begin an iteration. |
| Convergence condition | $\lvert g'(x)\rvert<1$ near the root for simple iteration to converge. |

## Worked examples

### Example 1: simple iteration (4 marks)

The equation $x^3+x-1=0$ can be written as $x=\frac{1}{x^2+1}$. Use the iteration $x_{n+1}=\frac{1}{x_n^2+1}$ with $x_0=0.7$ to find the root to 3 decimal places.

Solution: $x_1=\frac{1}{0.7^2+1}=\frac{1}{1.49}=0.671$ (M1 A1). Continuing: $x_2=0.689$, $x_3=0.678$, $x_4=0.685$, $x_5=0.681$, $x_6=0.683$, $x_7=0.682$ (M1). The values settle at $x=0.682$ to 3 decimal places (A1).

### Example 2: Newton–Raphson (5 marks)

Use Newton–Raphson with $x_0=2$ to find the root of $x^3-2x-5=0$ to 4 decimal places.

Solution: $f(x)=x^3-2x-5$ and $f'(x)=3x^2-2$. Using $x_{n+1}=x_n-\frac{f(x_n)}{f'(x_n)}$ (M1): $x_1=2-\frac{2^3-2(2)-5}{3(2)^2-2}=2-\frac{-1}{10}=2.1$ (A1). Then $f(2.1)=0.061$ and $f'(2.1)=11.23$, so $x_2=2.1-\frac{0.061}{11.23}=2.09457$ (M1 A1). Next $x_3=2.09455$, so the root is $2.0946$ to 4 decimal places (A1).

### Example 3: a diverging iteration (4 marks)

A student uses $x_{n+1}=1-x_n^3$ with $x_0=0.7$ to try to solve $x^3+x-1=0$. Show that the iteration diverges, and explain why using $g'(x)$.

Solution: $x_1=1-0.7^3=0.657$, $x_2=1-0.657^3=0.716$, $x_3=1-0.716^3=0.632$, $x_4=0.747$ (M1). The values move further from the root and do not settle (A1). Here $g(x)=1-x^3$, so $g'(x)=-3x^2$ and $g'(0.7)=-1.47$ (M1). Since $\lvert g'(0.7)\rvert=1.47>1$, the iteration diverges near the root (A1).

### Example 4: a Newton–Raphson cycle (4 marks)

For $f(x)=x^3-2x+2$ with $x_0=0$, use Newton–Raphson to find $x_1$ and $x_2$, and describe what happens.

Solution: $f'(x)=3x^2-2$. So $x_1=0-\frac{f(0)}{f'(0)}=0-\frac{2}{-2}=1$ (M1 A1). Then $f(1)=1$ and $f'(1)=1$, so $x_2=1-\frac{1}{1}=0$ (A1). The sequence is $0,1,0,1,\dots$: it cycles and never converges to a root (A1).

## Exam technique and mark-scheme wording

- Show the values to the accuracy the question asks plus one extra decimal place. Write a list such as $x_1=0.671$, $x_2=0.689$, $x_3=0.678$.
- State the final answer with the words "to 3 decimal places" (or the accuracy asked). The accuracy mark needs the correct rounded value.
- For Newton–Raphson, write the formula and show $f'(x)$. Method marks go for a correct substitution into the formula, even if the arithmetic slips.
- Do not round the iterates before substituting them into the next step; keep extra digits in the calculator.
- "Show that the equation has a root in ..." is a change-of-sign question: quote $f(a)$, $f(b)$, signs and continuity.
- For a "explain why the iteration fails" question, calculate $g'(x)$ and state $\lvert g'\rvert>1$, or for Newton–Raphson state $f'(x_n)=0$ or that the sequence cycles.
- A cobweb or staircase diagram question expects the curve $y=g(x)$, the line $y=x$, and the steps drawn between them, labelled with $x_0,x_1,x_2$.
- For 7357 nothing is printed in the exam: recall the Newton–Raphson formula and the convergence condition.

## Common examiner mistakes

1. **Rounding the iterates too early.** Use at least 5 decimal places in the working and round only the final answer.
2. **Stopping before the values are stable.** Check that consecutive values agree to the accuracy asked for before stating the root.
3. **Forgetting to differentiate correctly in Newton–Raphson.** Check $f'(x)$ term by term before substituting.
4. **Sign error in the Newton–Raphson formula.** It is $x_n$ **minus** $\frac{f(x_n)}{f'(x_n)}$.
5. **Assuming every rearrangement converges.** Test $\lvert g'(x)\rvert<1$ at the root; a rearrangement with $\lvert g'\rvert>1$ diverges.
6. **Calling an oscillating sequence convergent.** A sequence $0,1,0,1,\dots$ is a cycle, not convergence.
7. **Not mentioning division by zero.** If $f'(x_n)=0$, Newton–Raphson cannot continue; say the tangent is horizontal.
8. **Using degrees in a trigonometric iteration.** Work in radians when the function contains $\sin$, $\cos$ or $\tan$.

## Self-check quiz

1. State the Newton–Raphson formula for solving $f(x)=0$.
2. Using $x_{n+1}=\frac{1}{x_n^2+1}$ with $x_0=0.7$, find $x_1$ and $x_2$ to 3 decimal places.
3. Use Newton–Raphson on $f(x)=x^2-2$ with $x_0=2$ to find $x_1$ and $x_2$.
4. What is a cobweb diagram and what does a staircase shape show?
5. State the condition on $g'(x)$ for the iteration $x_{n+1}=g(x_n)$ to converge near a root.
6. Using $x_{n+1}=\frac{3}{x_n}$ with $x_0=1$ to solve $x^2=3$, describe what happens.
7. Why does Newton–Raphson fail if $f'(x_n)=0$ at some step?
8. For $f(x)=x^3-2x+2$ with $x_0=0$, find $x_1$ and $x_2$ and state why the method fails here.

```youtube
id: ep8wI-p5Zbg
title: A-Level Maths: I2-06 Locating Roots: Introducing the Newton-Raphson Method
channel: TLMaths
```

```youtube
id: d4TtDbC0zEo
title: A-Level Maths: I2-09 Locating Roots: Failure of the Newton-Raphson Method
channel: TLMaths
```

## Self-check answers

1. $x_{n+1}=x_n-\frac{f(x_n)}{f'(x_n)}$. (1 mark)
2. $x_1=\frac{1}{0.7^2+1}=0.671$ and $x_2=\frac{1}{0.671^2+1}=0.689$ to 3 decimal places. (2 marks)
3. $f'(x)=2x$, so $x_1=2-\frac{2^2-2}{2(2)}=2-\frac{2}{4}=1.5$ and $x_2=1.5-\frac{1.5^2-2}{2(1.5)}=1.5-\frac{0.25}{3}=1.41667$. (3 marks)
4. A cobweb diagram plots $y=x$ and $y=g(x)$ and shows the iteration as steps between them. A staircase shape means the sequence converges to the crossing point, approaching from one side. (2 marks)
5. $\lvert g'(x)\rvert<1$ near the root. (1 mark)
6. $x_1=3$, $x_2=1$, $x_3=3$, $x_4=1$, so the sequence cycles between 1 and 3 and does not converge. (2 marks)
7. The formula divides by $f'(x_n)$, which is zero. The tangent at that point is horizontal, so it never meets the $x$-axis and gives no next estimate. (2 marks)
8. $x_1=0-\frac{0-0+2}{0-2}=1$; then $f(1)=1$ and $f'(1)=1$, so $x_2=1-\frac{1}{1}=0$. The sequence is $0,1,0,1,\dots$, a cycle, so the method fails to converge. (3 marks)
