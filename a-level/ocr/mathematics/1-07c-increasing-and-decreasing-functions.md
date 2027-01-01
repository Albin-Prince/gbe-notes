**Specification:** OCR A Level Mathematics A H240 — 1.07c Increasing and decreasing functions (Differentiation).

## What you need to know

A function is **increasing** if its graph rises as you move to the right, and **decreasing** if it falls. Because the derivative gives the gradient at each point, the sign of $f'(x)$ tells you what the function is doing. This turns "where is the curve going up?" into an algebra problem.

**Analogy:** walking up and down a hill. When you are climbing, your height increases with distance; when you are descending, it decreases; at the flat summit your height is momentarily not changing. The sign of the slope tells you which part of the walk you are on.

### 1. Definitions

A function $f$ is **increasing** on an interval if $f'(x)>0$ for every interior point of that interval. It is **decreasing** on an interval if $f'(x)<0$ there.

A function is **strictly increasing** if $x_1<x_2$ always gives $f(x_1)<f(x_2)$ (the graph never stays level). A derivative that is zero at a single point but positive on both sides (such as $y=x^3$ at the origin) still gives a strictly increasing function.

### 2. Method: finding where a function increases or decreases

1. Differentiate: find $f'(x)$.
2. Solve $f'(x)=0$ to find the boundary values (the stationary points).
3. Put the boundary values on a number line to split the domain into intervals.
4. Test the sign of $f'(x)$ in each interval (pick any test value, or factorise and read the signs).
5. State the answer as inequalities: "$f$ is increasing for $x<\ldots$ and $x>\ldots$; decreasing for $\ldots<x<\ldots$".
6. At a boundary where $f'(x)=0$ the function is neither increasing nor decreasing; sometimes you include the boundary in both intervals using $\le$ or $\ge$ if the question uses that convention.

### 3. Example: a quadratic

For $f(x)=x^2-4x$:

1. $f'(x)=2x-4$.
2. $f'(x)=0$ at $x=2$.
3. For $x<2$: $2x-4<0$, so $f$ is decreasing.
4. For $x>2$: $2x-4>0$, so $f$ is increasing.
5. The minimum value is $f(2)=-4$; the graph is a valley with its lowest point at $(2,-4)$.

### 4. Proving a function is always increasing

To show $f$ is increasing for all real $x$, show $f'(x)>0$ for all $x$. Common ways:

- **Complete the square:** if $f'(x)=3x^2+4$, write $3x^2+4>0$ since $3x^2\ge 0$ for all real $x$.
- **Negative discriminant:** if $f'(x)=ax^2+bx+c$ with $a>0$ and $b^2-4ac<0$, the quadratic is always positive.
- **Factorised form:** if $f'(x)=4(x-1)^2+1$, it is at least 1 for every $x$.

For example, $f(x)=x^3+4x-7$ has $f'(x)=3x^2+4$. Since $x^2\ge 0$, $3x^2+4\ge 4>0$, so $f$ is strictly increasing for all $x$.

### 5. Finding unknown constants

If a question says "$f$ is increasing for all $x$", turn this into a condition on $f'(x)$:

- "Increasing for all $x$" means $f'(x)\ge 0$ for all $x$ (with equality only at isolated points).
- "Decreasing for all $x$" means $f'(x)\le 0$ for all $x$.
- For $f(x)=x^3+cx$, $f'(x)=3x^2+c$. For this to be $\ge 0$ for every $x$, we need $c\ge 0$.

### 6. Restricted domains and endpoints

If the function has a restricted domain, only test within that domain. The endpoint of a closed interval is not "increasing" in the derivative sense (there is no two-sided tangent), so state intervals using open intervals or describe the behaviour at the end point in words, for example "the function is increasing for $x\ge 2$ when $f'(x)\ge 0$".

### 7. Linking derivative and shape

| Behaviour of $f'$ | Behaviour of $f$ | Shape of graph |
| --- | --- | --- |
| $f'(x)>0$ | increasing | rising to the right |
| $f'(x)<0$ | decreasing | falling to the right |
| $f'(x)=0$ | stationary | horizontal tangent |
| $f'$ changes from $-$ to $+$ | local minimum | valley |
| $f'$ changes from $+$ to $-$ | local maximum | hill |

## Key terms

| Term | Meaning |
| --- | --- |
| Increasing function | $f'(x)>0$ on an interval; graph rises as $x$ increases |
| Decreasing function | $f'(x)<0$ on an interval; graph falls as $x$ increases |
| Strictly increasing | $x_1<x_2$ implies $f(x_1)<f(x_2)$ |
| Stationary point | Point where $f'(x)=0$ |
| Test value | A value chosen in an interval to check the sign of $f'(x)$ |
| Sign table | A table showing the sign of $f'(x)$ on each interval |
| Completing the square | Rewriting a quadratic as a square plus a constant, used to prove a sign |
| Discriminant | $b^2-4ac$; negative with $a>0$ means the quadratic is always positive |
| Interval | A range of $x$-values, for example $x<2$ |
| Local minimum | Point where the function is lower than all nearby points |

## Worked examples

### Example 1: cubic function (4 marks)

Find the intervals on which $f(x)=x^3-6x^2+9x+2$ is increasing and decreasing.

1. $f'(x)=3x^2-12x+9=3(x-1)(x-3)$ (M1, A1).
2. $f'(x)=0$ at $x=1$ and $x=3$ (A1).
3. Test: for $x<1$, take $x=0$: $f'(0)=9>0$; for $1<x<3$, take $x=2$: $f'(2)=12-24+9=-3<0$; for $x>3$, take $x=4$: $f'(4)=48-48+9=9>0$ (M1).
4. So $f$ is increasing for $x<1$ and $x>3$, and decreasing for $1<x<3$ (A1).

### Example 2: always increasing (3 marks)

Show that $f(x)=x^3+4x-7$ is increasing for all real $x$.

1. $f'(x)=3x^2+4$ (M1).
2. $x^2\ge 0$ for all real $x$, so $3x^2+4\ge 4>0$ (M1).
3. Therefore $f'(x)>0$ for all $x$, so $f$ is increasing for all real $x$ (A1).

### Example 3: unknown constant (3 marks)

Find the values of $c$ for which $f(x)=x^3+cx$ is increasing for all real $x$.

1. $f'(x)=3x^2+c$ (M1).
2. For $f$ to be increasing for all $x$, $3x^2+c\ge 0$ for all $x$ (M1).
3. Since $3x^2\ge 0$, the least value of $3x^2+c$ is $c$ at $x=0$, so $c\ge 0$ (A1).

### Example 4: reading from a quadratic derivative (3 marks)

A function has derivative $f'(x)=(x-2)(x+5)$. State the intervals where $f$ is increasing and where it is decreasing.

1. $f'(x)=0$ at $x=-5$ and $x=2$ (B1).
2. Test $x=0$: $f'(0)=(-2)(5)=-10<0$, so $f$ is decreasing for $-5<x<2$ (M1).
3. For $x<-5$ both factors are negative so $f'>0$; for $x>2$ both factors are positive so $f'>0$; $f$ is increasing for $x<-5$ and $x>2$ (A1).

## Exam technique and mark-scheme wording

- Show $f'(x)$ and the factorised form when solving $f'(x)=0$; this earns the method marks and makes the sign table easy.
- Use a sign table or test values, and write the conclusion with inequalities. "Increasing for $x<1$ and $x>3$" is an answer; "$f'$ is positive sometimes" is not.
- For "show that $f$ is increasing for all $x$", the key phrase is "$f'(x)>0$ for all $x$" together with a reason (a square is non-negative, or the discriminant is negative).
- For "find the values of the constant for which…", write the condition on $f'(x)$ explicitly, then solve the inequality. Do not accept just the answer without the condition.
- Use open intervals at turning points unless the question uses "non-decreasing" language.
- "State" questions need only the intervals; "find" or "determine" questions need the working.
- If the domain is restricted, say so in the answer.

## Common examiner mistakes

1. Writing "increasing where $f(x)>0$": the condition is on $f'(x)$, not $f(x)$.
2. Forgetting to solve $f'(x)=0$ and guessing the intervals: always find the boundaries first.
3. Reversing the signs: for $f'(x)=(x-1)(x-3)$, $f'>0$ for $x<1$ and $x>3$, and $f'<0$ between the roots.
4. Saying $f$ is decreasing at the turning point itself: at $x=1$ the derivative is zero, so the function is stationary there.
5. Proving a function is increasing by giving one test value: you must show $f'(x)>0$ for all $x$ in the domain.
6. Dropping the $\ge 0$ when finding a constant: for "$f$ increasing for all $x$", $f'(x)\ge 0$ is required; for the cubic family the boundary value $c=0$ is included.
7. Cancelling an $x$ that could be zero, losing a boundary or a sign change.
8. Using degrees or radians inconsistently for trig derivatives when checking signs of $f'(x)$: work in radians.

## Self-check quiz

1. State the condition on $f'(x)$ for $f$ to be increasing on an interval.
2. For $f(x)=x^2-6x$, find the interval where $f$ is decreasing.
3. For $f(x)=x^3-3x$, find the intervals where $f$ is increasing and decreasing.
4. Show that $f(x)=x^3+x$ is increasing for all real $x$.
5. A function has $f'(x)=(x+1)(x-4)$. For which $x$ is $f$ decreasing?
6. Find the values of $k$ for which $f(x)=x^3+kx$ is increasing for all $x$.
7. The derivative of $f$ is $f'(x)=x^2+2x+5$. Show that $f$ is increasing for all $x$.
8. Explain why $f(x)=x^3$ is strictly increasing even though $f'(0)=0$.

```youtube
id: RIz409Altzc
title: Differentiation (Increasing and Decreasing Functions)
channel: 1st Class Maths
```

## Self-check answers

1. $f'(x)>0$ on the interval (1 mark).
2. $f'(x)=2x-6$, so $f'(x)<0$ when $x<3$: decreasing for $x<3$ (2 marks).
3. $f'(x)=3x^2-3=3(x-1)(x+1)$; increasing for $x<-1$ and $x>1$; decreasing for $-1<x<1$ (3 marks).
4. $f'(x)=3x^2+1\ge 1>0$ for all $x$, so increasing for all $x$ (2 marks).
5. $f'(x)<0$ for $-1<x<4$ (1 mark).
6. $f'(x)=3x^2+k\ge 0$ for all $x$ requires $k\ge 0$ (2 marks).
7. $x^2+2x+5=(x+1)^2+4\ge 4>0$ for all $x$, so $f$ is increasing for all $x$ (2 marks).
8. $f'(x)=3x^2>0$ except at the single point $x=0$, so the graph never stays level; it is strictly increasing (1 mark).
