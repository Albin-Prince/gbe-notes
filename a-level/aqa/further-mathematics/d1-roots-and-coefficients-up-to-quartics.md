**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, D1.

## What you need to know

**Analogy:** the roots of a polynomial are the people in a group, and the coefficients are the only group photo you are given. Vieta's formulae are the clues that read the group's total height, total pairwise products and overall product from the photo alone.

### 1. What a root is and why factors matter

A **polynomial** is an expression such as $x^3-6x^2+11x-6$. A **root** of the polynomial $P(x)$ is a number $\alpha$ with $P(\alpha)=0$. The **factor theorem** (A-level Maths) says: if $\alpha$ is a root, then $(x-\alpha)$ is a factor. So a polynomial of degree $n$ with roots $\alpha,\beta,\gamma,\ldots$ factorises as

$$P(x)=a(x-\alpha)(x-\beta)(x-\gamma)\cdots$$

where $a$ is the **leading coefficient** (the number in front of the highest power). Everything below comes from expanding this product and comparing coefficients.

### 2. Quadratics

Expand $a(x-\alpha)(x-\beta)=ax^2-a(\alpha+\beta)x+a\alpha\beta$ and compare with $ax^2+bx+c$:

$$\alpha+\beta=-\frac{b}{a},\qquad \alpha\beta=\frac{c}{a}.$$

For the **monic** (leading coefficient 1) case $x^2+px+q=0$ this is $\alpha+\beta=-p$ and $\alpha\beta=q$.

### 3. Cubics

Expand the monic cubic $x^3+px^2+qx+r=(x-\alpha)(x-\beta)(x-\gamma)$. The right side is

$$x^3-(\alpha+\beta+\gamma)x^2+(\alpha\beta+\beta\gamma+\gamma\alpha)x-\alpha\beta\gamma.$$

Compare coefficients:

$$\sum\alpha=\alpha+\beta+\gamma=-p,\qquad \sum\alpha\beta=\alpha\beta+\beta\gamma+\gamma\alpha=q,\qquad \alpha\beta\gamma=-r.$$

The symbol $\sum\alpha\beta$ means the sum over all **pairs** of roots; for three roots there are 3 pairs.

### 4. Quartics

For the monic quartic $x^4+px^3+qx^2+rx+s=(x-\alpha)(x-\beta)(x-\gamma)(x-\delta)$:

$$\sum\alpha=-p,\qquad \sum\alpha\beta=q,\qquad \sum\alpha\beta\gamma=-r,\qquad \alpha\beta\gamma\delta=s.$$

$\sum\alpha\beta$ now has $\binom{4}{2}=6$ terms and $\sum\alpha\beta\gamma$ has $\binom{4}{3}=4$ terms. The signs alternate $+,-,+,-$ starting from the $x^3$ coefficient: the sum of $k$ roots multiplied together carries $(-1)^k$ times the coefficient of $x^{n-k}$.

### 5. General leading coefficient

If the polynomial is $ax^4+bx^3+cx^2+dx+e$ with $a\ne 0$, **divide every term by $a$ first**:

$$x^4+\frac{b}{a}x^3+\frac{c}{a}x^2+\frac{d}{a}x+\frac{e}{a}=0.$$

Then $p=\frac{b}{a}$, $q=\frac{c}{a}$, $r=\frac{d}{a}$, $s=\frac{e}{a}$ in the table above. For example, for $ax^3+bx^2+cx+d=0$: $\sum\alpha=-\frac{b}{a}$, $\sum\alpha\beta=\frac{c}{a}$, $\alpha\beta\gamma=-\frac{d}{a}$.

### 6. Derived symmetric sums you must know

A **symmetric function** of the roots is unchanged when the roots are swapped. Every symmetric function can be written using the elementary sums $\sum\alpha$, $\sum\alpha\beta$, and so on. Learn these three derivations, not just the results.

1. **Sum of squares** (any number of roots):
$$\sum\alpha^2=\left(\sum\alpha\right)^2-2\sum\alpha\beta.$$
Reason: $\left(\sum\alpha\right)^2=\sum\alpha^2+2\sum\alpha\beta$; the cross terms each appear twice.

2. **Sum of cubes** (three roots $\alpha,\beta,\gamma$):
$$\sum\alpha^3=\left(\sum\alpha\right)^3-3\left(\sum\alpha\right)\left(\sum\alpha\beta\right)+3\alpha\beta\gamma.$$
Reason: expanding $(\sum\alpha)^3$ gives $\sum\alpha^3+3\sum_{\text{sym}}\alpha^2\beta+6\alpha\beta\gamma$, and $\sum_{\text{sym}}\alpha^2\beta=(\sum\alpha)(\sum\alpha\beta)-3\alpha\beta\gamma$.

3. **Sum of reciprocals** (three roots):
$$\frac1\alpha+\frac1\beta+\frac1\gamma=\frac{\alpha\beta+\beta\gamma+\gamma\alpha}{\alpha\beta\gamma}=\frac{\sum\alpha\beta}{\alpha\beta\gamma}.$$
For four roots: $\sum\frac1\alpha=\frac{\sum\alpha\beta\gamma}{\alpha\beta\gamma\delta}$.

From Vieta, for a cubic $x^3+px^2+qx+r=0$ these become $\sum\alpha^2=p^2-2q$, $\sum\alpha^3=-p^3+3pq-3r$ and $\sum\frac1\alpha=-\frac{q}{r}$.

### 7. Method: answering a roots-and-coefficients question

1. Write down the roots you are using ($\alpha,\beta,\gamma$ for a cubic; add $\delta$ for a quartic).
2. Divide by the leading coefficient if it is not 1.
3. Write the Vieta relations you need, taking care with signs.
4. Express the target in terms of $\sum\alpha$, $\sum\alpha\beta$, $\alpha\beta\gamma$ (use the identities in section 6).
5. Substitute and simplify to an exact value (surd or fraction).
6. Check plausibility: for real roots the sum of squares cannot be negative, and a quick numerical check is cheap.

### 8. Building a polynomial from its roots

The monic polynomial with roots $\alpha,\beta,\gamma$ is

$$x^3-\left(\sum\alpha\right)x^2+\left(\sum\alpha\beta\right)x-\alpha\beta\gamma.$$

So if you know the symmetric sums you can write the equation immediately, then multiply by any constant $a\ne0$ if a non-monic answer is wanted.

## Key terms

| Term | Meaning |
| --- | --- |
| Polynomial | An expression of the form $a_nx^n+\dots+a_1x+a_0$ with whole-number powers of $x$ |
| Degree | The highest power of $x$ in the polynomial |
| Root | A value $\alpha$ with $P(\alpha)=0$ |
| Factor theorem | If $\alpha$ is a root then $(x-\alpha)$ is a factor of $P(x)$ |
| Leading coefficient | The constant $a$ multiplying the highest power of $x$ |
| Monic | A polynomial whose leading coefficient is 1 |
| Vieta's formulae | Equations linking sums and products of roots to the coefficients |
| Elementary symmetric sum | One of $\sum\alpha$, $\sum\alpha\beta$, $\sum\alpha\beta\gamma,\dots$ |
| Symmetric function | A function of the roots that is unchanged when roots are swapped |
| Power sum | $\sum\alpha^k$ for a fixed power $k$ |
| Pairwise sum | $\sum\alpha\beta$, the sum of all products of two roots |
| Reciprocal root | $1/\alpha$ for a root $\alpha$ |
| Expansion | Multiplying out brackets to write a polynomial as a sum of terms |

## Worked examples

### Example 1: cubic with known integer roots (4 marks)

The roots of $x^3-6x^2+11x-6=0$ are $\alpha,\beta,\gamma$. Find (a) $\sum\frac1\alpha$, (b) $\sum\alpha^2$, (c) $\sum\alpha^3$. (4 marks)

**Solution**

1. Monic cubic with $p=-6$, $q=11$, $r=-6$, so $\sum\alpha=6$, $\sum\alpha\beta=11$, $\alpha\beta\gamma=6$. (1 mark)
2. (a) $\sum\frac1\alpha=\frac{\sum\alpha\beta}{\alpha\beta\gamma}=\frac{11}{6}$. (1 mark)
3. (b) $\sum\alpha^2=(\sum\alpha)^2-2\sum\alpha\beta=36-22=14$. (1 mark)
4. (c) $\sum\alpha^3=(\sum\alpha)^3-3(\sum\alpha)(\sum\alpha\beta)+3\alpha\beta\gamma=216-3(6)(11)+18=216-198+18=36$. (1 mark)
5. Check: the roots are $1,2,3$, so $\sum\alpha^2=1+4+9=14$ and $\sum\alpha^3=1+8+27=36$.

### Example 2: quartic with leading coefficient 2 (3 marks)

The roots of $2x^4-5x^3+7x-3=0$ are $\alpha,\beta,\gamma,\delta$. Find $\sum\alpha$, $\sum\alpha\beta$, $\sum\alpha\beta\gamma$, $\alpha\beta\gamma\delta$ and $\sum\alpha^2$. (3 marks)

**Solution**

1. Divide by 2: $x^4-\frac52x^3+0x^2+\frac72x-\frac32=0$, so $p=-\frac52$, $q=0$, $r=\frac72$, $s=-\frac32$. (1 mark)
2. $\sum\alpha=\frac52$, $\sum\alpha\beta=0$, $\sum\alpha\beta\gamma=-\frac72$, $\alpha\beta\gamma\delta=-\frac32$. (1 mark)
3. $\sum\alpha^2=(\sum\alpha)^2-2\sum\alpha\beta=\frac{25}{4}-0=\frac{25}{4}$. (1 mark)

### Example 3: write the cubic from its symmetric sums (2 marks)

A cubic has roots with $\alpha+\beta+\gamma=2$, $\alpha\beta+\beta\gamma+\gamma\alpha=-5$ and $\alpha\beta\gamma=-6$. Write its equation.

**Solution**

1. $x^3-(\sum\alpha)x^2+(\sum\alpha\beta)x-\alpha\beta\gamma=0$ (M1)
2. $x^3-2x^2-5x+6=0$ (A1). Check: $x=1$ gives $1-2-5+6=0$, and $x^3-2x^2-5x+6=(x-1)(x-3)(x+2)$.

### Example 4: finding an unknown coefficient (3 marks)

The roots $\alpha,\beta,\gamma$ of $x^3+px^2+6x-4=0$ satisfy $\sum\alpha^2=4$. Find the possible values of $p$.

**Solution**

1. Vieta: $\sum\alpha=-p$, $\sum\alpha\beta=6$, $\alpha\beta\gamma=4$. (1 mark)
2. $\sum\alpha^2=(\sum\alpha)^2-2\sum\alpha\beta=p^2-12$. (1 mark)
3. $p^2-12=4$ gives $p^2=16$, so $p=\pm4$. (1 mark)

## Exam technique and mark-scheme wording

- Quote Vieta's relations **with the letters of the roots**: write "$\alpha+\beta+\gamma=6$, $\alpha\beta+\beta\gamma+\gamma\alpha=11$, $\alpha\beta\gamma=6$" rather than "sum $=6$". This earns the first method mark and shows what you are using.
- When a question says "**find** $\sum\alpha^2$" the answer must be a number; when it says "**express** $\sum\alpha^2$ in terms of $p$ and $q$" leave the answer in terms of $p$ and $q$. Exact forms (fractions, surds) are expected unless a degree of accuracy is asked for.
- Show the identity before substituting: "$(\sum\alpha)^2=\sum\alpha^2+2\sum\alpha\beta$" (M1), then the numbers (A1). A bare answer with no identity loses the method mark.
- "**Form the equation**" means write the polynomial and set it equal to zero, then simplify to integer coefficients if the question wants "in the form $x^3+ax^2+bx+c=0$" with integers. Do not leave fractions.
- For quartics, write out all four symmetric sums before using any; examiners look for the six pairwise terms and the four triple products being handled correctly (AO1 precise use of notation).
- A quick check in AO2 style questions: if the roots are small integers, substitute to test the final polynomial. If the question says "**hence**", reuse the symmetric sums you already found in the previous part.
- Non-monic polynomials: the first line of your solution should be "Dividing by $a$: ..." so the leading coefficient is visibly 1 before Vieta is quoted.

## Common examiner mistakes

1. **Wrong sign on the sum of roots.** For a monic cubic $x^3+px^2+qx+r=0$, the sum is $-p$, not $p$. The sign pattern is $-,+,-$ for sum, pairwise sum, product.
2. **Forgetting to divide by the leading coefficient.** For $2x^3+4x^2-x+6=0$, $\sum\alpha\beta=\frac{-1}{2}$, not $-1$; $\alpha\beta\gamma=-\frac{6}{2}=-3$, not $-6$.
3. **Forgetting the factor 2 in the sum of squares.** $\sum\alpha^2=(\sum\alpha)^2-2\sum\alpha\beta$; writing $(\sum\alpha)^2-\sum\alpha\beta$ is wrong. For roots $1,2,3$ it gives $36-11=25$ instead of $14$.
4. **Missing terms in pairwise sums.** A quartic has 6 pairwise products and 4 triple products; forgetting one makes the answer wrong. Count the terms.
5. **Mixing up which product has which sign.** For a cubic the constant term is $-\alpha\beta\gamma$; for a quartic it is $+\alpha\beta\gamma\delta$. A positive product with a positive constant term is correct for a quartic.
6. **Treating $\sum\alpha^2$ as $(\sum\alpha)^2$.** These are equal only when $\sum\alpha\beta=0$; cross terms matter.
7. **Using Vieta on a non-monic polynomial as if it were monic.** Dividing by the leading coefficient is not optional.
8. **Quoting $\sum\alpha$ for a cubic as if it were two roots.** For a cubic with roots $\alpha,\beta,\gamma$, the sum of all three is $-p$; the sum of two roots is not a Vieta result.

## Self-check quiz

1. The roots of $3x^2-7x+2=0$ are $\alpha,\beta$. Find $\alpha+\beta$ and $\alpha\beta$.
2. The roots of $x^3+5x^2-4x+3=0$ are $\alpha,\beta,\gamma$. State $\sum\alpha$, $\sum\alpha\beta$ and $\alpha\beta\gamma$.
3. The roots of $x^3-2x^2+5x-4=0$ are $\alpha,\beta,\gamma$. Find $\sum\frac1\alpha$.
4. The roots of $x^4-3x^2+2x-1=0$ are $\alpha,\beta,\gamma,\delta$. Find $\sum\alpha^2$.
5. The roots of $x^3-6x^2+11x-6=0$ are $\alpha,\beta,\gamma$. Find $\sum\alpha^3$.
6. The roots of $2x^3+4x^2-x+6=0$ are $\alpha,\beta,\gamma$. Find $\alpha\beta\gamma$.
7. The roots $\alpha,\beta,\gamma$ of $x^3+px^2+3x-2=0$ satisfy $\sum\alpha^2=10$. Find the possible values of $p$.
8. A cubic has roots with $\alpha+\beta+\gamma=2$, $\alpha\beta+\beta\gamma+\gamma\alpha=-5$ and $\alpha\beta\gamma=-6$. Write its equation.

```youtube
id: JzEUNPIsizM
title: A-Level Further Maths D1-04 Roots of Polynomials: Roots of Cubics
channel: TLMaths
```

```youtube
id: AKtpXJhyzMo
title: A-Level Further Maths D1-07 Roots of Polynomials: Roots of Quartics
channel: TLMaths
```

## Self-check answers

1. Divide by 3: $x^2-\frac73x+\frac23=0$. So $\alpha+\beta=\frac73$ and $\alpha\beta=\frac23$. (Each 1 mark)
2. Monic, $p=5$, $q=-4$, $r=3$: $\sum\alpha=-5$, $\sum\alpha\beta=-4$, $\alpha\beta\gamma=-3$. (1 mark for all three)
3. $\sum\frac1\alpha=\frac{\sum\alpha\beta}{\alpha\beta\gamma}=\frac{5}{4}$. (M1 for the ratio, A1)
4. $p=0$, $q=-3$: $\sum\alpha^2=(0)^2-2(-3)=6$. (M1 for $(\sum\alpha)^2-2\sum\alpha\beta$, A1)
5. $\sum\alpha^3=216-3(6)(11)+3(6)=36$. (M1 for the identity, A1; roots $1,2,3$ confirm it)
6. $\alpha\beta\gamma=-\frac{d}{a}=-\frac{6}{2}=-3$. (M1 for dividing by 2, A1)
7. $\sum\alpha=-p$, $\sum\alpha\beta=3$: $p^2-2(3)=10$, so $p^2=16$ and $p=\pm4$. (M1 for $p^2-6$, A1 for $p^2=16$, A1 for both values)
8. $x^3-2x^2-5x+6=0$. (M1 for $x^3-(\sum\alpha)x^2+(\sum\alpha\beta)x-\alpha\beta\gamma$, A1)
