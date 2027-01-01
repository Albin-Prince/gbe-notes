**Specification:** OCR A Level Mathematics A H240 — 2.04g Normal distribution links to histograms, mean and standard deviation (Statistical distributions).

## What you need to know

**Analogy:** a histogram is a photograph of the data taken in steps; the normal curve is the smooth outline you draw through the middle of those steps. You check whether the photo really shows a bell before you trust the smooth outline.

### 1. Histograms as pictures of a continuous distribution

For continuous data, a **histogram** has bars whose **area** is proportional to the frequency, so

$$\text{frequency density}=\frac{\text{frequency}}{\text{class width}},\qquad \text{frequency}=\text{frequency density}\times\text{class width}.$$

For equal class widths the bar heights can be the frequencies, but for a fair comparison with a normal curve the total area of the bars must represent the whole data set. A normal pdf is a curve with total area 1, so the histogram and the curve are compared by **shape**, not by bar height.

### 2. What a normal histogram looks like

A data set that is well modelled by a normal distribution gives a histogram that is:

- **symmetric** about the middle;
- **single-peaked** (one mode) at the centre;
- **bell-shaped**, with frequencies falling away gradually on both sides and tails that taper off.

For a normal model, the mean, the median and the mode are all equal to $\mu$, so in a symmetric bell-shaped histogram the mean and median are close together.

### 3. The 68–95–99.7 landmarks

For a normal distribution with mean $\mu$ and standard deviation $\sigma$:

| Interval | Approximate percentage of data | Used to check |
|---|---|---|
| $\mu\pm\sigma$ | about 68% (roughly two-thirds) | width of the steep part of the bell |
| $\mu\pm2\sigma$ | about 95% | 1 in 20 values outside the middle 95% |
| $\mu\pm3\sigma$ | about 99.7% (almost all) | a value beyond $\mu\pm3\sigma$ is a possible outlier |

The **points of inflection** of the curve are at $\mu\pm\sigma$: there the curve stops bending away from the centre and starts bending towards the axis. On a histogram this is roughly where the bars stop getting taller and start getting shorter.

### 4. Checking a histogram against a normal model

1. Estimate the mean and standard deviation of the data (use a calculator or the summary statistics given; for grouped data use midpoints).
2. Write the model $X\sim N(\mu,\sigma^2)$.
3. Check the shape: symmetric, single peak near $\mu$, tapering tails.
4. Estimate the proportion of data inside $\mu\pm\sigma$, $\mu\pm2\sigma$ and $\mu\pm3\sigma$ from the histogram and compare with 68%, 95% and 99.7%.
5. Comment on any mismatch: skewness, outliers, or gaps suggest a normal model may not be suitable.

### 5. Estimating the standard deviation from a normal-shaped histogram

Since about 95% of values lie within $4\sigma$ of each other, a rough estimate is

$$\sigma\approx\frac{\text{width of the middle 95\% of the data}}{4}.$$

Similarly a middle 68% range has width $2\sigma$. A larger standard deviation means a wider, flatter histogram; shifting the data changes $\mu$ only.

### 6. Expected frequencies from a normal model

If a data set has $N$ values, the expected number in an interval is

$$N\times P(\text{interval}),$$

with the probability found by standardising and using the normal distribution. Compare expected with observed counts to judge the fit.

## Key terms

| Term | Meaning |
|---|---|
| Histogram | A bar chart for continuous data; bar area is proportional to frequency. |
| Frequency density | Frequency divided by class width; the bar height in a histogram. |
| Class width | The width of a group of continuous values, e.g. $10\le x<20$ has width 10. |
| Normal curve | The symmetric bell curve with mean $\mu$ and standard deviation $\sigma$. |
| $\mu\pm\sigma$ | The middle roughly 68% of a normal distribution. |
| $\mu\pm2\sigma$ | The middle roughly 95% of a normal distribution. |
| Points of inflection | Points at $\mu\pm\sigma$ where the curve changes the direction of its bend. |
| Symmetric | The left half is a mirror image of the right half. |
| Skewed | Not symmetric: one tail is longer than the other. |
| Expected frequency | $N\times P(\text{interval})$, the count predicted by the model for $N$ values. |

## Worked examples

### Example 1 — expected counts in the 68% and 95% bands

The masses of 500 apples are modelled by $X\sim N(50,25)$. How many apples do you expect with mass (a) between 45 g and 55 g, (b) between 40 g and 60 g?

1. $\sigma=\sqrt{25}=5$. (B1)
2. 45 and 55 are $\mu\pm\sigma$, so $P(45<X<55)\approx0.6827$ (about 68%). (B1)
3. Expected number $=500\times0.6827=341.35\approx341$ apples. (M1 A1)
4. 40 and 60 are $\mu\pm2\sigma$, so $P(40<X<60)\approx0.9545$. Expected number $=500\times0.9545=477.25\approx477$. (A1)

### Example 2 — expected counts in the tails

A large data set of 400 observations is modelled by $X\sim N(20,9)$. Estimate (a) how many observations lie between 17 and 23, (b) how many lie below 14.

1. $\sigma=3$. (B1)
2. 17 and 23 are $\mu\pm\sigma$, so $P\approx0.6827$ and the expected number is $400\times0.6827=273.08\approx273$. (M1 A1)
3. For 14: $z=\frac{14-20}{3}=-2$, so $P(X<14)=P(Z<-2)=0.0228$. (M1)
4. Expected number $=400\times0.0228=9.12\approx9$ observations. (A1)

### Example 3 — estimating $\mu$ and $\sigma$ from a histogram

The masses of 200 parcels have a symmetric histogram. The middle 95% of the masses lie between 30 kg and 70 kg. Write down a normal model and comment on its suitability.

1. By symmetry the mean is the midpoint of the middle 95%: $\mu=\frac{30+70}{2}=50$ kg. (M1)
2. The middle 95% spans $\mu\pm2\sigma$, a width of $4\sigma$: $4\sigma=70-30=40$, so $\sigma=10$ kg. (M1 A1)
3. Model: $X\sim N(50,10^2)$, i.e. $N(50,100)$. (A1)
4. Suitability: the histogram is symmetric (given), so a normal model is plausible; the model allows negative masses, so check that values below 3$\sigma$ from the mean (20 kg) are not needed, and check that the tails taper as expected. (B1)

### Example 4 — judging whether a normal model fits

The waiting times at a clinic (200 values) have mean 12.4 minutes and standard deviation 6.1 minutes. The histogram has a long right-hand tail and a median of 9.8 minutes. Explain why a normal model is not suitable.

1. The histogram is not symmetric: it has a long tail to the right, so it is **skewed**. (B1)
2. The mean (12.4) is noticeably larger than the median (9.8), which happens in right-skewed data; for a normal model they would be about equal. (B1)
3. A normal model would allow negative waiting times: $\mu-2\sigma=12.4-12.2=0.2$ minutes, and about 2.5% of values would be predicted below that, with some below zero. (B1)
4. Any calculations using the normal model for this data would therefore be unreliable, especially in the tails. (E1)

## Exam technique and mark-scheme wording

- **Always state $\sigma=\sqrt{\text{variance}}$** before using the 68/95/99.7 percentages.
- **Quote the percentages**: "about 68% of values lie within one standard deviation of the mean", "95% within two", "almost all within three".
- **For "compare with a normal model"**, comment on symmetry, number of peaks, and whether the spread matches the 68/95/99.7 rule. One reason for and one against is a strong answer.
- **Do not overclaim**: a histogram that is only roughly symmetric is still only "roughly consistent with a normal model"; say "suggests", "consistent with", not "proves".
- **Expected counts** need $N\times P$ with $P$ to 4 d.p., rounded to a whole number of observations.
- **If the question gives a middle range instead of $\sigma$**, use the landmarks backwards: middle 68% has width $2\sigma$, middle 95% has width $4\sigma$.

## Common examiner mistakes

- **Using bar heights as frequencies for unequal class widths:** frequency density is the height; frequency is density times width.
- **Wrong conversion from variance to standard deviation:** $\sigma=\sqrt{\sigma^2}$, so $N(50,25)$ has $\sigma=5$.
- **Mixing up the 68% and 95% bands:** 68% is $\mu\pm\sigma$ (width $2\sigma$); 95% is $\mu\pm2\sigma$ (width $4\sigma$).
- **Saying the data "prove" the normal model:** a histogram only shows the model is plausible, not certain.
- **Ignoring skew:** if the mean is much larger than the median or the histogram has a long tail, a normal model is not suitable.
- **Forgetting impossible values:** a normal model can predict negative masses or times; check the fit near the end where values cannot go.
- **Computing expected counts without rounding to a whole number of observations:** an expected count of 341.35 should be given as about 341.

## Self-check quiz

1. State the formula linking frequency, frequency density and class width.
2. Give three features of a histogram that is well modelled by a normal distribution.
3. $X\sim N(20,9)$ models 400 observations. How many do you expect between 17 and 23?
4. $X\sim N(20,9)$ models 400 observations. Estimate how many lie below 14.
5. The middle 95% of a symmetric data set lies between 30 and 70. Estimate $\mu$ and $\sigma$.
6. A histogram of 200 waiting times has mean 12.4 and median 9.8 and a long right-hand tail. Explain why a normal model is unsuitable.
7. What percentage of a normal data set lies outside $\mu\pm3\sigma$, and what does this tell you about an outlier?
8. For $X\sim N(50,25)$ with 500 values, how many are expected between 40 and 60?

```youtube
id: UpfdAe1Q78Y
title: Normal Distribution Finding the Mean and Standard Deviation
channel: ExamSolutions
```

## Self-check answers

1. Frequency $=$ frequency density $\times$ class width, so frequency density $=$ frequency $\div$ class width.
2. Symmetric about the centre; single peak at the mean; bell shape with tapering tails (and about 68% of values within one standard deviation).
3. $\sigma=3$; 17 and 23 are $\mu\pm\sigma$; $400\times0.6827=273.08$, about 273 observations.
4. $z=\frac{14-20}{3}=-2$; $P(X<14)=0.0228$; $400\times0.0228=9.12$, about 9 observations.
5. $\mu=\frac{30+70}{2}=50$; the middle 95% has width $4\sigma=40$, so $\sigma=10$.
6. The histogram is skewed (long right tail) and the mean is larger than the median; a normal model is symmetric with mean equal to the median, and it would predict negative waiting times.
7. About 0.3% (0.0027) lie outside $\mu\pm3\sigma$; so a value more than 3 standard deviations from the mean is very rare and should be checked as a possible outlier.
8. 40 and 60 are $\mu\pm2\sigma$; $500\times0.9545=477.25$, about 477 values.
