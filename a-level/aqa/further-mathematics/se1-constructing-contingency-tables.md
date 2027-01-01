**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 2 – statistics, SE1.

## What you need to know

**Analogy:** A contingency table is like a seating plan for a school hall sorted two ways at once: the rows are year groups and the columns are lunch choices. Each box counts the students in that year who chose that lunch, and the totals round the edge give the one-question totals.

### 1. What a contingency table is

A **categorical variable** records a label or group, not a number (for example year group, sex, or a yes/no answer). A **contingency table** is a two-way table that records how many observations fall into each pair of categories for two categorical variables.

- The **rows** are the categories of the first variable; suppose there are $n$ rows.
- The **columns** are the categories of the second variable; suppose there are $m$ columns.
- Cell $(i,j)$ holds the **observed frequency** $O_{ij}$, the count of observations in row $i$ and column $j$.
- The **row total** is $R_i=\sum_j O_{ij}$, the number of observations in row $i$.
- The **column total** is $C_j=\sum_i O_{ij}$, the number of observations in column $j$.
- The **grand total** is $N=\sum_i R_i=\sum_j C_j$, the total number of observations.

The table is therefore an $n\times m$ table with a total column on the right and a total row along the bottom. Always show these totals: every later calculation uses them.

### 2. The hypotheses

- $H_0$: the two variables are **independent** (there is no association between them).
- $H_1$: the two variables are **not independent** (there is an association between them).

Write the hypotheses in words about the context, for example "$H_0$: choice of subject is independent of sex". The chi-squared test for association is always treated as a two-tailed test.

### 3. Expected frequencies under $H_0$

If the two variables were independent, the probability of falling in row $i$ would be $R_i/N$ and the probability of falling in column $j$ would be $C_j/N$. Independence would make the probability of cell $(i,j)$ their product, so the expected count is $N\times\frac{R_i}{N}\times\frac{C_j}{N}$:

$$E_{ij}=\frac{R_i\times C_j}{N}=\frac{(\text{row total})\times(\text{column total})}{\text{grand total}}.$$

The expected frequencies are counts, not proportions. The $E_{ij}$ always add to $N$, and the $E_{ij}$ in row $i$ add to $R_i$ (and likewise for columns). Use this as a check on your arithmetic.

### 4. Constructing the table from information (numbered steps)

1. Identify the two categorical variables and list the categories of each.
2. Decide which variable goes in the rows and which in the columns. Either way round gives the same test statistic.
3. Draw the grid and add a "Total" row and a "Total" column.
4. Put each count into its cell from the data or description; tally carefully and do not double-count.
5. Add the rows and columns to get $R_i$, $C_j$ and $N$.
6. Check that the row totals add to $N$ and the column totals add to $N$. If they do not agree, find the slip before going on.
7. If the question gives some totals and asks you to complete the table, find missing cells by subtraction: a missing cell $=(\text{row total})-(\text{other cells in that row})$.
8. Write $H_0$ and $H_1$ in context.

### 5. Degrees of freedom and the test

The degrees of freedom of an $n\times m$ contingency table are

$$v=(n-1)(m-1).$$

This is not the number of cells. Once $(n-1)(m-1)$ cells are known, all the others are forced by the row and column totals, so only $(n-1)(m-1)$ counts are free to vary.

The test statistic is

$$\chi^2=\sum\frac{(O_{ij}-E_{ij})^2}{E_{ij}},$$

where the sum is over all $nm$ cells (do not include the totals). Compare the value with the critical value from the chi-squared tables for $v$ degrees of freedom at the chosen significance level, or compare the $p$-value with the significance level. The tables are given in the exam. Reject $H_0$ if $\chi^2$ is greater than the critical value.

### 6. Critical values you may be given

| Degrees of freedom | 5% critical value | 1% critical value |
| --- | --- | --- |
| 1 | 3.841 | 6.635 |
| 2 | 5.991 | 9.210 |
| 3 | 7.815 | 11.345 |
| 4 | 9.488 | 13.277 |
| 5 | 11.070 | 15.086 |
| 6 | 12.592 | 16.812 |

### 7. Conditions for the test

The test assumes a random sample of independent observations, each counted in exactly one cell, and it uses the convention that all expected frequencies should be greater than 5. If an expected frequency is too small, combine rows or columns where it makes sense (see the SE3 note). The test detects association, not cause.

## Key terms

| Term | Meaning |
| --- | --- |
| Categorical variable | A variable that records a category or label rather than a number |
| Contingency table | A two-way table of counts for two categorical variables |
| Observed frequency $O_{ij}$ | The count actually recorded in row $i$, column $j$ |
| Expected frequency $E_{ij}$ | The count predicted in that cell if the variables are independent: $R_iC_j/N$ |
| Row total $R_i$ | The sum of the counts in row $i$ |
| Column total $C_j$ | The sum of the counts in column $j$ |
| Grand total $N$ | The total number of observations in the table |
| Null hypothesis $H_0$ | The two variables are independent (no association) |
| Alternative hypothesis $H_1$ | The two variables are not independent (there is association) |
| Degrees of freedom $v$ | The number of independent counts: $(n-1)(m-1)$ |
| $\chi^2$ statistic | $\sum (O-E)^2/E$, a measure of the total difference between observed and expected |
| Critical value | The table value of $\chi^2$ for $v$ degrees of freedom at the chosen significance level |
| Association | A statistical link between the two variables (not the same as causation) |

## Worked examples

### Example 1: constructing a $2\times2$ table and testing association (5 marks)

A survey of 120 students records sex (boy or girl) and preferred subject (maths or English). 35 boys prefer maths and 25 boys prefer English. 25 girls prefer maths and 35 girls prefer English. Construct the contingency table and carry out a chi-squared test at the 5% level.

1. Put the counts in a table and add the totals:

| | Maths | English | Row total |
| --- | --- | --- | --- |
| Boys | 35 | 25 | 60 |
| Girls | 25 | 35 | 60 |
| Column total | 60 | 60 | 120 |

Both sets of totals add to 120, so the table is consistent. (M1 for a correct table with totals)

2. $H_0$: preferred subject is independent of sex. $H_1$: preferred subject is not independent of sex. (B1)

3. Every expected frequency is $\frac{60\times60}{120}=30$. (M1)

4. $\chi^2=4\times\frac{(35-30)^2}{30}=4\times\frac{25}{30}=\frac{10}{3}=3.33$ (3 s.f.). (M1, A1)

5. $v=(2-1)(2-1)=1$, and the 5% critical value is 3.841. Since $3.33<3.841$ there is not enough evidence to reject $H_0$.

**Conclusion:** there is no significant evidence of an association between sex and preferred subject.

### Example 2: a $3\times2$ table from raw counts (6 marks)

Ninety people are sorted by age group and by preferred booking format. Under 25: 25 online, 15 in person; 25 to 40: 12 online, 18 in person; over 40: 11 online, 9 in person. Test at the 5% level for association.

1. Construct the table and totals:

| | Online | In person | Row total |
| --- | --- | --- | --- |
| Under 25 | 25 | 15 | 40 |
| 25 to 40 | 12 | 18 | 30 |
| Over 40 | 11 | 9 | 20 |
| Column total | 48 | 42 | 90 |

(M1)

2. Expected frequencies using $E=\frac{R\times C}{90}$:
   - Under 25: $40\times48/90=21.333$, $40\times42/90=18.667$;
   - 25 to 40: $30\times48/90=16$, $30\times42/90=14$;
   - Over 40: $20\times48/90=10.667$, $20\times42/90=9.333$. (M1, A1 for two shown)

3. Contributions $\frac{(O-E)^2}{E}$: $0.630$, $0.720$, $1.000$, $1.143$, $0.010$, $0.012$, so $\chi^2=3.52$ (3 s.f.). (M1, A1)

4. $v=(3-1)(2-1)=2$. The 5% critical value is 5.991. Since $3.52<5.991$, do not reject $H_0$.

**Conclusion:** there is insufficient evidence at the 5% level of an association between age group and booking format. (A1)

### Example 3: completing a table from a report and testing (6 marks)

A report states: 150 patients took part; 80 received treatment A and 70 received treatment B; 90 patients recovered in total; 55 of the patients who recovered had received treatment A. Test at the 5% level whether recovery is associated with treatment.

1. Fill the table by subtraction: treatment A recovered 55, so A not recovered $=80-55=25$; recovered on B $=90-55=35$; B not recovered $=70-35=35$. (B1)

| | Recovered | Not recovered | Row total |
| --- | --- | --- | --- |
| Treatment A | 55 | 25 | 80 |
| Treatment B | 35 | 35 | 70 |
| Column total | 90 | 60 | 150 |

2. $H_0$: recovery is independent of treatment. $H_1$: recovery is not independent of treatment. (B1)

3. Expected frequencies: $80\times90/150=48$, $80\times60/150=32$, $70\times90/150=42$, $70\times60/150=28$. (M1)

4. Contributions: $\frac{7^2}{48}=1.021$, $\frac{(-7)^2}{32}=1.531$, $\frac{(-7)^2}{42}=1.167$, $\frac{7^2}{28}=1.750$, so $\chi^2=5.47$ (3 s.f.). (M1, A1)

5. $v=(2-1)(2-1)=1$, critical value 3.841 at 5%. Since $5.47>3.841$, reject $H_0$.

**Conclusion:** there is significant evidence at the 5% level of an association between treatment and recovery. (A1) The data suggest a higher recovery rate on treatment A (55 out of 80) than on treatment B (35 out of 70). This does not prove that the treatment caused the difference.

## Exam technique and mark-scheme wording

- **Show the table with totals.** Marks in SE1 usually go to a correctly constructed table with row and column totals that both add to the grand total. A table without totals often loses a mark and makes later marks harder to earn.
- **Write hypotheses in context.** "$H_0$: the variables are independent" is acceptable, but add the variable names, for example "$H_0$: recovery is independent of treatment".
- **Expected frequency formula.** Write $E=\frac{\text{row total}\times\text{column total}}{\text{grand total}}$ before using it. Show at least one evaluation to earn the accuracy mark; then use unrounded values (store them in your calculator).
- **Degrees of freedom.** Write $v=(n-1)(m-1)$ with the numbers, for example $v=(2-1)(2-1)=1$, and compare with the critical value from the tables (or state the $p$-value and compare it with the significance level).
- **Conclusion in context.** Say "there is evidence of an association between A and B" or "there is insufficient evidence of an association", never "A causes B". Quote the significance level and, where useful, the statistic and degrees of freedom.
- **AO2 / AO3 wording.** For a comment question say "the result is significant at the 5% level, but the data are observational, so a lurking variable could explain the association".
- **Allow / do not accept.** Mark schemes allow the variables the other way round in rows and columns. Do not accept "proves" or "causes" for a significant result.

## Common examiner mistakes

1. **Testing before checking totals.** Adding a row wrongly makes every expected frequency wrong. Check that both sets of totals equal $N$.
2. **Using cells minus 1 for degrees of freedom.** For a $2\times3$ table $v=(2-1)(3-1)=2$, not $6-1=5$.
3. **Putting proportions in the table.** A contingency table holds counts; percentages or proportions cannot be used in the chi-squared statistic without converting back to counts.
4. **Including the totals in the chi-squared sum.** Sum only over the $nm$ data cells, not the row, column or grand totals.
5. **Rounding expected frequencies too early.** $E=21.333$ must be kept with full accuracy for the contribution; only the final $\chi^2$ is rounded (usually to 3 s.f. or as asked).
6. **Forgetting the second variable in the hypotheses.** "$H_0$: the results are random" is not a valid statement for this test. Name both variables.
7. **Concluding causation.** A significant association does not show that one variable causes the other.
8. **Double-counting or overlapping categories.** Each observation must go in exactly one cell. Check that the categories of each variable do not overlap (for example "age 16 to 18" and "age 18 to 20" overlap at 18).

## Self-check quiz

1. A contingency table has 2 rows and 3 columns. How many degrees of freedom does the test have?
2. In a table of 200 people, a row has total 40 and a column has total 25. What is the expected frequency for that cell?
3. Sixty people are surveyed on sex and preferred drink. There are 35 women and 25 men, and 30 prefer tea and 30 prefer coffee. What is the expected number of women who prefer tea?
4. A $3\times2$ table is tested for association. State the degrees of freedom and the 5% critical value.
5. One cell has observed frequency 22 and expected frequency 18. Calculate its contribution to $\chi^2$.
6. A $3\times3$ table is tested for association. State the degrees of freedom and the 5% critical value.
7. In a survey of 150 people, 90 are female and 60 are male; 50 people are left-handed (and 100 are right-handed). What is the expected number of female left-handed people if there is no association?
8. A table has row totals 45 and 55 and column totals 30, 40 and 30. What is the expected frequency in the first row and second column?

```youtube
id: 3_FNbD3kDck
title: OCR MEI Statistics Minor E: Chi-Squared Contingency Table Tests: 01 Introduction
channel: TLMaths
```

## Self-check answers

1. $v=(2-1)(3-1)=3$.
2. $E=\frac{40\times25}{200}=5$.
3. $E=\frac{35\times30}{60}=17.5$.
4. $v=(3-1)(2-1)=2$; the 5% critical value is 5.991.
5. Contribution $=\frac{(22-18)^2}{18}=\frac{16}{18}=0.889$ (3 s.f.).
6. $v=(3-1)(3-1)=4$; the 5% critical value is 9.488.
7. $E=\frac{90\times50}{150}=30$.
8. The grand total is $45+55=100$, so $E=\frac{45\times40}{100}=18$.
