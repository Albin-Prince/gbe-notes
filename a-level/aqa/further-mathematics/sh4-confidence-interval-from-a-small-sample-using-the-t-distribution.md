**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 2 – statistics, SH4.

## What you need to know

This note covers the confidence interval for the mean $\mu$ of a normal population when the sample is small and $\sigma$ is unknown. We use the $t$-distribution with $n-1$ degrees of freedom, because $s$ has to replace $\sigma$.

**Analogy:** a big survey lets you trust the spread in your data as a guide to the spread of everyone. A small survey does not. So with a small sample you must add extra safety room to your interval. The $t$-distribution supplies that room.

### 1. When to use the $t$-interval

Use the $t$-distribution when:

1. the sample is small (in practice $n<30$, or simply "small");
2. the population is normally distributed;
3. the population standard deviation $\sigma$ is unknown.

If $\sigma$ is known, use the normal interval with $\sigma$ and $z$. If the sample is large, the $z$ and $t$ values are almost equal and either is acceptable (see SH2).

### 2. The formula

A symmetric $100(1-\alpha)\%$ confidence interval for $\mu$ is
$$\bar x\pm t_{\alpha/2,\,n-1}\frac{s}{\sqrt n},$$
where:

- $\bar x$ is the sample mean;
- $s$ is the sample standard deviation with divisor $n-1$;
- $\frac{s}{\sqrt n}$ is the standard error;
- $t_{\alpha/2,\,n-1}$ is the value of the $t$-distribution with $n-1$ degrees of freedom and tail area $\alpha/2$ above it.

The half-width $t_{\alpha/2,\,n-1}\frac{s}{\sqrt n}$ is the margin of error. The interval is written as $(\text{lower limit},\ \text{upper limit})$.

### 3. $t$-table values you will meet

| Sample size $n$ | Degrees of freedom $\nu=n-1$ | 90 % $t_{0.05,\,\nu}$ | 95 % $t_{0.025,\,\nu}$ | 99 % $t_{0.005,\,\nu}$ |
| --- | --- | --- | --- | --- |
| 5 | 4 | 2.132 | 2.776 | 4.604 |
| 8 | 7 | 1.895 | 2.365 | 3.499 |
| 9 | 8 | 1.860 | 2.306 | 3.355 |
| 10 | 9 | 1.833 | 2.262 | 3.250 |
| 11 | 10 | 1.812 | 2.228 | 3.169 |
| 16 | 15 | 1.753 | 2.131 | 2.947 |
| 21 | 20 | 1.725 | 2.086 | 2.845 |
| 25 | 24 | 1.711 | 2.064 | 2.797 |

The $t$ values are always larger than the matching $z$ values (1.645, 1.960, 2.576). This gives the interval the extra width needed because $s$ estimates $\sigma$ with error. As $\nu$ grows, the $t$ values approach the $z$ values.

### 4. The method

1. Write down $n$, $\bar x$ and $s$. If raw data are given, calculate $\bar x$ and $s^2=\frac{\sum(x-\bar x)^2}{n-1}$ first.
2. Find the degrees of freedom $\nu=n-1$ and the confidence level. Look up $t_{\alpha/2,\,\nu}$.
3. Calculate the standard error $\frac{s}{\sqrt n}$ and the margin of error $t_{\alpha/2,\,\nu}\frac{s}{\sqrt n}$.
4. Form the interval $\bar x\pm$ margin of error.
5. State the interval with units in context, and interpret: "We are 95 % confident that the mean ... lies between ... and ...".

### 5. Link to the one-sample $t$-test

The same numbers drive the test. The $100(1-\alpha)\%$ interval is exactly the set of values $\mu_0$ that would **not** be rejected by a two-tailed $t$-test at level $\alpha$:
$$t=\frac{\bar x-\mu_0}{s/\sqrt n}.$$
So if a claimed value $\mu_0$ lies outside the interval, the two-tailed test rejects $H_0$ at level $\alpha$; if inside, it does not reject.

### 6. What changes the width

The width is $2t_{\alpha/2,\,n-1}\frac{s}{\sqrt n}$.

- **Higher confidence:** larger $t$ value, so wider interval.
- **Larger sample:** smaller $t$ value and smaller $\frac{1}{\sqrt n}$, so narrower interval.
- **More variable data:** larger $s$, so wider interval.

### 7. Assumptions

- The sample is random and the observations are independent.
- The population is normal. With small samples the $t$-interval is not valid for clearly non-normal data.
- $\sigma$ is unknown and is estimated by $s$ with divisor $n-1$.

## Key terms

| Term | Meaning |
| --- | --- |
| Small sample | A sample with fewer than about 30 observations |
| $t$-distribution | A symmetric distribution with heavier tails than $N(0,1)$, fixed by its degrees of freedom |
| Degrees of freedom $\nu$ | $n-1$ |
| $t_{\alpha/2,\,\nu}$ | Critical value with tail area $\alpha/2$ above it |
| Standard error | $\frac{s}{\sqrt n}$ |
| Margin of error | $t_{\alpha/2,\,\nu}\frac{s}{\sqrt n}$, half the interval width |
| Sample standard deviation $s$ | $\sqrt{\frac{\sum(x-\bar x)^2}{n-1}}$ |
| Confidence interval | Range of plausible values for $\mu$ at a stated confidence level |
| Confidence level | Long-run percentage of intervals made this way that contain $\mu$ |
| Assumption of normality | The population must be normal for the $t$-method to be exact |

## Worked examples

### Example 1: 95 % interval from summary statistics (3 marks)

A random sample of 10 bulbs from a normal population has mean life $\bar x=31.4$ hours and standard deviation $s=2.6$ hours. Find a 95 % confidence interval for the mean life $\mu$.

1. $\nu=10-1=9$, so $t_{0.025,\,9}=2.262$ (B1).
2. Standard error $=\frac{2.6}{\sqrt{10}}=0.8222$. Margin of error $=2.262\times0.8222=1.860$ (M1).
3. Interval: $31.4\pm1.860=(29.54,\ 33.26)$ hours to 2 decimal places (A1).

### Example 2: interval from raw data (6 marks)

A random sample from a normal population is:
$$12,\ 15,\ 14,\ 10,\ 13,\ 16,\ 11,\ 13.$$
Find a 95 % confidence interval for $\mu$.

1. $\sum x=104$, so $\bar x=\frac{104}{8}=13.0$ (A1).
2. Deviations from 13 are $-1,2,1,-3,0,3,-2,0$; their squares sum to $28$. So $s^2=\frac{28}{7}=4.0$ and $s=2.0$ (M1, A1).
3. $\nu=7$, so $t_{0.025,\,7}=2.365$. Standard error $=\frac{2.0}{\sqrt{8}}=0.7071$ (M1).
4. Margin of error $=2.365\times0.7071=1.672$. Interval: $13.0\pm1.672=(11.33,\ 14.67)$ hours to 2 decimal places (M1, A1).

### Example 3: 99 % interval (3 marks)

A random sample of 10 values from a normal population has $\bar x=45.6$ and $s=3.2$. Find a 99 % confidence interval for $\mu$.

1. $\nu=9$; for 99 %, $t_{0.005,\,9}=3.250$ (B1).
2. Standard error $=\frac{3.2}{\sqrt{10}}=1.0119$. Margin of error $=3.250\times1.0119=3.289$ (M1).
3. Interval: $45.6\pm3.289=(42.31,\ 48.89)$ to 2 decimal places (A1).

### Example 4: interval and test together (6 marks)

A random sample of 25 values from a normal population has $\bar x=63.8$ and $s=5.4$. Find a 95 % confidence interval for $\mu$, and test $H_0$: $\mu=60$ against $H_1$: $\mu\ne60$ at the 5 % level.

1. $\nu=24$, so $t_{0.025,\,24}=2.064$ (B1).
2. Standard error $=\frac{5.4}{\sqrt{25}}=1.08$. Margin of error $=2.064\times1.08=2.229$ (M1).
3. Interval: $63.8\pm2.229=(61.57,\ 66.03)$ to 2 decimal places (A1).
4. Test: $t=\frac{63.8-60}{1.08}=3.519$ (M1).
5. $3.519>2.064$, so reject $H_0$ at the 5 % level: there is sufficient evidence that the mean differs from 60 (A1).
6. Consistent check: 60 lies outside the 95 % interval, as expected (E1).

## Exam technique and mark-scheme wording

- State the degrees of freedom and quote the $t$ value: "$\nu=9$, $t_{0.025,\,9}=2.262$". This is usually a B mark.
- Show the standard error and the margin of error separately. Method marks come from the substitution $\bar x\pm t\frac{s}{\sqrt n}$.
- Give both limits with units. A bare "$\bar x\pm\ldots$" may lose the final accuracy mark when an interval is asked for.
- From raw data, show $\bar x$ and $s$ with the divisor $n-1$. The mark scheme gives marks for each.
- If asked for an interpretation, use the repeated-sampling wording: "we are 95 % confident that the mean ... lies between ...".
- When a test and an interval are both asked for, note the link: "$60$ lies outside the interval, so reject $H_0$ at the 5 % level". This earns the reasoning mark.
- Do not use 1.96 in a small-sample $t$-interval. Use the $t$ value with $n-1$ degrees of freedom.
- If the question gives a sample size that is not in the table row you expect, check the degrees of freedom: $n=16$ gives $\nu=15$.

## Common examiner mistakes

1. Using $z=1.96$ for a 95 % interval from a small sample. Correct: use $t_{0.025,\,n-1}$.
2. Using degrees of freedom $n$ instead of $n-1$. Correct: $\nu=n-1$.
3. Dividing by $\sqrt{n-1}$ instead of $\sqrt n$ in the standard error.
4. Using the divisor $n$ value of the standard deviation. Correct: $s^2=\frac{\sum(x-\bar x)^2}{n-1}$.
5. Forgetting the square root when going from $s^2$ to $s$.
6. Mixing confidence levels: using the 90 % column of the table for a 95 % interval. Check the tail area: 95 % uses $\alpha/2=0.025$.
7. Saying "the probability that $\mu$ is in the interval is 0.95". Correct: "we are 95 % confident", about the method.
8. Using the $t$-interval when the population is clearly not normal and the sample is small. Correct: state the assumption of normality; the method is not valid without it.

## Self-check quiz

1. State the degrees of freedom for a $t$-interval from a sample of size 12.
2. Write down the $t$ value used for a 95 % confidence interval from a sample of size 10.
3. A random sample of 16 values from a normal population has $\bar x=50.0$ and $s=4.4$. Find a 95 % confidence interval for $\mu$.
4. A 95 % confidence interval for $\mu$ is $(11.33,\ 14.67)$. State the decision for a two-tailed test of $H_0$: $\mu=13$ at the 5 % level.
5. A random sample of 8 values from a normal population has $\bar x=20.0$ and $s=3.0$. Find a 95 % confidence interval for $\mu$.
6. Explain what "95 % confident" means.
7. Explain why the $t$-distribution is used instead of the normal distribution for a small sample with unknown $\sigma$.
8. A 95 % interval and a 99 % interval are made from the same small sample. Which is wider? Give a reason.

## Self-check answers

1. $\nu=12-1=11$. (B1)
2. $\nu=9$, so $t_{0.025,\,9}=2.262$. (B1)
3. Standard error $=\frac{4.4}{\sqrt{16}}=1.1$. Margin of error $=2.131\times1.1=2.3441$. Interval: $50.0\pm2.3441=(47.66,\ 52.34)$ to 2 decimal places. (M1, A1, A1)
4. 13 lies inside the interval, so do not reject $H_0$ at the 5 % level. There is insufficient evidence that the mean differs from 13. (M1, A1)
5. $\nu=7$, $t_{0.025,\,7}=2.365$. Standard error $=\frac{3.0}{\sqrt{8}}=1.0607$. Margin of error $=2.365\times1.0607=2.5085$. Interval: $20.0\pm2.5085=(17.49,\ 22.51)$ to 2 decimal places. (M1, A1, A1)
6. If many random samples of the same size were taken and an interval made from each in the same way, about 95 % of those intervals would contain $\mu$. (E1, E1)
7. $\sigma$ is unknown, so $s$ is used in its place. The extra uncertainty from estimating $\sigma$ makes the tails of the standardised statistic heavier than the normal curve. The $t$-distribution with $n-1$ degrees of freedom accounts for this, and its critical values are larger than the $z$ values. (E1, E1)
8. The 99 % interval is wider. It uses a larger $t$ value ($t_{0.005,\,\nu}>t_{0.025,\,\nu}$), so the margin of error is larger. (B1, E1)
