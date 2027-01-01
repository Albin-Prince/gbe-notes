**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 2 – statistics, SE5.

## What you need to know

**Analogy:** A chi-squared curve is smooth, but the counts in a $2\times2$ table are whole numbers, like steps on a staircase. When the counts are small, a difference of 1 between what you saw and what you expected is just one step, yet the smooth curve treats it as a large distance. Yates' correction moves each count half a step towards its expected value before measuring the distance. It is like rounding the staircase to the nearest half-step so the smooth curve fits better.

### 1. What Yates' correction is

Yates' correction is a small adjustment to the chi-squared statistic for a **$2\times2$ contingency table** (two rows and two columns). It is also called the **continuity correction**.

Without the correction, each cell adds

$$\frac{(O-E)^2}{E}$$

to the test statistic. With Yates' correction, each cell adds

$$\frac{\left(\lvert O-E\rvert-0.5\right)^2}{E}$$

so the statistic is

$$\chi^2=\sum\frac{\left(\lvert O-E\rvert-0.5\right)^2}{E}.$$

Here $O$ is the observed frequency in a cell (the count recorded), $E$ is the expected frequency (the count predicted if the two variables are independent), and $\lvert O-E\rvert$ is the size of the difference without its sign. Subtracting $0.5$ from the size of the difference makes every contribution smaller, so the corrected statistic is always **less than or equal to** the uncorrected one.

### 2. Why 0.5 and why only $2\times2$ tables

1. A count is a whole number, so it can only jump in steps of 1. A continuous (smooth) curve such as the chi-squared distribution is a better model for a quantity that can take any value.
2. The statistic $\frac{(O-E)^2}{E}$ is built from squared differences. With small whole-number counts, these squared differences are too large on average compared with the smooth chi-squared curve.
3. Moving each observed count $0.5$ (half a step) towards its expected value is the standard continuity correction. It reduces each term from $(O-E)^2$ to $(\lvert O-E\rvert-0.5)^2$.
4. A $2\times2$ table has degrees of freedom $v=(2-1)(2-1)=1$. The one-degree-of-freedom chi-squared distribution is the one that suffers most from this whole-number effect, which is why the correction is used here.
5. Larger tables ($2\times3$, $3\times3$, and so on) have more cells and larger counts, so the effect is small. **Never** apply Yates' correction to a table larger than $2\times2$.

### 3. When to apply it (numbered method)

1. Set up the hypotheses: $H_0$: the two variables are independent (no association); $H_1$: the two variables are associated.
2. Check the table is $2\times2$ and calculate every expected frequency from $E=\frac{\text{row total}\times\text{column total}}{\text{grand total}}$.
3. Check the convention: **all expected frequencies should be greater than 5**. If one is less than 5, a $2\times2$ table cannot be combined, so say the test is not valid. Do not apply Yates' correction to a table with small $E$.
4. For each cell work out $\lvert O-E\rvert$, subtract $0.5$, square the result, and divide by $E$. Use unrounded $E$. (If $\lvert O-E\rvert<0.5$, the term is taken as 0, though this is rare.)
5. Add the four contributions to get the corrected $\chi^2$.
6. Degrees of freedom: $v=(2-1)(2-1)=1$. Compare with the critical value: 3.841 at the 5% level, 6.635 at the 1% level (or use a $p$-value).
7. State the conclusion in context. Always say that Yates' correction was used, for example "applying Yates' correction, $\chi^2=5.50$".

### 4. What the correction does to a conclusion

- The corrected $\chi^2$ is smaller, so the test is **more conservative**: it is harder to reject $H_0$. This means the test is less likely to claim an association that is not really there (a smaller chance of a Type I error).
- In a borderline case the correction can change the decision. Write both values in rough working so you can see whether the decision depends on the correction, and then give the conclusion using the corrected value.
- The mark scheme for a $2\times2$ table expects the correction unless the question says otherwise. If you decide not to use it, say why. Do not mix the two: do not use the correction in one cell and not in another.

## Key terms

| Term | Meaning |
| --- | --- |
| Yates' correction | Subtracting $0.5$ from $\lvert O-E\rvert$ in every cell of a $2\times2$ table before squaring |
| Continuity correction | Another name for Yates' correction: it adjusts whole-number counts to fit a smooth curve |
| Observed frequency $O$ | The count actually recorded in a cell |
| Expected frequency $E$ | The count predicted in a cell under independence: $\frac{\text{row total}\times\text{column total}}{\text{grand total}}$ |
| $2\times2$ table | A contingency table with two rows and two columns, with degrees of freedom $v=1$ |
| Degrees of freedom | For a contingency table, $v=(n-1)(m-1)$; for a $2\times2$ table, $v=1$ |
| Convention | The rule that all expected frequencies should be greater than 5 |
| Conservative test | A test that is less likely to reject $H_0$; Yates' correction makes the test conservative |
| Critical value | The value of $\chi^2$ from tables that the statistic must exceed to reject $H_0$ |
| Null hypothesis $H_0$ | The claim that the two variables are independent (no association) |
| Significant result | A result with a test statistic larger than the critical value, so $H_0$ is rejected |
| Context | The real-life variables in the question; the conclusion must name them |

## Worked examples

### Example 1: a $2\times2$ table of subject preference, using Yates' correction (6 marks)

A random sample of 60 students is classified by sex and by whether they like maths. Boys: 18 like maths, 12 do not. Girls: 8 like maths, 22 do not. Test at the 5% level for an association between sex and liking maths.

1. Totals: rows 30 and 30; columns 26 (like) and 34 (do not); $N=60$. $H_0$: sex and liking maths are independent. $H_1$: there is an association. (B1)

2. Expected frequencies: boys who like maths $\frac{30\times26}{60}=13$; boys who do not $17$; girls who like maths $13$; girls who do not $17$. All are greater than 5. (M1, A1)

3. Every cell has $\lvert O-E\rvert=5$, so $\lvert O-E\rvert-0.5=4.5$ and $4.5^2=20.25$. (M1)

4. Yates' correction: $\chi^2=\frac{20.25}{13}+\frac{20.25}{17}+\frac{20.25}{13}+\frac{20.25}{17}=1.5577+1.1912+1.5577+1.1912=5.498$ (3 d.p.). (A1)

5. $v=(2-1)(2-1)=1$. The 5% critical value is 3.841. Since $5.498>3.841$, reject $H_0$.

**Conclusion:** there is significant evidence at the 5% level of an association between sex and liking maths. (A1)

### Example 2: where the correction changes the decision (7 marks)

A trial of a new teaching method gives 12 passes and 8 fails among 20 students taught by the new method, and 5 passes and 15 fails among 20 students taught in the usual way. Test at the 5% level for an association between method and result, with and without Yates' correction.

1. Rows: 20 and 20; columns: passes 17, fails 23; $N=40$. Expected: new method 8.5 pass, 11.5 fail; usual method 8.5 pass, 11.5 fail. All are greater than 5. (M1)

2. Every cell has $\lvert O-E\rvert=3.5$. Without the correction: $\chi^2=2\left(\frac{3.5^2}{8.5}+\frac{3.5^2}{11.5}\right)=2(1.4412+1.0652)=5.013$ (3 d.p.). (M1, A1)

3. With Yates' correction: $\lvert O-E\rvert-0.5=3.0$, so $3^2=9$ and $\chi^2=2\left(\frac{9}{8.5}+\frac{9}{11.5}\right)=2(1.0588+0.7826)=3.683$ (3 d.p.). (M1, A1)

4. $v=1$; the critical value at the 5% level is 3.841. The uncorrected value $5.013>3.841$ would reject $H_0$, but the corrected value $3.683<3.841$ does not. (B1)

**Conclusion:** using Yates' correction, there is not enough evidence at the 5% level of an association between the teaching method and the pass rate. The result is borderline, so the correction changes the decision. (A1)

### Example 3: why the correction is not used on a $2\times3$ table (4 marks)

A $2\times3$ contingency table has $\chi^2=8.04$ with $v=2$. A student applies Yates' correction and gets $\chi^2=6.12$. Explain why this is wrong and what the correct conclusion is at the 5% level (critical value 5.991).

1. Yates' correction is a continuity correction for a table with one degree of freedom, which means a $2\times2$ table only. (B1)

2. A $2\times3$ table has $v=(2-1)(3-1)=2$ and six cells, so the whole-number effect is small and the uncorrected statistic is the one to use. Subtracting $0.5$ from $\lvert O-E\rvert$ in every one of six cells wrongly reduces $\chi^2$. (B1)

3. The correct statistic is $8.04$. Since $8.04>5.991$, reject $H_0$ at the 5% level. (M1, A1)

**Conclusion:** there is significant evidence at the 5% level of an association between the two variables; the corrected value $6.12$ must not be used.

## Exam technique and mark-scheme wording

- **Say that you used the correction.** Write "using Yates' correction" or "applying a continuity correction, $\chi^2=\dots$". The examiner must see that the $0.5$ was intended, not a slip.
- **Show the $\lvert O-E\rvert-0.5$ step.** Write $\lvert 12-8.5\rvert-0.5=3.0$ before squaring. The method mark is for subtracting $0.5$ from the size of the difference, not from $E$.
- **Use $\lvert O-E\rvert$, not $O-E$.** Subtract the sign first, then take the modulus, then subtract $0.5$. A negative $(\lvert O-E\rvert-0.5)$ is not possible.
- **Only for $2\times2$.** If the table is larger, do not use the correction; if a question says "use Yates' correction", it will be a $2\times2$ table.
- **Check the convention first.** All expected frequencies must be greater than 5. In a $2\times2$ table a small $E$ means the test is not valid, so say that rather than correcting it.
- **Degrees of freedom.** For a $2\times2$ table always state $v=(2-1)(2-1)=1$. The critical values are 3.841 at 5% and 6.635 at 1%.
- **Conclusion wording.** "There is sufficient evidence at the 5% significance level to reject $H_0$; there is an association between [variable 1] and [variable 2]." Do not say "proves" or "causes".
- **Allow / do not accept.** Both the corrected and the uncorrected value may be seen in working, but the final decision must use the corrected value. Do not accept applying the correction to a $2\times3$ or larger table.

## Common examiner mistakes

1. **Applying Yates' correction to a table larger than $2\times2$.** Use it only for $2\times2$ tables ($v=1$).
2. **Subtracting 0.5 from $E$ or from $O$ before the difference.** Subtract 0.5 from the size of the difference: $(\lvert O-E\rvert-0.5)^2$.
3. **Forgetting to take the modulus.** $(\lvert O-E\rvert-0.5)^2$ is not the same as $(O-E-0.5)^2$; the sign must be removed first.
4. **Using rounded expected frequencies.** Use the full calculator value of $E$ (for example 8.5 rather than a rounded 9) in each contribution.
5. **Not saying the correction was used.** A bare value of $\chi^2$ with no mention of Yates' correction can lose the method mark.
6. **Applying the correction when an expected frequency is less than 5.** In a $2\times2$ table the test is not valid; state that, do not correct it.
7. **Using the uncorrected value for the final decision.** When the question expects Yates' correction, compare the corrected statistic with the critical value.
8. **Writing a conclusion with no context.** Name the two variables and say that there is evidence of an association; do not claim cause.

## Self-check quiz

1. State the formula for the chi-squared statistic with Yates' correction.
2. For which table size is Yates' correction used, and what are the degrees of freedom?
3. A cell has $O=12$ and $E=8.5$. Calculate its contribution with Yates' correction.
4. A cell has $O=10$ and $E=10$. What is its corrected contribution?
5. Why does Yates' correction make a test more conservative?
6. A $2\times3$ table gives $\chi^2=6.5$ uncorrected. A student applies Yates' correction and gets $\chi^2=4.9$. Is this correct? Explain.
7. In a $2\times2$ table the expected frequency in one cell is 4.2. What should you say about Yates' correction and the test?
8. A $2\times2$ table gives a corrected $\chi^2=4.91$. State the conclusion at the 5% level (critical value 3.841) in words.

## Self-check answers

1. $\chi^2=\sum\frac{(\lvert O-E\rvert-0.5)^2}{E}$, with the sum over all four cells.
2. A $2\times2$ contingency table only; the degrees of freedom are $v=(2-1)(2-1)=1$.
3. $\lvert 12-8.5\rvert-0.5=3.5-0.5=3.0$, so the contribution is $\frac{3^2}{8.5}=\frac{9}{8.5}=1.059$ (3 d.p.). (M1 for $3.0$, A1)
4. $\lvert 10-10\rvert-0.5=-0.5$, and the term is taken as 0 because $\lvert O-E\rvert<0.5$; the contribution is 0.
5. Subtracting 0.5 from the size of each difference makes every contribution, and so $\chi^2$, smaller. A smaller statistic is less likely to exceed the critical value, so $H_0$ is rejected less often; the chance of a Type I error is smaller.
6. No. The correction applies only to $2\times2$ tables ($v=1$). A $2\times3$ table has $v=2$ and six cells, so the uncorrected value $6.5$ must be used.
7. The convention that all expected frequencies should be greater than 5 is not met, and a $2\times2$ table cannot be combined, so the chi-squared test is not valid here; a larger sample is needed. Yates' correction does not fix a small expected frequency.
8. Since $4.91>3.841$, reject $H_0$ at the 5% level: there is significant evidence of an association between the two variables being compared.
