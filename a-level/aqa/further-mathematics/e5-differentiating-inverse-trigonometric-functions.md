**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, E5.

## What you need to know

An **inverse trigonometric function** answers the question "which angle has this sine, cosine or tangent?". We write $\arcsin x$, $\arccos x$ and $\arctan x$ (also printed $\sin^{-1} x$, $\cos^{-1} x$, $\tan^{-1} x$). Last year you learned what these functions are and how to evaluate them. This note teaches how to **differentiate** them.

**Analogy:** a currency exchange booth gives two rates that are reciprocals of each other: if £1 buys €1.25, then €1 buys £0.80. Differentiating an inverse function works the same way. You first find the "forward" rate $\frac{dx}{dy}$ for $y=\arcsin x$ (that is, $x=\sin y$), then flip it over to get the rate you want, $\frac{dy}{dx}$.

### 1. What you already need

Recall the three functions, their domains and their ranges (radians throughout):

| Function | Domain | Range |
| --- | --- | --- |
| $y=\arcsin x$ | $-1\le x\le 1$ | $-\frac{\pi}{2}\le y\le\frac{\pi}{2}$ |
| $y=\arccos x$ | $-1\le x\le 1$ | $0\le y\le\pi$ |
| $y=\arctan x$ | all real $x$ | $-\frac{\pi}{2}<y<\frac{\pi}{2}$ |

Also recall the identity $\cos^2 y+\sin^2 y=1$, which gives $\cos y=\pm\sqrt{1-\sin^2 y}$. On the range of $\arcsin$, $\cos y\ge 0$, so $\cos y=+\sqrt{1-\sin^2 y}$.

### 2. The inverse function rule

If $y=f^{-1}(x)$ and the derivative $f'(y)$ is not zero, then

$$\frac{dy}{dx}=\frac{1}{\frac{dx}{dy}}.$$

In words: differentiate the relation with respect to $y$, then take the reciprocal. This is the same rule that gave $\frac{d}{dx}(\ln x)=\frac{1}{x}$ from $x=e^y$.

### 3. Deriving $\frac{d}{dx}(\arcsin x)$

1. Let $y=\arcsin x$, so $x=\sin y$ with $-\frac{\pi}{2}\le y\le\frac{\pi}{2}$.
2. Differentiate with respect to $y$: $\frac{dx}{dy}=\cos y$.
3. Flip it: $\frac{dy}{dx}=\frac{1}{\cos y}$.
4. Replace $\cos y$ by $\sqrt{1-\sin^2 y}=\sqrt{1-x^2}$.
5. Since $\cos y>0$ inside the interval, there is no $\pm$ sign:

$$\frac{d}{dx}(\arcsin x)=\frac{1}{\sqrt{1-x^2}},\qquad -1<x<1.$$

### 4. Deriving $\frac{d}{dx}(\arccos x)$

1. Let $y=\arccos x$, so $x=\cos y$ with $0\le y\le\pi$.
2. Differentiate: $\frac{dx}{dy}=-\sin y$.
3. Flip it: $\frac{dy}{dx}=-\frac{1}{\sin y}$.
4. On $0\le y\le\pi$, $\sin y\ge 0$, so $\sin y=\sqrt{1-\cos^2 y}=\sqrt{1-x^2}$:

$$\frac{d}{dx}(\arccos x)=-\frac{1}{\sqrt{1-x^2}},\qquad -1<x<1.$$

Notice this is the negative of the $\arcsin$ derivative. Their sum $\arcsin x+\arccos x=\frac{\pi}{2}$ is a constant, and constants differentiate to zero.

### 5. Deriving $\frac{d}{dx}(\arctan x)$

1. Let $y=\arctan x$, so $x=\tan y$ with $-\frac{\pi}{2}<y<\frac{\pi}{2}$.
2. Differentiate: $\frac{dx}{dy}=\sec^2 y$.
3. Flip it: $\frac{dy}{dx}=\frac{1}{\sec^2 y}$.
4. Use $\sec^2 y=1+\tan^2 y=1+x^2$:

$$\frac{d}{dx}(\arctan x)=\frac{1}{1+x^2},\qquad x\in\mathbb{R}.$$

### 6. The standard results you must know

$$\frac{d}{dx}(\arcsin x)=\frac{1}{\sqrt{1-x^2}},\qquad \frac{d}{dx}(\arccos x)=-\frac{1}{\sqrt{1-x^2}},\qquad \frac{d}{dx}(\arctan x)=\frac{1}{1+x^2}.$$

With the chain rule (if $u$ is a function of $x$):

$$\frac{d}{dx}(\arcsin u)=\frac{u'}{\sqrt{1-u^2}},\qquad \frac{d}{dx}(\arccos u)=-\frac{u'}{\sqrt{1-u^2}},\qquad \frac{d}{dx}(\arctan u)=\frac{u'}{1+u^2}.$$

So $\frac{d}{dx}\arcsin(3x)=\frac{3}{\sqrt{1-9x^2}}$ and $\frac{d}{dx}\arctan\left(\frac{x}{2}\right)=\frac{1/2}{1+x^2/4}=\frac{2}{4+x^2}$.

### 7. The link to integration

Every derivative is an integral read backwards. The next note (E6) uses these results as the two standard inverse-trig integrals:

$$\int\frac{dx}{\sqrt{a^2-x^2}}=\arcsin\frac{x}{a}+C,\qquad \int\frac{dx}{a^2+x^2}=\frac{1}{a}\arctan\frac{x}{a}+C.$$

### 8. Recognising when to use these derivatives

Use an inverse-trig derivative when the expression contains $\arcsin$, $\arccos$ or $\arctan$ of something. Apply the chain rule first, then simplify. For example, $y=\arctan(\sin x)$ needs the chain rule with $u=\sin x$: $y'=\frac{\cos x}{1+\sin^2 x}$.

## Key terms

| Term | Meaning |
| --- | --- |
| Inverse sine $\arcsin x$ | The angle in $[-\frac{\pi}{2},\frac{\pi}{2}]$ whose sine is $x$ |
| Inverse cosine $\arccos x$ | The angle in $[0,\pi]$ whose cosine is $x$ |
| Inverse tangent $\arctan x$ | The angle in $(-\frac{\pi}{2},\frac{\pi}{2})$ whose tangent is $x$ |
| Domain | The set of inputs a function accepts |
| Range | The set of outputs a function produces |
| Principal value | The single value chosen from the restricted range |
| Radians | The angle unit used in all calculus; $\pi$ radians $=180^\circ$ |
| Inverse function rule | $\frac{dy}{dx}=\frac{1}{dx/dy}$ for $y=f^{-1}(x)$ |
| Chain rule | $\frac{d}{dx}f(u)=\frac{df}{du}\cdot\frac{du}{dx}$ |
| $\arcsin x+\arccos x$ | Equals the constant $\frac{\pi}{2}$, so its derivative is $0$ |
| Implicit differentiation | Differentiating both sides of a relation such as $\sin y=x$ |
| Gradient | The derivative $\frac{dy}{dx}$ at a point |
| Odd function | $\arctan(-x)=-\arctan x$ |

## Worked examples

### Example 1 (3 marks)

Differentiate $y=\arcsin(3x)$.

1. Let $u=3x$, so $u'=3$ (M1).
2. Use $\frac{d}{dx}\arcsin u=\frac{u'}{\sqrt{1-u^2}}$:
$$y'=\frac{3}{\sqrt{1-(3x)^2}}$$ (M1).
3. Simplify: $y'=\frac{3}{\sqrt{1-9x^2}}$, valid for $-\frac13<x<\frac13$ (A1).

### Example 2 (4 marks)

Find the gradient of $y=(\arcsin x)^2$ at $x=\frac12$.

1. By the chain rule with $u=\arcsin x$, $y=u^2$, $y'=2u\cdot\frac{1}{\sqrt{1-x^2}}=\frac{2\arcsin x}{\sqrt{1-x^2}}$ (M1, M1).
2. At $x=\frac12$: $\arcsin\frac12=\frac{\pi}{6}$ and $\sqrt{1-\frac14}=\frac{\sqrt3}{2}$ (B1).
3. So the gradient is $\frac{2\cdot\pi/6}{\sqrt3/2}=\frac{\pi/3}{\sqrt3/2}=\frac{2\pi}{3\sqrt3}=\frac{2\pi\sqrt3}{9}$ (A1).

### Example 3 (5 marks)

Differentiate $y=x\arctan x$ and show that $y$ has a minimum point, giving its coordinates to 3 significant figures.

1. Product rule: $y'=\arctan x+x\cdot\frac{1}{1+x^2}$ (M1, M1).
2. Set $y'=0$. Both terms have the sign of $x$, since $\arctan x$ has the sign of $x$ and $\frac{x}{1+x^2}$ has the sign of $x$ (M1).
3. The minimum is at $x=0$: at $x=0$, $y=0$; for $x>0$, $y'>0$; for $x<0$, $y'<0$, so the curve falls then rises (A1).
4. Minimum point $(0,0)$ (A1).

### Example 4 (5 marks)

A curve has equation $y=\arccos(2x-1)$. Find $\frac{dy}{dx}$ and find the equation of the normal at the point where $y=\frac{\pi}{2}$.

1. $u=2x-1$, $u'=2$, so $\frac{dy}{dx}=-\frac{2}{\sqrt{1-(2x-1)^2}}$ (M1).
2. $y=\frac{\pi}{2}$ gives $2x-1=\cos\frac{\pi}{2}=0$, so $x=\frac12$ (M1).
3. At $x=\frac12$, $\frac{dy}{dx}=-\frac{2}{\sqrt{1-0}}=-2$ (A1).
4. The normal gradient is $+\frac12$ (M1).
5. Normal: $y-\frac{\pi}{2}=\frac12\left(x-\frac12\right)$, that is $y=\frac{x}{2}+\frac{\pi}{2}-\frac14$ (A1).

## Exam technique and mark-scheme wording

- "**Find $\frac{dy}{dx}$**" or "**differentiate**": the M1 is for showing the chain-rule structure $\frac{u'}{\sqrt{1-u^2}}$ or $\frac{u'}{1+u^2}$; the A1 is for the simplified exact answer. Keep the exact form unless a degree of accuracy is asked for.
- "**Show that** $\frac{d}{dx}\arcsin x=\frac{1}{\sqrt{1-x^2}}$": you must start from $x=\sin y$, state $\frac{dx}{dy}=\cos y$, then use $\cos y=\sqrt{1-x^2}$. Writing only the final result earns no marks.
- Do not write "$\sin^{-1}$" where the mark scheme expects $\arcsin$ if your handwriting could be read as a power; both are accepted in print, but write $\arcsin$ to be clear.
- For a "**gradient at a point**" question, mark points go to the derivative, then to the substitution. Give exact values (often in terms of $\pi$ and surds) unless told otherwise.
- For a tangent or normal, a normal has gradient $-\frac{1}{\text{tangent gradient}}$. A correct gradient with the wrong sign loses the final A1.
- Give angles in radians unless degrees are clearly demanded. Calculus with trigonometric functions needs radians.
- AO2 reasoning: explaining that $\arcsin x+\arccos x$ is constant because its derivative is zero links the two results.
- Do not lose a mark for leaving the domain unrestricted unless the question asks for it; but if asked, state $-1<x<1$ for the square-root derivatives.

## Common examiner mistakes

1. **Forgetting the chain rule factor** in $\arcsin(3x)$: writing $\frac{1}{\sqrt{1-9x^2}}$ instead of $\frac{3}{\sqrt{1-9x^2}}$. Always multiply by $u'$.
2. **Dropping the minus sign** in the derivative of $\arccos u$. It is $-\frac{u'}{\sqrt{1-u^2}}$.
3. **Forgetting to square $u$** inside the root: $\arcsin(2x)$ gives $\sqrt{1-4x^2}$, not $\sqrt{1-2x^2}$.
4. **Writing a $\pm$ sign**: on the stated range of $\arcsin$, $\cos y$ is non-negative, so the root is positive.
5. **Using degrees in calculus.** The derivative formula comes from radians; in degrees the constant $\frac{\pi}{180}$ would appear.
6. **Mixing up the forms**: the square root belongs with $\arcsin$ and $\arccos$; $\arctan$ has $1+u^2$ with no square root.
7. **Cancelling badly** in a normal or tangent: the normal gradient is the negative reciprocal, not just the reciprocal.
8. **Simplifying a surd wrongly**: $\frac{2\pi}{3\sqrt3}$ rationalises to $\frac{2\pi\sqrt3}{9}$ by multiplying top and bottom by $\sqrt3$.

## Self-check quiz

1. Differentiate $y=\arcsin(5x)$.
2. Differentiate $y=\arctan(4x)$.
3. Differentiate $y=x\arccos x$.
4. If $y=\arcsin x+\arccos x$, what is $\frac{dy}{dx}$ and why?
5. Differentiate $y=\arcsin(x^2)$.
6. Differentiate $y=\arctan(\sin x)$.
7. Find the gradient of $y=(\arcsin x)^2$ at $x=\frac{\sqrt3}{2}$.
8. Find the second derivative of $y=\arcsin x$.

```youtube
id: fxmHYZMehKk
title: A-Level Further Maths E5-01 Inverse Trig: Differentiating arcsin(x)
channel: TLMaths
```

```youtube
id: VOLqGm5NS0s
title: A-Level Further Maths E5-03 Inverse Trig: Differentiating arctan(x)
channel: TLMaths
```

## Self-check answers

1. $u=5x$, $u'=5$: $y'=\frac{5}{\sqrt{1-25x^2}}$ (M1, A1).
2. $u=4x$, $u'=4$: $y'=\frac{4}{1+16x^2}$ (M1, A1).
3. Product rule: $y'=\arccos x+x\cdot\left(-\frac{1}{\sqrt{1-x^2}}\right)=\arccos x-\frac{x}{\sqrt{1-x^2}}$ (M1, A1).
4. $\frac{dy}{dx}=0$ (B1). $\arcsin x+\arccos x=\frac{\pi}{2}$ is a constant, and $\frac{1}{\sqrt{1-x^2}}+\left(-\frac{1}{\sqrt{1-x^2}}\right)=0$ (B1).
5. $u=x^2$, $u'=2x$: $y'=\frac{2x}{\sqrt{1-x^4}}$ (M1, A1).
6. $u=\sin x$, $u'=\cos x$: $y'=\frac{\cos x}{1+\sin^2 x}$ (M1, A1).
7. $y'=\frac{2\arcsin x}{\sqrt{1-x^2}}$ (M1). At $x=\frac{\sqrt3}{2}$: $\arcsin\frac{\sqrt3}{2}=\frac{\pi}{3}$ and $\sqrt{1-\frac34}=\frac12$ (B1), so gradient $=\frac{2\pi/3}{1/2}=\frac{4\pi}{3}$ (A1).
8. $y'=(1-x^2)^{-1/2}$ (M1). $y''=-\frac12(1-x^2)^{-3/2}\cdot(-2x)=\frac{x}{(1-x^2)^{3/2}}$ (M1, A1).
