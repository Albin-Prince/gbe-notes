**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, C1.

## What you need to know

A straight line on a set of axes has a **gradient** that tells you how steep it is, and an **intercept** that tells you where it crosses an axis. Coordinate geometry uses algebra to describe these features exactly and to work out equations of lines from a few facts.

**Analogy:** the gradient of a line is like the slope of a ramp. A ramp that rises 2 metres for every 3 metres you walk along has gradient $\frac{2}{3}$.

### 1. Gradient between two points

The gradient $m$ of the line through $(x_1,y_1)$ and $(x_2,y_2)$ is

$$m=\frac{y_2-y_1}{x_2-x_1}.$$

It is the change in $y$ divided by the change in $x$ ("rise over run"). A line that goes up from left to right has positive gradient; one that goes down has negative gradient. A horizontal line has gradient $0$. A vertical line has **undefined** gradient because the change in $x$ is zero.

### 2. Forms of the equation of a straight line

- **Gradient–intercept form:** $y=mx+c$, where $m$ is the gradient and $(0,c)$ is the $y$-intercept.
- **Point–slope form:** $y-y_1=m(x-x_1)$, used when you know the gradient $m$ and one point $(x_1,y_1)$ on the line. This is the form in the AQA formulae booklet.
- **General form:** $ax+by+c=0$ (or $ax+by=d$). To read the gradient, rearrange to make $y$ the subject.
- **Vertical line** through $(a,b)$: $x=a$ (gradient undefined). **Horizontal line** through $(a,b)$: $y=b$ (gradient $0$).

### 3. Finding the equation of a line: method

1. Find the gradient, using $m=\frac{y_2-y_1}{x_2-x_1}$ for two points, or by rearranging a given equation.
2. Pick a point on the line (a given point, or an intercept such as $(0,c)$).
3. Substitute $m$ and the point into $y-y_1=m(x-x_1)$.
4. Rearrange into the form the question asks for, and clear fractions by multiplying out.

### 4. Parallel lines

Two lines are **parallel** when they have the same gradient: $m_1=m_2$. Parallel lines never meet. Two vertical lines are parallel to each other; a vertical line is not parallel to any line with a defined gradient.

### 5. Perpendicular lines

Two lines are **perpendicular** when they meet at $90^\circ$. If their gradients are $m_1$ and $m_2$ and neither line is vertical or horizontal, then

$$m_1m_2=-1.$$

So the perpendicular gradient is the **negative reciprocal**: flip the fraction and change the sign. For example, gradient $\frac{2}{3}$ becomes $-\frac{3}{2}$, and gradient $-4$ becomes $\frac{1}{4}$. A horizontal line (gradient $0$) is perpendicular to a vertical line (gradient undefined); the rule $m_1m_2=-1$ does not cover that pair.

### 6. Midpoint and distance

- Midpoint of $(x_1,y_1)$ and $(x_2,y_2)$: $\left(\frac{x_1+x_2}{2},\frac{y_1+y_2}{2}\right)$.
- Distance between them: $\sqrt{(x_2-x_1)^2+(y_2-y_1)^2}$ (Pythagoras' theorem).

### 7. Straight lines in context

In a model, the gradient is a **rate** and the $y$-intercept is an **initial value**. For example, a cost model $C=32t+45$ has gradient $32$ (£ per hour) and intercept $45$ (£ when $t=0$). Always state the units of both in your answer.

## Key terms

| Term | Meaning |
| --- | --- |
| Gradient | Change in $y$ divided by change in $x$; the steepness of a line |
| $y$-intercept | The value of $y$ where the line crosses the $y$-axis; $c$ in $y=mx+c$ |
| Point–slope form | $y-y_1=m(x-x_1)$, the equation of a line with gradient $m$ through $(x_1,y_1)$ |
| General form | $ax+by+c=0$, a way of writing the equation of a line |
| Parallel | Lines with equal gradients |
| Perpendicular | Lines that meet at $90^\circ$; gradients satisfy $m_1m_2=-1$ |
| Negative reciprocal | Flip a fraction and change its sign; the perpendicular gradient |
| Undefined gradient | The gradient of a vertical line, where the change in $x$ is zero |
| Midpoint | The point halfway between two points |
| Rate of change | What the gradient means in context, with units |
| Initial value | What the $y$-intercept means in context |

## Worked examples

### Example 1: equation from two points (3 marks)

Find the equation of the line through $(1,2)$ and $(5,10)$.

**Solution:**

1. Gradient $m=\frac{10-2}{5-1}=\frac{8}{4}=2$. (M1)
2. Use $y-y_1=m(x-x_1)$ with $(1,2)$: $y-2=2(x-1)$. (A1)
3. $y-2=2x-2$, so $y=2x$. (A1)

Check: $x=5$ gives $y=10$. Correct.

### Example 2: perpendicular line (4 marks)

Find the equation of the line through $(2,-1)$ perpendicular to $3x+4y=5$, in the form $ax+by+c=0$ with integers $a,b,c$.

**Solution:**

1. Rearrange $3x+4y=5$: $4y=-3x+5$, so $y=-\frac34x+\frac54$. Gradient $m_1=-\frac34$. (M1)
2. Perpendicular gradient: solve $m_1m_2=-1$, so $m_2=\frac{4}{3}$ (negative reciprocal). (M1)
3. Substitute into $y-y_1=m(x-x_1)$: $y-(-1)=\frac43(x-2)$. (M1)
4. $3(y+1)=4(x-2)$, so $3y+3=4x-8$ and $4x-3y-11=0$. (A1)

Check: $(2,-1)$ gives $8+3-11=0$. Gradients: $-\frac34\times\frac43=-1$. Correct.

### Example 3: parallel line (3 marks)

Find the equation of the line through $(3,5)$ parallel to $2x-5y=10$, in the form $ax+by+c=0$.

**Solution:**

1. Rearrange: $5y=2x-10$, so $y=\frac25x-2$. Gradient $m=\frac25$. (M1)
2. Parallel means the same gradient: $m=\frac25$. (M1)
3. $y-5=\frac25(x-3)$, so $5y-25=2x-6$, giving $2x-5y+19=0$. (A1)

Check: $(3,5)$ gives $6-25+19=0$. Correct.

### Example 4: straight-line model (4 marks)

A plumber charges a fixed call-out fee plus an hourly rate. The charge is £45 for 0 hours and £125 for 2.5 hours. Write a linear model for the charge $C$ in pounds after $t$ hours, and state what the gradient and intercept mean.

**Solution:**

1. Model $C=mt+45$, since the charge is £45 when $t=0$. (M1)
2. Gradient $m=\frac{125-45}{2.5-0}=\frac{80}{2.5}=32$. (A1)
3. Model: $C=32t+45$. (A1)
4. Gradient 32 means £32 per hour; intercept 45 means the fixed call-out fee of £45. (A1)

## Exam technique and mark-scheme wording

- "Find the equation" needs an equation, not just a gradient. If the question says "in the form $ax+by+c=0$" or "with integer coefficients", finish in that form or lose the final accuracy mark.
- Method marks (M1) come from using $m=\frac{y_2-y_1}{x_2-x_1}$, using $y-y_1=m(x-x_1)$, or using $m_1m_2=-1$. Accuracy marks (A1) come from the correct gradient and the correct final equation.
- For a perpendicular line, write the relation you used: "perpendicular, so $m_2=-\frac{1}{m_1}$". This makes the method clear.
- When a question gives an equation such as $3x+4y=5$, do not guess the gradient. Rearrange to $y=mx+c$ first, or read it as $m=-\frac{\text{coefficient of }x}{\text{coefficient of }y}$.
- "Interpret" questions need words, units and context: "the gradient is 32, which is £32 per hour" earns the reasoning mark. A bare number does not.
- If a line passes through two points, you may find the gradient first and then use either point. Do not use $(0,0)$ unless it lies on the line.

## Common examiner mistakes

1. Using one point twice in the gradient formula, for example $\frac{y_2-y_1}{x_2-x_1}$ with the same point in both brackets, giving $0$.
2. Forgetting to change the sign when finding a perpendicular gradient: $\frac32$ is not the negative reciprocal of $\frac23$; $-\frac32$ is.
3. Using $m_1m_2=-1$ for parallel lines. Parallel lines have $m_1=m_2$.
4. Giving the gradient as the answer when the question asks for an equation of the line.
5. Losing a minus sign when expanding $y-y_1=m(x-x_1)$, especially with $y-(-1)=y+1$.
6. Treating a vertical line as having gradient $0$. A vertical line has undefined gradient; a horizontal line has gradient $0$.
7. Not interpreting gradient and intercept in context with units in a modelling question.
8. Leaving the equation as $y-2=2(x-1)$ when a particular form was requested.

## Self-check quiz

1. Find the gradient of the line through $(2,1)$ and $(6,9)$.
2. Find the equation of the line with gradient $3$ through $(1,4)$, in the form $y=mx+c$.
3. Find the gradient of a line perpendicular to a line of gradient $\frac{2}{5}$.
4. Find the equation of the line through $(4,-2)$ parallel to $y=2x+1$, in the form $y=mx+c$.
5. Find the equation of the vertical line through $(3,7)$ and the equation of the horizontal line through $(3,7)$.
6. Find the midpoint of the line segment joining $(1,3)$ and $(7,-5)$.
7. The line $L$ has equation $4x+3y-12=0$. Find its gradient and its $y$-intercept.
8. A car's distance $d$ (km) after $t$ hours is modelled by $d=60t+15$. State the gradient with units and what the intercept means.

```youtube
id: WKFovATgmMg
title: A-Level Maths: C1-11 [Coordinate Geometry: Parallel and Perpendicular Lines]
channel: TLMaths
```

```youtube
id: mFkhdtN0csU
title: A-Level Maths: C1-13 [Coordinate Geometry: Find a Parallel & Perpendicular Line]
channel: TLMaths
```

## Self-check answers

1. $m=\frac{9-1}{6-2}=\frac84=2$. (2 marks)
2. $y-4=3(x-1)$, so $y=3x+1$. (2 marks)
3. Negative reciprocal: $-\frac52$. (1 mark)
4. Parallel gradient $2$: $y-(-2)=2(x-4)$, so $y=2x-10$. (2 marks)
5. Vertical: $x=3$. Horizontal: $y=7$. (2 marks)
6. Midpoint $=\left(\frac{1+7}{2},\frac{3+(-5)}{2}\right)=(4,-1)$. (2 marks)
7. $3y=-4x+12$, so $y=-\frac43x+4$: gradient $-\frac43$, $y$-intercept $4$. (3 marks)
8. Gradient $60$ km per hour: the car travels $60$ km each hour. The intercept $15$ means the car starts $15$ km from its destination at $t=0$ (its initial distance). (2 marks)
