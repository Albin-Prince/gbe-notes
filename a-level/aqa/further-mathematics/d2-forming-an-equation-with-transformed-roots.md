**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, D2.

## What you need to know

**Analogy:** the original equation is a machine that only accepts the old roots as keys. To make a machine for new roots, you work out what old key produces each new root and feed that back in. Substituting $x$ in terms of the new variable is exactly that: write the old root as a formula in the new one, then put it into the old equation.

### 1. The idea

Suppose $P(x)=0$ has roots $\alpha,\beta,\gamma$. You want a new equation whose roots are $w_1,w_2,w_3$, where each $w$ is made from an old root by a rule: $w=\alpha+2$, $w=2\alpha$, $w=1/\alpha$, $w=\alpha^2$, and so on. Because the rule works the same way for every root, the new roots are $f(\alpha),f(\beta),f(\gamma)$ for one function $f$.

The **substitution method**:

1. Write the link between the new root $w$ and the old root $x$: $w=f(x)$.
2. Rearrange to make $x$ the subject: $x=f^{-1}(w)$.
3. Replace $x$ in the original equation $P(x)=0$ by that expression in $w$.
4. Simplify. Multiply out any fractions.
5. If a monic or integer-coefficient equation is asked for, divide or multiply so the leading coefficient is 1 or a convenient integer.

### 2. Linear transformations $w=kx+c$

If $w=kx+c$ with $k\ne0$, then $x=\frac{w-c}{k}$. Substitute this for $x$ in $P(x)=0$ and simplify.

For example, to get roots $\alpha+2$ from $P(x)=0$, put $x=y-2$:

$$P(y-2)=0.$$

The new sum of roots follows from Vieta: for $n$ roots, $\sum w=\sum(k\alpha+c)=k\sum\alpha+nc$, so the new $x^{n-1}$ coefficient is $-\left(k\sum\alpha+nc\right)$. This is a quick check on your expansion.

1. Write the old Vieta sums: $\sum\alpha$, $\sum\alpha\beta,\dots$
2. Compute the new sum $\sum w=k\sum\alpha+nc$ (for $n$ roots) to check the sign and size of the new coefficient.
3. Carry out the substitution to get the whole equation, including the terms Vieta cannot check quickly.
4. Check the product: for $w=k\alpha+c$ the product is not a simple multiple of the old product unless $c=0$.

### 3. Reciprocals $w=1/\alpha$

Put $x=1/w$ in $P(x)=0$:

$$a\left(\frac1w\right)^3+b\left(\frac1w\right)^2+c\left(\frac1w\right)+d=0.$$

Multiply by $w^3$:

$$dw^3+cw^2+bw+a=0.$$

So the equation with reciprocal roots is obtained by **reversing the coefficients** of $ax^3+bx^2+cx+d=0$. For a quadratic $ax^2+bx+c=0$ it becomes $cw^2+bw+a=0$, and for a quartic $ax^4+bx^3+cx^2+dx+e=0$ it becomes $ew^4+dw^3+cw^2+bw+a=0$. This works as long as the constant term is not zero (no root is 0).

### 4. Squares $w=\alpha^2$

If $w=\alpha^2$ then $\alpha=\pm\sqrt w$, and both signs must lead to a root of the new equation. One clean way is the **even/odd split**.

Write $P(x)=x^3+px^2+qx+r$ as $P(x)=E(x)+O(x)$, where $E(x)=px^2+r$ contains the even powers and $O(x)=x^3+qx=x(x^2+q)$ contains the odd powers. Since $P(\alpha)=0$ gives $E(\alpha)=-O(\alpha)$, squaring gives $E(\alpha)^2=O(\alpha)^2$. Put $x^2=w$:

$$(pw+r)^2=w(w+q)^2.$$

Expand and collect to get a cubic in $w$ whose roots are $\alpha^2,\beta^2,\gamma^2$. For a quartic $x^4+px^3+qx^2+rx+s$, split $P(x)=(px^3+rx)+(x^4+qx^2+s)$ and substitute $x^2=w$: the odd part is $x(pw+r)$ and the even part is $w^2+qw+s$. The same squaring step gives $(w^2+qw+s)^2=w(pw+r)^2$, a quartic in $w$.

A second route uses symmetric sums directly. For a cubic with roots $\alpha,\beta,\gamma$ and $w=\alpha^2$ etc.:

$$\sum w=\sum\alpha^2=\left(\sum\alpha\right)^2-2\sum\alpha\beta,$$

$$\sum w_iw_j=\sum\alpha^2\beta^2=\left(\sum\alpha\beta\right)^2-2\alpha\beta\gamma\sum\alpha,$$

$$w_1w_2w_3=(\alpha\beta\gamma)^2.$$

Then the monic cubic for the squares is $w^3-(\sum w)w^2+(\sum w_iw_j)w-w_1w_2w_3=0$. For a quadratic $x^2+px+q=0$ the squares satisfy $w^2-(p^2-2q)w+q^2=0$.

### 5. Choosing the quickest method

| New roots | Best method | Check |
| --- | --- | --- |
| $k\alpha+c$ | substitute $x=(w-c)/k$ | new sum $=k\sum\alpha+nc$ |
| $1/\alpha$ | reverse the coefficients | new sum $=$ pairwise sum / product |
| $\alpha^2$ | even/odd split or symmetric sums | new sum $=\sum\alpha^2$, new product $=(\text{product})^2$ |

### 6. Method: answer template

1. State the substitution for $x$ in terms of $w$ (or $y$).
2. Substitute into the original equation, keeping brackets.
3. Expand carefully, collecting powers of $w$ in descending order.
4. Clear fractions by multiplying by a suitable power.
5. Check the sum of roots and (if easy) the product against Vieta on the original.
6. Write the final equation as "$=0$" in the required form.

## Key terms

| Term | Meaning |
| --- | --- |
| Transformed roots | New roots produced from old roots by a rule, such as $\alpha+2$ or $1/\alpha$ |
| Substitution method | Replace the old variable $x$ by an expression in the new variable $w$ |
| Linear transformation | A rule $w=k\alpha+c$ with constants $k\ne0$ and $c$ |
| Reciprocal roots | The roots $1/\alpha,1/\beta,\dots$ of the reversed-coefficient equation |
| Reverse coefficients | The rule for reciprocal roots: $a,b,c,d$ becomes $d,c,b,a$ |
| Even/odd split | Writing $P(x)=E(x)+O(x)$ to eliminate $\pm\sqrt w$ when squaring |
| Monic | Leading coefficient equal to 1 |
| Clear fractions | Multiply through so no denominators remain |
| Vieta's formulae | Links between $\sum\alpha$, $\sum\alpha\beta$, $\alpha\beta\gamma$ and the coefficients |
| Symmetric sum route | Using $\sum\alpha^2$, $(\sum\alpha\beta)^2-2\alpha\beta\gamma\sum\alpha$, $(\alpha\beta\gamma)^2$ directly |
| Consistency check | Comparing the new sum or product of roots with the value predicted from the old |
| Leading coefficient | The multiplier of the highest power of $w$ in the new equation |

## Worked examples

### Example 1: linear transformation (4 marks)

The roots of $x^3-2x^2+3x-4=0$ are $\alpha,\beta,\gamma$. Form the monic cubic whose roots are $\alpha+2$, $\beta+2$, $\gamma+2$. (4 marks)

**Solution**

1. Let $y=\alpha+2$, so $x=y-2$. (M1)
2. Substitute: $(y-2)^3-2(y-2)^2+3(y-2)-4=0$. (M1)
3. Expand: $(y^3-6y^2+12y-8)-2(y^2-4y+4)+3y-6-4$
$=y^3-6y^2+12y-8-2y^2+8y-8+3y-10$
$=y^3-8y^2+23y-26$. (A1)
4. The equation is $y^3-8y^2+23y-26=0$. Check with Vieta: old sum $=2$, so new sum $=2+3(2)=8$, giving $-8y^2$ ✓; new product $=26$, giving constant $-26$ ✓. (A1)

### Example 2: reciprocal roots (3 marks)

The roots of $x^3-2x^2+3x-4=0$ are $\alpha,\beta,\gamma$. Form the equation whose roots are $\frac1\alpha,\frac1\beta,\frac1\gamma$, with integer coefficients. (3 marks)

**Solution**

1. Put $x=\frac1y$: $\frac1{y^3}-\frac2{y^2}+\frac3y-4=0$. (M1)
2. Multiply by $y^3$: $1-2y+3y^2-4y^3=0$. (A1)
3. Multiply by $-1$: $4y^3-3y^2+2y-1=0$. (A1)
Check: new sum $=\frac34=\frac{\sum\alpha\beta}{\alpha\beta\gamma}=\frac34$ ✓.

### Example 3: roots squared (5 marks)

The roots of $x^3-2x^2+3x-4=0$ are $\alpha,\beta,\gamma$. Form the monic cubic whose roots are $\alpha^2,\beta^2,\gamma^2$. (5 marks)

**Solution**

1. With $y=\alpha^2$, split $P(x)=x^3-2x^2+3x-4$ into even part $E(x)=-2x^2-4$ and odd part $O(x)=x^3+3x=x(x^2+3)$.
2. $P(x)=0$ gives $E(x)=-O(x)$, so $E(x)^2=O(x)^2$. (M1)
3. Substitute $x^2=y$: $(-2y-4)^2=y(y+3)^2$. (M1)
4. Expand: $4y^2+16y+16=y(y^2+6y+9)=y^3+6y^2+9y$. (M1)
5. Collect: $y^3+2y^2-7y-16=0$. (A1)
6. Check: new sum $=-2=\sum\alpha^2=2^2-2(3)=-2$ ✓; new product $=16=(\alpha\beta\gamma)^2=4^2$ ✓. (A1)

### Example 4: simple quadratic check (3 marks)

The roots of $x^2-5x+6=0$ are $\alpha,\beta$. Form the equation whose roots are $2\alpha-3$ and $2\beta-3$.

**Solution**

1. Let $y=2\alpha-3$, so $x=\frac{y+3}{2}$. (M1)
2. Substitute: $\left(\frac{y+3}{2}\right)^2-5\left(\frac{y+3}{2}\right)+6=0$. (M1)
3. Multiply by 4: $(y+3)^2-10(y+3)+24=y^2+6y+9-10y-30+24=y^2-4y+3=0$. (A1)
Check: old roots $2,3$ give new roots $1,3$, whose equation is $y^2-4y+3=0$ ✓.

## Exam technique and mark-scheme wording

- The first mark in a transformation question is for the **substitution stated clearly**: write "Let $y=\alpha+2$ so $x=y-2$" (M1). Jumping straight to an expansion with no stated substitution loses marks.
- "**Form an equation**" means write a polynomial equal to 0; if the question says "with integer coefficients", clear every fraction and say so. If it says "monic", make the leading coefficient 1.
- "**Hence**" questions build: the new sum or product you worked out in part (a) is used to check or to finish part (b), so write the check out; it costs one line and can earn the final accuracy mark.
- For reciprocal roots, the reversed-coefficient result earns marks only if you show the substitution $x=1/y$ and the multiplication by $y^n$ at least once; after that you can quote it.
- For $\alpha^2$, name the method: "using $E(x)^2=O(x)^2$ with $x=\sqrt y$" or "using symmetric sums". Mark schemes accept either, but the identities must be shown before the numbers.
- Exact forms are expected; surds and fractions stay exact. If a root is 0 the reciprocal equation is not valid, so say "assuming no root is zero" if the question asks you to discuss validity (AO2).
- AO3 questions may ask for a transformation of a cubic into a quadratic (for example, roots $\alpha+\beta$, $\beta+\gamma$, $\gamma+\alpha$): handle those by finding $\sum$ and $\alpha\beta$ first rather than by blind substitution.

## Common examiner mistakes

1. **Substituting $x=y+2$ when you want roots $\alpha+2$.** If $y=x+2$ then $x=y-2$. Check with one root: $\alpha=2$ should give $y=4$, and $y=x+2$ gives 4, so $x=y-2$ is correct; $x=y+2$ would give 6.
2. **Forgetting to clear fractions.** For linear transformations with $k\ne1$ (for example $y=2\alpha-3$), multiply through so the equation has integer coefficients; leaving halves loses the final mark.
3. **Reversing the coefficients wrongly for reciprocals.** For $ax^3+bx^2+cx+d=0$ the reciprocal equation is $dw^3+cw^2+bw+a=0$; do not change any signs.
4. **Squaring without both signs for $\alpha^2$.** Writing $x=\sqrt y$ and expanding gives terms in $\sqrt y$; the even/odd squaring step is what removes them. Missing it gives an equation that is not a polynomial in $y$.
5. **Dropping the sign in $E(x)^2=O(x)^2$.** $P(x)=0$ gives $E=-O$, and squaring removes the sign; expanding $(E-O)(E+O)$ directly is another safe way to write it.
6. **Not checking the new sum.** Vieta predicts the new $x^{n-1}$ coefficient in seconds; an unchecked sign slip there is a common avoidable error.
7. **Using the symmetric-sum identities for squares of a cubic on a quartic.** The pairwise sum of squares for three roots is $(\sum\alpha\beta)^2-2\alpha\beta\gamma\sum\alpha$; a quartic has extra terms. Count the roots first.
8. **Assuming the transformed equation is monic when it is not.** Substituting $x=y-2$ into a monic polynomial keeps it monic, but $x=1/y$ gives a leading coefficient equal to the old constant term; divide if "monic" is asked for.

## Self-check quiz

1. The roots of $x^2-5x+6=0$ are $\alpha,\beta$. Form the equation with roots $\alpha+1$ and $\beta+1$.
2. The roots of $x^3-2x^2+3x-4=0$ are $\alpha,\beta,\gamma$. Form the monic cubic with roots $2\alpha,2\beta,2\gamma$.
3. The roots of $x^2+3x+1=0$ are $\alpha,\beta$. Form the equation with roots $1/\alpha$ and $1/\beta$.
4. The roots of $x^3+2x^2-5x+1=0$ are $\alpha,\beta,\gamma$. Form the equation with roots $1/\alpha,1/\beta,1/\gamma$.
5. The roots of $x^2-4x+1=0$ are $\alpha,\beta$. Form the equation with roots $\alpha^2$ and $\beta^2$.
6. The roots of $x^3-3x^2+2x-1=0$ are $\alpha,\beta,\gamma$. Form the monic cubic with roots $\alpha-1,\beta-1,\gamma-1$.
7. The roots of $x^3-2x^2+x-3=0$ are $\alpha,\beta,\gamma$. Form the equation with roots $3\alpha,3\beta,3\gamma$.
8. The roots of $x^3-x^2+2x-3=0$ are $\alpha,\beta,\gamma$. Form the monic cubic with roots $\alpha^2,\beta^2,\gamma^2$.

```youtube
id: uHJNZ-sV3qk
title: A-Level Further Maths D2-01 Roots of Polynomials: Forming New Equations Part 1
channel: TLMaths
```

## Self-check answers

1. Roots are $2,3$, so new roots $3,4$: $y^2-7y+12=0$. (M1 for $x=y-1$, A1)
2. Let $y=2\alpha$, so $x=\frac y2$: $\frac{y^3}{8}-2\frac{y^2}{4}+3\frac y2-4=0$; multiply by 8: $y^3-4y^2+12y-32=0$. (M1 substitution, M1 expand, A1)
3. Reverse coefficients of $x^2+3x+1$: $y^2+3y+1=0$. Check: $\frac{1}{\alpha}+\frac{1}{\beta}=\frac{\alpha+\beta}{\alpha\beta}=-3$ ✓. (M1 for $x=1/y$, A1)
4. Reverse $1,2,-5,1$: $y^3-5y^2+2y+1=0$. (M1 for $x=1/y$ and multiplying by $y^3$, A1)
5. Sum of squares $=4^2-2(1)=14$, product $=1$: $y^2-14y+1=0$. (M1 for $p^2-2q$, A1)
6. $x=y+1$: $(y+1)^3-3(y+1)^2+2(y+1)-1=y^3-y-1=0$. (M1 substitution, A1)
7. $x=\frac y3$: $\frac{y^3}{27}-\frac{2y^2}{9}+\frac y3-3=0$; multiply by 27: $y^3-6y^2+9y-81=0$. (M1 substitution, M1 clear fractions, A1)
8. With $p=-1$, $q=2$, $r=-3$: $\sum\alpha^2=1-4=-3$; $(\sum\alpha\beta)^2-2\alpha\beta\gamma\sum\alpha=4-2(-3)(-1)=-2$; product $=(-3)^2=9$. Equation $y^3+3y^2-2y-9=0$. (M1 for each sum, A1)
