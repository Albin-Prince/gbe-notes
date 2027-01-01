**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 2 – statistics, SA5.

## What you need to know

A **discrete random variable** (DRV) $X$ is a quantity whose value is decided by chance, and whose possible values can be listed one by one, such as the score on a die. Each value $x$ has a **probability** $P(X=x)$, and all the probabilities add to 1.

The **expectation** $E(X)$ is the long-run average value: the value you would get on average if the experiment were repeated many times. The **variance** $\operatorname{Var}(X)$ measures the spread of the values around that average.

So far you have found $E(X)$ and $\operatorname{Var}(X)$ for $X$ itself. This note teaches how to find the expectation and variance of a **function of $X$**, such as $X^2$, $2^X$, $5X-3$ or an exam profit formula.

**Analogy:** $X$ is the score on a die and $g(X)$ is a prize that depends on the score — for example "£2 for every point, minus £1". Your average prize is found by working out the prize for each face first, then taking the weighted average of the prizes, not by applying the prize rule to the average score.

### 1. The definition of $E(g(X))$

If $X$ takes values $x_1,x_2,\dots$ with probabilities $p_1,p_2,\dots$ (where $\sum p_i=1$), then for any function $g$:

$$E(g(X))=\sum_i g(x_i)\,p_i.$$

In words: apply $g$ to each value of $X$, multiply each result by the probability of that value, and add up.

Special cases you already know are $g(x)=x$ (giving $E(X)=\sum x_i p_i$) and $g(x)=x^2$ (giving $E(X^2)=\sum x_i^2 p_i$). The same rule works for $g(x)=x^3$, $g(x)=\lvert x-1\rvert$, $g(x)=2^x$ or $g(x)=\ln x$.

### 2. Method for $E(g(X))$

1. List the values of $X$ and their probabilities in a table.
2. Add a column for the values $g(x)$ of the function.
3. Add a column for $g(x)\,p$.
4. Multiply each $g(x)$ by its probability.
5. Add that column. Check that the probabilities sum to 1 first.

### 3. Expectation of a linear function

For constants $a$ and $b$:

$$E(aX+b)=aE(X)+b.$$

Proof: $E(aX+b)=\sum (ax_i+b)p_i=a\sum x_i p_i+b\sum p_i=aE(X)+b$, because $\sum p_i=1$.

So you may take a constant out of an expectation and add or subtract a constant outside it. For example, if $E(X)=1.7$, then $E(3X-2)=3(1.7)-2=3.1$.

### 4. Variance of a linear function

For constants $a$ and $b$:

$$\operatorname{Var}(aX+b)=a^2\operatorname{Var}(X).$$

Adding a constant $b$ shifts every value by the same amount, so the spread does not change. Multiplying by $a$ multiplies every deviation from the mean by $a$, and variance squares deviations, so the variance is multiplied by $a^2$.

A very useful consequence: $\operatorname{Var}(X-3)=\operatorname{Var}(X)$ and $\operatorname{Var}(-X)=\operatorname{Var}(X)$, because $(-1)^2=1$.

### 5. Using the rules with $E(X^2)$

Variance is still found from

$$\operatorname{Var}(X)=E(X^2)-[E(X)]^2,$$

and then the linear rule is applied. To find $\operatorname{Var}(3X+2)$: find $\operatorname{Var}(X)$ first, then multiply by $9$. Do **not** multiply by 3, and do **not** add 2.

### 6. Unknown constants and expectation

If the probabilities contain an unknown constant $k$, use $\sum p_i=1$ to find $k$ before any expectation. If a question gives $E(X)$, you can set up an equation in the unknown probability or constant.

## Key terms

| Term | Meaning |
| --- | --- |
| Discrete random variable | A variable whose values can be listed, each with a probability |
| Probability distribution | The list or formula giving each value and its probability |
| Expectation $E(X)$ | The long-run average $\sum x P(X=x)$ |
| $E(g(X))$ | The expectation of a function of $X$: $\sum g(x)P(X=x)$ |
| Linear function | A function of the form $aX+b$ |
| Variance $\operatorname{Var}(X)$ | $E(X^2)-[E(X)]^2$, the average squared deviation from the mean |
| Standard deviation | $\sqrt{\operatorname{Var}(X)}$ |
| Constant | A number with no randomness, such as $3$ or $b$ |
| $k$ | An unknown constant found from $\sum p_i=1$ |
| Weighted sum | A sum in which each value is multiplied by its probability |

## Worked examples

### Example 1: $E(X)$, $E(X^2)$ and a linear function (4 marks)

$X$ has the distribution below. Find $E(X)$, $E(X^2)$, $\operatorname{Var}(X)$ and $\operatorname{Var}(2X+1)$.

| $x$ | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| $P(X=x)$ | 0.1 | 0.3 | 0.4 | 0.2 |

1. Check: probabilities sum to $0.1+0.3+0.4+0.2=1$. (B1)
2. $E(X)=\sum x p=0(0.1)+1(0.3)+2(0.4)+3(0.2)=0.3+0.8+0.6=1.7$. (M1 A1)
3. $E(X^2)=\sum x^2 p=0(0.1)+1(0.3)+4(0.4)+9(0.2)=0.3+1.6+1.8=3.7$. (M1)
4. $\operatorname{Var}(X)=3.7-1.7^2=3.7-2.89=0.81$. (A1)
5. $\operatorname{Var}(2X+1)=2^2(0.81)=4(0.81)=3.24$. (A1)

### Example 2: non-linear functions $g(x)$ (4 marks)

Using the same table, find $E((X-1)^2)$ and $E(2^X)$.

1. Add columns for $g(x)$ and $g(x)p$:

| $x$ | $p$ | $(x-1)^2$ | $(x-1)^2p$ | $2^x$ | $2^xp$ |
| --- | --- | --- | --- | --- | --- |
| 0 | 0.1 | 1 | 0.1 | 1 | 0.1 |
| 1 | 0.3 | 0 | 0 | 2 | 0.6 |
| 2 | 0.4 | 1 | 0.4 | 4 | 1.6 |
| 3 | 0.2 | 4 | 0.8 | 8 | 1.6 |

2. $E((X-1)^2)=0.1+0+0.4+0.8=1.3$. (M1 A1)
3. $E(2^X)=0.1+0.6+1.6+1.6=3.9$. (M1 A1)

### Example 3: linear function with given $E(X)$ and $\operatorname{Var}(X)$ (1 marks)

$Y$ has $E(Y)=4$ and $\operatorname{Var}(Y)=3$. Find $E(2Y-5)$ and $\operatorname{Var}(2Y-5)$.

1. $E(2Y-5)=2E(Y)-5=2(4)-5=3$. (M1 A1)
2. $\operatorname{Var}(2Y-5)=2^2\operatorname{Var}(Y)=4(3)=12$. (A1)
The $-5$ shifts the values but does not change the spread.

### Example 4: unknown constant, then a profit function (2 marks)

$X$ is the number of items a shop sells per day, with $P(X=x)=kx$ for $x=1,2,3,4$. Each day costs £25 to run and each item gives £18 profit. Find the expected daily profit.

1. Probabilities sum to 1: $k(1+2+3+4)=10k=1$, so $k=0.1$. (M1 A1)
2. $P(X=1)=0.1$, $P(X=2)=0.2$, $P(X=3)=0.3$, $P(X=4)=0.4$.
3. $E(X)=0.1(1)+0.2(2)+0.3(3)+0.4(4)=0.1+0.4+0.9+1.6=3$. (M1 A1)
4. Profit $=g(X)=18X-25$.
5. $E(g(X))=18E(X)-25=18(3)-25=54-25=29$. (M1)
6. The expected daily profit is £29. (A1)

## Exam technique and mark-scheme wording

- Show the sum explicitly: $\sum g(x)p$ written out with numbers earns the method mark (M1). Only the final value earns the accuracy mark (A1).
- When a question says "find $E(X^2)$", do not use the variance shortcut: write the sum of $x^2p$.
- State the rules you use: with commands such as "hence" or "by stating a formula", write $E(aX+b)=aE(X)+b$ and $\operatorname{Var}(aX+b)=a^2\operatorname{Var}(X)$ before substituting.
- For "explain" questions (AO2), a good answer says: adding a constant does not change the spread, but multiplying by $a$ scales all deviations by $a$ and variance squares them, so the variance is multiplied by $a^2$.
- Check that your variance is non-negative. A negative answer means an arithmetic slip, most often a wrong square of $E(X)$.
- Give exact values (fractions, $e$ or surds) unless the question asks for a given accuracy. If a probability is requested, leave it between 0 and 1.
- Unknown constants: always earn the first mark by using "sum of probabilities $=1$".

## Common examiner mistakes

1. Writing $E(X^2)=[E(X)]^2$. Wrong: $E(X^2)=\sum x^2p$. For Example 1, $E(X^2)=3.7$ but $[E(X)]^2=2.89$.
2. Using $\operatorname{Var}(aX+b)=a\operatorname{Var}(X)+b$. Wrong: the correct rule is $\operatorname{Var}(aX+b)=a^2\operatorname{Var}(X)$.
3. Using $\operatorname{Var}(aX+b)=a^2\operatorname{Var}(X)+b$. Wrong: the constant $b$ has no effect on the variance.
4. Forgetting to find $k$ from $\sum p_i=1$ before computing expectations.
5. Applying $g$ to the mean instead of summing $g(x)p(x)$: $E(X^2)\ne g(E(X))$.
6. Writing a negative variance because $E(X^2)$ was computed with an error; recompute the sum.
7. Leaving the rounding in the middle of a calculation; keep exact values (or at least 4 significant figures) until the final answer.
8. For "units" of expectation: money is in £, counts have no units; include the unit in the final sentence.

## Self-check quiz

1. $X$ has $P(X=0)=0.1$, $P(X=1)=0.3$, $P(X=2)=0.4$, $P(X=3)=0.2$. Find $E(4X-1)$.
2. For the same $X$, find $\operatorname{Var}(2X+1)$.
3. For the same $X$, find $E((X-1)^2)$.
4. For the same $X$, find $E(2^X)$.
5. $P(X=x)=kx$ for $x=1,2,3,4$. Find $k$ and $\operatorname{Var}(X)$.
6. $X$ has $E(X)=4$ and $\operatorname{Var}(X)=3$. Find $E(5-2X)$ and $\operatorname{Var}(5-2X)$.
7. Explain why $\operatorname{Var}(X+7)=\operatorname{Var}(X)$.
8. $X$ is the number of sales per day with $P(X=x)=kx$ for $x=1,2,3,4$. Each sale gives £18 and daily costs are £25. Find the expected daily profit.

```youtube
id: 2JewmnVUZvc
title: OCR MEI Statistics Minor F: Discrete Random Variables: 09 E(aX+b)
channel: TLMaths
```

```youtube
id: Los6CSVo-JQ
title: OCR MEI Statistics Minor F: Discrete Random Variables: 12 Var(aX+b)
channel: TLMaths
```

## Self-check answers

1. $E(X)=0(0.1)+1(0.3)+2(0.4)+3(0.2)=1.7$, so $E(4X-1)=4(1.7)-1=5.8$. (M1 A1)
2. $E(X^2)=0.3+4(0.4)+9(0.2)=3.7$, $\operatorname{Var}(X)=3.7-1.7^2=0.81$, so $\operatorname{Var}(2X+1)=4(0.81)=3.24$. (M1 A1)
3. $E((X-1)^2)=1(0.1)+0(0.3)+1(0.4)+4(0.2)=0.1+0.4+0.8=1.3$. (M1 A1)
4. $E(2^X)=1(0.1)+2(0.3)+4(0.4)+8(0.2)=0.1+0.6+1.6+1.6=3.9$. (M1 A1)
5. $k(1+2+3+4)=10k=1$, so $k=0.1$; $E(X)=0.1(1)+0.2(2)+0.3(3)+0.4(4)=3$; $E(X^2)=0.1(1)+0.2(4)+0.3(9)+0.4(16)=0.1+0.8+2.7+6.4=10$; $\operatorname{Var}(X)=10-9=1$. (M1 A1, M1 A1)
6. $E(5-2X)=5-2(4)=-3$; $\operatorname{Var}(5-2X)=(-2)^2(3)=12$. (M1 A1, A1)
7. Adding 7 shifts every value by the same amount, so every deviation $x-\bar x$ is unchanged and the spread is the same. (B1 B1)
8. $k=0.1$, $E(X)=3$ (as above); profit $g(X)=18X-25$; $E(g(X))=18(3)-25=29$, so £29. (M1 A1, M1 A1)
