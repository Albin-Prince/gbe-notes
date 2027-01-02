**Specification:** AQA A-Level Mathematics 7357 — 3.12–3.16, 3.21 Statistics and use of data, K1.

## What you need to know

**Analogy:** a population is a whole pot of soup. A census tastes every drop; a sample is one spoonful. One spoonful is quick to test, but it only tells you about the pot if it was stirred first. A spoonful taken from the top (an opportunity sample) may not represent the pot at all.

### 1. Population, sample and census

A **population** is the whole collection of individuals or items about which information is wanted. It may be people, objects, events or measurements. The population must be described in context: "all students at the college" is vague; "all 1,200 full-time students at the college on 1 November 2026" is precise.

A **sample** is a smaller set of members of the population that is actually measured. A **census** measures every member of the population.

| Feature | Census | Sample |
| --- | --- | --- |
| Coverage | Every member | Part of the population |
| Accuracy | No sampling error | Results vary from sample to sample |
| Cost and time | High | Lower |
| Good when | Population is small or the survey is short | Population is large or measuring is destructive |

We use a sample to make an **inference** (a conclusion) about the population. A sample is **representative** when it has the main features of the population in the right proportions, so the inference is likely to be sound.

### 2. Sampling frame and bias

A **sampling frame** is a list of the members of the population from which a sample can be selected: a school register, a list of postcodes, a customer database.

**Bias** is a tendency for the sample to differ from the population in a systematic way. Sources of bias include:
- a frame that leaves out some groups (for example a list of landline numbers misses many young people);
- choosing the people who are easiest to reach;
- **non-response**: people who do not answer may differ from those who do;
- badly worded or leading questions.

### 3. Simple random sampling

In a **simple random sample** of size $n$, every member has an equal chance of being chosen and every possible sample of size $n$ is equally likely.

Method with a sampling frame:
1. Number every member of the frame from $1$ to $N$ (with leading zeros to the same number of digits, for example $001$ to $240$).
2. Choose $n$ numbers using a random number generator or a table of random digits.
3. Ignore repeats and numbers outside the range.
4. Select the members whose numbers were chosen.

Simple random sampling removes personal choice, so it removes selection bias. It still needs a complete frame, and a non-responder can still fail to take part.

### 4. Other sampling techniques

- **Systematic sampling:** choose a random starting point in the first $k$ members, then take every $k$th member. The sampling interval is $k=\frac{N}{n}$. It is quick when the frame is a long list. Danger: if the list has a repeating pattern that matches $k$, the sample can be biased.
- **Stratified sampling:** divide the population into **strata** (groups that differ, such as year group or sex) and take a random sample from each stratum. For a total sample of size $n$, the number taken from a stratum of size $N_i$ is
$$\text{stratum sample}=\frac{N_i}{N}\times n.$$
It guarantees that every stratum is represented, and it usually gives more precise estimates than a simple random sample of the same size. It needs information on the strata sizes.
- **Opportunity (convenience) sampling:** take the members who are easiest to reach, such as the first 50 people to walk past a shop. It is fast and cheap but very often biased.
- **Quota sampling:** an interviewer fills set quotas (for example 20 men and 20 women in three age bands). It is like stratified sampling in the targets, but the people within each quota are not chosen at random, so interviewer choice can bias the sample.
- **Voluntary response sampling:** people put themselves forward (a phone-in poll). It over-represents strong opinions.

### 5. Judging a sampling method

Describe a method, or criticise one, under these headings, always in the context of the question:
1. **Representativeness:** which parts of the population are left out or over-represented?
2. **Bias:** does the method favour a group?
3. **Sample size:** larger samples reduce random variation, but only a representative sample removes bias.
4. **Practicality:** cost, time, whether a sampling frame exists and how easy it is to contact people.
5. **Non-response:** what might the people who do not reply have in common?

### 6. Informal inference

From a sample, estimate a population value and say how sure you are. If 18 out of 60 sampled students walk to school, the estimate of the population proportion is
$$\frac{18}{60}=0.3,$$
so about 30% of students walk. Another sample would probably give a different value: this is **sampling variability**. For the AQA large data set, the same care applies: quote values with units, compare groups, and comment on whether the data are representative.

## Key terms

| Term | Meaning |
| --- | --- |
| Population | The whole group being studied |
| Sample | A smaller group chosen from the population and measured |
| Census | A measurement of every member of the population |
| Sampling frame | A list of all the members of the population |
| Representative sample | A sample with the main features of the population in the right proportions |
| Bias | A systematic tendency for the sample to differ from the population |
| Simple random sample | A sample in which every member and every sample of size $n$ is equally likely |
| Stratum | A group within the population used in stratified sampling |
| Systematic sampling | Taking every $k$th member after a random start |
| Quota sampling | Filling set target numbers of people in each group, with no random choice |
| Opportunity sample | A sample taken from the people who are easiest to reach |
| Non-response | Members of the sample who do not give data |
| Sampling variability | The natural spread of results from one random sample to another |

## Worked examples

### Example 1: population, census and sample (3 marks)

A college has 1,200 full-time students. It wants to know how many hours per week students spend on part-time work. Explain what is meant by the population, a sample and a census in this context.

Solution: the population is all 1,200 full-time students at the college (B1). A sample is a smaller group of these students, for example 100 chosen at random, whose working hours are collected (B1). A census would collect the working hours of every one of the 1,200 students (B1).

### Example 2: taking a simple random sample (3 marks)

The 240 members of a sports club are listed on a computer. Describe how to choose a simple random sample of 30 members.

Solution: number the members $001$ to $240$ (M1). Use a random number generator to produce numbers between 001 and 240, ignoring repeats and numbers above 240, until 30 different members are selected (A1). This gives every member and every group of 30 an equal chance of being chosen, which is a simple random sample (E1).

### Example 3: stratified sampling (4 marks)

A sixth form has 900 students: 450 in Year 12, 300 in Year 13 and 150 in Year 14. A stratified sample of 60 students is taken. How many are taken from each year group?

Solution: the overall sampling fraction is $\frac{60}{900}=\frac{1}{15}$ (M1). Year 12: $\frac{450}{900}\times60=30$ (M1). Year 13: $\frac{300}{900}\times60=20$ (A1). Year 14: $\frac{150}{900}\times60=10$ (A1). Check: $30+20+10=60$.

### Example 4: criticising a sample (3 marks)

To test the local bus service, a council asks 200 shoppers in the town centre on a Saturday afternoon. Give two reasons why this sample may be biased and suggest one improvement.

Solution: shoppers in the town centre on a Saturday are not representative of all residents: people who work on Saturday, are ill, have no reason to visit the centre or live in outlying villages are left out (B1). People with strong views about buses may be more willing to stop and answer (B1). Improvement: take a simple random sample from a list of all residents, or use a postal, online or telephone survey of a random sample (B1).

## Exam technique and mark-scheme wording

- "Define the population" means say who is included, where and when. Link the definition to the question's context.
- When asked to **describe how to take a simple random sample**, the marks are for: numbering the frame, using random numbers, and ignoring repeats or invalid numbers. Write all three steps.
- When asked for the sample size in a stratum, show the fraction you used, for example $\frac{450}{900}\times60$. The method mark is often for the proportional fraction.
- "Give one advantage and one disadvantage" needs a reason. "Stratified sampling is better" earns nothing; "stratified sampling guarantees each year group is represented" earns the mark.
- A statistical term alone is not enough: "it is biased because it is an opportunity sample" must be followed by the specific group that is under-represented in the context.
- For informal inference, give the estimate (for example 30%) and add a caveat about sampling variability.

## Common examiner mistakes

1. Giving a specific weakness of the sampling method in the context, not just "it is biased" or "it is an opportunity sample".
2. Forgetting to define the population precisely in context.
3. Saying that a larger sample removes bias. Correct: a larger sample only reduces random variation; the method still decides bias.
4. Thinking a census is always better in practice. A census has no sampling error but can be impossible or too costly, and can still have non-response and measurement errors.
5. Choosing members "at random" by picking friends or the first people seen. Correct: use numbered framework plus random numbers.
6. Using quota sampling as if it were stratified sampling. In quota sampling the interviewer chooses the people, so it is not random.
7. Forgetting that a sampling frame can be incomplete (for example telephone numbers leaving out people without a phone).
8. Quoting the sample value as the exact population value. A sample only gives an estimate.

## Self-check quiz

1. Define what is meant by a population, a sample and a census.
2. A firm has 240 employees. Describe how to select a simple random sample of 30 of them.
3. A factory has 480 employees: 300 on the day shift and 180 on the night shift. A stratified sample of 40 is needed. How many are taken from each shift?
4. Explain why a simple random sample of 30 employees may still give a biased result if 8 of them do not reply.
5. Give one weakness of an opportunity sample of shoppers in one street.
6. In a sample of 80 students, 24 say they read for fun every day. Estimate the population proportion and comment on the estimate.
7. One advantage and one disadvantage of systematic sampling.
8. Explain the difference between stratified sampling and quota sampling.

```youtube
id: W702aS8eXuM
title: A-Level Maths: K1-01 [Sampling: Population vs Sample]
channel: TLMaths
```

```youtube
id: xQCV5SGMDKs
title: Sampling Methods - Year 1 Statistics [A-level]
channel: 1st Class Maths
```

## Self-check answers

1. A population is the whole group being studied (1 mark). A sample is a smaller group chosen from the population (1 mark). A census measures every member of the population (1 mark).
2. Give every employee a number from 001 to 240, use a random number generator to produce numbers between 001 and 240, ignore repeats and numbers above 240, and choose the first 30 different employees (2 marks), then contact those 30 (1 mark).
3. Sampling fraction $\frac{40}{480}=\frac{1}{12}$ (1 mark). Day: $\frac{300}{480}\times40=25$ (1 mark); night: $\frac{180}{480}\times40=15$ (A1). Check $25+15=40$.
4. The 8 non-responders may differ from the 22 who reply in a way that matters to the question, so the results may not represent all 30 (1 mark), and the sample no longer covers the whole target group (1 mark).
5. People shopping in that street are at that place at that time, so groups such as those who work in the day or live elsewhere are left out (1 mark); those with strong views may be more willing to take part (1 mark).
6. $\frac{24}{80}=0.3$, so about 30% (1 mark). Another sample would probably give a slightly different value, so 30% is an estimate, not the exact population value (1 mark).
7. Advantage: it is quick and easy to use once a list is numbered, and it spreads the sample through the list (1 mark). Disadvantage: if the list has a pattern that repeats every $k$th item, the sample may be biased (1 mark).
8. Both split the population into groups and set numbers for each group (1 mark). Stratified sampling then chooses the people within each group at random, while quota sampling lets the interviewer choose whom to include until the quota is filled (1 mark), so quota sampling can be biased.
