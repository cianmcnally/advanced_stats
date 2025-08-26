Of course. Here is the complete transcription of Unit 4: Bayesian Statistics, formatted in Markdown.

---

## Unit 4: Bayesian Statistics

#### Study Goals
On completion of this unit, you will be able to ...
- understand what the Bayes' formula is.
- calculate the *a posteriori* probability of events in an Bayesian approach.
- identify methods for choosing priors.
- understand the differences between Frequentist and Bayesian statistics.

---

### Introduction

Intuitively, we have a good grasp of probabilities. For example, if we toss a coin many times and count the number of head or tails, we will observe that both occur with the same frequency. If we roll a die, we determine that each number comes up 1/6th of the time and we would agree with the statement “the probability for each number in a fair die is 1/6”.

Kurt (2019) gives a range of intuitive examples where we assume a specific behavior or outcome because it is consistent with what we observe in our world. For example, if we approach a traffic intersection and the traffic light in our direction shows “green”, we assume that the traffic light in the other direction crossing our path will show “red” and we can safely cross the road. We do not stop to check if the other traffic light does indeed show a red stop signal, we assume that this is the case – because based on all our experience, traffic lights are made such that they only show "green" in one direction and stopping the other, thus preventing accidents. In other words, we hold a prior belief that if our traffic light shows “green”, we can safely proceed as the others will wait.

The famous quote "When you hear hoofbeats, think of horses, not zebras" is attributed to Woodward (see, for example, Dickinson (2016)) who coined the term in the 1940s to teach medical students to look for common causes of an illness first before starting a detailed investigation in possible, but unlikely causes. Again, incorporating prior knowledge plays a major role in decision making and, importantly, directly affects the outcome and the decisions we make. This way of using and interpreting probabilities is called **"Bayesian statistics"**, named after Rvd. Thomas Bayes (1701 – 1761); (Bayes, 1763).

### 4.1 Bayes' Rule

Bayesian statistics formalizes the way we can express the probability of events incorporating data as well as prior beliefs or knowledge. Central to Bayesian analysis is the definition of conditional probabilities:

```
P(B|A) = P(B ∧ A) / P(A)   (4.1)
```

where we read `P(B|A)` as “P(B given A)”. This conditional probability describes the probability of observing event *B* when event *A* has already occurred. This conditional probability is the probability of observing both *A* and *B*, divided by the probability of observing *A*. We could have, of course, also started from the probability to observe event *A*, given we have observed event *B*, i.e., `P(A|B)`. Bayes' theorem connects these two probabilities:

```
P(A|B) = (P(B|A) * P(A)) / P(B)   (4.2)
```

The key point of Bayes' formula is that `P(B|A)` is not the same as `P(A|B)` but the two are connected with the respective probability of observing event *A* and *B*.

> #### DERIVATION OF BAYES' FORMULA
> We start from the definition of the conditional probabilities:
> `P(B|A) = P(B ∧ A) / P(A)` and `P(A|B) = P(A ∧ B) / P(B)`
>
> Noting that `P(A ∧ B) = P(B ∧ A)` because here we observe the events A and B at the same time, we can substitute `P(B ∧ A)` in the formula we started from and obtain:
> `P(B|A) = P(B ∧ A) / P(A) = (P(A|B) * P(B)) / P(A)`

In practice, Bayes' formula is essential if we want to express how well our beliefs or hypotheses are matched with the data. We use *H* to denote our hypothesis and *D* (or sometimes *E*) the data or "evidence". Then Bayes' theorem becomes

```
P(H|D) = (P(D|H) * P(H)) / P(D)   (4.3)
```

The components have the following distinct meanings:

-   **P(H|D)** is the ***a posteriori*** **probability**. This is the quantity we want to know: What is the probability of our prior belief or hypothesis after we look at the data?
-   **P(H)** is called the **“prior”** and reflects our prior knowledge or hypothesis before we look at the data.
-   **P(D|H)** is called the **“likelihood”**. For a given hypothesis, this quantity describes the probability of observing the data *D* we have recorded.
-   **P(D)** is called the **evidence**. In a way, this is a normalization constant and incorporates the probability to observe the data, i.e., it includes all ways we can observe the data. Note that the evidence does not depend on the hypothesis *H* and is therefore the same for all hypotheses we might want to test.

Therefore, in short, the posterior (the quantity we want to know) is given by the likelihood times the prior, normalized to the evidence.

> #### EXAMPLE: HOUSE ABLAZE IN FLAMES
> What we want to know is the probability that if we observe smoke, a house is ablaze and we need to call the firebrigade quickly to prevent damage. To apply Bayes' theorem, we need to know the other components: P(Smoke) is the probability of observing smoke. If we use our everyday experience, we would perhaps conclude that observing smoke is not very common but not rare either. In the summer, there are often barbeques, or people may have a fireplace in their home or garden. Let us say, the probability of observing smoke is 20%. We also need to define the likelihood, i.e., given that there is a fire, what is the probability of observing smoke: P(Smoke|Fire). Most fires will produce smoke, especially if wood or coal is burned. However, some fires do not, for example, if hydrogen and oxygen are burned. A clean gas also does not produce much smoke. We could say that the likelihood is 90%: Most, but not all fires produce smoke. Finally, we need to specify the prior, in our case, the probability that a house is ablaze P(Fire). Most people will not have encountered a house ablaze (unless we are firefighters) – but we do know that this happens, since our town does have a fire department. Say, the probability is P(Fire)= 0.1%. Putting this all together we have:
>
> P(Fire|Smoke) = [P(Smoke|Fire) * P(Fire)] / P(Smoke)
> = (0.90 * 0.001) / 0.20
> = 0.0045 or 0.45%
>
> Hence, if we observe smoke, we would say that there is less than half of a percent chance that this is due to a house burning down.

In this simple example, we have just taken a specific value for the evidence. In many cases, we do not have have access to this quantity directly, but we need to calculate it. To do so, we can decompose the evidence using the total law of probabilities,

```
P(A) = Σᵢ P(A|Bᵢ)P(Bᵢ)   (4.4)
```

and express the Bayes' theorem as

```
P(Aⱼ|B) = (P(B|Aⱼ)P(Aⱼ)) / (Σᵢ P(B|Aᵢ)P(Aᵢ))   (4.5)
```

### 4.2 Estimating the Prior, Benford's Law and Jeffrey's Rule

#### The Role of the Prior

When defining the Bayes' rule, we have already encountered the prior. In the previous simple example, we just "made up" the numbers to see how the formula works. Now we investigate the important role the prior plays in more detail. We start with an example:

> #### EXAMPLE: HIV TEST
> Imagine an HIV test is performed on a male patient who does not belong to a high risk group. The test is very reliable: If the subject has HIV, the test will be positive with 99.9% certainty. The test also has a low false-positive rate of 0.5%, i.e., in 0.5% of the cases, the test is positive, even though the subject does not have HIV. What is the probability of the patient having HIV if the test is positive? We first translate the probabilities regarding the test into the language of Bayesian statistics:
>
> -   P(pos|AIDS) = 0.999, from the accuracy of the test.
> -   P(neg|AIDS) = 0.001, because the probabilities need to be normalized.
> -   P(pos|¬AIDS) = 0.005, the false-positive rate of the test.
>
> However, to apply Bayes' formula, we need to know the prior. For this example, we can base the further evaluation on Germany and obtain the number from the epidemiological report of the Robert Koch Institute. According to Marcus, et al. (2019), there were 14,200 cases in Germany (excluding major risk factors). Using the official German census from 2011, adjusted for the progression until the end of 2018, there were 40,966,000 males. Hence our prior is:
> P(AIDS) = 14,200 / 40,966,000 ≈ 0.00035.
>
> We then need to calculate the probability of the evidence `P(D)` for our normalization:
> `P(D) = P(D|H)P(H) + P(D|¬H)P(¬H)`
> `P(pos) = (0.999 * 0.00035) + (0.005 * (1 - 0.00035)) ≈ 0.005`
>
> Putting this all together, we obtain:
> `P(H|D) = [P(D|H)P(H)] / [P(D|H)P(H) + P(D|¬H)P(¬H)]`
> `P(AIDS|pos) = (0.999 * 0.00035) / 0.005 ≈ 0.069` or **~7%**
>
> This means that even though the highly accurate and reliable test is positive, the *a posteriori* probability is only around 7%.

The example above shows the important role of the prior: Even with a highly accurate result, the quantity we want to know, the *a posteriori* probability, is quite low.

#### Benford's Law

Obtaining the prior is one of the most difficult aspects in Bayesian analysis. It is often suggested that this could be avoided if we used a uniform prior, meaning that we use a uniform distribution where all values of the prior are equally likely. In fact, this is one of the most common mistakes. At first glance, the argument seems to make sense, however, if we look at many systems we find that the distribution of numbers is not uniform. This was first noted by Newcomb (1881) and later studied systematically by Benford (1938). The empirical formula is:

```
P(d) = log₁₀(1 + 1/d)   (4.6)
```
where `d = 1, 2, ..., 9` is the leading digit and `P(d)` is the probability to observe this digit. This law is found in many applications, from financial fraud detection to phenomena in physics. The key point is that if a set of numbers follows Benford's law, it must be scale invariant.

*[Figure 43: Benford's Law Example, showing a bar chart where the frequency of first digits of physical constants closely follows the Benford's Law curve.]*

#### Jeffrey's Rule

In many cases we do not know much about the system we want to analyze using Bayesian statistics. In these cases we would like to avoid specifying the prior. Intuitively, using a uniform prior seems the most natural candidate – but as we have just seen, many numbers are not uniformly distributed. Using a uniform distribution as a prior is not a suitable choice as it is not invariant under re-parameterization.

The **Jeffrey's prior** (Jeffreys, 1946) defines a prior for a parametrized random variable that is invariant under transformations and is defined by the probability density function:

```
f(θ) ∝ √J(θ)   (4.9)
```

where `J(θ)` is the expected **Fisher information** of the parameter `θ`. The Fisher information measures the amount of information about the parameters `θ` and is given by the negative of the second derivative of the log-likelihood function:

```
I(θ) = -d²LogL(θ)/dθ²   (4.10)
```
`J(θ) = E[I(θ)]`

---

### 4.3 Conjugate Priors

The prior plays a central role in Bayesian statistics. However, if we look at the Bayes formula again, we also notice another crucial role the prior plays. The *a posteriori* probability can be written as:

```
f(θ|x) = [f(x|θ)f(θ)] / ∫f(x|θ)f(θ)dθ   (4.20)
```

Here, `θ` is the parameter, `f(θ)` is the prior, `x` is the data, `f(x|θ)` is the likelihood, and `f(θ|x)` is the posterior. This means we have to integrate the product of the likelihood and the prior.

We cannot influence the likelihood too much. However, we can influence the prior. We can choose the parametrization of the prior such that this integral becomes easier. As a remedy, we can choose the prior such that when combined with the likelihood, the resulting combination is again a probability distribution that we can use easily. We call these choices of priors **“conjugate priors”**.

> #### CONJUGATE PRIOR
> A class of priors is called a conjugate prior with respect to a given likelihood function, if the *a posteriori* distribution is of the same family of probability distributions as the prior.

A brief list of conjugate priors is given below:

| Likelihood | Conjugate Prior | Prior Hyper-parameter |
| :--- | :--- | :--- |
| Binomial, Bernoulli | Beta | α, β |
| Negative Binomial | Beta | α, β |
| Poisson | Gamma | α, β |
| Exponential | Gamma | α, β |
| Normal (σ² known) | Normal | μ, σ² |
| Normal (μ known) | Inverse Gamma | α, β |

---

### 4.4 Bayesian and Frequentist Approach

When thinking about probabilities, we can approach this in two different ways.

**Frequentist Approach**: Probability is understood as the frequency of events in long running processes or experiments. The data is observed as a concrete realization of a random but fixed process. The parameters of the process are fixed but may be unknown.

**Bayesian Approach**: We assign a degree of plausibility or belief to what we observe. We start with a **prior** belief about a parameter, and as we observe data, we update our belief to form a **posterior** distribution. The parameters of the model are treated as random variables.

The main difference between the two approaches is their understanding of probability. In the Frequentist's view, probabilities are the frequencies of the occurrence of events. In Bayesian statistics, they represent our degree of “belief” and are modelled as a random variable using a probability distribution.

Much of the debate between Frequentists and Bayesians centers around the understanding and treatment of probabilities. In the Frequentist's view one can say that using a prior introduces a subjective point of view into the statistical analysis. On the other hand, Bayesians might argue that this is exactly the point: We make our assumptions explicit and can calculate probabilities even for single events.

---

> ### SUMMARY
> Bayesian statistics allows us to make inferences using the data we observe. Central to Bayesian statistics is Bayes theorem that links the likelihood that we use to describe the data we observe using probability distributions with a prior to compute the posterior which expresses all our knowledge about a particular system, given the data. The prior is the most important aspect of Bayesian statistics as it encodes our prior knowledge, expert opinion or even our subjective degree of belief in a certain hypothesis. Choosing a suitable prior is a challenging task and there is no single way to do so. In some cases, we may wish to encode as little information in the prior as we can and Jeffrey's rule allows us to construct such a prior.
>
> To ease the computation of the posterior, we can also choose conjugate priors that have the property that they are of the same family of distributions as the posterior. Although, in a way, using priors corresponds to our natural way of thinking, the use of priors is also the most controversial aspect – critics point out that this use of subjective information makes the results difficult to generalize or transfer from person to person.