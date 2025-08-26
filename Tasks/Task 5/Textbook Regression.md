Of course. Here is the complete transcription of Unit 6: Parameter Estimation in Markdown format.

---

## Unit 6: Parameter Estimation

#### Study Goals
On completion of this unit, you will be able to ...
- find maximum likelihood estimates by directly maximizing the log-likelihood function and the ordinary least squares (OLS) approach to parameter estimation.
- define the OLS cost function and understand how OLS is implemented to find parameter estimates for linear regression.
- use the expectation maximization (EM) algorithm.
- understand Gaussian mixture models and how the EM algorithm is applied to estimate its parameters with incomplete data.
- analyze the role regularization plays in parameter estimation, including how ridge and lasso perform regularization, and the specific penalty terms they add to the cost function.
- understand how uncertainties are encoded for a vector of random variables.
- compute the uncertainties of a transformation (linear and non-linear) of a vector of random variables.

---

### Introduction

One of the primary goals of statistical inference is to use the observed data to make inferences about one or more of the following:

1.  How the data were generated
2.  The relationship between two or more variables of the observed data and theoretical values
3.  The relationship of two or more variables of the observed data

In each of these scenarios, an assumption is made as to either the underlying probability distribution that generated the data, or the functional form and the family of models that describe the relationship of two or more variables of the observed data. To figure out the underlying generating processes or relationships, we typically use some domain knowledge to assume the probability distribution or the model. In any of these cases, the assumptions contain unknown parameters. For example, if we have a set of data we believe came from a Gaussian distribution, we would not know the mean and standard deviation of this distribution that generated the data. If we assume that the model that relates two variables x and y is `y = t₀ + t₁x`, we still have to determine the parameters of the model `t₀` and `t₁`. In this unit, tools to estimate parameters will be presented. The different methods are used in different situations and it is important to know when each method is appropriate to apply. However, whichever tools are used for the specific problem at hand, there are some properties that we wish for our estimates to strive toward. In practice, we cannot have it all, but we would like our parameter estimates to be

-   **unbiased.** If the true parameter is denoted by `a₀`, the expected value of the estimated value `â` should be the true value, i.e. `E[â] = a₀`, i.e., the method we use to estimate the value of the parameter we are interested in from the data we have should not introduce an additional bias. However, we should keep in mind that the variance of the estimate may be quite large, especially for a small number of data points from which we derive our estimate.
-   **consistent.** As we add more data to the sample, the estimate should converge to the “true” value, i.e., `lim_{n→∞} â = a₀`.
-   **effective.** The variance of the estimated parameter should be as small as possible.
-   **robust.** The estimator should be insensitive to wrong data or any assumptions we may make.
-   **sufficient statistics.** The estimator includes all the information in the observed data relevant to the parameter.

As we can guess from this list of desirable quantities, it is difficult to find one method to estimate the value of a given parameter or a set of parameters that fulfills all our wishes. Instead, different approaches have their own strengths and weaknesses as well as assumptions and we need to choose the one that is most sensible in the specific case we are interested in. We will discuss two popular methods to estimate the values of parameters, namely the maximum likelihood approach as well as the method of least squares.

### 6.1 Maximum Likelihood

The first method of parameter estimation we will discuss in this unit is the method of maximum likelihood. If we believe that our observed data was generated from a distribution for a variable `X` with probability density function `f(·|θ)` parametrized by an unknown parameter (or a set of parameters) `θ`, the likelihood is the probability (distribution) of observing this data for a specific value of this parameter: `ℒ(θ) = P(x₁, ..., xN | θ)` where `x₁, ..., xN` represents the given data. 

> **Likelihood**
> The likelihood is the probability of observing a given dataset or the joint distribution of the data set.

The likelihood is the joint probability distribution of the observed data and describes the probability of observing the data given a specific value of `θ` for a specific choice of probability density function `f(·|θ)`. Note that the likelihood depends on the choice of this (unknown) parameter. If we pick a good value of this parameter, the likelihood value will be (relatively) large, and if we pick a bad value, the likelihood value will be (relatively) small. There is an optimal value: a value of `θ` that maximizes the likelihood of observing the data. This optimal value of `θ` is called the maximum likelihood estimate.

This means that if we want to use this method, we need to fulfill the following prerequisites:
-   We need a sample of n measurements of a random variable `x₁, ..., xN`, where `xi` can either be a single variable or a vector of variables.
-   We assume that we know the underlying probability density distribution `f(·|θ)` but not the value of `θ`. This means that there is a data-generating process that can be described using a probability density distribution (PDF) or probability mass function (PMF) for discrete variables `f(·|θ)` which maps measurements `x` to a number yielding the probability of sets of possible values. This function describes how the values of the measurements are distributed, and each measurement is a realization of this PDF. The functional form of the density function depends on some parameter `θ`. In the maximum likelihood approach, we estimate the best numerical value of the parameter `θ` that maximises the probability to observe the data, but we assume that the choice of the underlying PDF `f(x|θ)` is correct. This implies that if we make the wrong assumption about it, meaning that we choose the wrong type of probability distribution, the result will also be wrong, even if all subsequent numerical steps and estimates of the parameter are done correctly.

Before we dive in to a more complete and formal discussion, let us look at a simple example. Suppose that the number of daily accidents in a small town are independent from one day to another and follow the same Poisson distribution with an unknown mean `λ`. We use the Poisson distribution when we want to model events that are independent from one another and all we know is the average number of events per unit time, for example, the average number of accidents per day. We observe the number of accidents from 10 days: `6, 5, 6, 1, 3, 6, 3, 3, 2, 2`.

Therefore, this dataset consists of 10 realizations (or measurements) that all follow the Poisson distribution: `X₁, X₂, ..., X₁₀ ~ Poisson(λ)`:

```
f(x|λ) = (e⁻ˡλˣ) / x!,  x = 0, 1, 2, ...   (6.1)
```

Since the variables are independent and identically distributed (i.i.d.), this means that the joint PMF describing the entire data is just the product of the individual PMFs:

```
f(x₁, x₂, ..., x₁₀) = f(x₁)f(x₂)⋯f(x₁₀)
                  = Πᵢ (e⁻ˡλˣⁱ / xᵢ!)
                  = (e⁻¹⁰ˡλ^(Σxᵢ)) / (x₁!x₂!⋯x₁₀!)
                  = (e⁻¹⁰ˡλ³⁷) / constant
```

Note that this quantity depends on `λ`, which is the unknown average rate of accidents in this example that we want to determine. The likelihood for these data-points is given by:

```
ℒ(λ) = f(x₁, x₂, ..., x₁₀|λ) = (e⁻¹⁰ˡλ³⁷) / constant   (6.2)
```

Let us take a couple of guesses. For `λ = 3` we would obtain `ℒ(3) = 1.08 · 10⁻⁹`. For `λ = 4` we would obtain `ℒ(4) = 2.07 · 10⁻⁹`. Clearly, the second guess is better, it is more likely the data came from a Poisson distribution with parameter `λ = 4` than the one with parameter `λ = 3`.

After applying the full procedure, illustrated by the figure below, we will find that the optimal value of λ is 3.7:

```
ℒ(3.7) = 2.33 · 10⁻⁹   (6.3)
```

This optimal value is called the maximum likelihood estimate (MLE) of the parameter `λ`: `λ̂_MLE = 3.7`.

*[Figure 71: Likelihood Function From a Poisson Distribution, Highlighting Three Values of the Parameter λ]*

Note that this approach requires us to use the correct underlying probability distribution. In the case of this example, we used the Poisson distribution. The data themselves did not “tell” us this – we have to know this from external domain knowledge. Note that we would be able to compute the likelihood function even if we were to use the wrong probability distribution – but the result would be wrong.

The **likelihood function** `ℒ(θ₁, ..., θk)` is defined as the mapping from the parameters to the joint density evaluated on the observed data `(x₁, x₂, ..., xN)`. It describes the probability of observing the data given the parameter(s) `θ = (θ₁, ..., θk)`.

```
ℒ(θ) = f(x₁, ..., xN | θ)   (6.4)
```

Assuming that the random variables `X₁, ..., XN` are independent, the joint density is given by the product and, the likelihood function in this case reduces to:

```
ℒ(θ) = Πᵢᴺ fᵢ(xᵢ|θ)   (6.5)
```

Typically, we assume that there is only one underlying probability distribution that describes the data. Then the data are independent and identically distributed (i.i.d.) realizations of the random variable and the likelihood simplifies further to:

```
ℒ(θ) = Πᵢᴺ f(xᵢ|θ)   (6.6)
```

> **REMEMBER**
> The likelihood function gives the probability of observing the given data for the parameter(s) `θ`, i.e., `P(x|θ)`. It is not the probability of `θ` given the observed data given by `P(θ|x)`. This distinction is crucial and has already been discussed in the context of Bayes' theorem.

In the maximum likelihood method, our goal is to find the parameter(s) `θ` that maximizes `ℒ(θ)`.

In most practical applications, we do not work with the likelihood function directly but use the **log-likelihood** function.

```
ℓ(θ) = log ℒ(θ)   (6.7)
```

In the case of independent random variables, this reduces to

```
ℓ(θ) = Σᵢᴺ log fᵢ(xᵢ|θ)   (6.8)
```

Closely related to this quantity is the **negative log-likelihood function** given by

```
nℓℓ(θ) = -Σᵢᴺ log fᵢ(xᵢ|θ)   (6.9)
```

It is quite straightforward to see that any maximizer of the likelihood (log-likelihood) function is a minimizer of the negative log-likelihood function. Since most numerical algorithms for optimization are designed to minimize functions, this is the quantity used in practice.

Assuming i.i.d. variables, the likelihood, log-likelihood, and negative log-likelihood functions are given by:

```
ℒ(θ) = Πᵢᴺ f(xᵢ|θ)   (6.10)
ℓ(θ) = Σᵢᴺ log f(xᵢ|θ)   (6.11)
nℓℓ(θ) = -Σᵢᴺ log f(xᵢ|θ)   (6.12)
```
*[Figure 72: Log-Likelihood and Negative Log-Likelihood for the Poisson Example]*

---

### 6.2 Ordinary Least Squares (OLS)

In the case of maximum likelihood discussed earlier, one of the crucial assumptions we made was that we know the underlying probability distribution `f(x|θ)`. However, in many practical cases we do not know `f(x|θ)` – but we may have a model that can be used to describe the data. This can be an empirical model or a theoretical description of a stochastic process we wish to understand.

The crucial point is that while we do not know the underlying probability distribution, we do have a method to generate or predict values from a model that we can compare to the observed data. This can be done for example using the method of ordinary least squares (OLS) that requires only the functional dependence of two observed variables: the independent and dependent variables.

Suppose that we have observed the data `(X,Y) = ((x₁, y₁), ..., (xN, yN))` and assume that

```
yi = h_θ(xi)  (6.29)
```

The error or residual of the i-th prediction is

```
ri = yi − ŷi  (6.30)
```
The method of ordinary least squares minimizes the sum of squares of the residuals:

```
C(θ) = Σ(ri²) = Σ(yi − ŷi)²  (6.31)
```

The “average” cost function is:

```
C(θ) = (1/2N) * Σ(yi − ŷi)²  (6.32)
```

#### Linear Regressions and OLS

To demonstrate how the OLS estimates the parameters of the assumed model, we will explore this in the specific case of linear regression. Suppose that we have the set of observed data `(xi, yi)` and assume the functional family `yi = θ · xi` to model this data. The cost function to minimize is:

```
C(θ) = (1/2N) * Σ(yi - θxi)²  (6.37)
```
To find the minimum, we require that the first derivative with respect to θ vanishes, which gives the OLS estimate:

```
θ̂_OLS = (Σ xi yi) / (Σ xi²)  (6.39)
```
The approach can be extended if we want to consider more than one independent variable by replacing `x` with a vector `**x**` and `y` with a vector `**y**`.

---

### 6.3 Expectation Maximization (EM)

#### Gaussian Mixture Models
In many situations we want to represent data that appears to come from multiple underlying distributions. We can build an empirical model called a “mixture model”. Intuitively, we create a distribution with density function `p(x)` by adding multiple density functions together:

```
p(x) = Σₖᴷ πₖ pₖ(x)   (6.43)
```

where each component `pₖ(x)` contributes according to a factor `πₖ` called “mixture weights”. If the components are Gaussian distributions, the model is called a “Gaussian mixture model” (GMM):

```
p(x|θ) = Σₖᴷ πₖ f_{μₖ,σₖ}(x)   (6.44)
```

The quantity `θ = {(μₖ, σₖ, πₖ) : k=1, ..., K}` refers to the collection of all parameters. To find the best parameters, we can use maximum likelihood. The log-likelihood is:

```
ℒ = Σₙᴺ log(Σₖᴷ πₖ f_{μₖ,σₖ}(xₙ))   (6.45)
```
We cannot easily find an analytic solution for this. The **expectation-maximization (EM) algorithm** is an iterative approach to find the best maximum likelihood estimate. It consists of two steps:

-   **E-step**: Evaluate the responsibilities `rₙₖ` that determine the probability that a given data point `xₙ` belongs to component `k`.
    ```
    rₙₖ = (πₖ f_{μₖ,σₖ}(xₙ)) / (Σⱼᴷ πⱼ f_{μⱼ,σⱼ}(xₙ))   (6.47)
    ```
-   **M-step**: Use these updated responsibilities to re-estimate the model parameters `μₖ, σₖ, πₖ`.
    ```
    μₖ_new = (Σₙᴺ rₙₖ xₙ) / (Σₙᴺ rₙₖ)   (6.46)
    σₖ²_new = (1/Nₖ) Σₙᴺ rₙₖ(xₙ - μₖ)²   (6.48)
    πₖ_new = Nₖ / N   (6.50)
    where Nₖ = Σₙ rₙₖ   (6.49)
    ```
The algorithm starts by choosing some initial values for the parameters and then alternates between the E-step and the M-step until the procedure converges.

*[Figure 75: Gaussian Mixture Model With Three Gaussian Components, showing the fitted clusters vs the true clusters.]*
*[Figure 76: Gaussian Mixture Model With Four Gaussian Components, showing the algorithm can fit a different number of components.]*

---

### 6.4 Lasso and Ridge Regularization

When we use least squares, particularly with complex models like high-degree polynomials, we can perfectly describe the training data but create a "wiggly" curve that likely does not generalize well. This is called overfitting.

*[Figure 77: Dataset fitted to an 11-Degree Polynomial Using OLS, showing overfitting and the smoothing effect of regularization.]*

**Regularization** adds a penalty term to the optimization procedure to prevent this behavior and make the model more robust. The optimization task becomes:

```
â = argmin_a [ Σ(yi − ŷi)² + penalty(a) ]  (6.53)
```

The two commonly used regularizations are:

**Ridge Regression (L2 Regularization)**
```
penalty(a) = λ * Σ(ak)²  (6.54)
```
**Lasso Regression (L1 Regularization)**
```
penalty(a) = λ * Σ|ak|  (6.55)
```
Each scheme introduces a parameter `λ` that controls the strength of the regularization. Ridge regression forces coefficients to be small, while Lasso can force coefficients to be exactly zero, effectively performing feature selection.

*[Figure 78: Comparison of Impact at Lasso and Ridge Penalty, showing the geometric shapes of the penalty terms.]*

---

### 6.5 Propagation of Uncertainties

Whenever we deal with real systems or data, values are associated with an intrinsic uncertainty. We can group these into:
-   **Statistical uncertainties**: Arise from the inherent randomness of the process and the finite size of data samples.
-   **Systematic uncertainties**: Arise from the measurement setup, calibration errors, or other biases.

A measured parameter is often reported with its uncertainties, for example:
```
λ = 3.14 +0.14 -0.20 (stat.) +0.30 -0.15 (syst.)   (6.56)
```

#### Propagation for Variable Transformations
When we transform a vector of variables **x** to a new vector **y** using a matrix **B** (i.e., **y** = **Bx**), the mean and covariance of **y** are given by:

```
μ_y = Bμ_x   (6.68)
V[y] = B V[x] Bᵀ   (6.69)
```
This is the general rule for error propagation in linear systems.

> **ERROR PROPAGATION FOR THE SUM OF TWO VARIABLES**
> For the transformation `y = x₁ + x₂`, the variance is:
> `V[y] = σ₁² + σ₂²` (if uncorrelated)
> Colloquially: “Add the errors squared”.

> **ERROR PROPAGATION FOR THE PRODUCT OF TWO VARIABLES**
> For the transformation `y = x₁ · x₂`, the relative error is:
> `(σ_y/y)² = (σ₁/x₁)² + (σ₂/x₂)²` (if uncorrelated)

The rules for correlated variables are summarized in the table:

| Transformation | Propagation of uncertainties |
| :--- | :--- |
| `y = x₁ ± x₂` | `σ_y² = σ₁² + σ₂² ± 2ρσ₁σ₂` |
| `y = x₁ · x₂` | `(σ_y/y)² = (σ₁/x₁)² + (σ₂/x₂)² + 2ρ(σ₁σ₂)/(x₁x₂)` |
| `y = x₁ / x₂` | `(σ_y/y)² = (σ₁/x₁)² + (σ₂/x₂)² - 2ρ(σ₁σ₂)/(x₁x₂)` |

---

> ### SUMMARY
> In this unit, we explored maximum likelihood and ordinary least squares (OLS) as approaches to parameter estimation. Maximum likelihood estimation requires that we specify the distribution from which the data are drawn. OLS requires that we specify a model that describes the relationship between two variables.
>
> In the cases where we cannot determine the likelihood function, the expectation maximization algorithm provides a method to estimate the likelihood iteratively. This is commonly used in Gaussian mixture models that we can use, for example, to empirically describe a data set.
>
> We discussed two types of regularization: ridge and lasso. The ridge regularization adds a penalty term which is a multiple of the squared L2-norm, i.e., the sum of the squares of the parameters. The lasso regularization adds a penalty term which is a multiple of the L1-norm, i.e., the sum of the absolute values of the parameters. Each method works by promoting smaller values of the model parameters. Lasso can be interpreted as a model selection approach; regularization is commonly applied to regression problems.
>
> Finally, we discussed the propagation of uncertainties. The parameter estimators are functions of random variables, and the uncertainties of the random variables (sample) propagate to the parameter estimators. To evaluate certain properties of the estimator, it is important to note how these uncertainties are propagated. The general rule for the propagation of uncertainties is `V[y] = B V[x] Bᵀ`.