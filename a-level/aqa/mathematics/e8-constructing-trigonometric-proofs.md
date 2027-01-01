**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, E8.

## What you need to know

**Analogy:** a trigonometric identity is like two recipes that look different but always make the same cake. A proof is the set of steps that shows the two recipes give the same result for every ingredient you could choose.

### 1. What an identity is

An **identity** is an equation that is true for every value of the angle for which both sides are defined. The symbol $\equiv$ is sometimes used, as in $\sin^2\theta+\cos^2\theta\equiv1$. A "prove that" or "show that" question asks for a logical chain of steps from one side to the other. Checking a few values does not prove an identity.

To prove $LHS=RHS$, the safest method is to start with one side (usually the more complicated one) and transform it until it matches the other side. You may work down both sides separately, but you must never multiply or divide both sides by something unless you know it is not zero.

### 2. The identities you can quote

All of these must be recalled for AQA 7357 (Appendix B lists them, but they are not printed in the exam):

- $\tan\theta=\dfrac{\sin\theta}{\cos\theta}$ and $\cot\theta=\dfrac{\cos\theta}{\sin\theta}$.
- $\sin^2\theta+\cos^2\theta=1$.
- Dividing the second identity by $\cos^2\theta$ gives $1+\tan^2\theta=\sec^2\theta$.
- Dividing it by $\sin^2\theta$ gives $1+\cot^2\theta=\operatorname{cosec}^2\theta$.
- $\sec\theta=\dfrac{1}{\cos\theta}$, $\operatorname{cosec}\theta=\dfrac{1}{\sin\theta}$, $\cot\theta=\dfrac{1}{\tan\theta}$.
- Compound angles: $\sin(A\pm B)=\sin A\cos B\pm\cos A\sin B$ and $\cos(A\pm B)=\cos A\cos B\mp\sin A\sin B$.
- Double angles: $\sin2\theta=2\sin\theta\cos\theta$ and $\cos2\theta=\cos^2\theta-\sin^2\theta=2\cos^2\theta-1=1-2\sin^2\theta$.

### 3. The standard proof strategy

1. Write down the side you will start from and label it $LHS$ or $RHS$.
2. Replace $\tan$, $\sec$, $\operatorname{cosec}$ and $\cot$ with $\sin$ and $\cos$ wherever possible.
3. Use $\sin^2\theta+\cos^2\theta=1$ to simplify squares, or to turn a $1$ into $\sin^2\theta+\cos^2\theta$.
4. For a fraction, combine over a common denominator, or multiply numerator and denominator by the conjugate (for example $1+\cos\theta$ to pair with $1-\cos\theta$).
5. Use double-angle or compound-angle formulae when the angles differ (for example $2\theta$ and $\theta$).
6. Factorise and cancel common factors, then state the conclusion: "$LHS=RHS$, so the identity holds."

### 4. Useful starting moves

| What you see | Good first move |
| --- | --- |
| A single fraction with different denominators | Put over one common denominator |
| $(1-\cos\theta)$ in a denominator | Multiply top and bottom by $(1+\cos\theta)$ |
| $\sin2\theta$ or $\cos2\theta$ | Replace with a double-angle form that matches the other side |
| $1-\cos^2\theta$ or $1-\sin^2\theta$ | Replace with $\sin^2\theta$ or $\cos^2\theta$ |
| $\sec^2\theta$ or $\operatorname{cosec}^2\theta$ | Use $1+\tan^2\theta$ or $1+\cot^2\theta$ |
| A squared bracket | Expand, then use $\sin^2\theta+\cos^2\theta=1$ |

### 5. Proving equations is different

To **show that** an equation $f(\theta)=g(\theta)$ has solutions, or to prove an identity, answer the exact command word. "Prove" needs a general argument for all values. "Find" needs specific values. To disprove a claimed identity, a single **counterexample** is enough.

## Key terms

| Term | Meaning |
| --- | --- |
| Identity | An equation true for all values of the variable in its domain |
| Prove | Show the statement is true for every value by logical steps |
| LHS, RHS | Left-hand side and right-hand side of the equation |
| Quotient identity | $\tan\theta=\sin\theta/\cos\theta$ |
| Pythagorean identities | $\sin^2\theta+\cos^2\theta=1$, $1+\tan^2\theta=\sec^2\theta$, $1+\cot^2\theta=\operatorname{cosec}^2\theta$ |
| Compound-angle formula | Expansion of $\sin(A\pm B)$ or $\cos(A\pm B)$ |
| Double-angle formula | $\sin2\theta=2\sin\theta\cos\theta$ and the three forms of $\cos2\theta$ |
| Conjugate | The paired expression used to rationalise, e.g. $1+\cos\theta$ with $1-\cos\theta$ |
| Counterexample | One value that makes a claimed identity false, which disproves it |
| Hence | Use the result just proved in the next part |
| Harmonic form | $a\sin\theta+b\cos\theta=R\sin(\theta+\alpha)$ |
| Equivalent expressions | Two expressions that are equal for every allowed value |

## Worked examples

### Example 1 (4 marks)

Prove that $\dfrac{1-\cos2\theta}{\sin2\theta}=\tan\theta$ for all $\theta$ with $\sin2\theta\ne0$.

Start with the left-hand side. Use $\cos2\theta=1-2\sin^2\theta$: $1-\cos2\theta=2\sin^2\theta$ (M1). Use $\sin2\theta=2\sin\theta\cos\theta$: the left side becomes $\dfrac{2\sin^2\theta}{2\sin\theta\cos\theta}$ (M1 A1). Cancel $2\sin\theta$: $\dfrac{\sin\theta}{\cos\theta}=\tan\theta$ (A1), so the identity holds.

### Example 2 (4 marks)

Prove that $\dfrac{\sin\theta}{1-\cos\theta}=\dfrac{1+\cos\theta}{\sin\theta}$ for $\sin\theta\ne0$.

Start with the left-hand side and multiply numerator and denominator by the conjugate $1+\cos\theta$ (M1):
$$\frac{\sin\theta(1+\cos\theta)}{(1-\cos\theta)(1+\cos\theta)}.$$
The denominator is $1-\cos^2\theta=\sin^2\theta$ by the Pythagorean identity (M1 A1). Cancelling one factor of $\sin\theta$ gives $\dfrac{1+\cos\theta}{\sin\theta}$ (A1), which is the right side.

### Example 3 (5 marks)

Prove that $\sin3\theta=3\sin\theta-4\sin^3\theta$.

Write $3\theta=2\theta+\theta$ and use the compound-angle formula (M1):
$$\sin3\theta=\sin2\theta\cos\theta+\cos2\theta\sin\theta.$$
Use $\sin2\theta=2\sin\theta\cos\theta$ and $\cos2\theta=1-2\sin^2\theta$ (M1 A1):
$$\sin3\theta=2\sin\theta\cos^2\theta+\sin\theta-2\sin^3\theta.$$
Replace $\cos^2\theta$ by $1-\sin^2\theta$ (M1): $\sin3\theta=2\sin\theta-2\sin^3\theta+\sin\theta-2\sin^3\theta=3\sin\theta-4\sin^3\theta$. Hence the identity holds (A1).

### Example 4 (4 marks)

Show that $3\cos\theta-4\sin\theta=R\cos(\theta+\alpha)$ with $R>0$ and $0^\circ<\alpha<90^\circ$, and give $R$ and $\alpha$.

Expand the right side: $R\cos\theta\cos\alpha-R\sin\theta\sin\alpha$ (M1). Compare with $3\cos\theta-4\sin\theta$: $R\cos\alpha=3$ and $R\sin\alpha=4$ (M1). Squaring and adding gives $R^2=9+16=25$, so $R=5$ (A1). Then $\tan\alpha=\tfrac43$, so $\alpha=53.1^\circ$ (1 d.p.) and $3\cos\theta-4\sin\theta=5\cos(\theta+53.1^\circ)$ (A1).

## Exam technique and mark-scheme wording

- Write "$LHS=$" and then a chain of equalities ending at the right side. One clear chain is safer than mixing both sides.
- Name the identity you use, or show the substitution: "$1-\cos2\theta=2\sin^2\theta$ (double-angle formula)". Method marks come from the substitution, accuracy marks from the correct expression.
- When a denominator is $1-\cos\theta$ or $\sin\theta$, multiply top and bottom by the conjugate or by a factor that creates $\sin^2\theta$; this step is usually a method mark.
- Use "$\equiv$" only for identities. In a proof, finish with a sentence such as "This equals the right-hand side, so the identity holds for all $\theta$ in the domain."
- For "hence" parts, use the result from the previous part instead of starting again. For "state" or "write down", no working is needed.
- For a counterexample, show the value of both sides at one chosen angle.

## Common examiner mistakes

1. Starting from a value in degrees for a "prove" question. Correct: use the general angle $\theta$ and show the algebra for all values.
2. Multiplying or dividing both sides by an expression that can be zero. Correct: work on one side only, and cancel only factors known to be non-zero.
3. Using the wrong sign in a compound-angle expansion. Correct: $\cos(A+B)=\cos A\cos B-\sin A\sin B$; $\sin(A+B)$ has a plus sign.
4. Replacing $\cos2\theta$ by $1-2\sin^2\theta$ when $1-2\cos^2\theta$ is needed. Correct: match the form to the rest of the expression ($2\cos^2\theta-1$ uses cosines).
5. Leaving $\sec$, $\operatorname{cosec}$ and $\cot$ in the proof. Correct: convert to $\sin$ and $\cos$ unless the result is already in those forms and the steps are obvious.
6. Not stating that $\sin^2\theta+\cos^2\theta=1$ was used. Correct: write the line where it is applied.
7. Forgetting the domain restriction. Correct: state the condition, e.g. $\sin2\theta\ne0$ or $\cos\theta\ne0$, when cancelling.
8. Treating $(\sin\theta+\cos\theta)^2$ as $\sin^2\theta+\cos^2\theta$. Correct: expand to $\sin^2\theta+2\sin\theta\cos\theta+\cos^2\theta=1+\sin2\theta$.

## Self-check quiz

1. Prove that $\tan\theta\cos\theta=\sin\theta$.
2. Prove that $\dfrac{1-\cos^2\theta}{\sin\theta}=\sin\theta$.
3. Prove that $(\sin\theta+\cos\theta)^2=1+\sin2\theta$.
4. Prove that $\dfrac{1-\tan^2\theta}{1+\tan^2\theta}=\cos2\theta$.
5. Prove that $\operatorname{cosec}\theta-\sin\theta=\cos\theta\cot\theta$.
6. Show that $\sin(\theta+60^\circ)+\sin(\theta-60^\circ)=\sin\theta$.
7. Is $\sin2\theta=2\sin\theta$ an identity? Justify your answer.
8. Prove that $\sec^2\theta+\operatorname{cosec}^2\theta=\sec^2\theta\operatorname{cosec}^2\theta$.

```youtube
id: -HAJ7VnzRrc
title: A-Level Maths: E8-01 Proving Trigonometric Identities: The Methods
channel: TLMaths
```

## Self-check answers

1. $\tan\theta\cos\theta=\dfrac{\sin\theta}{\cos\theta}\cdot\cos\theta=\sin\theta$. (1 mark)
2. $1-\cos^2\theta=\sin^2\theta$, so $\dfrac{\sin^2\theta}{\sin\theta}=\sin\theta$ (with $\sin\theta\ne0$). (1 mark)
3. Expand: $\sin^2\theta+2\sin\theta\cos\theta+\cos^2\theta=1+2\sin\theta\cos\theta=1+\sin2\theta$. (2 marks)
4. Multiply top and bottom by $\cos^2\theta$: $\dfrac{\cos^2\theta-\sin^2\theta}{\cos^2\theta+\sin^2\theta}=\dfrac{\cos2\theta}{1}=\cos2\theta$. (2 marks)
5. $\dfrac{1}{\sin\theta}-\sin\theta=\dfrac{1-\sin^2\theta}{\sin\theta}=\dfrac{\cos^2\theta}{\sin\theta}=\cos\theta\cdot\dfrac{\cos\theta}{\sin\theta}=\cos\theta\cot\theta$. (2 marks)
6. $\sin(\theta+60^\circ)=\sin\theta\cos60^\circ+\cos\theta\sin60^\circ=\tfrac12\sin\theta+\tfrac{\sqrt3}{2}\cos\theta$ and $\sin(\theta-60^\circ)=\tfrac12\sin\theta-\tfrac{\sqrt3}{2}\cos\theta$. Adding gives $\sin\theta$. (2 marks)
7. No. Take $\theta=30^\circ$: $\sin60^\circ\approx0.866$ but $2\sin30^\circ=1$. Since $\sin2\theta=2\sin\theta\cos\theta$, the equation holds only when $\cos\theta=1$ or $\sin\theta=0$, that is $\theta=180^\circ n$. (2 marks)
8. $\sec^2\theta+\operatorname{cosec}^2\theta=\dfrac{1}{\cos^2\theta}+\dfrac{1}{\sin^2\theta}=\dfrac{\sin^2\theta+\cos^2\theta}{\sin^2\theta\cos^2\theta}=\dfrac{1}{\sin^2\theta\cos^2\theta}=\sec^2\theta\operatorname{cosec}^2\theta$. (2 marks)
