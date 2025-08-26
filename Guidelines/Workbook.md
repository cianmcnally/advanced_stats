---

# 📘 IU Advanced Workbook Submission

**Course**: DLMDSAS01 – Advanced Statistics
**Student Signature**: `accda01b8556c2b82e71dcaa79c12749c7166b15`

---

## Task 1: Basic Probabilities and Visualizations (1)

**Your Parameters:**

* ξ₁ = 2
* ξ₂ = 71
* ξ₃ = 0.35

**Chosen Distribution:** Negative Binomial

We model the number of meteorites falling into the ocean in a given year with a **Negative Binomial distribution**:

* Number of successes $k = 71$
* Probability of success $p = 0.35$

### Tasks:

* Plot the probability distribution for number of failures until 71 successes, up to where the probability drops below 0.5%
* Calculate and display the **expectation** and **median** on the plot.
* Use a justifiable and reproducible tool (e.g., Python, R, or Excel). Explain why the tool is reliable.

---

## Task 2: Basic Probabilities and Visualizations (2)

**Your Parameters:**

* ξ₄ = 3
* ξ₅ = 0.32
* ξ₆ = 9
* ξ₇ = 0.67
* ξ₈ = 9

### Chosen Survival Function:

$P(Y > y) = 0.32 e^{-9 y^2} + 0.67 e^{-9 y^2}$

### Tasks:

* Plot the **probability density function**.
* Plot a **histogram** showing the probability of hearing the owl at every **minute** between 0 and 6 hours.
* Compute and display:

  * Mean
  * Variance
  * Quartiles (Q1, Median, Q3)

*Ensure time units are consistent (hours for continuous distribution, minutes for histogram).*
*Note: ξ₅ + ξ₇ = 0.99 is approximately valid.*

---

## Task 3: Transformed Random Variables

**Your Parameters:**

* ξ₉ = 1 (Density: Gamma with shape 5)
* ξ₁₀ = \[287, 38, 138, 63, 143]

### Chosen Density Function:

$f_S(s) = \frac{1}{24\theta^5} s^4 e^{-s/\theta}$

Let $T = S_1 + S_2$ be the bandwidth to failure of a dual-router system. Assume:

* $S_1, S_2$ are i.i.d. gamma distributed with shape = 5, scale = $\theta$
* Then $T \sim \text{Gamma}(10, \theta)$

### Tasks:

* Derive and express the **density function** of $T$.
* Formulate the **likelihood function** for $\theta$ based on sample T-values.
* Propose a **log-likelihood** transformation for easier maximization.
* Compute the **MLE estimate of** $\theta$\*\* based on sample:

  * \[287, 38, 138, 63, 143]
* Compute the **expectation of T** using the estimated $\theta$:

  * $\mathbb{E}[T] = 10 \theta$

---

## Task 4: Hypothesis Test

**Your Parameters:**

* ξ₁₁ = 887 g
* ξ₁₂ = 71.8 g
* ξ₁₃ = 3 (Testing: Less constant weights)
* ξ₁₄ = \[924, 856, 884, 887, 877, 893, 892, 915, 894, 850]

### Tasks:

* Model weights as $N(\mu, \sigma^2)$
* Null hypothesis (H₀): $\sigma = 71.8$
* Alternative (H₁): $\sigma > 71.8$

### Statistical Test:

* Use a **chi-squared test for variance**:
  $\chi^2 = \frac{(n-1) s^2}{\sigma_0^2}$
* Compute test statistic from the sample.
* Compare to $\chi^2_{\alpha, n-1}$
* Suggest $\alpha = 0.05$, interpret critical value.
* Conclusion: Accept/reject H₀ based on result.

---

## Task 5: Regularized Regression

**Your Parameters:**

* ξ₁₅ = 0 (Polynomial degree 12)
* ξ₁₆ = 26 sample points

### Model:

$f(x) = \alpha_0 + \alpha_1 x + \alpha_2 x^2 + \dots + \alpha_{12} x^{12}$

### Tasks:

* Estimate parameters using:

  * **Ordinary Least Squares (OLS)**
  * **Ridge regression** with regularization weight $\lambda$
* Discuss:

  * Fit accuracy
  * Overfitting vs. smoothness
  * Optimal $\lambda$ (cross-validation or manual tuning)
* Provide code or math sketch for both solutions.

---

## Task 6: Bayesian Estimates

**Your Parameters:**

* ξ₁₇ = 45
* ξ₁₈ = 44
* ξ₁₉ = 51.85

### Given:

* Data: $x_1, ..., x_{10} \sim \text{Gamma}(\alpha = 3, \beta = 1/\theta)$
* Prior: $\theta \sim \text{Gamma}(\alpha = 45, \beta = 44)$
* Sample mean $\bar{x} = 51.85$

### Tasks:

1. Find the **posterior distribution** of $\theta$.
2. Compute the **Bayes estimator** under squared error loss: posterior **mean**.
3. Compute the **Bayes estimator** using the **posterior mode**.

---

---
