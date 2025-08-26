Of course. Apologies for the interruption. Here is the complete transcription of the chapter on probability distributions into Markdown format.

---

## UNIT 3: IMPORTANT PROBABILITY DISTRIBUTIONS AND THEIR APPLICATIONS

### STUDY GOALS
On completion of this unit, you will be able to ...
- identify the most important probability distributions.
- discuss practical application of these distributions.
- understand the key characteristics of each distribution.

---

## 3. IMPORTANT PROBABILITY DISTRIBUTIONS AND THEIR APPLICATIONS

### Introduction

In our everyday life, we perceive the world as mainly deterministic: Everything seems to follow a strict set of rules and we tend to assume that every action has a distinct outcome or consequence. However, even after a cursory glance, we find that this is not the case. While there are indeed deterministic systems such as a pendulum or grandfather clock (neglecting air resistance or friction), we find that we cannot describe even simple systems this way. If we toss a coin, will it show heads or tails? How many cars exactly will drive on a given road in the next hour? How many customers will enter a shop? When will a given component fail? When we look at many of these and other events, we find that while we cannot describe the outcome in a specific situation, the observed events follow a specific pattern. This means that the occurrence of events is not fully random as in the case of a lottery draw where we cannot predict the winning numbers at all, but we can describe the pattern of events fairly accurately. For example, while we cannot predict the exact number of customers who will enter a shop in the next hour, we can describe the underlying behavior in terms of a distribution: Each outcome, say, that we observe 10, 11, 12, or more customers in the next hour, can be associated with a probability. We can also describe these distributions in terms of their descriptive statistics such as the expected value (mean) or the variance.

More formally, we say that a given system or specific events are described by a random variable `x` that follows a specific probability distribution and the values of the random variable represent measurable outcomes. Random variables can be either discrete or continuous, and, correspondingly, probability distributions are also either discrete or continuous. The number facing upwards if we roll a die, is one of 1, 2, 3, 4, 5, 6. This is an example of a discrete probability distribution. The distribution of the height of people in a given country, on the other hand, is a continuous number as humans can, within a given range, grow to any height. In this unit, we discuss some of the most important of these probability distributions that are frequently used in practical applications.

### 3.1 Binomial and Negative Binomial Distribution

#### Bernoulli Trials

Let us suppose we toss a coin into the air −which side will face up when we catch it? Heads or tails? What will happen if we toss the coin 10 times or 100 times? How many heads will we count and often will the coin face up with tail? Or suppose we own an e-commerce and run a web-shop. Our objective is, in the end, to motivate the customer to buy our goods. Where should we place the icon for the check-out? We can run two different versions of the web-page: In one setting the icon is on the top right, in the other the top left −which one is more successful? This is called an A/B-test. We can also imagine that we show customers an advertisement on a web-page. Will they click on the corresponding link or not?

What all of these examples have in common is that there are two outcomes: The coin lands head or tail up, a customer clicks on the link or they do not. In the language of statistics, this is called a Bernoulli trial and we can call these outcomes A and B. Quite often, the outcomes are labelled "success" or "failure" as we typically wish to achieve something: If we place an advertisement on a web-page, we hope the customers will click on it and our ad campaign is successful. If the probability of observing the outcome A is given by $P(A) = p$, the corresponding probability for B is $P(B) = q = 1 - p$. This is because we only have two options, A or B and hence, if we observe A we cannot observe B and vice versa.

When a random variable X describes a Bernoulli trial with probability of success p, one generally writes $X \sim B(p)$.

#### Binomial Distribution

The Binomial distribution then describes what happens if we perform n independent Bernoulli trials. For example, we toss the coin n times and each event where we toss the coin is independent from all others, meaning that the result does not depend on the sequence of previous observations.

The random variable X then describes the probability that we observe the event A, the "success" m times in our n trials. Consequently, X is a discrete random variable that can take the values: 0, 1, 2, …, n. After we completed our trials, we have X “successes” (or occurrences of event A), and n − X "failures". With $P(A) = p$ and $P(B) = q = 1 - p$, the overall probability is given by: $p^x q^{n-x}$. However, we also assumed that the individual events or outcomes are independent. This means that the sequence ABAB has the same probability as AABB or BBAA or BABA: In each case there are two “successes” and two “failures”. The number of these permutation is given by the binomial coefficient:

$$
\binom{n}{k} = \frac{n!}{k!(n-k)!} \quad (3.1)
$$

for $0 \le k \le n$, that describes the number of ways we can arrange the outcomes if the order or sequence of events does not matter. The binomial distribution describes the probability of observing k “successes” in n trials where p is the probability of observing a “success” in a single trial or event:

$$
X \sim B(n,p) \implies P(X=k) = \binom{n}{k} p^k (1-p)^{n-k} \quad (3.2)
$$

The mean or expectation value is given by:

$$
\langle X \rangle = E[X] = \sum_{k=0}^{n} k P(k) = np \quad (3.3)
$$

This can be understood intuitively by the fact that a Binomial distribution describes a sequence of n Bernoulli trials. Each Bernoulli trial has an expectation value of p for success and since we assume the events to be independent, the expectation value for the series is np.

$$
V(X) = \sigma^2 = \sum_{k=0}^{n} (k - \langle X \rangle)^2 P(k) = np(1-p) \quad (3.4)
$$

The figure below shows the behavior of the distribution for n = 10 trials with p = 0.1, 0.2, 0.5 and p = 0.9.

**Figure 31: Binomial Distribution for n = 10 Trials with p = 0.1, 0.2, 0.5 and p = 0.9**
*(Image of four plots showing binomial distributions for different p values)*

> **EXAMPLE**
> What is the probability of observing five heads in 10 tosses of a fair coin?
> We assume the coin to be fair, i.e., the probability for head (or "success") is: p = 0.5. Hence, if K is the random variable counting the number of heads:
> $$
> P(K=5) = \binom{10}{5} (0.5)^5 (1-0.5)^{10-5} = 0.25
> $$

In practical applications the following recurrence formula is often helpful:

$$
P(X=k+1) = \frac{p}{1-p} \frac{n-k}{k+1} P(X=k) \quad (3.5)
$$

#### Negative Binomial Distribution

In the discussion of the binomial distribution so far, we have assumed that we are observing the number of successes in a fixed number of trials. For example, tossing a coin 10 times and then observing the number of heads and tails.

We could also ask: How many failures do we observe before we observe the $k^{th}$ success? One way to obtain this result is the following: We first observe k − 1 successes and then observe m failures, before observing the final success. Again, the probability to observe a success is p and the probability for failure is q = 1 − p, hence the probability of this sequence is $\prod_{i=1}^{k-1} p_i \cdot \prod_{j=1}^{m} q_j \cdot p = p^k q^m$. This particular sequence is just one permutation and we need to keep in mind that the events are independent from each other. We can express this as before with the binomial coefficient and the negative binomial distribution is then given by:

$$
M \sim NB(k,p) \implies P(M=m) = \binom{m+k-1}{k-1} p^k (1-p)^m \quad (3.6)
$$

where m is the number of failures before the $k^{th}$ success, k is the number of successes and p is the probability to observe a success.

The distribution takes its name from the relationship:

$$
\binom{m+k-1}{k-1} = (-1)^m \binom{-k}{m} \quad (3.7)
$$

which defines the binomial coefficient for negative integers. The mean and the variance of the negative binomial distribution are given by:

$$
E[M] = \frac{k(1-p)}{p} \quad \text{and} \quad V[M] = \frac{k(1-p)}{p^2} \quad (3.8)
$$

### 3.2 Gaussian or Normal Distribution

The Gaussian or normal distribution is one of the most important distributions in statistics. It is attributed to Gauss (1877), although, unsurprisingly, the historical developments are more complex. You can find a good overview over the history in Stahl (2006). The normal distribution appears in all aspects of our everyday life, science and engineering.

A normal random variable X for $x \in (-\infty, \infty)$ has the probability density function:

$$
f(x) = \frac{1}{\sqrt{2\pi}\sigma} e^{-\frac{(x-\mu)^2}{2\sigma^2}} \quad (3.9)
$$

The density depends on two parameters $\mu$ and $\sigma$. The mean or expectation value of the distribution is given by $\mu$ and the standard deviation by $\sigma$.

If we set $\mu = 0$ and $\sigma = 1$, we obtain the “standard” normal distribution whose density function is shown in the figure below. The normal distribution is often indicated by the notation $N(\mu, \sigma^2)$.

**Figure 32: Gaussian or Normal Distribution**
*(Image of a bell-shaped curve representing the normal distribution)*

The reason the normal distribution is of such high importance is because of the central limit theorem (which we provide without proof):

> **CENTRAL LIMIT THEOREM**
> The probability distribution of a sum $W = \sum_{i=1}^{n} X_i$ of n independent random variables $X_i$ that follow some probability distribution with mean $\langle X \rangle$ and variance $\sigma^2$, will converge towards a normal distribution with mean $\langle W \rangle = n \langle X \rangle$ and variance $V[W] = n\sigma^2$.

This means that if we take the sum of the values $x_i$ from n random variables $X_i$, the sum will approximate a normal distribution. The random variables $X_i$ are in general required to be identically and independently distributed (i.i.d.). Proof is provided in Hogg, McKean, and Craig (2020). Extensions of the central limit theorem exist for cases the $X_i$ do not follow the same distribution but a particular convergence criterion is assumed.

> **Bernoulli trial:** A Bernoulli trial is an experiment with two distinct outcomes.

To understand this a bit better, we start with the famous Galton board (Galton, 1894) shown in the left part of the figure below. The board consists of a reservoir at the top in which we put beans or marbles – this is also why the board is often called a “bean machine.” The funnel directs the beans to a board with nails in a regular grid, and the beans are then collected in a set of slots at the bottom. As a bean falls through the nails, it gets directed either left or right, meaning that at each nail, a **Bernoulli trial** is performed where we can define “success” as the bean goes to the left and “failure” as the bean goes to the right. As the bean falls through the lines of nails, this Bernoulli trial is repeated line by line and in the end we observe the sum of the Bernoulli trials for each bean. As we can see from the left part in the figure below, the shape of the resulting distribution is given by a normal distribution.

**Figure 33: Galton Board**
*(Image of a Galton Board demonstrating the central limit theorem)*

We can also illustrate this in another way: the figure below shows a sample of five random numbers that are distributed according to a uniform distribution in the interval [0,1), meaning that the occurrence of each value in this interval is equally likely. As shown in the figure below, if we repeat calculating this sum, the distribution of this new random variable, the sum of the individual values we obtained from the uniform distribution, approximates a normal distribution.

**Figure 34: Sample of Five Random Numbers Following a Uniform Distribution**
*(Image of a histogram of five random numbers)*

**Figure 35: Distribution of 10, 100, 100000 Sums of Five Random Numbers**
*(Image of three histograms showing the distribution of sums of random numbers, approaching a normal distribution)*

Because of its enormous importance in practical applications, we typically assume a normal distribution when we report measured or determined values as well as a dispersion relation. For example, if we say that the average body mass index (BMI) in young men aged 18-30 in Italy is $23.05 \pm 2.83$ (Krul, Daanen, & Choi, 2010), we understand that the distribution of the BMI follows a normal distribution with $\mu = 23.05$ and $\sigma = 2.83$. An important detail that often gets forgotten in practice is that only $\approx 68\%$ of the distribution are within $\pm 1\sigma$ and $32\%$ are outside. For example, if we were to measure a BMI of 26.38, the value is outside the $\pm 1\sigma$ interval (but only just) and we would expect this to happen in $32\%$ of the cases.

If we observe less than $32\%$ of the values outside the range indicated by the uncertainties, this should raise suspicion if the results are correctly reported. The percentages outside the first three standard deviations are:

| Range | Percentage Outside |
| :--- | :--- |
| $|x-\mu| \ge \sigma$ | 31.74% |
| $|x-\mu| \ge 2\sigma$ | 4.55% |
| $|x-\mu| \ge 3\sigma$ | 0.27% |

### 3.3 Poisson, Gamma-Poisson and Exponential Distribution

If you drop a small handful of rice on a chess board, how many grains will fall on each square? Admittedly, this is not the most obvious question we might ask ourselves in our daily lives, but related questions appear in many different applications. For example, how many lighting bolts will strike the ground in a one square kilometer area? Which amount of a specific product will be sold on any given day in a specific supermarket location? In these and similar situations we want to investigate how many items we can count in a given situation such as a supermarket store or a square of land, and how the number of items we count differs from what we would expect if the process was entirely random.

#### Poisson Distribution

The Poisson distribution describes the count data, i.e. the number of items we observe per defined unit time interval, for a fully random process. The distribution $X \sim P(\lambda)$ is defined as:

$$
P(X=k) = \frac{\lambda^k e^{-\lambda}}{k!} \quad (3.10)
$$

The Poisson distribution is a discrete distribution and $P(X=k)$ is the probability of observing k events if we observe on average per unit time $\lambda$ events. For example, if a given product is sold 5 times per day in a specific supermarket on average, $P(X=k) = \frac{\lambda^k e^{-\lambda}}{k!}$ for k = 0, 1, 2, 3, … is the probability of observing the sales of 0, 1, 2, 3, … items on any given day.

The Poisson distribution emerges as the limit if we take many trials n while keeping the mean $E[X] = \lambda = np$ fixed.

Some examples of the Poisson distribution for $\lambda = 0.1, 1.5$ and $\lambda = 15$ are shown in the figure below. Notably, as the parameter $\lambda$ increases, the Poisson distribution approximates a Gaussian or normal distribution.

**Figure 36: Example of a Poisson Distribution with 0.1; 1.5 and 15**
*(Image of three plots showing Poisson distributions for different lambda values)*

> **PROOF**
> Show that the Poisson distribution $X \sim P(\lambda)$ emerges as the limit for $\lim_{n \to \infty} X_n$ with fixed mean $\lambda = np$ of the Binomial distributions $X_n \sim B(n,p)$.
>
> The probability of getting $X_n = k$:
> $$
> P(X_n=k) = \binom{n}{k} p^k (1-p)^{n-k} = \frac{n!}{k!(n-k)!} p^k (1-p)^{n-k}
> $$
> We now take the limit $n \to \infty$:
> $$
> \lim_{n \to \infty} \frac{n!}{k!(n-k)!} \left(\frac{\lambda}{n}\right)^k \left(1-\frac{\lambda}{n}\right)^{n-k}
> $$
> $$
> \approx \frac{\lambda^k e^{-\lambda}}{k!}
> $$

The mean or expectation value of the Poisson distribution is given by $\lambda$ and equal to the variance. This implies that the Poisson distribution is described by only one free parameter, i.e. $E[X] = Var[X] = \lambda = \sigma^2$.

If we look at sales data from a UK supermarket chain (Venkatesan, 2014), we can see in the figure below that at least some product sales can be described reasonably well by a Poisson distribution. The data show that the mean is not the same as the variance, hence the assumption of Poisson distribution does not quite hold, however, if we overlay the expected behavior with the observed data, we can see that the description points us in the right direction.

**Figure 37: Count Supermarket Sales Overlaid With a Poisson Distribution**
*(Image of a histogram of sales data with a Poisson distribution overlay)*

> **SUM OF INDEPENDENT POISSON NUMBERS IS A POISSON**
> We will now show that the sum of independent numbers distributed according to a Poisson distribution is again distributed according to a Poisson distribution.
>
> We start from two random variables $X_1$ and $X_2$ that follow a Poisson distribution with parameters $\lambda_1$ and $\lambda_2$. We need to show that $Z = X_1 + X_2$ also follows a Poisson distribution. The starting point is:
> $$
> P(Z=z) = \sum_{j=0}^{z} P(X_1=j \ \& \ X_2=z-j)
> $$
> because $Z = X_1 + X_2$, i.e., we need to choose $x_1$ and $x_2$ so that we obtain all ways in which we can combine the two to obtain the sum. Because we assume that $x_1$ and $x_2$ are independent from each other, the joint probability factorizes into the product of the individual probabilities: $P(X_1=j \ \& \ X_2=z-j) = P(X_1=j)P(X_2=z-j)$. With this we can write:
> $$
> p(z) = \sum_{j=0}^{z} \frac{\lambda_1^j e^{-\lambda_1}}{j!} \cdot \frac{\lambda_2^{z-j} e^{-\lambda_2}}{(z-j)!} = \frac{e^{-(\lambda_1+\lambda_2)}}{z!} \sum_{j=0}^{z} \frac{z!}{j!(z-j)!} \lambda_1^j \lambda_2^{z-j}
> $$
> Using the binomial identity: $(x+y)^n = \sum_{k=0}^{n} \binom{n}{k} x^{n-k} y^k$, we get:
> $$
> p(z) = \frac{e^{-(\lambda_1+\lambda_2)}(\lambda_1+\lambda_2)^z}{z!}
> $$
> Which is again a Poisson distribution with parameter $\lambda = \lambda_1 + \lambda_2$.
>
> We can apply the same approach to more numbers that follow a Poisson distribution. The sum $x_1 + x_2 + \dots + x_n$ will also follow a Poisson distribution with parameter $\lambda = \lambda_1 + \lambda_2 + \dots + \lambda_n$. The larger the parameter $\lambda$ becomes, the more the resulting Poisson distribution resembles a normal distribution, as we would expect from the central limit theorem.

#### Gamma-Poisson Mixture Model

> **Conjugate prior:** For a conjugate prior, the prior is of the same family of distributions as the posterior.

The main feature of the Poisson distribution, namely, that the mean is the same as the variance, also is its limitation: We cannot use the Poisson distribution to describe over-dispersed count data where $\sigma^2 > \lambda$. As already seen in the figure above, even if we can see that the underlying process is Poisson-like, we cannot use the Poisson distribution to describe it. We therefore need a more general approach to describe discrete count data. An early investigation can be found in Greenwood and Yule (1920). The Poisson distribution has one free parameter $\lambda$ which defines the mean of the distribution. However, this implies that we know the value of the mean without uncertainties. In practical applications, the mean itself is typically a random variable and therefore needs to be described by a probability distribution which can be done in Bayesian statistics; in this field, the information of a sample and the prior assumption allow to compute the modelled distribution. The Gamma family of distribution is a **conjugate prior** for the Poisson distribution (Gelman et al., 2013, p.44) and we therefore choose the Gamma distribution as prior for the Poisson parameter $\lambda$. This means that the random numbers $n_i = P(X=k)$ are given by a Poisson distribution where $\lambda$ is not a fixed single number but follows a Gamma distribution. This means that for a random variable X:

$$
X \sim \text{Poisson}(\lambda) \quad \text{where} \quad \lambda \sim \text{Gamma}(r,p) \quad (3.11)
$$

This is typically parameterized as Gamma:

$$
\Lambda \sim \text{Gamma}\left(r, \frac{p}{1-p}\right) \implies P(\Lambda < t) = \int_{-\infty}^{t} \frac{(\frac{p}{1-p})^r}{\Gamma(r)} \lambda^{r-1} e^{-\frac{p}{1-p}\lambda} d\lambda \quad (3.12)
$$

where r is a form parameter and the rate $\frac{p}{1-p}$ is chosen from the binomial distribution, indicating that this prior describes the total count of r − 1 in $\frac{p}{1-p}$ prior observations (Gelman et al., 2013, p.44). We can also express this by the following convolution integral:

$$
P(\gamma < c | r,p) = \int_{0}^{\infty} f_{\text{Poisson}(\lambda)}(c) \cdot f_{\text{Gamma}(r, \frac{p}{1-p})}(\lambda) d\lambda \quad (3.13)
$$

> **GAMMA-POISSON MIXTURE MODEL AND NEGATIVE BINOMIAL DISTRIBUTION**
> To show that the Gamma-Poisson mixture model can be expressed as the negative binomial distribution, we start from the convolution integral in Eqn. (3.13) and insert the definition of the distributions.
>
> The density function of the Poisson distribution is given by Eqn. (3.10), and the Gamma distribution by:
> $$
> f_{\alpha, \beta}(x) = \frac{\beta^\alpha x^{\alpha-1} e^{-\beta x}}{\Gamma(\alpha)} \quad (3.14)
> $$
> where $\alpha$ is a shape parameter and $\beta$ an inverse scale parameter.
>
> The Gamma function arises from the extension of the factorial to non-integer numbers via:
> $$
> x! = \int_{0}^{\infty} y^x e^{-y} dy \quad (3.15)
> $$
> and
> $$
> \Gamma(x+1) = x! \quad (3.16)
> $$
> Inserting this into Eqn. (3.13), using $\alpha=r$ and $\beta = (\frac{p}{1-p})^{-1}$ (because of the inverse scale parameter) we obtain a negative binomial distribution.

The advantage of the Gamma-Poisson mixture model is that it describes random events that are overdispersed with respect to a Poisson distribution, because the variance can be greater than the mean. Some examples are shown in the first figure below for the case $\mu = 0.1, \sigma^2 = 0.5$, $\mu = 1.5, \sigma^2 = 3.5$ and $\mu = 15, \sigma^2 = 30$. The second figure below shows how the negative binomial is overdispersed with respect to the Poisson distribution for the same mean but $\sigma^2 > \mu$.

**Figure 38: Negative Binomial Distribution With $\mu = 0.1, \sigma^2 = 0.5$, $\mu = 1.5, \sigma^2 = 3.5$ and $\mu = 15, \sigma^2 = 30$**
*(Image of plots showing negative binomial distributions)*

**Figure 39: Comparison of Poisson and Negative Binomial Distribution for the Same Mean $\mu$ and Varying Variance $\sigma^2 = 30$ and $\sigma^2 = 50$**
*(Image comparing Poisson and Negative Binomial distributions)*

We can use the following relationship between the mean and variance of the distribution with the parameters of the negative-binomial distribution:

$$
p = \frac{\mu}{\sigma^2} \quad (3.27)
$$
$$
r = \frac{\mu^2}{\sigma^2 - \mu} \quad (3.28)
$$

where we assume $\sigma^2 > \mu$. For the case $\sigma^2 = \mu$ we will use the Poisson distribution.

Returning to the example of the supermarket from above, we can use the Gamma-Poisson mixture model or negative binomial distribution to describe the data as shown in the figure below. Its use to describe sales data is well established in the theory of Operations Research, see, for example, A. S. C. Ehrenberg (1959); Goodhardt and Ehrenberg (1967); A. Ehrenberg (1972); Chatfield and Goodhardt (1973); Schmittlein, Bemmaor, and Morrison (1985).

**Figure 40: Count of Supermarket Sales Overlaid With a Gamma-Poisson Distribution**
*(Image of sales data with a Gamma-Poisson distribution overlay)*

#### Exponential Distribution

In our discussion so far we focused on describing count data, meaning that we described how many items we can observe in a given unit time, for example, daily sales numbers for a given product in a supermarket or how many bolts of lighting we can count per square kilometer per month.

> **Fixed rate:** The rate and mean are connected via $\mu = \lambda t$.

Alternatively, we can ask a related question: How long do we have to wait until we observe the next event? In this case, we want to describe the time between two count events, this is called the “arrival time”. We said earlier, that the Poisson distribution describes random events where we only know how many events happen on average per unit time, i.e., with a **fixed rate** $\lambda$. We can rewrite the Poisson distribution for this case as:

$$
P(k \text{ events in time } t) = \frac{(\lambda t)^k e^{-\lambda t}}{k!} \quad (3.29)
$$

We now want to determine the arrival time until the next event for such a process.

Let $Y_n$ denote the time from the beginning of our measurement, i.e., when we start the clock, until we observe the n-th measurement. $X(t)$ denotes the number of events we observe until time t, i.e. the corresponding count data. The two quantities are related in the following way:

$$
Y_n \le t \iff X(t) \ge n \quad (3.30)
$$

If we denote the distribution of the count data as $C_n(t)$, we can express this using the following relationship:

$$
C_n(t) = P(X(t)=n) = P(X(t) \ge n) - P(X(t) \ge n+1) = P(Y_n \le t) - P(Y_{n+1} \le t) \quad (3.31-3.33)
$$

If $F_n(t)$ is the cumulative probability distribution of $Y_n(t)$, we can express this as:

$$
C_n(t) = F_n(t) - F_{n+1}(t) \quad (3.34)
$$

If we consider a pure Poisson process, we observe on average $\mu = \lambda$ events per unit time. Alternatively, we can say that we observe the occurrence of events with a fixed rate $\lambda$. If we denote the time until some event (for example, the first) is observed with L, we can express the probability that the time until the event occurs is longer than t as:

$$
P(L>t) = P(\text{no event until time } t) = \frac{(\lambda t)^0 e^{-\lambda t}}{0!} = e^{-\lambda t} \quad (3.35)
$$

using the definition of the Poisson distribution for a fixed rate $\lambda$. Consequently, if $P(L>t) = e^{-\lambda t}$, the distribution for $P(L \le t)$ is given by:

$$
P(L \le t) = 1 - e^{-\lambda t} \quad (3.36)
$$

As this is the cumulative distribution, we obtain the probability distribution by taking the derivative with respect to t and obtain:

$$
f(t) = \lambda e^{-\lambda t}, \quad t > 0 \quad (3.37)
$$

This is the exponential distribution and our derivation above has shown that the exponential distribution can describe the time between two events that happen with a fixed rate but are otherwise completely random. Some examples are shown in the figure below.

**Figure 41: Graphs of the Density of Examples of the Exponential Distribution for $\lambda = 0.5, 1.0$ and $\lambda = 1.5$**
*(Image of three exponential decay curves for different lambda values)*

### 3.4 Weibull Distribution

We previously encountered exponential distribution when we discussed the time between two events for a random Poisson process that is described by an average rate. This means that the events occur at some specific and fixed rate per unit time, and the exponential distribution describes when it is most likely that the next event occurs. Given the nature of the exponential distribution, the most likely moment for the next event is always “now”, since the exponential distribution is falls monotonously. However, in many cases this is not what we want – in fact, a lot of effort is made in engineering to make sure that things do not break at random times.

For example, imagine a turbine of a plane – for safety reasons we want to make sure that it does not fail “now” but we want to be able to shape the probability distribution for the event “turbine fails” such that it is extremely unlikely that the event occurs before the next maintenance cycle is scheduled. In practice, most maintenance cycles follow a rigid pattern at the moment but the idea of “predictive maintenance” is to estimate the time to the next failure using operational data from a machine using machine learning.

> **Weibull modulus:** In materials science, the Weibull modulus is used to characterize brittle materials.

The Weibull distribution (Weibull, 1939) was originally developed in the context of materials science to describe the failure of materials under stress, but has also numerous other applications such as reliability engineering (Yong, 2004), failure analysis, (Abernethy, Breneman, Medlin, and Reinman, 1983; Zhang and Xie, 2007; Hall and Strutt, 2003), and even the description of wind speeds (Mahmood, Resen, and Khamees, 2020; Bowden, Barker, Shestopal, and Twidell, 1983; Perez, Sanchez, and Garca 2007).

The Weibull distribution is given by:

$$
P(X=x; \lambda, k) = \begin{cases} \frac{k}{\lambda} \left(\frac{x}{\lambda}\right)^{k-1} e^{-(x/\lambda)^k} & x \ge 0 \\ 0 & x < 0 \end{cases} \quad (3.38)
$$

The parameter $k > 0$ is called the "shape parameter" or **Weibull modulus** and $\lambda > 0$ is called the “scale parameter”. In the case of $k=1$, the Weibull distribution reduces to the exponential distribution. We can therefore discuss three different regimes for the shape parameter k:
*   **k < 1:** The failure rate decreases with time, meaning that most failures occur early on ("infant mortality").
*   **k = 1:** The Weibull distribution becomes the exponential distribution. Failures occur randomly with a fixed rate over time.
*   **k > 1:** The failure rate increases with time. This means that there are few to no failures early on but then failures occur at later times, for example, due to aging.

These three cases are illustrated in the figure below. Notably, the distribution becomes more symmetric and localized for values $k >> 1$. This means that, for example, the probability of failure is localized in a specific region.

**Figure 42: Weibull Distribution for k = 0.5, k = 1 and k = 1.5 and k = 5**
*(Image showing Weibull distributions for different k values)*

If the x-axis represents time, the probability of failure is very low initially and then rises after some time. If we are to schedule the maintenance for a specific component, we could, for example, define a threshold where the risk of failure is acceptable (this depends on the exact use case) and then schedule the maintenance once the probability if failure approaches this threshold. In predictive maintenance, we can use observational data from the component to predict the parameters of the Weibull distribution describing this component and then schedule the maintenance according to this prediction.

### 3.5 Transformed Random Variables

Suppose that you know that a random experiment is determined by a system that yields points in the upper right quadrant (so it can be described by X and Y two random variables both with values in $\mathbb{R}^+$. Let us suppose, for example, that X and Y are independent and follow $\Gamma(2,5)$ distribution $X \sim \Gamma(2,5)$ and $Y \sim \Gamma(2,5)$. What can be said about the difference $T = X - Y$? The difference is, again, a random variable, i.e. a mapping from the sample space to the real numbers $T: S \to \mathbb{R}$ with any real values. Is it possible to compute the density of T? The answer is yes and it is provided by the following general theorem which requires to reason over multivariate random variables (so, to see random variables as having values with $\mathbb{R}^n$).

#### Transformed Variables

Recall that a multivariate continuous random variable is a mapping from the sample space S to the set of vectors in $\mathbb{R}^n$: $X: S \to \mathbb{R}^n$; let us call D the set of possible values of $X(s)$. In the case of the X and Y both Gamma as above, D is the set of $(x, y)$ with $x > 0$ and $y > 0$.

Suppose that we have a mapping $g: D \to E$ where E is a subset of $\mathbb{R}^n$: we call the transformed random variable $g \circ X$, often written as $g(X)$, the random variable whose values are $g(X(s))$ for each outcome s in the sample space.

This is the same as saying, suppose that we have a series of continuous random variables $X_i, 0 \le i \le n$ and a series of functions $g_i: \mathbb{R}^n \to \mathbb{R}$. We consider the transformed variable $g(X)$ defined by:
$g(X(s)) = (g_1(X_1(s), \dots, X_n(s)), \dots, g_n(X_1(s), \dots, X_n(s)))$.

In the case of the example above, we have $X_1 = X$ and $X_2 = Y$. We could take, as transformation the mapping $g(x,y) = (x-y, x+y)$ from $D = \mathbb{R}^+ \times \mathbb{R}^+$.

Suppose that g is a differentiable transformation (which means: $g_i(x_1, \dots, x_n)$ is differentiable, i.e. $\frac{\partial g_i}{\partial x_j}$ exists for each $0 \le i,j \le n$) and that the inverse $g^{-1}: E \to D$ of g exists. The transformation theorem, proven in Hogg et al. (2020, 2.7), says that:
*   $g(X)$ is a continuous random variable.
*   if X has a probability density function (pdf) $f_X: D \to \mathbb{R}$ then the pdf of $g(X)$, noted, $f_{g(X)}$, is equal to the following, $\forall e \in E$:

$$
f_{g(X)}(e) = f_X(g^{-1}(e)) \cdot |J_{g^{-1}}(e)| \quad (3.39)
$$

Where $J_{g^{-1}}(e)$ is the Jacobian of the transformation $g^{-1}$ and is non-zero at least in on e: The Jacobian is the determinant of the matrix of each partial derivative of $g^{-1}$:

$$
J_{g^{-1}}(e) = \det \begin{pmatrix} \frac{\partial g_1}{\partial e_1}(e) & \dots & \frac{\partial g_1}{\partial e_n}(e) \\ \vdots & \ddots & \vdots \\ \frac{\partial g_n}{\partial e_1}(e) & \dots & \frac{\partial g_n}{\partial e_n}(e) \end{pmatrix}
$$

Said simply, the transformation theorem allows us to calculate the probability density function of a transformed random variable by combining the density with the inverse of the transformation and multiplying by the Jacobian of the inverse of the transformation. If X has a single dimension (and thus g can be written as $g(x)=u$):

$$
f_{g(X)}(u) = f_X(g^{-1}(u)) \cdot |(g^{-1})'(u)|
$$

It is important to note that D (the value-set of X and source set of the transformation) and E (the value-set of the transformation) are rarely equal to complete $\mathbb{R}^n$. It could be a subset of a plane where the lowest x depends on y as we shall see in the example.

> **EXAMPLE: DIFFERENCE OF TWO GAMMA-VARIABLES**
> Coming back to our example random variable $T(s) = X(s) - Y(s)$ with $X \sim \Gamma(2,5)$ and $Y \sim \Gamma(2,5)$ independent of each other. We consider the random variable couple $C(s) = (X(s), Y(s))$ which gives a point for each possible random outcome (the points are in the upper-half quadrant $\{(x,y) | x>0 \text{ and } y>0\}$).
>
> To calculate the density of the $T = X - Y$, we can simply use a transformation where $x-y$ is one of the components. For example, we could choose the following mapping:
> $$
> g: \mathbb{R}^+ \times \mathbb{R}^+ \to E
> $$
> $$
> (x,y) \mapsto (a,b) = g(x,y) = (x-y, x+y)
> $$
> What is the destination subset $E \subset \mathbb{R} \times \mathbb{R}$ of the transformation g? It is the set of $(a,b) = g(x,y)$. That is, it is the set of $(a,b)$ such that we can find $(x,y) \in D$ with $x-y=a$ and $x+y=b$. We can calculate this set by solving the equation to obtain x and y from a and b:
> $$
> \begin{cases} a = x-y \\ b = x+y \end{cases} \implies \begin{cases} x = \frac{1}{2}(a+b) \\ y = \frac{1}{2}(b-a) \end{cases} \quad (3.40-3.41)
> $$
> Thus, E is the set of pairs $(a,b) \in \mathbb{R} \times \mathbb{R}$ such that $b-a > 0$ and $b+a > 0$ which is the hatched region in the figure below.
>
> The equation solution (Eqn 3.41) let us calculate the inverse transformation $g^{-1}$:
> $$
> (x,y) = g^{-1}(a,b) = \left(\frac{1}{2}(a+b), \frac{1}{2}(b-a)\right)
> $$
> We now apply the transformation theorem's formula 3.39 with the transformation g so as to get the density of $g(C)$. This will give us the joint density of $(X-Y, X+Y)$ from which we shall be able to deduce the density of $X-Y$ as intended.
>
> To apply the theorem, we need to calculate the Jacobian of $g^{-1}$:
> $$
> J_{g^{-1}}(a,b) = \det \begin{pmatrix} \frac{\partial}{\partial a}(\frac{1}{2}(b-a)) & \frac{\partial}{\partial b}(\frac{1}{2}(b-a)) \\ \frac{\partial}{\partial a}(\frac{1}{2}(b+a)) & \frac{\partial}{\partial b}(\frac{1}{2}(b+a)) \end{pmatrix} = \det \begin{pmatrix} -1/2 & 1/2 \\ 1/2 & 1/2 \end{pmatrix} = -\frac{1}{4}
> $$
> Let us remind that the density of the X and Y (both $\sim \Gamma(2,5)$) is given by the function $f(t) = \frac{25}{1} t^{2-1} e^{-5t} = 25te^{-5t}$ and they are independent thus the joint density of $(X,Y)$ is:
> $$
> f_{X,Y}(x,y) = 25xe^{-5x} \cdot 25ye^{-5y} = 625 \cdot x \cdot y \cdot e^{-5(x+y)}
> $$
> The theorem thus gives us the joint density of $g(X,Y)$ is the following for $(a,b) \in E$ and is 0 otherwise:
> $$
> f_{g(X,Y)}(a,b) = f_{X,Y}(g^{-1}(a,b)) \cdot |J_{g^{-1}}(a,b)| = \frac{625}{16}(b-a)(a+b)e^{-5b} = \frac{625}{16}(b^2-a^2)e^{-10b}
> $$
> To calculate the density of $X-Y$, we simply have to calculate the density of the first component a of $g(X,Y)$; since $g(x,y) = (x-y, x+y)$. This can be done by calculating the marginal density of $g(X,Y)$:
> $$
> f_{X-Y}(a) = \int_{-\infty}^{\infty} f_{g(X,Y)}(a,b) db = \int_{b=|a|}^{\infty} \frac{625}{16}(b^2-a^2)e^{-10b} db
> $$
> as $f_{g(X,Y)}(a,b)$ is 0 outside of E. Thus, as calculated by Wolfram Alpha:
> $$
> f_{X-Y}(a) = \frac{5}{16}(10|a|+1)e^{-10|a|}
> $$

---

### SUMMARY

In many processes, specific probability distributions play a major role in describing the data observed. We therefore say that the data observed are concrete realizations of a random variable following a specific probability distribution.

The binomial and negative binomial distributions are discrete probability distributions that describe the number of successes and failures in repeated trials with two outcomes, such as tossing a coin.

The normal or Gaussian distribution is one of the most important probability distributions due to the central limit theorem that states that the sum of random numbers that follow any probability distribution converge to a normal or Gaussian distribution. The normal distribution is often denoted as $N(\mu, \sigma)$ and is described by two parameters, the mean $\mu$ and the standard deviation $\sigma$.

The discrete Poisson distribution describes the observed count data of random events that occur with a fixed rate and is characterized by one parameter describing the rate or mean. The variance of the Poisson distribution is equal to the mean. This distribution is linked to the exponential distribution that describes the arrival time between Poisson events. The Gamma-Poisson distribution describes count data that are overdispersed with respect to a pure Poisson distribution where the variance is greater than the mean.

The Weibull distribution plays a major role in particular in describing the failure of materials or components. The value of its shape parameter k determines if failure occurs mainly early on, randomly with a fixed rate, or is more localized at a specific time interval.