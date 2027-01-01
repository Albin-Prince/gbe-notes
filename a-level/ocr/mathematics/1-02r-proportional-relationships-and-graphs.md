**Specification:** OCR A Level Mathematics A H240 — 1.02r Proportional relationships and graphs (Algebra and functions).

## What you need to know

Two quantities are **directly proportional** when one is a constant multiple of the other. The symbol is $\propto$, and $y\propto x$ means $y=kx$ for some fixed non-zero number $k$, called the **constant of proportionality**. If $y$ is **inversely proportional** to $x$, then $y\propto \dfrac{1}{x}$, which means $y=\dfrac{k}{x}$. The graph shape tells you which relationship is at work, and one data pair fixes $k$.

**Analogy:** direct proportion is like buying apples at a fixed price per kilogram: double the kilograms and you double the cost. Inverse proportion is like sharing a fixed number of sweets between friends: double the friends and each gets half as many.

### 1. The main proportional relationships

| Relationship | Equation | Shape of graph | Key test |
| --- | --- | --- | --- |
| $y\propto x$ | $y=kx$ | straight line through the origin | $\dfrac{y}{x}$ is constant |
| $y\propto x^2$ | $y=kx^2$ | half of a U-shaped parabola through the origin (for $x\geq 0$) | $\dfrac{y}{x^2}$ is constant |
| $y\propto x^3$ | $y=kx^3$ | S-shaped curve through the origin | $\dfrac{y}{x^3}$ is constant |
| $y\propto \sqrt{x}$ | $y=k\sqrt{x}$ | curve that rises but flattens | $\dfrac{y}{\sqrt{x}}$ is constant |
| $y\propto \dfrac{1}{x}$ | $y=\dfrac{k}{x}$ | two-branch reciprocal curve with the axes as asymptotes | $xy$ is constant |
| $y\propto \dfrac{1}{x^2}$ | $y=\dfrac{k}{x^2}$ | two branches on the same side of the $x$-axis | $yx^2$ is constant |

### 2. Finding the constant and using the model

1. Write the proportion as an equation with $k$: for example $y\propto x^2$ becomes $y=kx^2$.
2. Substitute the given pair of values to find $k$.
3. Rewrite the equation with the value of $k$.
4. Use the equation to find the missing value or to answer the question in context.
5. State the units of $k$ if the quantities are measured, for example $\text{N/m}$ for a spring constant.

### 3. Recognising the relationship from data or a graph

- A straight line through the origin means direct proportion $y=kx$, and $k$ is the gradient.
- A straight line that does **not** pass through the origin is **linear** but **not proportional**: $y=mx+c$ with $c\neq 0$. The ratio $\dfrac{y}{x}$ is not constant.
- A curve through the origin that bends upwards is a candidate for $y\propto x^2$; test by checking whether $\dfrac{y}{x^2}$ is constant.
- A curve with the axes as asymptotes is reciprocal; check whether $xy$ is constant.
- To confirm a power relationship, plot one quantity against the power of the other, for example plot $y$ against $x^2$. If the graph is a straight line through the origin, the relationship is confirmed and the gradient is $k$.

### 4. Why the distinction matters

A model such as "the extension of a spring is proportional to the load" allows prediction by multiplying. A relationship that is only linear, such as a cost with a fixed call-out charge, is not proportional and must not be used as "double the input, double the output".

## Key terms

| Term | Meaning |
| --- | --- |
| Directly proportional | $y=kx$: one quantity is a constant multiple of the other |
| Inversely proportional | $y=k/x$: the product $xy$ stays constant |
| Constant of proportionality | The constant $k$ relating the two quantities |
| Proportionality symbol | $\propto$, read as "is proportional to" |
| Origin | The point $(0,0)$ |
| Asymptote | A line the graph approaches but never meets |
| Linear relationship | A straight-line graph $y=mx+c$, not necessarily proportional |
| Gradient | The steepness of a line, equal to $k$ for $y=kx$ |
| Power relationship | A relationship such as $y=kx^2$ or $y=kx^3$ |
| Model | A mathematical rule that represents a real situation |

## Worked examples

### Example 1: direct proportion with a square (4 marks)

$y$ is directly proportional to $x^2$, and $y=36$ when $x=3$. Find $y$ when $x=5$.

1. Write $y=kx^2$ (M1).
2. Substitute: $36=k(3)^2=9k$, so $k=4$ (M1, A1).
3. Hence $y=4x^2$; when $x=5$, $y=4(25)=100$ (A1).

### Example 2: inverse proportion (3 marks)

$y$ is inversely proportional to $x$, and $y=6$ when $x=2$. Find $y$ when $x=4$, and describe how the graph of $y$ against $x$ behaves.

1. $y=\dfrac{k}{x}$ with $6=\dfrac{k}{2}$, so $k=12$ and $y=\dfrac{12}{x}$ (M1, A1).
2. When $x=4$, $y=3$ (A1).
3. The graph is the reciprocal curve $y=\dfrac{12}{x}$: two branches in the first and third quadrants, with the axes as asymptotes (accept as part of the explanation mark).

### Example 3: identifying the relationship from a table (5 marks)

A table shows $x=1,2,3$ and $y=5,20,45$. Show that $y\propto x^2$ and find $y$ when $x=6$.

1. Test $\dfrac{y}{x^2}$: $\dfrac{5}{1}=5$, $\dfrac{20}{4}=5$, $\dfrac{45}{9}=5$; the ratio is constant, so $y\propto x^2$ with $k=5$ (M1, A1).
2. Hence $y=5x^2$ (A1).
3. When $x=6$, $y=5(36)=180$ (A1, plus 1 mark for showing the test clearly).

### Example 4: linear but not proportional (2 marks)

A taxi charges a fixed £3 plus £2 per mile, so the cost is $C=2m+3$. Explain why $C$ is not proportional to $m$.

1. Proportional would require $C=km$, so the ratio $\dfrac{C}{m}$ would be constant (1 mark).
2. Here $\dfrac{C}{m}=\dfrac{2m+3}{m}=2+\dfrac{3}{m}$, which changes with $m$; the graph is a straight line with intercept $3$, not through the origin (1 mark).

## Exam technique and mark-scheme wording

- Always write the equation with $k$ first ("Let $y=kx^2$"). The first mark is usually for the correct form of equation.
- Show the substitution and the value of $k$ separately; "find $k$" is often a mark on its own.
- Give units for $k$ when the quantities have units: the units of $k$ are the units of $y$ divided by the units of the power of $x$.
- "**Show that $y$ is proportional to $x^2$**" needs evidence: a constant ratio table or a straight-line graph through the origin.
- "**Describe the relationship**" means give the proportion and what the constant means in the context, not just "it is a curve".
- For graph questions "**sketch the graph**" needs the right shape through the origin (or the right asymptotes for inverse proportion), labelled axes and the origin marked.
- Do not accept "linear" as a synonym for "proportional"; write that the line must pass through the origin.

## Common examiner mistakes

1. Writing $y=kx+c$ for a proportional relationship. Correct: direct proportion through the origin is $y=kx$ with no added constant.
2. Treating a straight line with a non-zero intercept as proportional. Correct: it is only linear.
3. Forgetting to square $x$ when finding $k$ for $y\propto x^2$ (for example using $36/3$ instead of $36/9$). Correct: substitute into $y=kx^2$.
4. Using $k$ in the wrong direction for inverse proportion, for example $y=kx$. Correct: $y=k/x$.
5. Giving $k$ without units when the question uses units. Correct: attach units to $k$.
6. Claiming two quantities are proportional from two points alone. Correct: use the ratio test over several data pairs or a graph through the origin.
7. Mixing up $y\propto x^2$ with exponential growth. Correct: a parabola through the origin has $y=0$ at $x=0$ and grows as a power of $x$; exponential growth never passes through the origin.

## Self-check quiz

1. Write an equation for "$y$ is directly proportional to $x$" with constant $k$.
2. What is the shape of the graph of $y\propto 1/x$?
3. $y\propto x$ and $y=15$ when $x=3$. Find $k$ and $y$ when $x=7$.
4. If $xy=20$, what is the relationship between $x$ and $y$?
5. Explain why a line through $(0,4)$ with gradient $2$ does not show direct proportion.
6. What would you plot to test whether $y\propto x^3$, and what would the graph look like?
7. If $y\propto x^2$ and $y$ is multiplied by $9$, by what factor has $x$ changed?
8. Explain the difference between "linear" and "proportional".

```youtube
id: G9AxMH2Mrcg
title: A-Level Maths: B7-26 [Proportion: Introducing Direct Proportion and Inverse Proportion]
channel: TLMaths
```

## Self-check answers

1. $y=kx$ (or $y\propto x$).
2. A two-branch reciprocal curve with the axes as asymptotes, in the first and third quadrants if $k>0$.
3. $k=\dfrac{15}{3}=5$, so $y=5x$; when $x=7$, $y=35$ (M1, A1, A1).
4. Inversely proportional: $y=\dfrac{20}{x}$.
5. The equation is $y=2x+4$, which has a non-zero intercept; $\dfrac{y}{x}=2+\dfrac{4}{x}$ is not constant, so the line does not pass through the origin.
6. Plot $y$ against $x^3$; a straight line through the origin would confirm the relationship, with gradient $k$.
7. By a factor of $3$, since $3^2=9$.
8. Linear means the graph is a straight line ($y=mx+c$); proportional means a straight line through the origin ($y=kx$). Every proportional relationship is linear, but not every linear relationship is proportional.
