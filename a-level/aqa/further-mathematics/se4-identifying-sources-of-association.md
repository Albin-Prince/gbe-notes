**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 2 – statistics, SE4.

## What you need to know

**Analogy:** A significant chi-squared test is like a smoke alarm going off: it tells you that something is different from the "no association" pattern, but not where the smoke is coming from. To find the source, you look cell by cell at which cells are furthest from what was expected and in which direction.

### 1. What the chi-squared test tells you

The test answers only one question: is there evidence of an association between the two variables? It does **not** say:

- which categories are responsible for the association;
- how strong the association is;
- whether one variable causes the other.

A large $\chi^2$ value can come from one cell being far from its expected value, or from several cells each being a little away from expectation. Identifying the sources of the association means finding the cells that contribute most to $\chi^2$ and reading in which direction they depart from expectation.

### 2. Contributions: which cell is the source?

Each cell contributes

$$c_{ij}=\frac{(O_{ij}-E_{ij})^2}{E_{ij}}$$

to $\chi^2=\sum c_{ij}$. The cells with the **largest contributions** are the main sources of the association.

- A large contribution means the observed count is far from what independence would predict, either higher or lower.
- It is useful to compare the contribution of a cell with the total $\chi^2$ as a percentage of the total, for example "the two maths cells each contribute 6.43, which is 32.5% of the total of 19.78".
- The direction also matters: compare $O$ with $E$.
  - If $O>E$, there are **more** observations in that cell than expected under independence.
  - If $O<E$, there are **fewer** observations than expected.

### 3. Wording a conclusion about sources (numbered steps)

1. Make sure the overall test is significant first; there is little point hunting for sources if the test does not reject $H_0$.
2. List the contributions $c_{ij}=\frac{(O-E)^2}{E}$ for each cell (at least the largest ones), or their percentage of the total.
3. Pick out the largest contribution or contributions. If two cells share a row or column, state the pattern.
4. State the direction for each: more or fewer observations than expected under independence.
5. Write a sentence that names the categories and the variables, for example: "The largest contribution comes from boys who prefer maths (6.43, 32.5% of the total): more boys than expected under independence prefer maths, and fewer girls than expected prefer maths."
6. Add a caution: an association is not proof of cause; a third (lurking or confounding) variable could explain both variables; the data may come from a sample or an observational study so the conclusion is about the population sampled and the evidence is statistical, not causal.

### 4. Causation and confounding

A significant association between A and B can arise because:

- A affects B;
- B affects A;
- both are affected by a third variable C (a common cause, sometimes called a confounding variable);
- the association is a coincidence (the significance level controls this risk but does not remove it);
- the sample was biased, or the categories were recorded inconsistently.

For example, an association between students who eat breakfast and exam grades might be explained by household income or lesson attendance affecting both. So the safe wording is "there is evidence of an association between A and B", not "A causes B".

### 5. Data checks before interpreting

- Were the observations **independent**? Paired data (the same person counted twice, for example before and after) need a different test.
- Are the categories **mutually exclusive**, so each observation belongs to exactly one cell? Overlapping categories (for example age 16 to 18 and age 18 to 20) break the table.
- Was the sample **random and representative**?
- Were the **expected frequencies** all greater than 5 after any combining?

## Key terms

| Term | Meaning |
| --- | --- |
| Contribution $c_{ij}$ | The quantity $\frac{(O_{ij}-E_{ij})^2}{E_{ij}}$ added to $\chi^2$ by one cell |
| Source of association | A cell or group of cells with a large contribution to $\chi^2$ |
| Direction | Whether the observed count in a cell is higher (more than expected) or lower than expected |
| Positive association | More observations than expected in the cells where both variables have the same "high" or "low" category |
| Negative association | More observations than expected in cells with opposite categories |
| Percentage contribution | The cell contribution as a percentage of the total $\chi^2$ |
| Causation | A change in one variable brings about a change in the other; a test cannot show this |
| Confounding variable | A third variable that affects both variables and can explain the association |
| Lurking variable | A variable that is not in the table but affects both variables |
| Observational study | Data collected without assigning treatments, so cause cannot be established |
| Paired data | Two observations linked to the same item; these are not independent |
| Mutually exclusive categories | Categories in which each observation fits exactly one cell |

## Worked examples

### Example 1: a $2\times2$ table of subject preference (8 marks)

Two hundred students are classified by sex and by preferred subject. Boys: 50 maths, 50 English; girls: 20 maths, 80 English. The chi-squared test gives $\chi^2=19.78$. At the 1% level the critical value for $v=1$ is 6.635. Identify the sources of association and comment on them.

1. Totals: 100 boys, 100 girls; 70 maths, 130 English; $N=200$. Expected frequencies: boys: $100\times70/200=35$, $100\times130/200=65$; girls: $35$, $65$. (M1)

2. Contributions:

| | Maths | English |
| --- | --- | --- |
| Boys | $\frac{(50-35)^2}{35}=6.429$ | $\frac{(50-65)^2}{65}=3.462$ |
| Girls | $\frac{(20-35)^2}{35}=6.429$ | $\frac{(80-65)^2}{65}=3.462$ |

(M1, A1)

3. Total $=6.429+3.462+6.429+3.462=19.78$, which agrees with the given value, and $19.78>6.635$, so reject $H_0$ at the 1% level. (A1)

4. The two maths cells contribute 6.429 each, which is $6.429/19.78=32.5\%$ of the total each (65% together). (B1)

5. Sources: the maths cells are the main sources. Boys: $O=50>E=35$, so more boys than expected under independence prefer maths. Girls: $O=20<E=35$, so fewer girls than expected prefer maths. The English cells contribute less (3.462 each) but point the opposite way. (B1)

6. Conclusion in context: there is strong evidence at the 1% level of an association between sex and preferred subject; the association is driven by more boys than expected preferring maths and fewer girls than expected doing so. (A1)

7. Caution: the data are observational, so they show an association, not that sex causes the subject preference; other variables such as previous teaching or timetabling could affect both. (B1)

### Example 2: a $3\times2$ table with unequal contributions (6 marks)

Ninety people are grouped by experience (year 1, year 2, year 3) and by preferred booking format (online, in person). Observed counts: year 1: 28, 12; year 2: 12, 18; year 3: 8, 12. The chi-squared statistic is 8.036 with $v=2$. Identify the main source of association and state the conclusion at the 5% level.

1. Expected frequencies: year 1: 21.333, 18.667; year 2: 16, 14; year 3: 10.667, 9.333. (M1)

2. Contributions:

| | Online | In person | Row total |
| --- | --- | --- | --- |
| Year 1 | $\frac{(28-21.333)^2}{21.333}=2.083$ | $\frac{(12-18.667)^2}{18.667}=2.381$ | 4.464 |
| Year 2 | $\frac{(12-16)^2}{16}=1.000$ | $\frac{(18-14)^2}{14}=1.143$ | 2.143 |
| Year 3 | $\frac{(8-10.667)^2}{10.667}=0.667$ | $\frac{(12-9.333)^2}{9.333}=0.762$ | 1.429 |

(M1, A1)

3. The year 1 cells contribute $4.464$ of the total $8.036$, which is $4.464/8.036=55.6\%$. They are the largest contributions. (B1)

4. The 5% critical value for $v=2$ is 5.991 and $8.036>5.991$, so reject $H_0$ at the 5% level. The 1% critical value is 9.210, so the result is not significant at 1%. (A1)

5. Conclusion: there is significant evidence at the 5% level of an association between experience and booking format; the main source is year 1, where more people than expected booked online ($28>21.333$) and fewer than expected booked in person ($12<18.667$). (A1)

### Example 3: interpreting an association in context (4 marks)

A study of 300 patients finds a significant association between taking a herbal supplement and recovering from a cold. More than half the patients took the supplement. Comment on the conclusion that the supplement causes recovery.

1. The test shows evidence of an association, not of cause and effect. (B1)

2. A possible confounding variable is the general health or age of the patient, which could affect both the likelihood of taking the supplement and the chance of recovery. Alternatively patients who take a supplement may already rest more or eat better. (B1, B1)

3. To investigate cause you would need a controlled trial in which the supplement is assigned at random, not an observational study. (B1)

## Exam technique and mark-scheme wording

- **First confirm significance.** Write "since $\chi^2=...>...$ we reject $H_0$" before discussing sources. If the result is not significant, the answer is "there is no evidence of association; no individual cell can be picked out".
- **Show the contributions.** Either list the cell contributions or quote the largest one with its value. Compare with the total, for example "6.43 out of 19.78, about 32.5%".
- **Name the cell and the direction.** "The largest contribution is the boys who prefer maths (6.43), where there are more than expected." A mark is given for the direction (more or fewer than expected).
- **Use the phrase "under independence" or "than expected".** "More boys chose maths than expected if sex and subject were independent."
- **Avoid causal language.** Say "there is evidence of an association", "this suggests that ... is related to ...". Use "causes", "leads to" or "proves" only if a controlled experiment is described, and even then with caution.
- **AO2/AO3 marks** come from the context sentence and the caution about confounding or sample bias.
- **Allow / do not accept.** A conclusion that names only the test statistic with no context is usually limited to the accuracy mark. "Proves that ..." is not accepted.

## Common examiner mistakes

1. **Trying to identify sources when the test is not significant.** If $H_0$ is not rejected, there is no evidence of association to explain; saying "the largest contribution shows the association" is wrong.
2. **Quoting only the largest contribution with no direction.** State whether the observed count is more or fewer than expected.
3. **Confusing contributions with expected frequencies.** The largest $E$ is not necessarily the largest contribution; the largest $\frac{(O-E)^2}{E}$ is the source.
4. **Concluding causation.** "Taking the supplement caused recovery" does not follow from a significant chi-squared test.
5. **Ignoring confounding variables.** A third variable could explain both; a good answer names one in context.
6. **Testing paired data as if independent.** For example before/after measurements on the same people are not two independent samples.
7. **Overlapping categories.** Counts that could be placed in two cells make the table invalid, so the association cannot be interpreted.
8. **Treating a large sample association as important.** With a big sample even a trivial difference is significant; comment on the size of the effects in the cells, not only on the $p$-value.

## Self-check quiz

1. What does a chi-squared test tell you, and what does it not tell you?
2. A cell has $O=24$ and $E=18$. Calculate its contribution and state the direction of the difference.
3. An association between two variables has contributions 2.5, 2.045, 2.5 and 2.045. Which cells are the main sources, and what percentage of the total does each pair contribute?
4. Write a sentence interpreting a significant association between diet and heart disease without claiming causation.
5. Give two possible explanations, other than "A causes B", for a significant association between A and B.
6. Explain why paired data (the same person measured twice) should not be analysed with this chi-squared test.
7. A study finds a significant association between eye colour and favourite subject. Explain why you should not conclude that eye colour causes subject preference.
8. A significant chi-squared result has $\chi^2=9.09$ and $v=1$. At the 1% level (critical value 6.635) is the result significant, and what is the correct conclusion about the two variables?

```youtube
id: BJtPAzoNIxk
title: OCR MEI Statistics Minor E: Chi-Squared Contingency Table Tests: 09 Interpreting Contributions
channel: TLMaths
```

## Self-check answers

1. It tells you whether there is evidence of an association between two categorical variables (insufficient evidence to reject independence if not significant). It does not tell you which categories cause the association, how strong it is, or whether one variable causes the other.
2. Contribution $=\frac{(24-18)^2}{18}=\frac{36}{18}=2.0$. The direction is "more than expected" because $O>E$.
3. The two cells with contribution 2.5 are the main sources. Total $=2.5+2.045+2.5+2.045=9.09$, so each 2.5 cell contributes $2.5/9.09=27.5\%$, about 27.5%.
4. "There is significant evidence of an association between diet and heart disease. The data are observational, so a third factor such as smoking or age could explain some of the association; a controlled trial would be needed to test cause."
5. (a) B causes A. (b) A third variable C (for example age or income) causes both; other acceptable answers are chance and selection bias.
6. Because paired observations are not independent; each person appears twice, so the counts in the cells are linked, which breaks the independence assumption of the test.
7. Eye colour is fixed at birth and cannot be changed, so it cannot cause a subject preference; a confounding variable (for example school or family background) could be linked to both, or the result could be chance if many subjects were tested.
8. $9.09>6.635$, so the result is significant at the 1% level; the correct conclusion is that there is significant evidence at the 1% level of an association between the two variables (not that one causes the other).
