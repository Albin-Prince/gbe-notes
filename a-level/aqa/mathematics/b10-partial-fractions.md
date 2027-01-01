**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, B10.

## What you need to know

A **rational expression** is a fraction with polynomials on top and bottom, such as $\frac{5x+1}{(x-1)(x+2)}$. **Partial fractions** means writing it as a sum of simpler fractions whose denominators are the factors of the original denominator. The split is useful for integration and for binomial expansions.

**Analogy:** adding fractions the other way round. You know $\frac12+\frac13=\frac56$. Partial fractions unpicks $\frac56$ back into $\frac12+\frac13$. Here the "denominators" are brackets like $(x-1)$ and $(x+2)$.

### 1. Proper and improper

A fraction is **proper** if the degree of the numerator is less than the degree of the denominator. It is **improper** if the degree on top is the same or higher.

- If the fraction is improper, divide first: numerator $\div$ denominator gives a quotient plus a proper remainder. Split only the remainder.
- For example $\frac{x^2+5x+3}{(x+1)(x+2)}=\frac{x^2+5x+3}{x^2+3x+2}=1+\frac{2x+1}{(x+1)(x+2)}$.

### 2. Distinct linear factors

For $\frac{px+q}{(x-a)(x-b)}$ with $a\ne b$, write
$$\frac{px+q}{(x-a)(x-b)}=\frac{A}{x-a}+\frac{B}{x-b}.$$

Method:
1. Multiply both sides by $(x-a)(x-b)$ to get $px+q=A(x-b)+B(x-a)$.
2. Put $x=a$: the $B$ term vanishes, so $A=\frac{pa+q}{a-b}$.
3. Put $x=b$: the $A$ term vanishes, so $B=\frac{pb+q}{b-a}$.
4. (Or compare coefficients of $x$ and the constant.) Check by adding the two fractions back.

This short cut (putting each factor equal to zero) is called the **cover-up method**.

### 3. Repeated linear factors

For a repeated factor $(x-b)^2$, the split needs a term for each power:
$$\frac{px^2+qx+r}{(x-a)(x-b)^2}=\frac{A}{x-a}+\frac{B}{x-b}+\frac{C}{(x-b)^2}.$$

Note the numerator of the squared term is a constant $C$, not a linear expression. Method:
1. Multiply through: $px^2+qx+r=A(x-b)^2+B(x-a)(x-b)+C(x-a)$.
2. Put $x=a$ to find $A$.
3. Put $x=b$ to find $C$.
4. Compare coefficients (say of $x^2$) to find $B$.

### 4. Three linear factors

For three distinct linear factors the split has three terms $\frac{A}{x-a}+\frac{B}{x-b}+\frac{C}{x-c}$. Find $A$, $B$, $C$ by substituting $x=a$, $x=b$, $x=c$ in turn, or by comparing coefficients.

### 5. Checking your answer

Always check with one easy value of $x$ (not a forbidden value) or by combining the partial fractions. In an exam, a quick numerical check catches sign errors.

## Key terms

| Term | Meaning |
| --- | --- |
| Rational expression | A fraction of two polynomials |
| Proper fraction | Numerator degree less than denominator degree |
| Improper fraction | Numerator degree same as or higher than denominator degree |
| Partial fraction | One term in the split of a rational expression |
| Linear factor | A bracket of the form $x-a$ |
| Repeated factor | A factor $(x-a)^2$ appearing twice |
| Cover-up method | Substituting the value that makes a factor zero to find its constant |
| Identity | An equation true for all values of $x$ |
| Comparing coefficients | Equating the numbers of $x^2$, $x$ and constants on both sides |
| Algebraic division | Dividing the numerator by the denominator to remove a whole-number or polynomial part |

## Worked examples

### Example 1: two distinct linear factors (5 marks)

Express $\frac{5x+1}{(x-1)(x+2)}$ in partial fractions.

1. Write $\frac{5x+1}{(x-1)(x+2)}=\frac{A}{x-1}+\frac{B}{x+2}$. (M1)
2. Multiply out: $5x+1=A(x+2)+B(x-1)$. (M1)
3. Put $x=1$: $6=3A$, so $A=2$. (A1)
4. Put $x=-2$: $-9=-3B$, so $B=3$. (A1)
5. So $\frac{5x+1}{(x-1)(x+2)}=\frac{2}{x-1}+\frac{3}{x+2}$. Check at $x=0$: left $=-\frac12$; right $=-2+\frac32=-\frac12$. (A1)

### Example 2: a repeated linear factor (6 marks)

Express $\frac{6x-2}{(x-3)(x+1)^2}$ in partial fractions.

1. Write $\frac{6x-2}{(x-3)(x+1)^2}=\frac{A}{x-3}+\frac{B}{x+1}+\frac{C}{(x+1)^2}$. (M1)
2. Multiply out: $6x-2=A(x+1)^2+B(x-3)(x+1)+C(x-3)$. (M1)
3. Put $x=3$: $16=16A$, so $A=1$. (A1)
4. Put $x=-1$: $-8=-4C$, so $C=2$. (A1)
5. Compare $x^2$ coefficients: $0=A+B$, so $B=-1$. (M1)
6. So $\frac{6x-2}{(x-3)(x+1)^2}=\frac{1}{x-3}-\frac{1}{x+1}+\frac{2}{(x+1)^2}$. Check at $x=0$: left $=\frac{-2}{(-3)(1)}=\frac23$; right $=-\frac13-1+2=\frac23$. (A1)

### Example 3: an improper fraction (6 marks)

Express $\frac{x^2+5x+3}{(x+1)(x+2)}$ in partial fractions.

1. Denominator: $(x+1)(x+2)=x^2+3x+2$. Degrees are equal, so divide: $\frac{x^2+5x+3}{x^2+3x+2}=1+\frac{2x+1}{(x+1)(x+2)}$. (M1 A1)
2. Write $\frac{2x+1}{(x+1)(x+2)}=\frac{A}{x+1}+\frac{B}{x+2}$. (M1)
3. Multiply out: $2x+1=A(x+2)+B(x+1)$.
4. Put $x=-1$: $-1=A$, so $A=-1$. Put $x=-2$: $-3=-B$, so $B=3$. (A1 A1)
5. So $\frac{x^2+5x+3}{(x+1)(x+2)}=1-\frac{1}{x+1}+\frac{3}{x+2}$. (A1)

### Example 4: three distinct linear factors (6 marks)

Express $\frac{4x^2+4x-2}{(x-1)(x+1)(x+2)}$ in partial fractions.

1. Write $\frac{4x^2+4x-2}{(x-1)(x+1)(x+2)}=\frac{A}{x-1}+\frac{B}{x+1}+\frac{C}{x+2}$. (M1)
2. Multiply out: $4x^2+4x-2=A(x+1)(x+2)+B(x-1)(x+2)+C(x-1)(x+1)$. (M1)
3. Put $x=1$: $6=6A$, so $A=1$. (A1)
4. Put $x=-1$: $-2=-2B$, so $B=1$. (A1)
5. Put $x=-2$: $6=3C$, so $C=2$. (A1)
6. So the expression equals $\frac{1}{x-1}+\frac{1}{x+1}+\frac{2}{x+2}$. Check at $x=0$: left $=\frac{-2}{(-1)(1)(2)}=1$; right $=-1+1+1=1$. (A1)

## Exam technique and mark-scheme wording

- The first mark is usually for the **correct form** of the split. Write it out explicitly, including $C/(x+1)^2$ for a repeated factor and a whole-number part for an improper fraction.
- The method mark for finding the constants is earned by a valid identity: multiply both sides by the denominator and either substitute values or compare coefficients. Show the identity line.
- Accuracy marks are for each correct constant. A wrong constant from a correct method can still earn the method mark.
- "Express in the form $\frac{A}{x-1}+\frac{B}{x+2}$" fixes the form: match it exactly and do not add extra terms.
- Start with a sentence: "First divide, because the numerator degree is not less than the denominator." That shows the reasoning for AO2.
- Take care with signs on negative roots: putting $x=-2$ into $(x+2)$ gives zero, so the other bracket is $(x-1)(x+1)=(-3)(-1)=3$.

## Common examiner mistakes

1. Skipping the division when the fraction is improper. Correct: divide first, then split the remainder.
2. Writing only $\frac{B}{x-b}$ for a repeated factor $(x-b)^2$. Correct: include $\frac{B}{x-b}+\frac{C}{(x-b)^2}$.
3. Putting a linear numerator $Bx+C$ over a squared linear factor. Correct: $C$ is a constant when the factor is $(x-b)^2$.
4. Sign errors when substituting a negative root, for example writing $(-2)^2-1=-3$ when the value is $3$.
5. Balancing the identity wrongly, for example leaving out a bracket when multiplying.
6. Not checking the answer; combining the fractions back catches constant errors.
7. Writing the split as an equation instead of an identity: use $\equiv$ or "for all $x$" to show it is true for every value.

## Self-check quiz

1. Write the correct form for $\frac{3x+5}{(x-2)(x+4)}$.
2. Express $\frac{7x+2}{(x+1)(x+3)}$ in partial fractions.
3. Write the correct form for $\frac{x-1}{(x+2)^2(x-3)}$.
4. Express $\frac{2x+9}{(x-1)(x+4)}$ in partial fractions.
5. Express $\frac{x^2+3x+5}{x+1}$ in the form $Ax+B+\frac{C}{x+1}$.
6. Express $\frac{3}{(x-1)(x+2)}$ in partial fractions.
7. Express $\frac{3x-2}{(x+1)^2}$ in partial fractions.
8. Express $\frac{x^2+4x+5}{(x+1)(x+2)}$ in partial fractions.

```youtube
id: 0Qdf8lYpWng
title: A-Level Maths: B10-03 Algebraic Fractions: Introducing Partial Fractions via Substitution
channel: TLMaths
```

```youtube
id: vwo8-_OIyKQ
title: A-Level Maths: B10-08 Algebraic Fractions: How we deal with Repeated Factors in the Denominator
channel: TLMaths
```

## Self-check answers

1. $\frac{A}{x-2}+\frac{B}{x+4}$.
2. $\frac{7x+2}{(x+1)(x+3)}=\frac{A}{x+1}+\frac{B}{x+3}$ with $7x+2=A(x+3)+B(x+1)$. Put $x=-1$: $-5=2A$, so $A=-\frac52$. Put $x=-3$: $-19=-2B$, so $B=\frac{19}{2}$. Answer: $-\frac{5}{2(x+1)}+\frac{19}{2(x+3)}$.
3. $\frac{A}{x-3}+\frac{B}{x+2}+\frac{C}{(x+2)^2}$.
4. $2x+9=A(x+4)+B(x-1)$. Put $x=1$: $11=5A$, so $A=\frac{11}{5}$. Put $x=-4$: $1=-5B$, so $B=-\frac15$. Answer: $\frac{11}{5(x-1)}-\frac{1}{5(x+4)}$.
5. Divide: $(x+1)(x+2)=x^2+3x+2$, so $x^2+3x+5=(x+1)(x+2)+3$. Answer: $x+2+\frac{3}{x+1}$, so $A=1$, $B=2$, $C=3$.
6. $3=A(x+2)+B(x-1)$. Put $x=1$: $3=3A$, so $A=1$. Put $x=-2$: $3=-3B$, so $B=-1$. Answer: $\frac{1}{x-1}-\frac{1}{x+2}$.
7. $3x-2=A(x+1)+B$. Compare $x$: $A=3$; constants: $A+B=-2$, so $B=-5$. Answer: $\frac{3}{x+1}-\frac{5}{(x+1)^2}$.
8. Divide: $x^2+4x+5=(x^2+3x+2)+(x+3)$, so the expression is $1+\frac{x+3}{(x+1)(x+2)}$. For the remainder, $x+3=A(x+2)+B(x+1)$. Put $x=-1$: $2=A$. Put $x=-2$: $1=-B$, so $B=-1$. Answer: $1+\frac{2}{x+1}-\frac{1}{x+2}$.
