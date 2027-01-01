**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 2 – statistics, SE2.

## What you need to know

**Analogy:** The chi-squared statistic is like a score for how far a table of real counts has strayed from the "boring, no-link" table. Each cell adds a penalty equal to the squared size of its miss divided by its expected size; a big total score means the data do not look like the no-link story.

### 1. The statistic

For each cell you have an **observed frequency** $O$ (what was counted) and an **expected frequency** $E$ (what independence predicts). The **chi-squared statistic** is

$$\chi^2=\sum\frac{(O-E)^2}{E},$$

where the sum runs over every data cell (not over totals). Each term is non-negative, so $\chi^2\ge0$. A value of $0$ means every count matched its expectation exactly; large values mean the counts differ strongly from the expected pattern.

- The difference $O-E$ is squared so that a miss above the expectation counts the same as a miss below it.
- The term is divided by $E$ so that a miss of 5 is more serious in a cell that expects 10 than in a cell that expects 100.
- The sum is the total discrepancy between observed and expected counts.

### 2. Where the expected frequencies come from

- **Contingency table (test for association):** $E_{ij}=\frac{R_i\,C_j}{N}$, where $R_i$ is the row total, $C_j$ the column total and $N$ the grand total. Degrees of freedom: $v=(n-1)(m-1)$ for $n$ rows and $m$ columns.
- **Goodness-of-fit test:** a single categorical variable is compared with a claimed model. If the model gives each category probability $p_i$, then $E_i=Np_i$. If the model is fully specified in advance (no parameters estimated from the data), $v=k-1$ for $k$ categories. If $p$ parameters are estimated from the data first, then $v=k-1-p$.

In both cases the degrees of freedom count the independent values left after the constraints: the total count is fixed, and every estimated parameter uses up one more degree of freedom.

### 3. Comparing with the distribution

Under $H_0$ the statistic $\chi^2$ follows a chi-squared distribution with $v$ degrees of freedom, approximately, provided the expected frequencies are large enough. You reject $H_0$ when the statistic is unusually large, that is when

$$\chi^2>\chi^2_{\text{critical}}(v,\ \text{significance level}).$$

Equivalently, you find the $p$-value from tables or a calculator and reject $H_0$ when $p<\alpha$. The test is always one-tailed in the upper tail because only large discrepancies count against $H_0$, even though the underlying question "is there an association?" has no direction.

### 4. Critical values (given in the exam)

| $v$ | 5% | 1% | $v$ | 5% | 1% |
| --- | --- | --- | --- | --- | --- |
| 1 | 3.841 | 6.635 | 5 | 11.070 | 15.086 |
| 2 | 5.991 | 9.210 | 6 | 12.592 | 16.812 |
| 3 | 7.815 | 11.345 | 7 | 14.067 | 18.475 |
| 4 | 9.488 | 13.277 | 8 | 15.507 | 20.090 |

### 5. Method (numbered steps)

1. Write $H_0$ and $H_1$ in context; choose the significance level $\alpha$ (usually 5% or 1%).
2. Compute every expected frequency, using $R_iC_j/N$ or $Np_i$.
3. Check the convention that all expected frequencies are greater than 5. Combine rows or columns if not (see the SE3 note).
4. Find the degrees of freedom: $(n-1)(m-1)$ for a contingency table; $k-1$ (or $k-1-p$) for goodness of fit.
5. Calculate each contribution $\frac{(O-E)^2}{E}$ and add them to get $\chi^2$.
6. Compare with the critical value for $v$ at $\alpha$, or compare the $p$-value with $\alpha$.
7. State the conclusion in context, for example "there is significant evidence at the 5% level of an association between the two variables" or "there is insufficient evidence of an association".

### 6. Conditions

- The observations are a random sample and each is counted in one cell only.
- The expected frequencies are all greater than 5 (after any permitted combining).
- The test measures evidence of a difference or association, not its size or its cause.

## Key terms

| Term | Meaning |
| --- | --- |
| Observed frequency $O$ | The count actually recorded in a cell |
| Expected frequency $E$ | The count predicted under $H_0$ |
| Contribution | The quantity $(O-E)^2/E$ for one cell |
| $\chi^2$ statistic | The sum of the contributions over all data cells |
| Degrees of freedom $v$ | The number of independent counts in the table: $(n-1)(m-1)$ for association, $k-1$ (or $k-1-p$) for goodness of fit |
| Goodness of fit | A test of whether one categorical variable follows a claimed model |
| Critical value | The value of $\chi^2$ for $v$ degrees of freedom that is exceeded with probability $\alpha$ |
| $p$-value | The probability, under $H_0$, of a statistic at least as large as the one observed |
| Significance level $\alpha$ | The probability of rejecting $H_0$ when it is true; usually 0.05 or 0.01 |
| Upper-tail test | The rejection region is the large values of $\chi^2$ only |
| Association | a statistical dependence between two categorical variables |
| Parameter estimated | A value taken from the data to fit the model, which costs one degree of freedom |

## Worked examples

### Example 1: a $2\times2$ contingency table (6 marks)

A $2\times2$ table records observed frequencies 20 and 10 in the first row and 5 and 15 in the second row. Test for association at the 1% level.

1. Row totals: 30, 20; column totals: 25, 25; grand total 50. Expected frequencies: $30\times25/50=15$, $30\times25/50=15$, $20\times25/50=10$, $20\times25/50=10$. (M1)

2. Contributions: $\frac{(20-15)^2}{15}=1.667$, $\frac{(10-15)^2}{15}=1.667$, $\frac{(5-10)^2}{10}=2.500$, $\frac{(15-10)^2}{10}=2.500$.

3. $\chi^2=1.667+1.667+2.500+2.500=8.33$ (3 s.f.). (M1, A1)

4. $v=(2-1)(2-1)=1$, so the 1% critical value is 6.635. Since $8.33>6.635$, reject $H_0$. (M1, A1)

**Conclusion:** there is significant evidence at the 1% level of an association between the two variables. (The $p$-value is about 0.0039.) (A1)

### Example 2: goodness-of-fit for a die (5 marks)

A die is rolled 60 times and the six scores occur 12, 8, 9, 11, 10 and 10 times. Test at the 5% level whether the die is fair.

1. $H_0$: the die is fair, so each score has probability $1/6$. $H_1$: the die is not fair. (B1)

2. Under $H_0$, $E=60\times\frac16=10$ for each of the 6 categories. All are greater than 5. (M1)

3. $\chi^2=\frac{2^2}{10}+\frac{(-2)^2}{10}+\frac{(-1)^2}{10}+\frac{1^2}{10}+\frac{0^2}{10}+\frac{0^2}{10}=\frac{4+4+1+1}{10}=1.0$. (M1, A1)

4. The model is fully specified in advance (no parameter estimated from the data), so $v=k-1=6-1=5$. The 5% critical value is 11.070. Since $1.0<11.070$, do not reject $H_0$.

**Conclusion:** there is insufficient evidence at the 5% level that the die is biased. (A1)

### Example 3: finding the degrees of freedom (3 marks)

State the degrees of freedom for (a) a $4\times3$ contingency table, (b) a goodness-of-fit test with 5 categories when the Poisson mean is estimated from the data.

1. (a) $v=(4-1)(3-1)=3\times2=6$. (B1)

2. (b) The total gives one constraint and the estimated mean gives one more: $v=5-1-1=3$. (B1)

3. The critical value at the 5% level is 12.592 for (a) and 7.815 for (b). (M1)

### Example 4: interpreting a $2\times2$ table (5 marks)

In a $2\times2$ table of 40 observations the expected frequencies are 8, 12, 8 and 12, and the observed frequencies are 12, 8, 4 and 16. Find $\chi^2$ and test at the 5% level.

1. Contributions: $\frac{(12-8)^2}{8}=2.0$, $\frac{(8-12)^2}{12}=1.333$, $\frac{(4-8)^2}{8}=2.0$, $\frac{(16-12)^2}{12}=1.333$. (M1)

2. $\chi^2=6.67$ (3 s.f.). (A1)

3. $v=(2-1)(2-1)=1$; the 5% critical value is 3.841. Since $6.67>3.841$, reject $H_0$. (A1)

**Conclusion:** there is significant evidence at the 5% level of an association. (A1) The $p$-value is about 0.0098, so the result would also be significant at the 1% level. (B1)

## Exam technique and mark-scheme wording

- **Write the formula.** $E=\frac{R\times C}{N}$ (or $E=Np$) before substituting; this is usually a method mark, and it shows the examiner where your numbers came from.
- **Degrees of freedom must be justified.** Write the calculation, for example $v=(2-1)(2-1)=1$ or $v=6-1=5$, and compare with the tables or state the $p$-value and compare with $\alpha$.
- **Show at least one contribution in full.** The method mark is for $\frac{(O-E)^2}{E}$ with the numbers substituted; the accuracy mark is for the total, rounded to 3 s.f. unless told otherwise.
- **Upper tail only.** Reject $H_0$ only for large $\chi^2$ (greater than the critical value). A very small $\chi^2$ means the counts agree closely with the model.
- **Conclusion wording.** "There is evidence at the 5% level of an association between ..." or "there is insufficient evidence to suggest an association between ...". Avoid "there is no association" — a test never proves the null.
- **Goodness of fit wording.** "There is insufficient evidence to reject the claim that the die is fair at the 5% level."
- **Allow / do not accept.** "Accept $H_0$" is often allowed as an alternative to "do not reject $H_0$", but "prove $H_0$" is not accepted. "Significant" must be linked to the level used.

## Common examiner mistakes

1. **Using $n-1$ for a contingency table.** For an $n\times m$ table the degrees of freedom are $(n-1)(m-1)$, not $nm-1$.
2. **Forgetting to subtract 1 for an estimated parameter.** In a goodness-of-fit test where a parameter is estimated from the data (for example $p$ for a geometric or a mean for a Poisson model), $v=k-1-p$, not $k-1$.
3. **Squaring without dividing by $E$.** The contribution is $\frac{(O-E)^2}{E}$, not $(O-E)^2$.
4. **Including totals in the sum.** Totals of columns, rows or the grand total contribute zero only if computed exactly; summing over them is not part of the formula and can hide mistakes.
5. **Rejecting for a small $\chi^2$.** The test rejects only when $\chi^2$ is larger than the critical value.
6. **Mixing up percentages with counts.** If given proportions, convert to counts ($O=Np$) before using the formula.
7. **Quoting the critical value for the wrong degrees of freedom.** Check $v$ first; a $3\times2$ table needs $v=2$.
8. **Treating a significant result as proof of a cause.** The test shows an association with the data; it does not show that one variable causes the other.

## Self-check quiz

1. Data are summarised in a $4\times3$ contingency table. State the degrees of freedom.
2. A goodness-of-fit test uses 5 categories and no parameters are estimated. State the degrees of freedom and the 5% critical value.
3. A $2\times2$ table has observed frequencies 15, 10, 10, 15 with all expected frequencies equal to 12.5. Calculate $\chi^2$.
4. A $2\times2$ table of 40 observations has expected frequencies 8, 12, 8 and 12 and observed frequencies 12, 8, 4 and 16. State $\chi^2$ to 3 s.f. and whether it is significant at the 5% level.
5. A goodness-of-fit test has 5 categories and the parameter $\lambda$ of a Poisson model is estimated from the data. State the degrees of freedom.
6. A chi-squared statistic with 1 degree of freedom is 3.84. State the $p$-value to 2 s.f. and whether the result is significant at the 5% level.
7. A chi-squared statistic with 2 degrees of freedom is 7.0. Compare with the 5% critical value at 5.991 and state the conclusion.
8. Which cell contributes most to the chi-squared statistic if a cell has $O=30$, $E=20$ and another has $O=8$, $E=4$? Show both contributions.

```youtube
id: KBpWpgBIgJQ
title: OCR MEI Statistics Minor E: Chi-Squared Contingency Table Tests: 02 The Chi-Squared Statistic
channel: TLMaths
```

```youtube
id: MfAAvRkIuKc
title: OCR MEI Statistics Minor E: Chi-Squared Contingency Table Tests: 05 Degrees of Freedom
channel: TLMaths
```

## Self-check answers

1. $v=(4-1)(3-1)=3\times2=6$.
2. $v=5-1=4$; the 5% critical value is 9.488.
3. Each contribution is $\frac{2.5^2}{12.5}=0.5$, so $\chi^2=4\times0.5=2.0$.
4. $\chi^2=6.67$ (3 s.f.); $v=1$, the 5% critical value is 3.841, and $6.67>3.841$, so the result is significant at the 5% level.
5. One constraint for the total and one for the estimated parameter: $v=5-1-1=3$.
6. With $v=1$ the $p$-value for 3.84 is 0.050 (3.841 is the 5% point), so the result is right on the boundary; it just fails to reach significance at the 5% level (do not reject $H_0$).
7. $7.0>5.991$, so reject $H_0$: there is significant evidence at the 5% level against the null hypothesis.
8. First cell: $\frac{(30-20)^2}{20}=5.0$. Second cell: $\frac{(8-4)^2}{4}=4.0$. The first cell contributes 5.0, so it contributes most.
