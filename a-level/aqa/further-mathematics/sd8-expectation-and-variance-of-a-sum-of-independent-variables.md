**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 2 – statistics, SD8.

## What you need to know

When two random variables are added, or combined with multipliers, the mean adds in a simple way and the variance adds in a simple way — but only if the variables are **independent**. Independence means that knowing the value of one variable gives no information about the other.

**Analogy:** two friends drive separate cars to the same place. On average, the total distance is the sum of their average distances. But their variations do not cancel: one may be 5 km long and the other 3 km short, so the total distance can still be 5 km off. The spreads add, they do not cancel.

### 1. Rules for two variables

For ANY two random variables $X$ and $Y$ (discrete or continuous), with finite means and variances:

$$E(aX+bY+c)=aE(X)+bE(Y)+c.$$

If $X$ and $Y$ are **independent**, then

$$\operatorname{Var}(aX+bY+c)=a^2\operatorname{Var}(X)+b^2\operatorname{Var}(Y).$$

In particular, with $a=b=1$, $c=0$:
$$E(X+Y)=E(X)+E(Y),\qquad \operatorname{Var}(X+Y)=\operatorname{Var}(X)+\operatorname{Var}(Y).$$

And with $a=1$, $b=-1$:
$$E(X-Y)=E(X)-E(Y),\qquad \operatorname{Var}(X-Y)=\operatorname{Var}(X)+\operatorname{Var}(Y).$$

**The minus sign does NOT appear in the variance of a difference.** Subtracting a variable that varies independently makes the difference MORE spread out, not less.

### 2. Why the variances add

For independent $X$ and $Y$, let $\mu_X=E(X)$ and $\mu_Y=E(Y)$. Then
$$\operatorname{Var}(X+Y)=E\big((X+Y-\mu_X-\mu_Y)^2\big)=E\big((X-\mu_X)^2\big)+E\big((Y-\mu_Y)^2\big)+2E\big((X-\mu_X)(Y-\mu_Y)\big).$$
For independent variables the last term is $E(X-\mu_X)\,E(Y-\mu_Y)=0\cdot0=0$, so
$$\operatorname{Var}(X+Y)=\operatorname{Var}(X)+\operatorname{Var}(Y).$$
For $X-Y$ the middle term is again 0, and the two variance terms are unchanged, giving $\operatorname{Var}(X-Y)=\operatorname{Var}(X)+\operatorname{Var}(Y)$.

If $X$ and $Y$ are NOT independent, the covariance term $\operatorname{Cov}(X,Y)=E((X-\mu_X)(Y-\mu_Y))$ need not be zero and the simple rule fails. The syllabus applies the variance rule only to independent variables.

### 3. Sums of several independent variables

If $X_1,X_2,\dots,X_n$ are independent with means $\mu_i$ and variances $\sigma_i^2$, then
$$E\left(\sum X_i\right)=\sum \mu_i,\qquad \operatorname{Var}\left(\sum X_i\right)=\sum \sigma_i^2.$$
If they are identically distributed with mean $\mu$ and variance $\sigma^2$ (for example $n$ repeated measurements), then
$$E(S)=n\mu,\qquad \operatorname{Var}(S)=n\sigma^2,\qquad \sigma_S=\sqrt{n}\,\sigma.$$

### 4. Linear combinations

For independent $X$ and $Y$ and constants $a,b,c$:
$$E(aX+bY+c)=aE(X)+bE(Y)+c,\qquad \operatorname{Var}(aX+bY+c)=a^2\operatorname{Var}(X)+b^2\operatorname{Var}(Y).$$
The constant $c$ does not affect the variance. Only the independent variables' variances are combined; the constant plays no part.

### 5. Normal variables combine into normal variables

If $X\sim N(\mu_X,\sigma_X^2)$ and $Y\sim N(\mu_Y,\sigma_Y^2)$ are independent, then
$$aX+bY\sim N(a\mu_X+b\mu_Y,\ a^2\sigma_X^2+b^2\sigma_Y^2).$$
The distribution stays normal, with the mean and variance found by the rules above.

### 6. Method for applied questions

1. Name the variables and write down their means and variances (convert a standard deviation by squaring).
2. Check the independent assumption from the wording ("independent", "separate", "at random and independently").
3. Write the quantity you want as a linear combination, for example $T=X+Y$ or $D=X-Y$.
4. Compute the mean with $E(aX+bY+c)=aE(X)+bE(Y)+c$.
5. Compute the variance with $a^2$ and $b^2$ on the variances only. Take the square root for a standard deviation.
6. Give units: mean in the units of the variables, variance in squared units.

## Key terms

| Term | Meaning |
| --- | --- |
| Independent | Knowing one variable's value gives no information about the other |
| $E(X+Y)$ | $E(X)+E(Y)$; true for any two variables |
| $\operatorname{Var}(X+Y)$ | $\operatorname{Var}(X)+\operatorname{Var}(Y)$, true when $X$ and $Y$ are independent |
| $\operatorname{Var}(X-Y)$ | $\operatorname{Var}(X)+\operatorname{Var}(Y)$ when independent; the spread adds even for a difference |
| Linear combination | An expression $aX+bY+c$ with constant coefficients |
| $\operatorname{Var}(aX+bY+c)$ | $a^2\operatorname{Var}(X)+b^2\operatorname{Var}(Y)$ for independent $X,Y$ |
| Covariance | $\operatorname{Cov}(X,Y)=E((X-\mu_X)(Y-\mu_Y))$; zero for independent variables |
| Identically distributed | Having the same distribution (same mean and variance) |
| Sum of $n$ iid variables | $E=n\mu$ and $\operatorname{Var}=n\sigma^2$ |
| Standard deviation of a sum | $\sigma_S=\sqrt{n}\,\sigma$, so the spread grows like $\sqrt n$ |
| Normal combination | If $X,Y$ independent normal, $aX+bY$ is normal with the combined mean and variance |
| Units of variance | Squared units of the variable |

## Worked examples

### Example 1: adding two independent measurements (4 marks)

$X$ and $Y$ are independent with $E(X)=12$, $\operatorname{Var}(X)=0.5$, $E(Y)=15$ and $\operatorname{Var}(Y)=0.8$. Find $E(X+Y)$, $\operatorname{Var}(X+Y)$ and the standard deviation of $X+Y$.

1. $E(X+Y)=12+15=27$ (M1 A1).
2. Independence gives $\operatorname{Var}(X+Y)=0.5+0.8=1.3$ (M1 A1).
3. Standard deviation $=\sqrt{1.3}\approx1.14$.

### Example 2: a difference of two independent weights (2 marks)

Bags of a product have weights $X$ and $Y$ that are independent, each with mean $100$ g and standard deviation $2$ g. A retailer compares two bags. Find the mean and variance of $D=X-Y$ and the standard deviation of $D$.

1. Means: $E(D)=100-100=0$ g (A1).
2. Variances: $\operatorname{Var}(X)=\operatorname{Var}(Y)=2^2=4$ g$^2$ (B1).
3. Independence: $\operatorname{Var}(D)=\operatorname{Var}(X)+\operatorname{Var}(Y)=4+4=8$ g$^2$ — the variances add even though this is a difference (M1 A1).
4. Standard deviation $=\sqrt8\approx2.83$ g. Notice this is LARGER than the standard deviation of one bag; subtracting an independent weight adds uncertainty.

### Example 3: linear combination with a constant (5 marks)

A packet contains $X$ grams of type A and $Y$ grams of type B, independent, with $E(X)=4$, $\operatorname{Var}(X)=1.5$, $E(Y)=6$, $\operatorname{Var}(Y)=2$. The cost in pence is $C=3X+2Y+5$. Find $E(C)$ and $\operatorname{Var}(C)$.

1. $E(C)=3(4)+2(6)+5=12+12+5=29$ pence (M1 A1).
2. The constant 5 does not affect the variance; the coefficients are squared: $\operatorname{Var}(C)=3^2(1.5)+2^2(2)=9(1.5)+4(2)=13.5+8=21.5$ p$^2$ (M1 A1).
3. Standard deviation $=\sqrt{21.5}\approx4.64$ pence.

### Example 4: sum of repeated independent trials (4 marks)

Ten independent items are produced. Each has mass (in grams) with mean $20$ and standard deviation $3$. Find the mean and variance of the total mass $T$ of the ten items, and the standard deviation of $T$.

1. $T=X_1+\dots+X_{10}$, so $E(T)=10\times20=200$ g (M1 A1).
2. Each variance is $3^2=9$ g$^2$, so $\operatorname{Var}(T)=10\times9=90$ g$^2$ (M1 A1).
3. Standard deviation $=\sqrt{90}\approx9.49$ g. Note $\sigma_T=\sqrt{10}\times3\approx9.49$, not $10\times3=30$.

### Example 5: normal combination (2 marks)

$X\sim N(50,16)$ and $Y\sim N(30,9)$ are independent. Find the distribution of $T=X+Y$ and the probability that $T$ exceeds 85.

1. Mean: $E(T)=50+30=80$ (B1).
2. Variance: $\operatorname{Var}(T)=16+9=25$, so $\sigma=5$ and $T\sim N(80,25)$ (M1 A1).
3. $P(T>85)=P\left(Z>\dfrac{85-80}{5}\right)=P(Z>1)=0.1587$ (3 s.f.) (A1).

## Exam technique and mark-scheme wording

- State the independence condition in your answer. "Since $X$ and $Y$ are independent, $\operatorname{Var}(X+Y)=\operatorname{Var}(X)+\operatorname{Var}(Y)$" is often the key method mark.
- For a difference, write out $\operatorname{Var}(X-Y)=\operatorname{Var}(X)+(-1)^2\operatorname{Var}(Y)=\operatorname{Var}(X)+\operatorname{Var}(Y)$ to show the sign is handled correctly.
- Square the standard deviations before combining, and square the coefficients: $\operatorname{Var}(3X)=9\operatorname{Var}(X)$.
- The added constant $c$ changes the mean by $c$ and leaves the variance alone.
- For $n$ independent identical variables, cite $E(S)=n\mu$ and $\operatorname{Var}(S)=n\sigma^2$; the standard deviation becomes $\sqrt n\,\sigma$.
- If the question asks for a standard deviation, take the positive square root at the end and give units.
- For a normal combination, state the distribution as $N(\text{mean},\text{variance})$ with the variance, not the standard deviation, in the second slot.

## Common examiner mistakes

1. **Subtracting variances for $X-Y$.** When independent, $\operatorname{Var}(X-Y)=\operatorname{Var}(X)+\operatorname{Var}(Y)$.
2. **Using the rule without independence.** If $X$ and $Y$ are not independent, the simple addition of variances is not valid.
3. **Forgetting to square the coefficient.** $\operatorname{Var}(2X)=4\operatorname{Var}(X)$, not $2\operatorname{Var}(X)$.
4. **Adding the constant into the variance.** $\operatorname{Var}(aX+b)=\operatorname{Var}(aX)$; the constant $b$ drops out.
5. **Confusing variance and standard deviation.** Add the variances, then take the square root at the very end.
6. **Using $\sigma_n=n\sigma$.** For $n$ independent items the standard deviation of the sum is $\sqrt n\,\sigma$.
7. **Thinking the mean of a difference must be positive.** $E(X-Y)=E(X)-E(Y)$ can be zero or negative.
8. **Writing $N(\mu,\sigma)$ when the second value is the variance.** Standard notation is $N(\mu,\sigma^2)$.

## Self-check quiz

1. $X$ and $Y$ are independent with $E(X)=20$, $\operatorname{Var}(X)=4$, $E(Y)=8$, $\operatorname{Var}(Y)=3$. Find $E(2X+3Y)$ and $\operatorname{Var}(2X+3Y)$.
2. $X$ and $Y$ are independent with $\operatorname{Var}(X)=5$ and $\operatorname{Var}(Y)=7$. Find $\operatorname{Var}(X-Y)$ and $\operatorname{Var}(2X-Y)$.
3. $X\sim N(10,4)$ and $Y\sim N(5,9)$ are independent. Find the mean and variance of $D=X-Y$, and state the distribution of $D$.
4. Six independent screws have lengths with mean 12 mm and standard deviation 0.4 mm. Find the mean and variance of the total length $T$ of six screws.
5. For the screws in Question 4, find the standard deviation of $T$.
6. A random variable $X$ has $E(X)=5$ and $\operatorname{Var}(X)=2$. Find $\operatorname{Var}(4X+7)$.
7. A packet contains $X$ grams of item A and $Y$ grams of item B, independent, with $E(X)=E(Y)=10$ and $\operatorname{Var}(X)=0.6$, $\operatorname{Var}(Y)=0.9$. Find the mean and variance of the total mass $T=X+Y$ and the standard deviation of $T$.
8. Explain why $\operatorname{Var}(X+Y)=\operatorname{Var}(X)+\operatorname{Var}(Y)$ is not true for two variables that are not independent.

```youtube
id: c0-vyPCrzlM
title: OCR MEI Statistics Minor F: Discrete Random Variables: 17 E(X±Y) & Var(X±Y)
channel: TLMaths
```

## Self-check answers

1. $E(2X+3Y)=2(20)+3(8)=40+24=64$. $\operatorname{Var}(2X+3Y)=4(4)+9(3)=16+27=43$. (M1 A1 each)
2. $\operatorname{Var}(X-Y)=5+7=12$. $\operatorname{Var}(2X-Y)=4(5)+7=27$. (M1 A1 each)
3. $E(D)=10-5=5$; $\operatorname{Var}(D)=4+9=13$; $D\sim N(5,13)$. (B1 A1)
4. $E(T)=6(12)=72$ mm; $\operatorname{Var}(T)=6(0.4^2)=6(0.16)=0.96$ mm$^2$. (M1 A1 each)
5. $\sigma_T=\sqrt{0.96}\approx0.980$ mm. (M1 A1)
6. $\operatorname{Var}(4X+7)=4^2(2)=32$; the constant adds nothing. (M1 A1)
7. $E(T)=10+10=20$ g; $\operatorname{Var}(T)=0.6+0.9=1.5$ g$^2$; $\sigma_T=\sqrt{1.5}\approx1.22$ g. (M1 A1 A1)
8. The variance of $X+Y$ includes a covariance term $2\operatorname{Cov}(X,Y)=2E((X-\mu_X)(Y-\mu_Y))$. For dependent variables this term need not be zero: if $X$ and $Y$ tend to move together the variance is larger, and if they tend to move in opposite directions it is smaller. (B1 B1)
