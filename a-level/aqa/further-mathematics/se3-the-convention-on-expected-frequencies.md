**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 2 – statistics, SE3.

## What you need to know

**Analogy:** Expected frequencies are the "typical" cell counts the no-association story predicts. The chi-squared table only behaves well when every one of those typical counts is big enough to be a fair comparison — a bit like judging a class by how far each pupil is from the average, when every pupil has to score on the same scale. When a cell's typical count is tiny, the comparison is unfair and you must merge it with a neighbour.

### 1. What the convention says

The chi-squared statistic follows a chi-squared distribution **only approximately**, and the approximation is good only when the expected frequencies are not too small. The convention used in AQA questions is:

> **All expected frequencies should be greater than 5.**

Many mark schemes treat an expected frequency of exactly 5 as acceptable, so say "all expected frequencies are at least 5" or "greater than 5" clearly, and check every $E$ before you calculate $\chi^2$. The convention is about **expected** frequencies $E$, not observed frequencies $O$. An observed count of 2 is fine if its expected count is large.

### 2. Why small expected frequencies cause trouble

- A cell with $E=2$ has only a few possible observed values ($0,1,2,\dots$), so the count is mostly discrete and the smooth chi-squared curve is a poor model for $\frac{(O-E)^2}{E}$.
- The contribution $\frac{(O-E)^2}{E}$ becomes very large and jumpy when $E$ is small, so one sparse cell can dominate $\chi^2$ and give a misleadingly large statistic.
- The tables of critical values are then unreliable, so the conclusion can be wrong.

### 3. The remedy: combine rows or columns

If one or more expected frequencies are less than 5 (or 5 or less, depending on the wording), **combine** that row or column with another one where it makes sense. This gives a smaller table with larger expected frequencies.

Numbered method:

1. Calculate every expected frequency $E=\frac{R\times C}{N}$ (or $Np$ for a goodness-of-fit model).
2. Check each $E$. Note which cells have $E$ too small.
3. Choose an adjacent row or column with a small $E$ and a **sensible** partner: for example combine "under 16" with "16 to 25", or combine the two smallest categories, or combine the last two groups of a tail. The combined category must still make sense in the context.
4. **Add the observed counts** for the combined categories. Do **not** add the old expected frequencies by hand: recompute the new expected frequencies from the new row totals, column totals and grand total using $E=\frac{R\times C}{N}$.
5. Recompute the contributions and $\chi^2$ for the new table.
6. Find the new degrees of freedom: $v=(n_{\text{new}}-1)(m_{\text{new}}-1)$ for a contingency table. Combining two rows into one reduces $n$ by 1; combining two columns into one reduces $m$ by 1. For a goodness-of-fit test, $v=k_{\text{new}}-1$ (or $k_{\text{new}}-1-p$).
7. Compare with the critical value for the **new** degrees of freedom and state the conclusion in context.
8. In your answer, write a sentence explaining what you combined and why: "The expected frequencies for the 'over 60' group were 4.2 and 2.8, both less than 5, so the groups 'over 40' and 'over 60' were combined."

### 4. When combining is not sensible

- If the table is $2\times2$ and a cell has $E<5$, there is no spare row or column to combine; the test as taught is not reliable. Say so: "The expected frequency in cell ... is 2.67, which is less than 5, so the chi-squared test is not valid here." A sensible comment is to collect more data or to use a larger sample.
- Do not combine categories that have different meanings just to make the arithmetic work (for example merging "yes" and "no").
- Do not combine across two variables: combine only rows with rows, or columns with columns.

### 5. Rounding the expected frequencies

Use **unrounded** expected frequencies in the contributions. Showing them to 2 or 3 decimal places in a table is fine, but calculate $\frac{(O-E)^2}{E}$ with the full value stored in your calculator. Rounding $E$ to whole numbers before squaring changes $\chi^2$ and can change the conclusion.

## Key terms

| Term | Meaning |
| --- | --- |
| Expected frequency $E$ | The count predicted in a cell by the null hypothesis: $E=RC/N$ or $E=Np$ |
| Observed frequency $O$ | The count actually recorded in that cell |
| Convention | The rule that all expected frequencies should be greater than 5 |
| Combine rows or columns | Merge two sensible categories so that the new expected frequencies are large enough |
| Recompute | Work out the new $E$ values from the new totals after combining |
| New degrees of freedom | $(n_{\text{new}}-1)(m_{\text{new}}-1)$ after combining for a contingency table; $k_{\text{new}}-1$ for goodness of fit |
| Sparse cell | A cell whose expected frequency is too small (less than 5) |
| Validity | Whether the chi-squared approximation, and so the test, can be trusted |
| Unrounded value | The full calculator value of $E$, used in $\frac{(O-E)^2}{E}$ |
| Tail combining | Merging the last categories of a distribution that have small expected counts |
| Goodness of fit | A test comparing one categorical variable with a claimed model |
| Random sample | A sample in which each observation is chosen independently of the others |

## Worked examples

### Example 1: combining two columns (6 marks)

A survey of 50 people records age band (young or older) and preferred social media platform (A, B or C). The observed counts are: young: 16, 10, 4; older: 9, 8, 3. Carry out a chi-squared test for association at the 5% level.

1. Row totals are 30 and 20; column totals are 25, 18 and 7; $N=50$. Expected frequencies: young: $30\times25/50=15$, $30\times18/50=10.8$, $30\times7/50=4.2$; older: $10$, $7.2$, $2.8$. (M1)

2. The last column has expected frequencies 4.2 and 2.8, both less than 5, so combine platform B with platform C (they are the two smaller platforms). (B1)

3. The combined table is young: 16, 14; older: 9, 11, with row totals 30, 20 and column totals 25, 25. New expected frequencies: $30\times25/50=15$, $15$, $10$, $10$; all are at least 5. (M1)

4. Contributions: $\frac{(16-15)^2}{15}=0.0667$, $\frac{(14-15)^2}{15}=0.0667$, $\frac{(9-10)^2}{10}=0.100$, $\frac{(11-10)^2}{10}=0.100$, so $\chi^2=0.333$ (3 s.f.). (M1, A1)

5. $v=(2-1)(2-1)=1$; the 5% critical value is 3.841. Since $0.333<3.841$, do not reject $H_0$.

**Conclusion:** there is insufficient evidence at the 5% level of an association between age band and preferred social media platform. (A1)

### Example 2: combining two rows (5 marks)

Twenty-two students are grouped by class (A, B or C) and by whether they walk or take the bus. The observed counts are: class A: 8 walk, 2 bus; class B: 1 walk, 9 bus; class C: 2 walk, 0 bus. Test at the 5% level.

1. Row totals: 10, 10, 2; column totals: 11, 11; $N=22$. Expected frequencies: class A: $10\times11/22=5$, $5$; class B: $5$, $5$; class C: $2\times11/22=1$, $1$. (M1)

2. Class C has expected frequencies 1 and 1, both less than 5, so combine class C with class B (both are small classes). (B1)

3. Combined table: class A: 8, 2; classes B and C: 3, 9. Totals: 10, 12 and 11, 11. New expected frequencies: $10\times11/22=5$, $5$, $12\times11/22=6$, $6$; all are at least 5. (M1)

4. Contributions: $\frac{3^2}{5}=1.8$, $\frac{(-3)^2}{5}=1.8$, $\frac{(-3)^2}{6}=1.5$, $\frac{3^2}{6}=1.5$, so $\chi^2=6.6$. (M1, A1)

5. $v=(2-1)(2-1)=1$; the 5% critical value is 3.841 (the 1% value is 6.635). Since $6.6>3.841$ but $6.6<6.635$, reject $H_0$ at the 5% level but not at the 1% level.

**Conclusion:** there is significant evidence at the 5% level of an association between class and travel method.

### Example 3: small expected frequency in a $2\times2$ table (4 marks)

Thirty students are grouped by sex and by whether they passed a test: boys 14 passed and 6 failed; girls 8 passed and 2 failed. Explain why the chi-squared test should not be carried out.

1. Row totals: 20 and 10; column totals: 22 and 8; $N=30$. Expected frequency for girls who failed: $\frac{10\times8}{30}=2.667$. (M1)

2. This is less than 5. (A1)

3. The table is $2\times2$, so there is no other row or column to combine with without destroying the comparison of boys with girls (or pass with fail). (B1)

4. Conclusion: the convention that all expected frequencies should be greater than 5 is not met, so the chi-squared test is not valid here; a larger sample is needed for a reliable test. (B1)

### Example 4: keeping expected frequencies unrounded (4 marks)

A $2\times3$ table has 90 observations with row totals 50 and 40 and column totals 30, 35 and 25. Find the expected frequency in the first row and first column to a suitable accuracy, and explain how it should be used.

1. $E=\frac{50\times30}{90}=16.666\ldots$ (M1, A1)

2. In the chi-squared calculation use $16.666\ldots$, not 17 or 16.7, in the contribution $\frac{(O-E)^2}{E}$; round only the final $\chi^2$. (B1)

3. Rounding $E$ early changes the numerator $(O-E)^2$ and can change the conclusion; the expected frequencies shown in a table may be rounded to 2 d.p. for display only. (B1)

## Exam technique and mark-scheme wording

- **Check $E$ before squaring.** Write "all expected frequencies are greater than 5" (or "the smallest is 5.33, so the convention is met") before calculating the contributions. Examiners look for this sentence.
- **Show the combining explicitly.** Draw the new table or write the merged rows/columns and their totals. State which categories you combined and why: "because the expected frequencies 4.2 and 2.8 are less than 5".
- **Recompute $E$ and $v$.** The mark scheme expects the new expected frequencies from the new totals and the new degrees of freedom $(n_{\text{new}}-1)(m_{\text{new}}-1)$.
- **Use $E$, not $O$.** A small observed count is allowed; a small expected count is the problem: "the convention concerns expected frequencies".
- **State the consequence for validity.** If combining is impossible, say the test is not valid and a larger sample is needed — that is a mark on its own.
- **AO2 wording.** "The convention is used because the chi-squared distribution is only an approximation when expected frequencies are small."
- **Allow / do not accept.** Do not accept combining non-adjacent categories without a context reason, or combining a row with a column.

## Common examiner mistakes

1. **Checking the observed frequencies instead of the expected ones.** A cell with $O=2$ is fine when $E=8$; a cell with $O=8$ is a problem when $E=2$.
2. **Calculating $\chi^2$ first and only then noticing small $E$.** Check the convention before you calculate, otherwise the work is wasted.
3. **Combining rows in a $2\times2$ table.** There is nothing to combine; say the test is not valid.
4. **Forgetting to recompute the degrees of freedom.** Combining two columns in a $2\times3$ table gives a $2\times2$ table with $v=1$, not $v=2$.
5. **Adding old expected frequencies when combining.** Recompute each new $E$ from the new row and column totals (the result equals the sum of the old $E$, but the written method should show the formula).
6. **Rounding $E$ to whole numbers.** Use the unrounded value in the contribution; only the final statistic is rounded.
7. **Combining categories that do not belong together.** "Yes" and "no" or "male" and "female" cannot be merged just to remove a small cell. Choose adjacent, sensible groups.
8. **Not mentioning the convention in the answer.** If a small $E$ exists and it matters, the examiner expects a comment on validity or a combining step.

## Self-check quiz

1. State the convention on expected frequencies used in chi-squared tests.
2. A cell has observed frequency 3 and expected frequency 9. Is the convention met? Explain.
3. A $2\times2$ table of 50 people has expected frequencies 16.32, 17.68, 7.68 and 8.32. Is the convention met?
4. A $2\times3$ table has a column whose expected frequencies are 2.1 and 1.4. What should you do, and what is the new degrees of freedom?
5. A goodness-of-fit test with 4 categories has expected frequencies 12, 8, 3 and 7. What should you do?
6. After combining two rows of a $3\times2$ table, what is the new degrees of freedom?
7. Explain why an expected frequency of 2 makes the chi-squared test unreliable.
8. In a $2\times2$ table, one expected frequency is 3.0 and no combining is possible. What should the answer say?

```youtube
id: EDid6RhLv9k
title: OCR MEI Statistics Minor E: Chi-Squared Contingency Table Tests: 10 Small Expected Frequencies
channel: TLMaths
```

## Self-check answers

1. All expected frequencies should be greater than 5 (many mark schemes accept 5 itself).
2. Yes. The convention applies to the expected frequency, not the observed one; $E=9>5$, so the cell is acceptable.
3. Yes. All four expected frequencies are at least 5 (the smallest is 7.68).
4. Combine that column with an adjacent column where it makes sense (for example the two smaller categories); the table becomes $2\times2$, so the new degrees of freedom are $(2-1)(2-1)=1$.
5. Combine the category with expected frequency 3 with a sensible adjacent category (for example the 7), giving 3 categories with $E=12, 8, 10$; the new degrees of freedom are $v=3-1=2$ (one fewer than the original $4-1=3$).
6. The $3\times2$ table becomes $2\times2$, so $v=(2-1)(2-1)=1$.
7. With $E=2$ the observed count takes only a few discrete values and the contribution $\frac{(O-E)^2}{E}$ is large and jumpy, so the chi-squared distribution is a poor approximation and the critical values are unreliable.
8. State that the expected frequency is less than 5, that the convention is not met, and that the chi-squared test is not valid here (a larger sample is needed); do not calculate the test and claim a result.
