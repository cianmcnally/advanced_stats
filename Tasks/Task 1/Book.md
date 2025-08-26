
3.1 Binomial and Negative Binomial Distribution

Bernoulli Trials

Let us suppose we toss a coin into the air— which side will face up when we catch it? Heads or tails? What will happen if we toss the coin 10 times or 100 times? How many heads will we count and how often will the coin face up with tail? Or suppose we own an e-commerce and run a web-shop. Our objective is, in the end, to motivate the customer to buy our goods. Where should we place the icon for the check-out? We can run two different versions of the web-page: In one setting the icon is on the top right, in the other the top left — which one is more successful? This is called an A/B-test. We can also imagine that we show customers an advertisement on a web-page. Will they click on the corresponding link or not?

What all of these examples have in common is that there are two outcomes: The coin lands head or tail up, a customer clicks on the link or they do not. In the language of statistics, this is called a Bernoulli trial and we can call these outcomes A and B. Quite often, the outcomes are labelled “success” or “failure” as we typically wish to achieve something: If we place an advertisement on a web-page, we hope the customers will click on it and our ad campaign is successful. If the probability of observing the outcome A is given by P(A) = p, the corresponding probability for B is P(B) = q = 1 - p. This is because we only have two options, A or B, and hence, if we observe A, we cannot observe B and vice versa.

When a random variable X describes a Bernoulli trial with probability of success p, one generally writes:

X \sim B(p)

⸻

Binomial Distribution

The Binomial distribution describes what happens if we perform n independent Bernoulli trials. For example, we toss the coin n times and each event where we toss the coin is independent from all others, meaning that the result does not depend on the sequence of previous observations.

The random variable X then describes the probability that we observe the event A, the “success”, m times in our n trials. Consequently, X is a discrete random variable that can take the values: 0, 1, 2, …, n. After we completed our trials, we have X “successes” (or occurrences of event A), and n - X “failures”. With P(A) = p and P(B) = q = 1 - p, the overall probability is given by:

p^x q^{n-x}

We also assumed that the individual events or outcomes are independent. This means that the sequence ABAB has the same probability as AABB or BBAA or BABA. In each case there are two “successes” and two “failures”. The number of these permutations is given by the binomial coefficient:

\binom{n}{k} = \frac{n!}{k!(n-k)!} \tag{3.1}

The binomial distribution describes the probability of observing k “successes” in n trials where p is the probability of observing a “success” in a single trial or event:

X \sim B(n, p) \Longleftrightarrow P(X = k) = \binom{n}{k} p^k (1 - p)^{n - k} \tag{3.2}

The mean or expectation value is given by:

E[X] = \sum_{k = 0}^{n} k P(k) = np \tag{3.3}

This can be understood intuitively by the fact that a Binomial distribution describes a sequence of n Bernoulli trials. Each Bernoulli trial has an expectation value of p for success and since we assume the events to be independent, the expectation value for the series is np.

The variance is given by:

V[X] = \sigma^2 = \sum_{k = 0}^{n} \left( k - X \right)^2 P(k) = np(1 - p) \tag{3.4}

⸻

Example:

What is the probability of observing five heads in 10 tosses of a fair coin?

We assume the coin to be fair, i.e., the probability for head (or “success”) is p = 0.5. Hence, if K is the random variable counting the number of heads:

P(K = 5) = \binom{10}{5} (0.5)^5 (1 - 0.5)^{10 - 5} = 0.25

In practical applications, the following recurrence formula is often helpful:

P(X = k + 1) = \frac{p}{1 - p} \cdot \frac{n - k}{k + 1} P(X = k) \tag{3.5}

⸻

Negative Binomial Distribution

In the discussion of the binomial distribution so far, we have assumed that we are observing the number of successes in a fixed number of trials. For example, tossing a coin 10 times and then observing the number of heads and tails.

We could also ask: How many failures do we observe before we observe the k^\text{th} success? One way to obtain this result is the following: We first observe k - 1 successes and then observe m failures, before observing the final success. Again, the probability to observe a success is p and the probability for failure is q = 1 - p, hence the probability of this sequence is:

\prod_{i = 1}^{k - 1} p_i \cdot \prod_{j = 1}^{m} q_j \cdot p = p^{k} q^m

This particular sequence is just one permutation and we need to keep in mind that the events are independent from each other. We can express this as before with the binomial coefficient and the negative binomial distribution is then given by:

M \sim NB(k, p) \Longleftrightarrow P(M = m) = \binom{m + k - 1}{k - 1} p^k (1 - p)^m \tag{3.6}

Where:
	•	m: number of failures before the k^\text{th} success
	•	k: number of successes
	•	p: probability to observe a success

The distribution takes its name from the relationship:

\binom{m + k - 1}{k - 1} = (-1)^m \binom{-k}{m} \tag{3.7}

which defines the binomial coefficient for negative integers.
The mean and variance of the negative binomial distribution are given by:

E[M] = \frac{k(1 - p)}{p} \quad \text{and} \quad V[M] = \frac{k(1 - p)}{p^2} \tag{3.8}

⸻

Let me know if you’d like this exported as a .md file too.