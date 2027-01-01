**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, E5.

## What you need to know

**Analogy:** the trig identities are three different "views" of the same right-angled triangle. The quotient identity is simply $\frac{\text{opposite}}{\text{adjacent}}$ written as a ratio, and the two Pythagorean identities are the Pythagoras rule dressed in reciprocal clothes.

### 1. What an identity is

An **identity** is an equation that is true for every value of the variable where both sides are defined. The symbol $\equiv$ can be used instead of "$=$": $\sin^2\theta+\cos^2\theta\equiv1$. A proof of an identity starts from one side and transforms it, step by step, until it becomes the other side. You may not multiply both sides by something or move terms across, because that assumes what you are trying to prove.

### 2. The quotient identity

$$\tan\theta=\frac{\sin\theta}{\cos\theta},\qquad \cot\theta=\frac{\cos\theta}{\sin\theta},\qquad \theta\ne\frac{\pi}{2}+k\pi\ \text{(for tan)}$$

1. It comes straight from the definitions: $\tan\theta=\frac{\sin\theta}{\cos\theta}$.
2. The reciprocal version follows: $\cot\theta=\frac{1}{\tan\theta}=\frac{\cos\theta}{\sin\theta}$.
3. It converts between mixed expressions, for example $\tan\theta\cos\theta=\sin\theta$ (for $\cos\theta\ne0$).

### 3. The Pythagorean identities

The first is Pythagoras on the unit circle, where the point $(\cos\theta,\sin\theta)$ lies on a circle of radius $1$:

$$\sin^2\theta+\cos^2\theta=1.$$

The other two come from dividing this equation by $\cos^2\theta$ or by $\sin^2\theta$.

1. **Divide by $\cos^2\theta$:** $\dfrac{\sin^2\theta}{\cos^2\theta}+1=\dfrac{1}{\cos^2\theta}$, which is
$$\tan^2\theta+1=\sec^2\theta.$$
2. **Divide by $\sin^2\theta$:** $1+\dfrac{\cos^2\theta}{\sin^2\theta}=\dfrac{1}{\sin^2\theta}$, which is
$$1+\cot^2\theta=\operatorname{cosec}^2\theta.$$
3. Each identity holds for every value where the functions are defined. The first holds for all $\theta$; the others hold where $\cos\theta\ne0$ and $\sin\theta\ne0$ respectively.

**Rearranged forms** you use constantly:

$$\sin^2\theta=1-\cos^2\theta,\qquad \cos^2\theta=1-\sin^2\theta,\qquad \sec^2\theta-\tan^2\theta=1,\qquad \operatorname{cosec}^2\theta-\cot^2\theta=1.$$

### 4. Finding one ratio from another

1. Use $\sin^2\theta+\cos^2\theta=1$ (or $\sec^2\theta=1+\tan^2\theta$ if tangent is the given ratio).
2. Decide the sign from the quadrant: in quadrant 1 all positive; quadrant 2 only $\sin$ positive; quadrant 3 only $\tan$ positive; quadrant 4 only $\cos$ positive.
3. Take the square root and choose the sign for that quadrant.
4. Use $\tan\theta=\frac{\sin\theta}{\cos\theta}$ for the remaining ratio.

### 5. Proving an identity: a reliable method

1. Work on **one side only** (usually the more complicated side). Keep the other side in view as the target.
2. Replace $\tan$, $\sec$, $\cot$ and $\operatorname{cosec}$ by $\sin$ and $\cos$ wherever that helps.
3. Combine fractions over a common denominator, factorise, or multiply top and bottom by a conjugate such as $1-\cos\theta$.
4. Use $\sin^2\theta+\cos^2\theta=1$ to simplify squares.
5. Cancel common factors (with the condition that the factor is not zero) and finish with "= the other side" and a concluding sentence.
6. Alternatively, simplify both sides separately to the same expression and then state "LHS = RHS".

## Key terms

| Term | Meaning |
| --- | --- |
| Identity | An equation true for every value of the variable for which both sides are defined. |
| Quotient identity | $\tan\theta=\frac{\sin\theta}{\cos\theta}$ (and $\cot\theta=\frac{\cos\theta}{\sin\theta}$). |
| Pythagorean identities | $\sin^2\theta+\cos^2\theta=1$, $\tan^2\theta+1=\sec^2\theta$, $1+\cot^2\theta=\operatorname{cosec}^2\theta$. |
| LHS / RHS | Left-hand side and right-hand side of an equation. |
| Proof | A logical chain of steps showing one side always equals the other. |
| Counterexample | One value where an identity fails; it disproves a false "identity". |
| Common denominator | A single denominator used to add or subtract fractions. |
| Conjugate | The paired expression used to rationalise, such as $1-\cos\theta$ with $1+\cos\theta$. |
| Quadrant sign | Which of $\sin$, $\cos$, $\tan$ is positive in each quarter turn. |
| $\sec\theta$ | $\frac{1}{\cos\theta}$; appears in $\sec^2\theta=1+\tan^2\theta$. |
| $\operatorname{cosec}\theta$ | $\frac{1}{\sin\theta}$; appears in $\operatorname{cosec}^2\theta=1+\cot^2\theta$. |
| $\equiv$ | The identity symbol: "is identically equal to". |

## Worked examples

### Example 1 (4 marks)

Given that $\sin\theta=-\dfrac45$ and $\dfrac{3\pi}{2}<\theta<2\pi$, find the exact values of $\cos\theta$ and $\tan\theta$.

Solution:

1. The interval $\frac{3\pi}{2}<\theta<2\pi$ is quadrant 4, where cosine is positive and tangent is negative. (B1)
2. $\cos^2\theta=1-\sin^2\theta=1-\frac{16}{25}=\frac{9}{25}$. (M1)
3. Cosine is positive, so $\cos\theta=\dfrac35$. (A1)
4. $\tan\theta=\dfrac{\sin\theta}{\cos\theta}=\dfrac{-4/5}{3/5}=-\dfrac43$. (A1)

### Example 2 (4 marks)

Simplify: (a) $\sin^2\theta\left(1+\cot^2\theta\right)$; (b) $\dfrac{\sec^2 x-1}{\tan x}$.

Solution:

1. (a) $1+\cot^2\theta=\operatorname{cosec}^2\theta$, so the expression is $\frac{\sin^2\theta}{\sin^2\theta}=1$ (for $\sin\theta\ne0$). (M1 A1)
2. (b) $\sec^2 x-1=\tan^2 x$ from $\tan^2 x+1=\sec^2 x$. (M1)
3. Hence $\dfrac{\tan^2 x}{\tan x}=\tan x$ (for $\tan x\ne0$). (A1)

### Example 3 (5 marks)

Prove that $\dfrac{\sin x}{1+\cos x}+\dfrac{1+\cos x}{\sin x}=2\operatorname{cosec} x$.

Solution: start with the left-hand side.

1. Common denominator $\sin x(1+\cos x)$:
$$\text{LHS}=\frac{\sin^2 x+(1+\cos x)^2}{\sin x(1+\cos x)}.$$
(M1)
2. Expand the top: $\sin^2 x+1+2\cos x+\cos^2 x=2+2\cos x$ using $\sin^2 x+\cos^2 x=1$. (M1 A1)
3. Factorise: $\dfrac{2(1+\cos x)}{\sin x(1+\cos x)}=\dfrac{2}{\sin x}$, cancelling $1+\cos x\ne0$ for the given domain. (M1)
4. $\dfrac{2}{\sin x}=2\operatorname{cosec} x=$ RHS. (A1)

### Example 4 (5 marks)

Prove that $(\tan\theta+\sec\theta)^2=\dfrac{1+\sin\theta}{1-\sin\theta}$ for $\cos\theta\ne0$.

Solution: start with the left-hand side.

1. Write in terms of $\sin$ and $\cos$: $\tan\theta+\sec\theta=\dfrac{\sin\theta}{\cos\theta}+\dfrac{1}{\cos\theta}=\dfrac{1+\sin\theta}{\cos\theta}$. (M1 A1)
2. Square it: $\text{LHS}=\dfrac{(1+\sin\theta)^2}{\cos^2\theta}$. (M1)
3. Replace $\cos^2\theta=1-\sin^2\theta=(1-\sin\theta)(1+\sin\theta)$. (M1)
4. Cancel one factor $1+\sin\theta$: $\dfrac{1+\sin\theta}{1-\sin\theta}=$ RHS. (A1)

## Exam technique and mark-scheme wording

- **Prove means prove.** Begin with "LHS =" (or "RHS =") and finish with a sentence such as "LHS = RHS, so the identity is proved". Never start by writing the identity and working down both sides.
- **State the identity you use.** Write "using $\sin^2\theta+\cos^2\theta=1$" or "using $\sec^2\theta=1+\tan^2\theta$". Examiners award the method mark for the correct substitution.
- **Show the factorisation and the cancellation.** In Example 3 the mark is for expanding $\sin^2x+1+2\cos x+\cos^2x$ as $2+2\cos x$ and factorising; jumping to $2\operatorname{cosec}x$ loses marks.
- **Exact values with a sign.** When finding $\cos\theta$ from $\sin\theta$, write "$\theta$ is in quadrant 4, so $\cos\theta>0$". That sentence earns the sign mark (B1).
- **Do not divide by zero.** Add the condition such as $\sin\theta\ne0$ or $\cos\theta\ne0$ when you cancel.
- **Which identity first?** If secant or tangent appears, try $\sec^2=1+\tan^2$. If everything is in $\sin$ and $\cos$, try $\sin^2+\cos^2=1$ and factorise as a difference of two squares.

## Common examiner mistakes

1. Starting a proof by writing the two sides equal and doing the same operation to both sides. That works for an equation, not for a proof; work down one side only.
2. Writing $\sin^2\theta+\cos^2\theta=1$ but then using $\sin\theta+\cos\theta=1$, which is false.
3. Sign errors when finding a ratio: choosing the positive square root without checking the quadrant.
4. Using $\sec^2\theta=1-\tan^2\theta$ (plus sign confusion). The correct form is $\sec^2\theta=1+\tan^2\theta$.
5. Writing $\operatorname{cosec}^2\theta=1-\cot^2\theta$ instead of $1+\cot^2\theta$.
6. Cancelling a sum rather than a factor, for example "cancelling $\sin x$" from $\frac{\sin x+1}{\sin x}$ to get $1+1$; only factors can be cancelled.
7. Forgetting the domain condition when dividing by $\sin\theta$ or $\cos\theta$.
8. Replacing $\tan\theta$ by $\frac{\cos\theta}{\sin\theta}$; the correct quotient is $\frac{\sin\theta}{\cos\theta}$.

## Self-check quiz

1. Write $\tan\theta$ in terms of $\sin\theta$ and $\cos\theta$.
2. Write down the value of $\sin^2\theta+\cos^2\theta$.
3. Write down the Pythagorean identity that links $\sec^2\theta$ and $\tan^2\theta$.
4. Derive $1+\cot^2\theta=\operatorname{cosec}^2\theta$ from $\sin^2\theta+\cos^2\theta=1$.
5. Given $\tan\theta=3$ and $\theta$ is acute, find the exact values of $\sec\theta$ and $\cos\theta$.
6. Simplify $\left(1+\tan^2 x\right)\left(1-\sin^2 x\right)$.
7. Given $\cos\theta=\frac23$ and $\theta$ is obtuse, find the exact value of $\tan\theta$.
8. Explain what is wrong with "proving" an identity by writing it down and saying "both sides are the same".

```youtube
id: G9uaA3O4Hxg
title: A-Level Maths: E5-01 [Trigonometric Identities: Proving tanθ = sinθ / cosθ]
channel: TLMaths
```

```youtube
id: mTxBRhkup2I
title: A-Level Maths: E5-06 Trigonometric Identities: Proving tan^2 θ + 1 = sec^2 θ
channel: TLMaths
```

## Self-check answers

1. $\tan\theta=\frac{\sin\theta}{\cos\theta}$ (for $\cos\theta\ne0$). (1 mark)
2. $1$. (1 mark)
3. $1+\tan^2\theta=\sec^2\theta$. (1 mark)
4. Divide $\sin^2\theta+\cos^2\theta=1$ by $\sin^2\theta$: $1+\frac{\cos^2\theta}{\sin^2\theta}=\frac{1}{\sin^2\theta}$, that is $1+\cot^2\theta=\operatorname{cosec}^2\theta$ (for $\sin\theta\ne0$). (2 marks)
5. $\sec^2\theta=1+\tan^2\theta=1+9=10$, so $\sec\theta=\sqrt{10}$ (positive because $\theta$ is acute). Then $\cos\theta=\frac{1}{\sqrt{10}}=\frac{\sqrt{10}}{10}$. (3 marks)
6. $1+\tan^2 x=\sec^2 x=\frac{1}{\cos^2 x}$ and $1-\sin^2 x=\cos^2 x$, so the product is $1$. (2 marks)
7. $\sin^2\theta=1-\frac49=\frac59$, so $\sin\theta=\frac{\sqrt5}{3}$ (positive in quadrant 2). Then $\tan\theta=\frac{\sqrt5/3}{-2/3}=-\frac{\sqrt5}{2}$. (3 marks)
8. Nothing has been proved: writing the statement and asserting it is true assumes the result. A proof must transform one side, step by step, into the other side (or reduce both sides separately to the same expression). (2 marks)
