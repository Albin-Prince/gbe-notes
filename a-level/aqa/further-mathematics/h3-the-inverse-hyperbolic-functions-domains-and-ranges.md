**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, H3.

## What you need to know

The **inverse hyperbolic functions** answer the question "which hyperbola value gives this number?". We write them $\operatorname{arsinh}x$, $\operatorname{arcosh}x$ and $\operatorname{artanh}x$ (also printed $\sinh^{-1}x$, $\cosh^{-1}x$, $\tanh^{-1}x$). In this note you learn what they mean, how to sketch them, their domains and ranges, how to find exact values and how to differentiate them. The logarithmic forms of these functions are taught in the next note (H4).

**Analogy:** reversing a one-way road is only safe if no two addresses share the same number. The function $\sinh$ gives a different output to every input, so you can reverse it on its whole domain. The function $\cosh$ gives the same output for $x$ and $-x$ (like odd and even house numbers on a long straight road), so you must first agree to use only the right-hand side $x\ge0$ before you can reverse it.

### 1. What an inverse function is

A function $f$ has an inverse $f^{-1}$ if each output comes from only one input (the function is **one-to-one**). The inverse undoes $f$: $f^{-1}(f(x))=x$ and $f(f^{-1}(x))=x$. Two rules help:

1. The domain of $f^{-1}$ is the range of $f$.
2. The range of $f^{-1}$ is the domain of $f$.
3. The graph of $y=f^{-1}(x)$ is the reflection of the graph of $y=f(x)$ in the line $y=x$.

### 2. The three inverse hyperbolic functions

Recall the definitions: $\sinh x=\frac{e^x-e^{-x}}{2}$, $\cosh x=\frac{e^x+e^{-x}}{2}$, $\tanh x=\frac{\sinh x}{\cosh x}$.

| Function | Restriction needed | Inverse | Domain of inverse | Range of inverse |
| --- | --- | --- | --- | --- |
| $y=\sinh x$ | none: strictly increasing on $\mathbb{R}$ | $\operatorname{arsinh}x$ | all real $x$ | all real $y$ |
| $y=\cosh x$ | $x\ge0$ only, since $\cosh(-x)=\cosh x$ | $\operatorname{arcosh}x$ | $x\ge1$ | $y\ge0$ |
| $y=\tanh x$ | none: strictly increasing, $-1<y<1$ | $\operatorname{artanh}x$ | $-1<x<1$ | all real $y$ |

Why each one works:

1. **$\sinh$:** it is strictly increasing and its range is $\mathbb{R}$, so $\operatorname{arsinh}$ exists for all real $x$.
2. **$\cosh$:** it is even, so we restrict it to $x\ge0$, where it increases from $\cosh0=1$ upwards. Hence $\operatorname{arcosh}$ takes $x\ge1$ and gives $y\ge0$ only.
3. **$\tanh$:** it increases from $-1$ (as $x\to-\infty$) to $1$ (as $x\to+\infty$), so $\operatorname{artanh}$ takes $-1<x<1$ and returns any real number.

### 3. Graphs and properties

- $y=\operatorname{arsinh}x$: passes through $(0,0)$, increasing, odd: $\operatorname{arsinh}(-x)=-\operatorname{arsinh}x$. It has no asymptotes.
- $y=\operatorname{arcosh}x$: starts at $(1,0)$, increasing, never negative. It is not odd or even.
- $y=\operatorname{artanh}x$: passes through $(0,0)$, increasing, odd. It has vertical asymptotes at $x=-1$ and $x=1$ because $\tanh x\to\pm1$ as $x\to\pm\infty$.

### 4. Finding exact values from the definitions

To evaluate $\operatorname{arsinh}c$ or $\operatorname{arcosh}c$, first write the statement as $\sinh y=c$ or $\cosh y=c$, then use the exponential definition.

1. Write $\sinh y=\frac{e^y-e^{-y}}{2}=c$ and let $u=e^y$ (so $u>0$ and $e^{-y}=\frac1u$).
2. Multiply by $2u$: $u^2-2cu-1=0$.
3. Solve: $u=c\pm\sqrt{c^2+1}$. Since $\sqrt{c^2+1}>|c|$, the minus root is negative and is rejected, so $u=c+\sqrt{c^2+1}$.
4. Then $y=\ln\left(c+\sqrt{c^2+1}\right)$. This is the logarithmic form of $\operatorname{arsinh}c$.

For $\cosh y=c$ with $c\ge1$, the same method gives $u^2-2cu+1=0$, so $u=c\pm\sqrt{c^2-1}$. We need $u=e^y\ge1$ (because $y\ge0$), so we take the plus sign: $y=\ln\left(c+\sqrt{c^2-1}\right)$.

For $\tanh y=c$ with $|c|<1$, use $\tanh y=\frac{e^{2y}-1}{e^{2y}+1}=c$. Then $e^{2y}=\frac{1+c}{1-c}$ and $y=\frac12\ln\frac{1+c}{1-c}$ (see note H4 for the full derivation).

### 5. Domains of composite expressions

Always ask "is the input allowed?" before you write an answer.

1. $\operatorname{arcosh}(g(x))$ needs $g(x)\ge1$.
2. $\operatorname{artanh}(g(x))$ needs $-1<g(x)<1$.
3. $\operatorname{arsinh}(g(x))$ needs only that $g$ is defined, because $\operatorname{arsinh}$ accepts every real number.

For example, $\operatorname{arcosh}(2x-3)$ needs $2x-3\ge1$, that is $x\ge2$. And $\operatorname{artanh}(1-x)$ needs $\lvert1-x\rvert<1$, that is $0<x<2$.

### 6. Derivatives of the inverse hyperbolic functions

Use the **inverse function rule**: if $y=f^{-1}(x)$ then $\frac{dy}{dx}=\frac{1}{dx/dy}$.

1. **$\operatorname{arsinh}x$:** let $x=\sinh y$. Then $\frac{dx}{dy}=\cosh y$. Using $\cosh^2y-\sinh^2y=1$ and $\cosh y\ge1>0$, $\cosh y=\sqrt{1+x^2}$. So
$$\frac{d}{dx}\left(\operatorname{arsinh}x\right)=\frac{1}{\sqrt{1+x^2}}.$$
2. **$\operatorname{arcosh}x$:** let $x=\cosh y$ with $y\ge0$. Then $\frac{dx}{dy}=\sinh y\ge0$, and $\sinh y=\sqrt{x^2-1}$. So
$$\frac{d}{dx}\left(\operatorname{arcosh}x\right)=\frac{1}{\sqrt{x^2-1}}\qquad(x>1).$$
3. **$\operatorname{artanh}x$:** let $x=\tanh y$. Then $\frac{dx}{dy}=\operatorname{sech}^2y=1-\tanh^2y=1-x^2$. So
$$\frac{d}{dx}\left(\operatorname{artanh}x\right)=\frac{1}{1-x^2}\qquad(-1<x<1).$$

With the chain rule (using $u$ for a function of $x$):

$$\frac{d}{dx}\operatorname{arsinh}u=\frac{u'}{\sqrt{1+u^2}},\qquad \frac{d}{dx}\operatorname{arcosh}u=\frac{u'}{\sqrt{u^2-1}},\qquad \frac{d}{dx}\operatorname{artanh}u=\frac{u'}{1-u^2}.$$

## Key terms

| Term | Meaning |
| --- | --- |
| One-to-one function | Each output comes from exactly one input, so the function can be reversed |
| Inverse function $f^{-1}$ | The function that undoes $f$: $f^{-1}(f(x))=x$ |
| $\operatorname{arsinh}x$ | The number $y$ with $\sinh y=x$; defined for all real $x$ |
| $\operatorname{arcosh}x$ | The number $y\ge0$ with $\cosh y=x$; defined for $x\ge1$ |
| $\operatorname{artanh}x$ | The number $y$ with $\tanh y=x$; defined for $-1<x<1$ |
| Domain | The set of inputs a function accepts |
| Range | The set of outputs a function produces |
| Restriction | Cutting a function down to part of its domain so it becomes one-to-one |
| Odd function | $f(-x)=-f(x)$: $\operatorname{arsinh}$ and $\operatorname{artanh}$ are odd |
| Reflection in $y=x$ | How the graph of an inverse function is drawn from the original |
| Asymptote | A line the graph approaches but never meets; $\operatorname{artanh}$ has $x=\pm1$ |
| Inverse function rule | $\frac{dy}{dx}=\frac{1}{dx/dy}$ for the inverse of $y=f(x)$ |
| Chain rule | $\frac{d}{dx}f(u)=\frac{df}{du}\cdot\frac{du}{dx}$ |
| $\operatorname{sech}x$ | $1/\cosh x$; used in the derivative of $\operatorname{artanh}x$ |

## Worked examples

### Example 1: exact value (4 marks)

Find the exact value of $\operatorname{arsinh}\frac34$.

1. Let $y=\operatorname{arsinh}\frac34$, so $\sinh y=\frac34$. Using $\sinh y=\frac{e^y-e^{-y}}{2}$ and writing $u=e^y>0$: $\frac{u-\frac1u}{2}=\frac34$ (M1).
2. Multiply by $2u$: $2u^2-3u-2=0$ (M1).
3. Factorise: $(2u+1)(u-2)=0$, so $u=2$ or $u=-\frac12$. The second is negative and $u=e^y>0$, so $u=2$ only (A1).
4. Hence $y=\ln2$, that is $\operatorname{arsinh}\frac34=\ln2$ (A1).

### Example 2: domains and ranges (6 marks)

State the largest possible domain and the corresponding range for (a) $f(x)=\operatorname{arcosh}(2x-3)$ and (b) $g(x)=\operatorname{artanh}(1-x)$.

1. (a) $\operatorname{arcosh}$ needs its input to be at least $1$: $2x-3\ge1$ (M1).
2. Solve: $x\ge2$, and the range of $\operatorname{arcosh}$ is $y\ge0$ (A1, A1).
3. (b) $\operatorname{artanh}$ needs its input strictly between $-1$ and $1$: $-1<1-x<1$ (M1).
4. Solve: subtract $1$: $-2<-x<0$, multiply by $-1$ and reverse the inequalities: $0<x<2$ (A1).
5. The range of $\operatorname{artanh}$ is all real numbers (A1).

### Example 3: solving an equation (5 marks)

Solve $\operatorname{arsinh}x=\operatorname{arcosh}(2x)$.

1. The right side needs $2x\ge1$, so $x\ge\frac12$ (B1).
2. Take $\sinh$ of both sides. Since $\sinh(\operatorname{arcosh}u)=\sqrt{u^2-1}$ for $u\ge1$, this gives $\sqrt{(2x)^2-1}=x$ (M1).
3. Square both sides: $4x^2-1=x^2$ (M1).
4. Solve: $3x^2=1$, so $x=\frac{1}{\sqrt3}$ (positive because $x\ge\frac12$) (A1).
5. Check: $\frac{1}{\sqrt3}\approx0.577\ge\frac12$, so the solution is valid (A1).

### Example 4: differentiating (5 marks)

Differentiate (a) $y=\operatorname{arsinh}(3x)$ and (b) $y=\operatorname{artanh}\frac{x}{2}$.

1. (a) Use $u=3x$, $u'=3$: $y'=\frac{3}{\sqrt{1+(3x)^2}}=\frac{3}{\sqrt{1+9x^2}}$ (M1, A1).
2. (b) Use $u=\frac x2$, $u'=\frac12$: $y'=\frac{\frac12}{1-\left(\frac x2\right)^2}$ (M1).
3. Simplify: $\frac{\frac12}{1-\frac{x^2}{4}}=\frac12\cdot\frac{4}{4-x^2}=\frac{2}{4-x^2}$, valid for $-2<x<2$ (A1, A1).

## Exam technique and mark-scheme wording

- "**Write down the domain and range**": one mark each. Use set notation or words: $x\ge1$ and $y\ge0$ for $\operatorname{arcosh}$. Do not write "all real numbers" for $\operatorname{arcosh}$.
- "**Find the exact value**": show the step $\sinh y=\dots$ and the quadratic in $u=e^y$. The M1 is for the exponential definition, the A1 for the correct root and the final logarithm. Leaving a decimal loses the exact-value mark.
- "**Show that** $\operatorname{arsinh}x=\ln(x+\sqrt{x^2+1})$": you must solve the quadratic and reject the negative root. Just quoting the result earns no marks.
- "**Differentiate**": the M1 is for the correct structure (square root on the bottom for $\operatorname{arsinh}$ and $\operatorname{arcosh}$, $1-u^2$ with no root for $\operatorname{artanh}$); the A1 is for multiplying by $u'$ and simplifying.
- If a question says "**state the largest domain**", give the inequality only, not the justification, unless it also says "justify".
- For an equation like $\operatorname{arsinh}x=\operatorname{arcosh}(2x)$, always check the final answer against the domain of every inverse function used. An answer outside the domain earns no marks even if the algebra is right.
- AO2 reasoning: questions often ask you to explain why $\cosh$ must be restricted before its inverse is formed. Say "$\cosh$ is not one-to-one on $\mathbb{R}$, so we restrict to $x\ge0$".
- Do not confuse $\sinh^{-1}x$ with $\frac{1}{\sinh x}$; write $\operatorname{arsinh}x$ to avoid the mark-scheme rejecting an answer read as a reciprocal.

## Common examiner mistakes

1. **Giving the domain of $\operatorname{arcosh}x$ as all real $x$.** It is $x\ge1$, because $\cosh x\ge1$.
2. **Allowing negative outputs for $\operatorname{arcosh}$.** By definition $\operatorname{arcosh}x\ge0$; the negative partner is $-\operatorname{arcosh}x$ and is not part of the principal inverse.
3. **Writing $\operatorname{artanh}$ for $x>1$.** It is only defined for $-1<x<1$.
4. **Giving the wrong power in the derivative of $\operatorname{arsinh}$:** it is $\frac{1}{\sqrt{1+x^2}}$ with a plus sign inside the root, not $\frac{1}{\sqrt{x^2-1}}$.
5. **Forgetting the chain-rule factor:** $\frac{d}{dx}\operatorname{arsinh}(3x)$ is $\frac{3}{\sqrt{1+9x^2}}$, not $\frac{1}{\sqrt{1+9x^2}}$.
6. **Keeping the negative root** of $u^2-2cu-1=0$ for $\operatorname{arsinh}c$. Since $u=e^y>0$, only $u=c+\sqrt{c^2+1}$ is allowed.
7. **Using $\frac{1}{\sinh x}$** when an answer asks for $\sinh^{-1}$ in the inverse sense. Write $\operatorname{arsinh}$.
8. **Missing the domain check** when solving an inverse-hyperbolic equation: reject any root that makes an $\operatorname{arcosh}$ input below $1$ or an $\operatorname{artanh}$ input outside $(-1,1)$.

## Self-check quiz

1. State the domain and range of $\operatorname{arcosh}x$.
2. Evaluate $\operatorname{arsinh}0+\operatorname{arcosh}1$.
3. Find the exact value of $\operatorname{arsinh}\frac{5}{12}$.
4. Find the exact value of $\operatorname{arcosh}\frac54$.
5. State the largest domain on which $g(x)=\operatorname{artanh}(3x)$ is defined.
6. Solve $\sinh x=1$, giving $x$ in exact logarithmic form.
7. Differentiate $y=\operatorname{arcosh}(2x)$ for $x>\frac12$.
8. Solve $\operatorname{arsinh}x=\ln3$.

```youtube
id: ocPYGAwLK20
title: A-Level Further Maths H3-01 Hyperbolic Inverse: Sketching y=arsinh(x)
channel: TLMaths
```

```youtube
id: p2VJBVIVsn8
title: A-Level Further Maths H3-02 Hyperbolic Inverse: Sketching y=arcosh(x)
channel: TLMaths
```

## Self-check answers

1. Domain $x\ge1$; range $y\ge0$ (B1, B1).
2. $\operatorname{arsinh}0=0$ and $\operatorname{arcosh}1=0$, so the sum is $0$ (B1, B1).
3. Let $u=e^y$: $u-\frac1u=\frac56$ (M1), so $6u^2-5u-6=0$ (M1), $(3u+2)(2u-3)=0$, so $u=\frac32$ (A1) and $y=\ln\frac32$ (A1).
4. Let $u=e^y$ with $u\ge1$: $u+\frac1u=\frac52$ (M1), so $2u^2-5u+2=0$ (M1), $(2u-1)(u-2)=0$, so $u=2$ (A1) and $y=\ln2$ (A1).
5. $\lvert3x\rvert<1$ (M1), so $-\frac13<x<\frac13$ (A1).
6. $u-\frac1u=2$ (M1), $u^2-2u-1=0$ (M1), $u=1+\sqrt2$ since $u>0$ (A1), so $x=\ln(1+\sqrt2)$ (A1).
7. $u=2x$, $u'=2$: $y'=\frac{2}{\sqrt{(2x)^2-1}}=\frac{2}{\sqrt{4x^2-1}}$ (M1, A1).
8. $x=\sinh(\ln3)=\frac{3-\frac13}{2}$ (M1) $=\frac{\frac83}{2}=\frac43$ (A1).
