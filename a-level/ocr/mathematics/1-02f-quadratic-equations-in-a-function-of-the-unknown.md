**Specification:** OCR A Level Mathematics A H240 — 1.02f Quadratic equations in a function of the unknown (Algebra and functions).

## What you need to know

Some equations are not quadratics in $x$, but they become quadratics after you replace a whole expression with a single letter. Examples are $x^4-5x^2+6=0$ (quadratic in $x^2$), $2^{2x}-5\cdot2^x+4=0$ (quadratic in $2^x$) and $x-6\sqrt{x}+8=0$ (quadratic in $\sqrt{x}$). The trick is called **substitution**: you name the block of the equation that repeats, solve the quadratic, then work back to $x$.

**Analogy:** this is like finding a friend at a festival by searching for their friend group first. You spot the group (say $x^2$), then you can name each person in the group. Recognising the repeating block turns a hard equation into a familiar quadratic.

### 1. Recognising a quadratic in a function of $x$

An equation is quadratic in a block $u$ if it has the structure

$$a u^2 + b u + c = 0, \qquad a\neq0.$$

Check three patterns:

1. **$x^4$, $x^2$, constant**: let $u=x^2$, since $x^4=(x^2)^2$.
2. **$2^{2x}$, $2^x$, constant**: let $u=2^x$, since $2^{2x}=(2^x)^2$.
3. **$x$, $\sqrt{x}$, constant**: let $u=\sqrt{x}$, since $x=(\sqrt{x})^2$.
4. More generally, if the powers of the unknown are in the ratio $2:1$ (for example $x^6$ and $x^3$, or $\tan^2\theta$ and $\tan\theta$), the substitution is the lower power.

### 2. Solving method

1. Choose the substitution $u$ for the repeating block and state it.
2. Rewrite the equation in terms of $u$ as a quadratic.
3. Solve the quadratic for $u$ (factorise, complete the square or use the formula).
4. For each value of $u$, solve the original equation to find $x$.
5. Apply the **domain restriction** of the substitution: $x^2\ge0$ for real $x$, $2^x>0$, and $\sqrt{x}\ge0$. Reject any value that breaks it.
6. Check each answer in the original equation, especially where squaring or odd powers were involved.

### 3. Domain checks and rejected roots

- If $u=x^2$ comes out negative, there is no real $x$ from that value, so reject it.
- If $u=2^x$ comes out zero or negative, reject it: an exponential is always positive.
- If $u=\sqrt{x}$ comes out negative, reject it: the root symbol means the non-negative square root.
- For $u=x^3$, any real value of $u$ gives a valid $x=\sqrt[3]{u}$, but there is only one real cube root (no $\pm$).

### 4. Solving a quadratic in a disguised block

1. Rewrite the original equation so that it is easy to see the block: for example $2^{2x}$ is $(2^x)^2$ and $x$ is $(\sqrt{x})^2$.
2. Spot the block and choose $u$.
3. Substitute and rearrange to $au^2+bu+c=0$.
4. Solve for $u$.
5. Reverse the substitution carefully: "solve $x^2=u$" and "solve $2^x=u$" are different steps.

### 5. Worked structure

For $x^4-5x^2+6=0$: let $u=x^2$, giving $u^2-5u+6=0$, so $(u-2)(u-3)=0$ and $u=2$ or $u=3$. Then $x^2=2$ gives $x=\pm\sqrt2$, and $x^2=3$ gives $x=\pm\sqrt3$. All four values are real, and each satisfies the original equation.

For $2^{2x}-5\cdot2^x+4=0$: let $u=2^x$, giving $u^2-5u+4=0$, so $u=1$ or $u=4$. Then $2^x=1$ gives $x=0$ (since $2^0=1$) and $2^x=4$ gives $x=2$.

## Key terms

| Term | Meaning |
| --- | --- |
| Quadratic in a function of $x$ | An equation that becomes a quadratic after substituting a single letter for a block of it |
| Substitution | Replacing a repeated expression by a new letter, such as $u=x^2$ |
| Domain restriction | A condition the substituted letter must meet, such as $u\ge0$ for $u=\sqrt{x}$ |
| Reject | Discard a solution that fails the domain restriction or does not satisfy the original equation |
| Disguised quadratic | An equation that does not look quadratic until it is rearranged or substituted |
| Root | A value of $x$ that satisfies the equation |
| Extraneous solution | A value produced by squaring or substituting that does not satisfy the original equation |

## Worked examples

### Example 1: quartic in $x^2$ (4 marks)

Solve $x^4-5x^2+6=0$.

1. Let $u=x^2$: $u^2-5u+6=0$ (M1).
2. $(u-2)(u-3)=0$, so $u=2$ or $u=3$ (A1).
3. $x^2=2$ gives $x=\pm\sqrt2$; $x^2=3$ gives $x=\pm\sqrt3$ (M1, A1).

### Example 2: exponential equation (4 marks)

Solve $2^{2x}-5\cdot2^x+4=0$.

1. Let $u=2^x$, so $2^{2x}=u^2$: $u^2-5u+4=0$ (M1).
2. $(u-1)(u-4)=0$, so $u=1$ or $u=4$ (A1).
3. $2^x=1$ gives $x=0$; $2^x=4$ gives $x=2$ (M1). Both values are valid since $2^x>0$ (A1).

### Example 3: equation in $\sqrt{x}$ with a rejected root (4 marks)

Solve $x-5\sqrt{x}-6=0$.

1. Let $u=\sqrt{x}$, so $x=u^2$: $u^2-5u-6=0$ (M1).
2. $(u-6)(u+1)=0$, so $u=6$ or $u=-1$ (A1).
3. $u=\sqrt{x}\ge0$, so reject $u=-1$ (A1).
4. $u=6$ gives $\sqrt{x}=6$, so $x=36$. Check: $36-5(6)-6=0$ (A1).

### Example 4: disguised cubic (4 marks)

Solve $x^6-9x^3+8=0$.

1. Let $u=x^3$: $u^2-9u+8=0$ (M1).
2. $(u-1)(u-8)=0$, so $u=1$ or $u=8$ (A1).
3. $x^3=1$ gives $x=1$; $x^3=8$ gives $x=2$ (M1, A1).

## Exam technique and mark-scheme wording

- "Solve" needs all real solutions. Write the $\pm$ in $x=\pm\sqrt{\dots}$ explicitly.
- Show the substitution line: "let $u=x^2$" earns the method mark even if the arithmetic later slips.
- State the reason for rejecting a value: "since $\sqrt{x}\ge0$" or "since $u=x^2$ cannot be negative".
- For exponential equations, do not jump from $2^x=4$ to $x=4/2$: solve it as $2^x=2^2$, so $x=2$.
- For $x^3=8$, there is only one real root: do not write $\pm2$.
- If the question says "hence", the substitution must be used; a different method may not earn the method mark.

## Common examiner mistakes

1. Forgetting the domain and keeping the negative value of $u=\sqrt{x}$. Correct: reject it and say why.
2. Writing $x=\pm\sqrt{2}$ but losing one of the other pair: both $u$ values give a pair of answers.
3. Treating $2^{2x}$ as $2^{x}\cdot2$ or $2^{2x}=4^x$ only. Correct: $2^{2x}=(2^x)^2$.
4. Using $u=x^3$ and writing $x=\pm\sqrt[3]{u}$ as two roots. Correct: there is one real cube root.
5. Failing to check that an answer satisfies the original equation after squaring.
6. Forgetting to solve for $x$ at all and giving the $u$ values as the final answer.
7. In $2^x=1$, writing no solution or $x=1$. Correct: $x=0$ because $2^0=1$.
8. Giving negative values of $u=x^2$ as valid solutions for real $x$.

## Self-check quiz

1. Solve $x^4-7x^2+12=0$.
2. Solve $2^{2x}-6\cdot2^x+8=0$.
3. Solve $x+4\sqrt{x}-5=0$ (remember the domain of $\sqrt{x}$).
4. Solve $x^6-7x^3-8=0$.
5. Explain why $u=-3$ must be rejected when solving an equation in $u=\sqrt{x}$.
6. Solve $x^4-13x^2+36=0$.
7. Solve $4^{x}-3\cdot2^x+2=0$ by using $u=2^x$.
8. Write the substitution you would use for $3x^2+2x-5=0$? (Careful: is this one of the disguised quadratics?)

```youtube
id: 84c100TyemU
title: A-Level Maths: B3-23 [Quadratics: Solving More Complicated Equations Using Quadratic Methods]
channel: TLMaths
```

## Self-check answers

1. $u=x^2$: $(u-3)(u-4)=0$, so $x=\pm\sqrt3$ or $x=\pm2$ (M1, M1, A1).
2. $u=2^x$: $u^2-6u+8=0$, $(u-2)(u-4)=0$, so $2^x=2$ or $2^x=4$, giving $x=1$ or $x=2$ (M1, A1, A1).
3. $u=\sqrt{x}$: $u^2+4u-5=0$, $(u+5)(u-1)=0$, so $u=1$ (reject $u=-5$), giving $x=1$ (M1, A1, A1).
4. $u=x^3$: $u^2-7u-8=0$, $(u-8)(u+1)=0$, so $x^3=8$ gives $x=2$, and $x^3=-1$ gives $x=-1$ (M1, A1, A1).
5. Because $\sqrt{x}$ is defined as the non-negative root, so it cannot equal a negative number (A1).
6. $u=x^2$: $(u-4)(u-9)=0$, so $x=\pm2$ or $x=\pm3$ (M1, A1, A1).
7. $4^x=(2^x)^2=u^2$: $u^2-3u+2=0$, $(u-1)(u-2)=0$, so $2^x=1$ or $2^x=2$, giving $x=0$ or $x=1$ (M1, A1, A1).
8. It is an ordinary quadratic in $x$, so no substitution is needed; solve directly (A1).
