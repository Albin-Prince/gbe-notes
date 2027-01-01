**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, H6.

## What you need to know

**Analogy:** Hyperbolic identities are the trigonometric identities with the signs flipped wherever a product of two $\sinh$ terms appears. Think of $\sinh$ as the "sign-flipping" twin: it obeys the same rules as $\sin$ except that whenever two $\sinh$ factors meet, the sign changes. That single fact explains $\cosh^2x-\sinh^2x=1$ and every formula in this note.

### 1. The three Pythagorean-type identities

From the definitions $\sinh x=\dfrac{e^x-e^{-x}}2$ and $\cosh x=\dfrac{e^x+e^{-x}}2$:

$$\cosh^2x-\sinh^2x=\frac{(e^x+e^{-x})^2-(e^x-e^{-x})^2}{4}=\frac{4e^x e^{-x}}{4}=1.$$

This is the fundamental identity. Divide it by $\cosh^2x$ (which is never zero) and use $\operatorname{sech}x=\frac{1}{\cosh x}$, $\tanh x=\frac{\sinh x}{\cosh x}$:

$$1-\tanh^2x=\operatorname{sech}^2x.$$

Divide the fundamental identity by $\sinh^2x$ (valid for $x\ne0$) and use $\operatorname{cosech}x=\frac{1}{\sinh x}$, $\coth x=\frac{\cosh x}{\sinh x}$:

$$\coth^2x-1=\operatorname{cosech}^2x.$$

Compare with the trigonometric versions: $\cos^2+\sin^2=1$, $1+\tan^2=\sec^2$, $\cot^2+1=\operatorname{cosec}^2$. In each hyperbolic version the sign between the squared terms is reversed.

### 2. Addition identities

Expanding the right-hand sides with the definitions gives, for all real $x$ and $y$:

$$\sinh(x+y)=\sinh x\cosh y+\cosh x\sinh y,$$

$$\sinh(x-y)=\sinh x\cosh y-\cosh x\sinh y,$$

$$\cosh(x+y)=\cosh x\cosh y+\sinh x\sinh y,$$

$$\cosh(x-y)=\cosh x\cosh y-\sinh x\sinh y,$$

$$\tanh(x+y)=\frac{\tanh x+\tanh y}{1+\tanh x\tanh y},\qquad \tanh(x-y)=\frac{\tanh x-\tanh y}{1-\tanh x\tanh y}.$$

Sign pattern to remember: $\cosh$ keeps the same sign on both sides ($+$ with $+$, $-$ with $-$); $\sinh$ has a swapped sign on the right ($+$ with mixed signs, $-$ with mixed signs). The $\tanh$ formula has a plus on the bottom for the plus version, again opposite to the trigonometric formula.

### 3. Double-angle identities

Put $y=x$ in the addition identities:

$$\sinh 2x=2\sinh x\cosh x,$$

$$\cosh 2x=\cosh^2x+\sinh^2x=2\cosh^2x-1=1+2\sinh^2x,$$

$$\tanh 2x=\frac{2\tanh x}{1+\tanh^2x}.$$

The three forms of $\cosh 2x$ come from replacing $\sinh^2x=\cosh^2x-1$ or $\cosh^2x=1+\sinh^2x$. Choose the form that turns the equation into a quadratic in the function you already have.

### 4. Reducing equations to one hyperbolic function

1. Look at the functions present. If both $\sinh$ and $\cosh$ appear, use $\cosh^2x=1+\sinh^2x$ or $\sinh^2x=\cosh^2x-1$ to keep only one of them.
2. If second arguments appear (for example $2x$), replace them with the double-angle identity so every term has the same argument.
3. Solve the resulting quadratic in $\sinh x$, $\cosh x$ or $\tanh x$.
4. Reject impossible roots using the ranges: $\cosh x\ge1$ always, $\sinh x$ takes every real value, $\lvert\tanh x\rvert<1$, $0<\operatorname{sech}x\le1$.
5. Finish with the inverse hyperbolic function, or with a log form.

### 5. Range and graph facts you must use when solving

| Function | Domain | Range |
| --- | --- | --- |
| $\sinh x$ | all real $x$ | all real $y$ |
| $\cosh x$ | all real $x$ | $y\ge1$ |
| $\tanh x$ | all real $x$ | $-1<y<1$ |
| $\operatorname{sech}x$ | all real $x$ | $0<y\le1$ |
| $\operatorname{cosech}x$ | $x\ne0$ | $y\ne0$ |
| $\coth x$ | $x\ne0$ | $\lvert y\rvert>1$ |

## Key terms

| Term | Meaning |
| --- | --- |
| $\cosh x$ | Even function, $(e^x+e^{-x})/2$, with minimum value $1$ at $x=0$ |
| $\sinh x$ | Odd function, $(e^x-e^{-x})/2$, defined for all real $x$ |
| $\tanh x$ | $\sinh x/\cosh x$, taking values between $-1$ and $1$ |
| $\operatorname{sech}x$ | $1/\cosh x$, taking values in $(0,1]$ |
| $\operatorname{cosech}x$ | $1/\sinh x$, undefined at $x=0$ |
| $\coth x$ | $\cosh x/\sinh x$, undefined at $x=0$ |
| Fundamental identity | $\cosh^2x-\sinh^2x=1$ |
| Addition identity | A formula for $\sinh(x\pm y)$, $\cosh(x\pm y)$ or $\tanh(x\pm y)$ |
| Double-angle identity | The addition identity with $y=x$ |
| Even function | $f(-x)=f(x)$, as for $\cosh x$ and $\operatorname{sech}x$ |
| Odd function | $f(-x)=-f(x)$, as for $\sinh x$ and $\tanh x$ |
| Range | The set of output values a function can take |

## Worked examples

### Example 1: solve an equation using the identity (5 marks)

Solve $2\sinh^2x+5\cosh x=5$.

1. Replace $\sinh^2x=\cosh^2x-1$: $2\cosh^2x-2+5\cosh x=5$ (M1).
2. Rearrange: $2\cosh^2x+5\cosh x-7=0$ (M1).
3. Factorise: $(2\cosh x+7)(\cosh x-1)=0$ (M1).
4. So $\cosh x=-\frac72$ or $\cosh x=1$. Since $\cosh x\ge1$, reject $\cosh x=-\frac72$ (A1).
5. $\cosh x=1$ gives $x=0$ (only solution, because $\cosh$ is even and equals $1$ only at $0$). (A1)

### Example 2: prove a double-angle identity (3 marks)

Prove that $\cosh 2x=1+2\sinh^2x$.

1. Use $\cosh(x+y)=\cosh x\cosh y+\sinh x\sinh y$ with $y=x$: $\cosh 2x=\cosh^2x+\sinh^2x$ (M1).
2. Use $\cosh^2x=1+\sinh^2x$ (A1).
3. Substituting: $\cosh 2x=1+\sinh^2x+\sinh^2x=1+2\sinh^2x$, as required (A1).

### Example 3: use the addition formula (4 marks)

Given $\sinh x=\frac34$ and $\cosh y=2$ with $y>0$, find $\sinh(x+y)$.

1. $\cosh x=\sqrt{1+\sinh^2x}=\sqrt{1+\frac{9}{16}}=\frac54$ (M1).
2. $\sinh y=\sqrt{\cosh^2y-1}=\sqrt{4-1}=\sqrt3$ (M1).
3. $\sinh(x+y)=\sinh x\cosh y+\cosh x\sinh y=\frac34\cdot2+\frac54\sqrt3$ (M1).
4. $=\frac32+\frac{5\sqrt3}{4}=\frac{6+5\sqrt3}{4}$ (A1).

### Example 4: solve with $\tanh$ (4 marks)

Solve $\tanh x=\frac13$, and then find $\tanh 2x$.

1. $\operatorname{artanh}\frac13=\frac12\ln\frac{1+1/3}{1-1/3}=\frac12\ln\frac{4/3}{2/3}=\frac12\ln 2$ (M1, A1).
2. $\tanh 2x=\frac{2\tanh x}{1+\tanh^2x}=\frac{2/3}{1+1/9}=\frac{2/3}{10/9}=\frac35$ (M1, A1).

## Exam technique and mark-scheme wording

- "Prove that" identities: start from one side (usually the more complicated one) and show every step to the other side. Mark schemes give one mark for using a correct identity and one for completing the algebra.
- "Hence" means use the previous result; "hence or otherwise" allows any method.
- For equation questions, the marks are usually: substituting an identity (M1), forming and solving the quadratic (M1, A1), rejecting a root using the range (A1, often with a reason required), giving the final solution (A1).
- Write the rejection reason explicitly: "$\cosh x\ge1$, so $\cosh x=-\frac72$ has no real solution". "No" without the reason may not earn the mark.
- Give exact values in terms of $\ln$ unless the question asks for decimals. For example $x=\ln 2$ or $x=\operatorname{arsinh}\frac34=\ln 2$.
- When a question asks for the number of solutions, refer to the shape of the graph (even function, minimum at $0$, asymptotes for $\tanh$) and the range.

## Common examiner mistakes

1. **Writing $\cosh^2x+\sinh^2x=1$.** The correct identity is $\cosh^2x-\sinh^2x=1$. The trigonometric $\cos^2+\sin^2=1$ has the opposite sign.
2. **Using $\tanh 2x=\frac{2\tanh x}{1-\tanh^2x}$.** That is the trigonometric $\tan$ formula. For $\tanh$ the denominator is $1+\tanh^2x$.
3. **Forgetting that $\cosh x\ge1$.** Roots such as $\cosh x=-2$ or $\cosh x=0.5$ must be rejected with this reason.
4. **Writing $\sinh 2x=\sinh^2x+\cosh^2x$.** It is $2\sinh x\cosh x$. Only $\cosh 2x$ is the sum of squares.
5. **Missing solutions because $\cosh$ is even.** If $\cosh x=3$ then $x=\pm\operatorname{arcosh}3$, not only the positive value. For $\sinh x=k$ there is a single real solution.
6. **Wrong sign in $\tanh(x-y)$.** It is $\frac{\tanh x-\tanh y}{1-\tanh x\tanh y}$, with a minus on the bottom for the difference form; check with $y=0$: you must get $\tanh x$.
7. **Dropping the argument.** $\sinh^2x$ means $(\sinh x)^2$, not $\sinh(x^2)$. Write brackets when in doubt.
8. **Using $\operatorname{sech}$ or $\coth$ where the value is undefined.** $\operatorname{cosech}x$ and $\coth x$ are undefined at $x=0$; check the domain before including $x=0$ as a solution.

## Self-check quiz

1. State the identity linking $\cosh^2x$ and $\sinh^2x$, and derive the version with $\tanh^2x$.
2. Express $\cosh 2x$ in three different ways.
3. Solve $2\cosh^2x-5\sinh x-5=0$.
4. If $\sinh x=\frac43$ and $x>0$, find $\cosh x$ and $\tanh 2x$.
5. Prove that $\cosh 2x-\cosh^2x=\sinh^2x$.
6. Solve $\sinh x=2$, giving an exact value.
7. Simplify $\cosh(x+y)+\cosh(x-y)$.
8. Show that $\tanh x=\frac{e^{2x}-1}{e^{2x}+1}$ and use it to solve $\tanh x=\frac12$.

```youtube
id: bCjX5O0yDT0
title: AQA A-Level Further Maths H6-01 Hyperbolic Identities: Prove sinh(2x)=2sinh(x)cosh(x)
channel: TLMaths
```

```youtube
id: Fo5O3l2wiWs
title: AQA A-Level Further Maths H6-02 Hyperbolic Identities: Prove cosh(2x)=cosh²(x)+sinh²(x)
channel: TLMaths
```

## Self-check answers

1. $\cosh^2x-\sinh^2x=1$. Divide by $\cosh^2x$: $1-\tanh^2x=\operatorname{sech}^2x$. (2 marks)
2. $\cosh 2x=\cosh^2x+\sinh^2x=2\cosh^2x-1=1+2\sinh^2x$. (3 marks)
3. Use $\cosh^2x=1+\sinh^2x$: $2+2\sinh^2x-5\sinh x-5=0$, so $2\sinh^2x-5\sinh x-3=0$ (M1), i.e. $(2\sinh x+1)(\sinh x-3)=0$ (M1). So $\sinh x=-\frac12$ or $\sinh x=3$ (A1). Both are valid because $\sinh$ takes every real value: $x=\operatorname{arsinh}(-1/2)=-\ln\left(\frac12+\frac{\sqrt5}{2}\right)$ and $x=\operatorname{arsinh}3=\ln(3+\sqrt{10})$ (A1, A1).
4. $\cosh x=\sqrt{1+\frac{16}{9}}=\frac53$ (M1, A1). $\tanh x=\frac{4/3}{5/3}=\frac45$ (M1), so $\tanh 2x=\frac{2(4/5)}{1+16/25}=\frac{8/5}{41/25}=\frac{40}{41}$ (M1, A1).
5. Use $\cosh 2x=\cosh^2x+\sinh^2x$; subtract $\cosh^2x$: the result is $\sinh^2x$. (2 marks)
6. $x=\operatorname{arsinh}2=\ln(2+\sqrt5)$. (2 marks)
7. $\cosh(x+y)=\cosh x\cosh y+\sinh x\sinh y$ and $\cosh(x-y)=\cosh x\cosh y-\sinh x\sinh y$; adding gives $2\cosh x\cosh y$. (3 marks)
8. Write $\tanh x=\frac{e^x-e^{-x}}{e^x+e^{-x}}$ and multiply top and bottom by $e^x$: $\frac{e^{2x}-1}{e^{2x}+1}$ (M1, A1). Set this equal to $\frac12$: $2e^{2x}-2=e^{2x}+1$, so $e^{2x}=3$, $x=\frac12\ln 3$ (M1, A1).
