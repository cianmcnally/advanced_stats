
Task 1: Basic Probabilities and Visualizations

Signature: accda01b8556c2b82e71dcaa79c12749c7166b15
Parameters:
	•	ξ₂ = 71
	•	ξ₃ = 0.35

⸻

Problem Statement

We model the number of failures observed before the 71st meteorite detection using a Negative Binomial distribution:
	•	Number of successes: k = 71
	•	Probability of success: p = 0.35

We are asked to:
	•	Plot the probability mass function (PMF),
	•	Continue until the probability drops below 0.5%,
	•	Annotate the plot with the mean and median values.

⸻

Theoretical Background

The Negative Binomial distribution gives the probability of observing m failures before the k-th success. Its probability mass function is:

P(M = m) = \binom{m + k - 1}{k - 1} p^k (1 - p)^m
\tag{figure 3.6, IU Coursebook}

Where:
	•	m is the number of failures,
	•	k is the number of required successes,
	•	p is the probability of success per trial.

The expectation and variance of this distribution are given by:

\mathbb{E}[M] = \frac{k(1 - p)}{p}
\quad \text{and} \quad
\mathrm{Var}[M] = \frac{k(1 - p)}{p^2}
\tag{figure 3.8, IU Coursebook}

These formulae are referenced directly from IU’s official course materials under diagrams (3.6) and (3.8).

How to calculate the median of a Negative Binomial Distribution was not mentioned in the IU course textbook nor on Wikipedia. I found the following remark in the Wikipedia article’s discussion section:

“I realize the median of this distribution is hard to find (papers exist on the bounds).”
— Wikipedia Talk: Negative Binomial Distribution (https://en.wikipedia.org/wiki?title=Talk%3ANegative_binomial_distribution&utm_source=chatgpt.com#Median_is_hard_to_find)

This highlights that the median is the subject of ongoing research. I found one research paper titled “Bounds for the Median of the Negative Binomial Distribution” (Springer, 1993)(https://link.springer.com/article/10.1007/BF02613677), but unfortunately, access to the full article is restricted behind a paywall.

In the absence of strong academic literature, I found an answer on stats.stackexchange.com where a user provided bounds for the median when r > 1:

\left\lfloor \frac{(r - 1)(1 - p)}{p} \right\rfloor < \text{median} < \frac{r(1 - p)}{p}

Using my parameters:

\left\lfloor \frac{(71 - 1)(1 - 0.35)}{0.35} \right\rfloor = \left\lfloor 130 \right\rfloor
\frac{71(1 - 0.35)}{0.35} = 131.86

So the median must lie between 130 and 131.86.
I suspect these bounds were taken from some academic source but in the absence of other bounds I could find freely online this is the best approximation I have to work with. 

⸻

Step-by-Step Python Code

import numpy as np
import matplotlib.pyplot as plt
from math import comb, floor

# Parameters
k = 71
p = 0.35

# PMF based on formula (3.6)
def negative_binomial_pmf(m, k, p):
    combinations = comb(m + k - 1, k - 1)
    success_term = p ** k
    failure_term = (1 - p) ** m
    return combinations * success_term * failure_term

# Generate values while cumulative probability < 99.9%
m_vals = []
pmf_vals = []
cumulative = 0
m = 0

while cumulative < 0.999:
    prob = negative_binomial_pmf(m, k, p)
    m_vals.append(m)
    pmf_vals.append(prob)
    cumulative += prob
    m += 1

# Mean from formula (3.8)
expected_value = k * (1 - p) / p  # ≈ 131.86

# Median bounds from discussion
lower_bound = floor((k - 1) * (1 - p) / p)  # floor((71 - 1)(1 - 0.35)/0.35) = floor(130)
upper_bound = (k * (1 - p)) / p            # (71 * (1 - 0.35))/0.35 = 131.86

# Estimate median as midpoint of bounds
median_m = (lower_bound + upper_bound) / 2  # ≈ 130.93

# Plotting
plt.figure(figsize=(10, 6))
plt.plot(m_vals, pmf_vals, label="PMF", color="blue")
plt.axvline(expected_value, color="green", linestyle="--", label=f"Mean ≈ {expected_value:.2f}")
plt.axvline(median_m, color="red", linestyle=":", label=f"Median ≈ {median_m:.2f}")
plt.title("Negative Binomial Distribution (k=71, p=0.35)")
plt.xlabel("Number of Failures Before 71st Success")
plt.ylabel("Probability")
plt.legend()
plt.grid(True)
plt.tight_layout()
plt.show()


⸻

Conclusion
	•	Mean number of failures:
\mathbb{E}[M] = \frac{71 \cdot (1 - 0.35)}{0.35} \approx 131.86
	•	Median = between 130 and 131.85

The resulting distribution is right-skewed, with probabilities concentrated around the mean and tapering off slowly. This is typical of the Negative Binomial when p < 0.5, reflecting a higher chance of needing many trials to reach success.
