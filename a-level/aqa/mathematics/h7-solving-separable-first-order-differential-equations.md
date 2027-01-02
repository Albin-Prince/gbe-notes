**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, H7.

## What you need to know

**Analogy:** think of sorting laundry. You put all the socks into one pile and all the shirts into another before you wash each pile. Separating variables does the same: put every $y$ term with $dy$ and every $x$ term with $dx$, then integrate each pile on its own.

### 1. What a differential equation is

A **differential equation** is an equation that contains a derivative, such as $\frac{dy}{dx}$. It tells you how a quantity changes, not the quantity itself. For example, $\frac{dy}{dx}=2xy$ says that the gradient of the curve at each point is $2xy$.

The **order** of a differential equation is the highest derivative in it. $\frac{dy}{dx}=2xy$ is **first order** because the highest derivative is the first derivative.

A **solution** of a differential equation is a function $y$ that makes the equation true. Solving $\frac{dy}{dx}=2xy$ means finding every function $y(x)$ whose derivative obeys that rule.

### 2. What "separable" means

A first-order differential equation is **separable** if the right-hand side can be written as a product of a function of $x$ and a function of $y$:

$$\frac{dy}{dx}=f(x)\,g(y).$$

Examples that are separable: $\frac{dy}{dx}=2xy$ (here $f(x)=2x$, $g(y)=y$), $\frac{dy}{dx}=\frac{3x^2}{y+1}$ (here $f(x)=3x^2$, $g(y)=\frac{1}{y+1}$), and $\frac{dy}{dx}=y\cos x$.

Examples that are not separable: $\frac{dy}{dx}=x+y$ (you cannot write a sum as a single product) and $\frac{dy}{dx}=\sin(xy)$.

### 3. The method

1. Write the equation in the form $\frac{dy}{dx}=f(x)g(y)$.
2. Divide both sides by $g(y)$ (take care if $g(y)=0$) and multiply by $dx$. This gives $\frac{1}{g(y)}\,dy=f(x)\,dx$.
3. Integrate the left side with respect to $y$ and the right side with respect to $x$: $\int \frac{1}{g(y)}\,dy=\int f(x)\,dx$.
4. Add **one** constant of integration, $c$, on one side. Two constants would simply combine into one, so there is no need for two.
5. If you are given a condition such as $y=3$ when $x=0$, substitute it now to find $c$.
6. Make $y$ the subject if the question asks for an explicit solution. If not, leave the answer in **implicit form** and check the constant is found.

The method works because both sides are differentiated with respect to the same variable. In $\int \frac{1}{g(y)}\,dy$, the $dy$ tells you the variable of integration is $y$.

### 4. A first example, done slowly

Solve $\frac{dy}{dx}=2xy$ with $y=3$ when $x=0$.

1. Separate: $\frac{1}{y}\,dy=2x\,dx$.
2. Integrate: $\ln\lvert y\rvert=x^2+c$.
3. Substitute $x=0$, $y=3$: $\ln 3=c$.
4. So $\ln\lvert y\rvert=x^2+\ln 3$, which gives $\lvert y\rvert=\mathrm{e}^{x^2+\ln3}=3\mathrm{e}^{x^2}$.
5. Since $y=3>0$ at $x=0$, take the positive sign: $y=3\mathrm{e}^{x^2}$.
6. Check: $\frac{dy}{dx}=6x\mathrm{e}^{x^2}=2x(3\mathrm{e}^{x^2})=2xy$. Correct.

### 5. Rearranging after integrating

Sometimes the integrated equation gives $y$ directly; sometimes it is hidden. Useful rearrangements:

- $\ln\lvert y\rvert=F(x)+c$ gives $\lvert y\rvert=\mathrm{e}^{F(x)+c}=\mathrm{e}^{c}\,\mathrm{e}^{F(x)}$, so $y=A\mathrm{e}^{F(x)}$ where $A$ can be positive or negative. Find $A$ from the condition instead of writing $c$ again.
- $(y+k)^2=F(x)+c$: the condition decides which square root sign is right. For example if $y=0$ when $x=0$ and $k=1$, then $y+1=+1>0$, so take the positive root.
- If the equation has $\mathrm{e}^{y}$, take $\ln$ of both sides at the end.

### 6. Equations that need factorising first

Some equations are separable only after you take out a common factor:

$$\frac{dy}{dx}=xy+x=x(y+1),\qquad \frac{dy}{dx}=x\sin y+2x=x(\sin y+2).$$

When you see a sum on the right, try factorising before deciding it is not separable. A useful check is the product-to-sum algebra $y+xy'=y(1+x)$: a sum that shares a factor becomes a product.

### 7. What the answer means

A differential equation with no condition has a whole family of solutions, one for each constant $c$ (the **general solution**). A condition picks out one curve (the **particular solution**). Conditions are often written $y(0)=3$, meaning $y=3$ when $x=0$.

In modelling, the differential equation describes a rate, and the solution gives the quantity at time $t$. Always state what each variable and constant means and its units.

## Key terms

| Term | Meaning |
| --- | --- |
| Differential equation | An equation involving a derivative; it gives a rule for a rate of change. |
| First order | The highest derivative in the equation is the first derivative $\frac{dy}{dx}$. |
| Separable | The right-hand side can be written as $f(x)g(y)$, a product of a function of $x$ and a function of $y$. |
| General solution | The family of all solutions, containing an arbitrary constant $c$. |
| Particular solution | One solution found by using a given condition to fix the value of $c$. |
| Constant of integration | The constant $c$ added after integrating; only one is needed for a first-order equation. |
| Initial condition | A value such as $y(0)=3$ (or $y=3$ when $x=0$) used to find $c$. |
| Implicit form | The solution left as an equation linking $x$ and $y$, not written as $y=\ldots$. |
| Explicit form | The solution written with $y$ alone on one side. |
| Variable of integration | The variable named by $dy$ or $dx$ in an integral. |
| Modulus | The sign-free size $\lvert y\rvert$; it appears after integrating $\frac{1}{y}$. |
| Rate of change | How fast a quantity changes; the derivative $\frac{dy}{dt}$ is a rate. |
| Family of curves | The set of solution curves for different values of $c$. |

## Worked examples

### Example 1: separation with an exponential solution (5 marks)

Solve the differential equation $\frac{dy}{dx}=2xy$, given that $y=3$ when $x=0$.

Solution: Separate the variables: $\frac{1}{y}\,dy=2x\,dx$ (M1). Integrate both sides: $\ln\lvert y\rvert=x^2+c$ (M1 A1). Substitute $x=0$, $y=3$: $\ln 3=c$ (M1). Hence $\ln\lvert y\rvert=x^2+\ln 3$, so $\lvert y\rvert=3\mathrm{e}^{x^2}$, and since $y>0$ at $x=0$ we get $y=3\mathrm{e}^{x^2}$ (A1).

### Example 2: finding a square-root solution (5 marks)

Solve $\frac{dy}{dx}=\frac{3x^2}{y+1}$, given that $y(0)=0$. Give the answer in the form $y=\ldots$.

Solution: Multiply by $(y+1)$ and by $dx$: $(y+1)\,dy=3x^2\,dx$ (M1). Integrate: $\frac{(y+1)^2}{2}=x^3+c$ (M1 A1). Substitute $x=0$, $y=0$: $\frac12=c$ (M1). So $(y+1)^2=2x^3+1$. At $x=0$, $y+1=1>0$, so take the positive root: $y=\sqrt{2x^3+1}-1$ (A1).

### Example 3: factorising before separating (4 marks)

Solve $\frac{dy}{dx}=xy+x$, given that $y=1$ when $x=0$.

Solution: Factorise the right-hand side: $\frac{dy}{dx}=x(y+1)$ (B1). Separate: $\frac{1}{y+1}\,dy=x\,dx$ (M1). Integrate: $\ln\lvert y+1\rvert=\frac{x^2}{2}+c$. Substitute $x=0$, $y=1$: $\ln 2=c$. So $y+1=2\mathrm{e}^{x^2/2}$ and $y=2\mathrm{e}^{x^2/2}-1$ (A1 A1).

### Example 4: a trigonometric term (4 marks)

Solve $\frac{dy}{dx}=y\cos x$, given that $y=2$ when $x=0$.

Solution: Separate: $\frac{1}{y}\,dy=\cos x\,dx$ (M1). Integrate: $\ln\lvert y\rvert=\sin x+c$ (M1 A1). Substitute $x=0$, $y=2$: $\ln 2=c$, so $y=2\mathrm{e}^{\sin x}$ (A1). Check: $\frac{dy}{dx}=2\cos x\,\mathrm{e}^{\sin x}=y\cos x$.

## Exam technique and mark-scheme wording

- The first mark is almost always for **separating the variables** correctly. Write the separated line explicitly, such as $\frac{1}{y}\,dy=2x\,dx$, before integrating.
- The next marks are for the two integrals. If you write $\ln\lvert y\rvert$, the modulus earns credit; if you assume $y>0$, say so.
- Use **one** constant $c$ and place it on the right. Write "$\ln\lvert y\rvert=x^2+c$", not two constants.
- If a condition is given, substitute it into the integrated equation **before** rearranging for $y$. This is usually the easiest route to the constant.
- "Find the particular solution" means apply the condition. "Find the general solution" means leave the $c$ in.
- If the question says "give your answer in the form $y=\ldots$", you must rearrange and choose the correct sign of any square root. Look at the condition to decide the sign.
- For "show that" questions, do the reverse check: differentiate your answer and show it equals the original right-hand side.
- In context, finish with a sentence that says what the constant means, with units, for example "the initial mass is 3 kg".
- Do not write "the formula is in the formula booklet": for 7357 nothing is given in the exam, so recall the integrals of $\frac1y$, $\mathrm{e}^{x}$, $\sin x$ and $\cos x$.

## Common examiner mistakes

1. **Not separating before integrating.** Integrating $2xy$ with respect to $x$ while $y$ is still present is wrong. Separate first, then integrate.
2. **Two constants of integration.** Writing $\ln\lvert y\rvert+c_1=x^2+c_2$ wastes time. Use one constant.
3. **Forgetting the constant.** $\ln\lvert y\rvert=x^2$ with no $c$ gives only one curve of the family and loses marks for the general solution.
4. **Losing the modulus or choosing the wrong sign.** $\ln\lvert y\rvert=x^2+c$ gives $y=\pm A\mathrm{e}^{x^2}$. Use the condition to find the sign; do not drop it silently.
5. **Dividing by $g(y)=0$ without comment.** Dividing by $y$ assumes $y\ne0$. The constant solution $y=0$ also satisfies $\frac{dy}{dx}=2xy$ and should be mentioned if the question asks for all solutions.
6. **Not factorising a sum.** $\frac{dy}{dx}=xy+x$ is separable once written as $x(y+1)$; do not give up and call it non-separable.
7. **Substituting the condition at the wrong time.** Substitute into the integrated equation before making $y$ the subject, or the algebra becomes messy and errors creep in.
8. **Missing the units or the meaning of a constant in context.** A constant such as $A=3$ in $y=3\mathrm{e}^{kx}$ often has a meaning (initial value) and units.

## Self-check quiz

1. Write the differential equation $\frac{dy}{dx}=\frac{x}{y+1}$ in separated form.
2. Solve $\frac{dy}{dx}=2xy$, given that $y=1$ when $x=0$.
3. Solve $\frac{dy}{dx}=\frac{4x}{y+2}$, given that $y=0$ when $x=0$. Give $y$ explicitly.
4. Solve $\frac{dy}{dx}=y\cos x$, given that $y=2$ when $x=0$.
5. Solve $\frac{dy}{dx}=x(y+1)$, given that $y=1$ when $x=0$.
6. For the solution of $\frac{dy}{dx}=2xy$ with $y(0)=3$, find $y$ when $x=0.5$, to 3 significant figures.
7. Why does a first-order separable equation need only one constant of integration?
8. A quantity $y$ satisfies $\frac{dy}{dx}=ky$ with $y=5$ when $x=0$ and $y=15$ when $x=1$. Find the value of $y$ when $x=2$.

```youtube
id: 5DkjYCd95ms
title: A-Level Maths: H7-02 Differential Equations: The Method of Separation of Variables
channel: TLMaths
```

```youtube
id: nlvr3UyMiQ4
title: Solving a Differential Equation by separating the variables (1) : ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. $(y+1)\,dy=x\,dx$. (1 mark)
2. $\ln\lvert y\rvert=x^2+c$; $y(0)=1$ gives $c=0$; so $y=\mathrm{e}^{x^2}$. (3 marks)
3. $(y+2)\,dy=4x\,dx$ gives $\frac{(y+2)^2}{2}=2x^2+c$. At $x=0$, $y=0$: $\frac42=c$, so $c=2$. Then $(y+2)^2=4x^2+4$, and $y+2=2>0$ at $x=0$, so $y=\sqrt{4x^2+4}-2$ (or $2\sqrt{x^2+1}-2$). (4 marks)
4. $\ln\lvert y\rvert=\sin x+c$; $y(0)=2$ gives $c=\ln 2$; so $y=2\mathrm{e}^{\sin x}$. (3 marks)
5. $\frac{dy}{dx}=x(y+1)$ gives $\ln\lvert y+1\rvert=\frac{x^2}{2}+c$. At $x=0$, $y=1$: $c=\ln 2$. So $y+1=2\mathrm{e}^{x^2/2}$ and $y=2\mathrm{e}^{x^2/2}-1$. (4 marks)
6. $y=3\mathrm{e}^{0.5^2}=3\mathrm{e}^{0.25}=3\times1.2840=3.85$ (3 s.f.). (2 marks)
7. The two arbitrary constants from the two integrals differ only by a fixed number, so they combine into a single arbitrary constant $c$; one constant is enough to describe the whole family. (1 mark)
8. The solution is $y=5\mathrm{e}^{kx}$. From $y(1)=15$: $\mathrm{e}^k=3$, so $k=\ln 3$. Then $y(2)=5\mathrm{e}^{2\ln3}=5\times9=45$. (4 marks)
