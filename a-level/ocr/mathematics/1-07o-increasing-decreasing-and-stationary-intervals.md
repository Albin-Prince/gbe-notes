**Specification:** OCR A Level Mathematics A H240 — 1.07o Increasing, decreasing and stationary intervals (Differentiation).

## What you need to know

The sign of the derivative tells you whether a function is going up or down. A function is **increasing** on an interval where its derivative is positive, and **decreasing** where its derivative is negative. Points where the derivative is zero are stationary points, and the intervals between them are where the function rises or falls. This note shows how to find those intervals exactly using inequalities.

**Analogy:** a share price graph over a day is rising while its slope is positive and falling while its slope is negative. The moments when the price is flat (slope zero) separate the rising spells from the falling spells; finding those flat moments tells you when the price trend changed.

### 1. Definitions

A function $f$ is increasing on an interval if $f'(x)>0$ for every $x$ in that interval. Equivalently, walking left to right, the graph goes up. A function is decreasing where $f'(x)<0$; the graph goes down. A point where $f'(x)=0$ is stationary.

In an exam, "increasing" is usually tested with strict inequalities $f'(x)>0$ and $f'(x)<0$. Give answers as inequalities or intervals, for example $x<1$ or $x>3$.

### 2. The method

1. Differentiate the function.
2. Solve $f'(x)=0$ to find the critical $x$-values (the boundaries of the intervals).
3. Factorise $f'(x)$ or find its sign chart.
4. Test the sign of $f'(x)$ in each interval between the critical values:
   - positive: increasing;
   - negative: decreasing.
5. Write the answer as intervals of $x$, and state any stationary points separately.

### 3. Solving the inequalities

- If $f'(x)=a(x-p)(x-q)$ with $a>0$ and $p<q$: $f'(x)>0$ for $x<p$ or $x>q$; $f'(x)<0$ for $p<x<q$.
- If $a<0$ the signs reverse.
- If $f'(x)$ has repeated factors with no sign change, the function is increasing (or decreasing) on both sides.
- For trigonometric functions, the derivative repeats every period; restrict answers to the interval asked (usually $0\le x\le 2\pi$ or in degrees if specified, though calculus needs radians).

### 4. Connecting to stationary points

The stationary points are the boundaries where the intervals meet. If the function changes from increasing to decreasing at $x=p$, that point is a local maximum; decreasing to increasing is a local minimum; no sign change means a stationary point of inflection. This is the sign-change test for classifying points (note 1-07n).

### 5. Useful checks

- A quick sketch of the curve shows the regions of rise and fall and confirms the algebra.
- If $f'(x)$ is always positive (for example $e^{x}+e^{-x}$ or $3x^2$), the function is increasing for all $x$.
- A polynomial of degree 2 with positive leading coefficient has a single minimum, so it decreases then increases; the interval of decrease is between the vertex and the minimum.
- Write endpoints in the form the question expects; if it asks "find the values of $x$ for which the function is increasing", answer with inequalities, not an interval in $y$.

## Key terms

| Term | Meaning |
| --- | --- |
| Increasing | $f'(x)>0$ on an interval: the graph rises left to right |
| Decreasing | $f'(x)<0$ on an interval: the graph falls left to right |
| Stationary point | Point where $f'(x)=0$, so the tangent is horizontal |
| Critical value | An $x$-value where $f'(x)=0$, marking the boundary of intervals |
| Sign chart | Table showing the sign of $f'(x)$ in each interval |
| Inequality | A statement such as $x>3$ or $1<x<4$ |
| Interval | A range of $x$-values, for example $(1,3)$ or $[0,2]$ |
| Local maximum | Point where the function changes from increasing to decreasing |
| Local minimum | Point where the function changes from decreasing to increasing |
| Monotonic | Always increasing or always decreasing on an interval |

## Worked examples

### Example 1: cubic function (5 marks)

Find the values of $x$ for which $f(x)=x^3-6x^2+9x+1$ is increasing and decreasing.

1. $f'(x)=3x^2-12x+9=3(x-1)(x-3)$ (M1, A1).
2. $f'(x)=0$ at $x=1$ and $x=3$ (A1).
3. Test: for $x<1$, $f'(x)>0$; for $1<x<3$, $f'(x)<0$; for $x>3$, $f'(x)>0$ (M1).
4. Increasing for $x<1$ or $x>3$; decreasing for $1<x<3$ (A1).

### Example 2: quadratic with a negative leading coefficient (3 marks)

Show that $f(x)=-x^2+4x$ is increasing for $x<2$ and decreasing for $x>2$.

1. $f'(x)=-2x+4=0$ gives $x=2$ (M1).
2. For $x<2$, $-2x+4>0$ so increasing; for $x>2$, $-2x+4<0$ so decreasing (M1, A1).

### Example 3: trigonometric function on an interval (4 marks)

Find the values of $x$ in $[0,2\pi]$ where $f(x)=\sin x$ is decreasing.

1. $f'(x)=\cos x$ (M1).
2. $\cos x<0$ for $\frac{\pi}{2}<x<\frac{3\pi}{2}$ (M1, A1).
3. So $f$ is decreasing for $\frac{\pi}{2}<x<\frac{3\pi}{2}$ (A1).

## Exam technique and mark-scheme wording

- "Find the values of $x$ for which $f$ is increasing" means find where $f'(x)>0$; state the inequality.
- Show the derivative and its factorised form: the method mark is for a correct $f'(x)$.
- Mark the critical values and test each region; do not guess the sign of $f'(x)$ from the graph alone unless the question is only worth one mark.
- Use "or" for separate intervals: $x<1$ or $x>3$. Do not write $3<x<1$.
- If the question gives an interval for $x$, restrict the answer to it and check the endpoints.
- For a "find the range of values" question with a parameter, form the inequality and solve it, then state any conditions.
- Include a concluding sentence: "increasing for ..., decreasing for ...".
- If the function is differentiable and the derivative is zero at a single point but positive either side, the function is still increasing overall; do not exclude that point unless asked to.

## Common examiner mistakes

1. Solving $f(x)=0$ instead of $f'(x)=0$ to find the boundaries. Correct: use the derivative.
2. Writing the intervals the wrong way round after a sign slip with a negative coefficient. Correct: check by testing a value in each interval.
3. Giving the answer as a $y$-range instead of $x$-values. Correct: state the values of $x$.
4. Joining separate intervals into one inequality such as $x<1$ or $x>3$ written as $3>x>1$. Correct: write "or", or use union notation.
5. Forgetting to restrict a trigonometric answer to the given interval. Correct: list only solutions in the interval.
6. Assuming the stationary point is always a maximum at the boundary between increasing and decreasing. Correct: check which sign comes first.
7. Saying a function is decreasing just because $f'(x)$ is negative somewhere, without finding the whole interval. Correct: give the full interval where the sign holds.

## Self-check quiz

1. State the condition on $f'(x)$ for a function to be increasing on an interval.
2. For $f(x)=x^2-4x+1$, find the values of $x$ where $f$ is decreasing.
3. For $f(x)=x^3-3x$, find $f'(x)$ and the intervals where $f$ is increasing.
4. Find the values of $x$ for which $f(x)=x^3+3x$ is increasing, and comment on the result.
5. If $f'(x)=-(x-2)(x-5)$, find the values of $x$ where $f$ is increasing.
6. Find the values of $x$ in $[0,2\pi]$ where $\cos x$ is increasing.
7. Explain the link between a change in the sign of $f'(x)$ and a local maximum or minimum.

```youtube
id: cQZ8qLi_ZYo
title: Increasing and Decreasing Functions - Corbettmaths
channel: corbettmaths
```

## Self-check answers

1. $f'(x)>0$ on the interval (1 mark).
2. $f'(x)=2x-4<0$ gives $x<2$ (M1, A1).
3. $f'(x)=3x^2-3=3(x-1)(x+1)$ (M1, A1); positive for $x<-1$ or $x>1$ (A1).
4. $f'(x)=3x^2+3>0$ for all $x$; so $f$ is increasing for all $x\in\mathbb{R}$ (M1, A1).
5. $f'(x)>0$ when $(x-2)(x-5)<0$, i.e. $2<x<5$ (M1, A1).
6. $\frac{d}{dx}(\cos x)=-\sin x>0$ when $\sin x<0$, so $\pi<x<2\pi$ (M1, A1).
7. If $f'$ changes from positive to negative at a point, the function turns from rising to falling, giving a local maximum; negative to positive gives a local minimum (1 mark each).
