**Chapter 11**

**Bayesian Statistics**

**11.1 Bayesian Procedures**

To understand the Bayesian inference, let us review Bayes Theorem, (1.4.3), in a situation in which we are trying to determine something about a parameter of a distribution. Suppose we have a Poisson distribution with parameter θ > 0, and we know that the parameter is equal to either θ = 2 or θ = 3. In Bayesian inference, the parameter is treated as a random variable Θ. Suppose, for this example, we assign subjective **prior** probabilities of P(Θ = 2) = 1/3 and P(Θ = 3) = 2/3 to the two possible values. These subjective probabilities are based upon past experiences, and it might be unrealistic that Θ can only take one of two values, instead of a continuous θ > 0 (we address this immediately after this introductory illustration). Now suppose a random sample of size n = 2 results in the observations x₁ = 2, x₂ = 4. Given these data, what are the **posterior** probabilities of Θ = 2 and Θ = 3? By Bayes Theorem, we have
P(Θ = 2|X₁ = 2, X₂ = 4)
= P(Θ = 2 and X₁ = 2, X₂ = 4) / [P(X₁ = 2, X₂ = 4|Θ = 2)P(Θ = 2) + P(X₁ = 2, X₂ = 4|Θ = 3)P(Θ = 3)]
= [(1/3) (e⁻²2²/2!)(e⁻²2⁴/4!)] / [(1/3)(e⁻²2²/2!)(e⁻²2⁴/4!) + (2/3)(e⁻³3²/2!)(e⁻³3⁴/4!)] = 0.245.
Similarly,
P(Θ = 3|X₁ = 2, X₂ = 4) = 1 − 0.245 = 0.755.

That is, with the observations x₁ = 2, x₂ = 4, the posterior probability of Θ = 2 was smaller than the prior probability of Θ = 2. Similarly, the posterior probability of Θ = 3 was greater than the corresponding prior. That is, the observations x₁ = 2, x₂ = 4 seemed to favor Θ = 3 more than Θ = 2; and that seems to agree with our intuition as x̄ = 3. Now let us address in general a more realistic situation in which we place a prior pdf h(θ) on a support that is a continuum.

**11.1.1 Prior and Posterior Distributions**

We now describe the Bayesian approach to the problem of estimation. This approach takes into account any prior knowledge of the experiment that the statistician has, and it is one application of a principle of statistical inference that may be called **Bayesian statistics**. Consider a random variable X that has a distribution of probability that depends upon the symbol θ, where θ is an element of a well-defined set Ω. For example, if the symbol θ is the mean of a normal distribution, Ω may be the real line. We have previously looked upon θ as being a parameter, albeit an unknown parameter. Let us now introduce a random variable Θ that has a distribution of probability over the set Ω; and just as we look upon x as a possible value of the random variable X, we now look upon θ as a possible value of the random variable Θ. Thus, the distribution of X depends upon θ, an experimental value of the random variable Θ. We denote the pdf of Θ by h(θ) and we take h(θ) = 0 when θ is not an element of Ω. The pdf h(θ) is called the **prior pdf** of Θ. Moreover, we now denote the pdf of X by f(x|θ) since we think of it as a conditional pdf of X, given Θ = θ. For clarity in this chapter, we use the following summary of this model:
X|θ ~ f(x|θ)
Θ ~ h(θ). (11.1.1)

Suppose that X₁, X₂,...,Xₙ is a random sample from the conditional distribution of X given Θ = θ with pdf f(x|θ). Vector notation is convenient in this chapter. Let **X** = (X₁, X₂,...,Xₙ)' and **x** = (x₁, x₂,...,xₙ)'. Thus we can write the joint conditional pdf of **X**, given Θ = θ, as
L(**x** | θ) = f(x₁|θ)f(x₂|θ) ··· f(xₙ|θ). (11.1.2)

Thus the joint pdf of **X** and Θ is
g(**x**, θ) = L(**x** | θ)h(θ). (11.1.3)

If Θ is a random variable of the continuous type, the joint marginal pdf of **X** is given by
g₁(**x**) = ∫_(-∞)^∞ g(**x**, θ) dθ. (11.1.4)

If Θ is a random variable of the discrete type, integration would be replaced by summation. In either case, the conditional pdf of Θ, given the sample **X**, is
k(θ|**x**) = g(**x**, θ) / g₁(**x**) = L(**x** | θ)h(θ) / g₁(**x**). (11.1.5)

The distribution defined by this conditional pdf is called the **posterior distribution** and (11.1.5) is called the **posterior pdf**. The prior distribution reflects the subjective belief of Θ before the sample is drawn, while the posterior distribution is the conditional distribution of Θ after the sample is drawn. Further discussion on these distributions follows an illustrative example.

**Example 11.1.1.** Consider the model
Xᵢ|θ ~ iid Poisson(θ)
Θ ~ Γ(α, β), α and β are known.

Hence the random sample is drawn from a Poisson distribution with mean θ and the prior distribution is a Γ(α, β) distribution. Let **X** = (X₁, X₂,...,Xₙ)'. Thus, in this case, the joint conditional pdf of **X**, given Θ = θ, (11.1.2), is
L(**x** | θ) = (θ^(x₁)e⁻θ)/x₁! ··· (θ^(xₙ)e⁻θ)/xₙ!, xᵢ = 0, 1, 2,... , i = 1, 2, . . . , n,
and the prior pdf is
h(θ) = [θ^(α−1)e⁻θ/β] / [Γ(α)β^α], 0 < θ < ∞.
Hence the joint mixed continuous-discrete pdf is given by
g(**x**, θ) = L(**x** | θ)h(θ) = [ (θ^(x₁)e⁻θ)/x₁! ··· (θ^(xₙ)e⁻θ)/xₙ! ] [ (θ^(α−1)e⁻θ/β) / (Γ(α)β^α) ],
provided that xᵢ = 0, 1, 2, 3,..., i = 1, 2,...,n, and 0 < θ < ∞, and is equal to zero elsewhere. Then the marginal distribution of the sample, (11.1.4), is
g₁(**x**) = ∫₀^∞ [θ^(Σxᵢ+α−1)e⁻(n+1/β)θ] / [x₁! ··· xₙ!Γ(α)β^α] dθ = [Γ(Σᵢⁿxᵢ + α)] / [x₁! ··· xₙ!Γ(α)β^α(n + 1/β)^(Σxᵢ+α)]. (11.1.6)

Finally, the posterior pdf of Θ, given **X** = **x**, (11.1.5), is
k(θ|**x**) = L(**x** | θ)h(θ) / g₁(**x**) = [θ^(Σxᵢ+α−1)e⁻θ/[β/(nβ+1)]] / [Γ(Σxᵢ + α)[β/(nβ + 1)]^(Σxᵢ+α)], (11.1.7)
provided that 0 < θ < ∞, and is equal to zero elsewhere. This conditional pdf is of the gamma type, with parameters α* = Σᵢⁿ xᵢ + α and β* = β/(nβ + 1). Notice that the posterior pdf reflects both prior information (α, β) and sample information (Σᵢⁿ xᵢ).

In Example 11.1.1, notice that it is not really necessary to determine the marginal pdf g₁(**x**) to find the posterior pdf k(θ|**x**). If we divide L(**x** | θ)h(θ) by g₁(**x**), we must get the product of a factor that depends upon **x** but does not depend upon θ, say c(**x**), and
θ^(Σxᵢ+α−1)e⁻θ/[β/(nβ+1)].
That is,
k(θ|**x**) = c(**x**)θ^(Σxᵢ+α−1)e⁻θ/[β/(nβ+1)],
provided that 0 < θ < ∞ and xᵢ = 0, 1, 2,..., i = 1, 2,...,n. However, c(**x**) must be that “constant” needed to make k(θ|**x**) a pdf, namely,
c(**x**) = 1 / [Γ(Σxᵢ + α)[β/(nβ + 1)]^(Σxᵢ+α)].

Accordingly, we frequently write that k(θ|**x**) is proportional to L(**x** | θ)h(θ); that is, the posterior pdf can be written as
k(θ|**x**) ∝ L(**x** | θ)h(θ). (11.1.8)

Note that in the right-hand member of this expression, all factors involving constants and **x** alone (not θ) can be dropped. For illustration, in solving the problem presented in Example 11.1.1, we simply write
k(θ|**x**) ∝ θ^(Σxᵢ)e⁻nθ θ^(α−1)e⁻θ/β
or, equivalently,
k(θ|**x**) ∝ θ^(Σxᵢ+α−1)e⁻θ/[β/(nβ+1)],
0 < θ < ∞, and is equal to zero elsewhere. Clearly, k(θ|**x**) must be a gamma pdf with parameters α* = Σxᵢ + α and β* = β/(nβ + 1).
There is another observation that can be made at this point. Suppose that there exists a sufficient statistic Y = u(**X**) for the parameter so that
L(**x** | θ) = g[u(**x**)|θ]H(**x**),
where now g(y|θ) is the pdf of Y, given Θ = θ. Then we note that
k(θ|**x**) ∝ g[u(**x**)|θ]h(θ)
because the factor H(**x**) that does not depend upon θ can be dropped. Thus, if a sufficient statistic Y for the parameter exists, we can begin with the pdf of Y if we wish and write
k(θ|y) ∝ g(y|θ)h(θ), (11.1.9)
where now k(θ|y) is the conditional pdf of Θ given the sufficient statistic Y = y. In the case of a sufficient statistic Y, we also use g₁(y) to denote the marginal pdf of Y; that is, in the continuous case,
g₁(y) = ∫_(-∞)^∞ g(y|θ)h(θ) dθ.

**11.1.2 Bayesian Point Estimation**

Suppose we want a point estimator of θ. From the Bayesian viewpoint, this really amounts to selecting a decision function δ, so that δ(**x**) is a predicted value of θ (an experimental value of the random variable Θ) when both the computed value **x** and the conditional pdf k(θ|**x**) are known. Now, in general, how would we predict
an experimental value of any random variable, say W, if we want our prediction to be “reasonably close” to the value to be observed? Many statisticians would predict the mean, E(W), of the distribution of W; others would predict a median (perhaps unique) of the distribution of W; and some would have other predictions. However, it seems desirable that the choice of the decision function should depend upon a loss function L[θ, δ(**x**)]. One way in which this dependence upon the loss function can be reflected is to select the decision function δ in such a way that the conditional expectation of the loss is a minimum. A **Bayes estimate** is a decision function δ that minimizes
E{L[Θ, δ(**x**)]|**X** = **x**} = ∫_(-∞)^∞ L[θ, δ(**x**)]k(θ|**x**) dθ
if Θ is a random variable of the continuous type. That is,
δ(**x**) = Argmin ∫_(-∞)^∞ L[θ, δ(**x**)]k(θ|**x**) dθ. (11.1.10)

The associated random variable δ(**X**) is called a **Bayes estimator** of θ. The usual modification of the right-hand member of this equation is made for random variables of the discrete type. If the loss function is given by L[θ, δ(**x**)] = [θ − δ(**x**)]², then the Bayes estimate is δ(**x**) = E(Θ|**x**), the mean of the conditional distribution of Θ, given **X** = **x**. This follows from the fact that E[(W − b)²], if it exists, is a minimum when b = E(W). If the loss function is given by L[θ, δ(**x**)] = |θ − δ(**x**)|, then a median of the conditional distribution of Θ, given **X** = **x**, is the Bayes solution. This follows from the fact that E(|W − b|), if it exists, is a minimum when b is equal to any median of the distribution of W.
It is easy to generalize this to estimate a specified function of θ, say, l(θ). For the loss function L[θ, δ(**x**)], a **Bayes estimate** of l(θ) is a decision function δ that minimizes
E{L[l(Θ), δ(**x**)]|**X** = **x**} = ∫_(-∞)^∞ L[l(θ), δ(**x**)]k(θ|**x**) dθ.
The random variable δ(**X**) is called a **Bayes estimator** of l(θ).
The conditional expectation of the loss, given **X** = **x**, defines a random variable that is a function of the sample **X**. The expected value of that function of **X**, in the notation of this section, is given by
∫_(-∞)^∞ {∫_(-∞)^∞ L[θ, δ(**x**)]k(θ|**x**) dθ} g₁(**x**) d**x** = ∫_(-∞)^∞ ∫_(-∞)^∞ L[θ, δ(**x**)]L(**x**|θ) d**x** h(θ) dθ,
in the continuous case. The integral within the braces in the latter expression is, for every given θ ∈ Θ, the **risk function** R(θ, δ); accordingly, the latter expression is the mean value of the risk, or the expected risk. Because a Bayes estimate δ(**x**) minimizes
∫_(-∞)^∞ L[θ, δ(**x**)]k(θ|**x**) dθ
for every **x** for which g(**x**) > 0, it is evident that a Bayes estimate δ(**x**) minimizes this mean value of the risk. We now give two illustrative examples.

**Example 11.1.2.** Consider the model
Xᵢ|θ ~ iid binomial, b(1, θ)
Θ ~ beta(α, β), α and β are known;
that is, the prior pdf is
h(θ) = { [Γ(α+β) / (Γ(α)Γ(β))] θ^(α−1)(1 − θ)^(β−1), 0 < θ < 1
{ 0, elsewhere.,
where α and β are assigned positive constants. We seek a decision function δ that is a Bayes solution. The sufficient statistic is Y = Σᵢⁿ Xᵢ, which has a b(n, θ) distribution. Thus the conditional pdf of Y given Θ = θ is
g(y|θ) = { (ⁿᵧ) θʸ(1 − θ)ⁿ⁻ʸ, y = 0, 1,...,n
{ 0, elsewhere.

Thus, by (11.1.9), the conditional pdf of Θ, given Y = y at points of positive probability density, is
k(θ|y) ∝ θʸ(1 − θ)ⁿ⁻ʸθ^(α−1)(1 − θ)^(β−1), 0 < θ < 1.
That is,
k(θ|y) = [Γ(n + α + β) / (Γ(α + y)Γ(n + β − y))] θ^(α+y−1)(1 − θ)^(β+n−y−1), 0 < θ < 1,
and y = 0, 1,...,n. Hence the posterior pdf is a beta density function with parameters (α + y, β + n − y). We take the squared-error loss, i.e., L[θ, δ(y)] = [θ − δ(y)]², as the loss function. Then, the Bayesian point estimate of θ is the mean of this beta pdf, which is
δ(y) = (α + y) / (α + β + n).
It is very instructive to note that this Bayes estimator can be written as
δ(y) = (n / (α + β + n))(y / n) + ((α + β) / (α + β + n))(α / (α + β)),
which is a weighted average of the maximum likelihood estimate y/n of θ and the mean α/(α + β) of the prior pdf of the parameter. Moreover, the respective weights are n/(α + β + n) and (α + β)/(α + β + n). Note that for large n, the Bayes estimate is close to the maximum likelihood estimate of θ and that, furthermore, δ(Y) is a consistent estimator of θ. Thus we see that α and β should be selected so that not only is α/(α + β) the desired prior mean, but the sum α + β indicates the worth of the prior opinion relative to a sample of size n. That is, if we want our prior opinion to have as much weight as a sample size of 20, we would take α + β = 20. So if our prior mean is 3/4, we have that α and β are selected so that α = 15 and β = 5.

**Example 11.1.3.** For this example, we have the normal model,
Xᵢ|θ ~ iid N(θ, σ²), where σ² is known
Θ ~ N(θ₀, σ₀²), where θ₀ and σ₀² are known.
Then Y = X̄ is a sufficient statistic. Hence an equivalent formulation of the model is
Y |θ ~ N(θ, σ²/n), where σ² is known
Θ ~ N(θ₀, σ₀²), where θ₀ and σ₀² are known.
Then for the posterior pdf, we have
k(θ|y) ∝ [1 / (√2πσ/√n)] [1 / (√2πσ₀)] exp [−(y − θ)² / (2(σ²/n)) − (θ − θ₀)² / (2σ₀²)].
If we eliminate all constant factors (including factors involving only y), we have
k(θ|y) ∝ exp[ −{[σ₀² + (σ²/n)]θ² − 2[yσ₀² + θ₀(σ²/n)]θ} / {2(σ²/n)σ₀²} ].
This can be simplified by completing the square to read (after eliminating factors not involving θ)
k(θ|y) ∝ exp[ -{[θ − (yσ₀² + θ₀(σ²/n))/(σ₀² + (σ²/n))]²} / {2(σ²/n)σ₀² / [σ₀² + (σ²/n)]} ].
That is, the posterior pdf of the parameter is obviously normal with mean
(yσ₀² + θ₀(σ²/n)) / (σ₀² + (σ²/n)) = (σ₀² / (σ₀² + (σ²/n)))y + ( (σ²/n) / (σ₀² + (σ²/n)))θ₀ (11.1.11)
and variance (σ²/n)σ₀²/[σ₀² + (σ²/n)]. If the squared-error loss function is used, this posterior mean is the Bayes estimator. Again, note that it is a weighted average of the maximum likelihood estimate y = x̄ and the prior mean θ₀. As in the last example, for large n, the Bayes estimator is close to the maximum likelihood estimator and δ(Y) is a consistent estimator of θ. Thus the Bayesian procedures permit the decision maker to enter his or her prior opinions into the solution in a very formal way such that the influences of these prior notions are less and less as n increases.

In Bayesian statistics, all the information is contained in the posterior pdf k(θ|y). In Examples 11.1.2 and 11.1.3, we found Bayesian point estimates using the squared-error loss function. It should be noted that if L[δ(y), θ] = |δ(y) − θ|, the absolute value of the error, then the Bayes solution would be the median of the posterior distribution of the parameter, which is given by k(θ|y). Hence the Bayes estimator changes, as it should, with different loss functions.

**11.1.3 Bayesian Interval Estimation**

If an interval estimate of θ is desired, we can find two functions u(**x**) and v(**x**) so that the conditional probability
P[u(**x**) < Θ < v(**x**)|**X** = **x**] = ∫ᵤ⁽**ˣ**⁾ᵛ⁽**ˣ**⁾ k(θ|**x**) dθ
is large, for example, 0.95. Then the interval u(**x**) to v(**x**) is an interval estimate of θ in the sense that the conditional probability of Θ belonging to that interval is equal to 0.95. These intervals are often called **credible** or **probability intervals**, so as not to confuse them with confidence intervals.

**Example 11.1.4.** Consider Example 11.1.3, where X₁, X₂,...,Xₙ is a random sample from a N(θ, σ²) distribution, where σ² is known, and the prior distribution is a normal N(θ₀, σ₀²) distribution. The statistic Y = X̄ is sufficient. Recall that the posterior pdf of Θ given Y = y was normal with mean and variance given in expression (11.1.11). Hence a credible interval is found by taking the mean of the posterior distribution and adding and subtracting 1.96 of its standard deviation; that is, the interval
(yσ₀² + θ₀(σ²/n)) / (σ₀² + (σ²/n)) ± 1.96√[(σ²/n)σ₀² / (σ₀² + (σ²/n))]
forms a credible interval of probability 0.95 for θ.

**Example 11.1.5.** Recall Example 11.1.1, where **X**' = (X₁, X₂,...,Xₙ) is a random sample from a Poisson distribution with mean θ and a Γ(α, β) prior, with α and β known, is considered. As given by expression (11.1.7), the posterior pdf is a Γ(y + α, β/(nβ + 1)) pdf, where y = Σᵢⁿ xᵢ. Hence, if we use the squared-error loss function, the Bayes point estimate of θ is the mean of the posterior
δ(y) = [β(y + α)] / [nβ + 1] = [nβ / (nβ + 1)](y/n) + [αβ / (nβ + 1)].
As with the other Bayes estimates we have discussed in this section, for large n this estimate is close to the maximum likelihood estimate and the statistic δ(Y) is a consistent estimate of θ. To obtain a credible interval, note that the posterior distribution of 2(nβ + 1)/β Θ is χ²(2(Σᵢⁿ xᵢ + α)). Based on this, the following interval is a (1 − α)100% credible interval for θ:
( [β / (2(nβ + 1))]χ²₁₋₍ₐ⸝₂₎(2(Σᵢⁿxᵢ + α)), [β / (2(nβ + 1))]χ²ₐ⸝₂(2(Σᵢⁿxᵢ + α)) ) (11.1.12)
where χ²₁₋₍ₐ⸝₂₎(2(Σᵢⁿ xᵢ + α)) and χ²ₐ⸝₂(2(Σᵢⁿ xᵢ + α)) are the lower and upper χ² quantiles for a χ² distribution with 2(Σᵢⁿ xᵢ + α) degrees of freedom.

**11.1.4 Bayesian Testing Procedures**

As above, let X be a random variable with pdf (pmf) f(x|θ), θ ∈ Ω. Suppose we are interested in testing the hypotheses
H₀ : θ ∈ ω₀ versus H₁ : θ ∈ ω₁,
where ω₀ ∪ ω₁ = Ω and ω₀ ∩ ω₁ = φ. A simple Bayesian procedure to test these hypotheses proceeds as follows. Let h(θ) denote the prior distribution of the prior random variable Θ; let **X** = (X₁, X₂,...,Xₙ) denote a random sample on X; and denote the posterior pdf or pmf by k(θ|**x**). We use the posterior distribution to compute the following conditional probabilities:
P(Θ ∈ ω₀|**x**) and P(Θ ∈ ω₁|**x**).
In the Bayesian framework, these conditional probabilities represent the truth of H₀ and H₁, respectively. A simple rule is to
Accept H₀ if P(Θ ∈ ω₀|**x**) ≥ P(Θ ∈ ω₁|**x**);
otherwise, accept H₁; that is, accept the hypothesis that has the greater conditional probability. Note that the condition ω₀ ∩ ω₁ = φ is required, but ω₀ ∪ ω₁ = Ω is not necessary. More than two hypotheses may be tested at the same time, in which case a simple rule would be to accept the hypothesis with the greater conditional probability. We finish this subsection with a numerical example.

**Example 11.1.6.** Referring again to Example 11.1.1, where **X**' = (X₁, X₂,...,Xₙ) is a random sample from a Poisson distribution with mean θ, suppose we are interested in testing
H₀ : θ ≤ 10 versus H₁ : θ > 10. (11.1.13)
Suppose we think θ is about 12, but we are not quite sure. Hence we choose the Γ(10, 1.2) pdf as our prior, which is shown in the left panel of Figure 11.1.1. The mean of the prior is 12, but as the plot shows, there is some variability (the variance of the prior distribution is 14.4). The data for the problem are
11 7 11 6 5 9 14 10 9 5
8 10 8 10 12 9 3 12 14 4
(these are the values of a random sample of size n = 20 taken from a Poisson distribution with mean 8; of course, in practice we would not know the mean is 8). The value of the sufficient statistic is y = Σ²⁰ᵢ₌₁ xᵢ = 177. Hence, from Example 11.1.1, the posterior distribution is a Γ(177 + 10, 1.2/[20(1.2) + 1]) = Γ(187, 0.048) distribution, which is shown in the right panel of Figure 11.1.1. Note that the data have moved the mean to the left of 12 to 187(0.048) = 8.976, which is the Bayes estimate (under squared-error loss) of θ. Using R, we compute the posterior probability of H₀ as
P[Θ ≤ 10|y = 177] = P[Γ(187, 0.048) ≤ 10] = pgamma(10, 187, 1/0.048) = 0.9368.
Thus P[Θ > 10|y = 177] = 1 − 0.9368 = 0.0632; consequently, our rule would accept H₀.
The 95% credible interval, (11.1.12), is (7.77, 10.31), which also contains 10; see Exercise 11.1.7 for details.

**11.1.5 Bayesian Sequential Procedures**

Finally, we should observe what a Bayesian would do if additional data were collected beyond x₁, x₂,...,xₙ. In such a situation, the posterior distribution found with the observations x₁, x₂,...,xₙ becomes the new prior distribution, additional observations give a new posterior distribution, and inferences would be made from that second posterior. Of course, this can continue with even more observations. That is, the second posterior becomes the new prior, and the next set of observations yields the next posterior from which the inferences can be made. Clearly, this gives Bayesians an excellent way of handling sequential analysis. They can continue taking data, always updating the previous posterior, which has become a new prior distribution. Everything a Bayesian needs for inferences is in that final posterior distribution obtained by this sequential procedure.

**EXERCISES**

**11.1.1.** Let Y have a binomial distribution in which n = 20 and p = θ. The prior probabilities on θ are P(θ = 0.3) = 2/3 and P(θ = 0.5) = 1/3. If y = 9, what are the posterior probabilities for θ = 0.3 and θ = 0.5?

**11.1.2.** Let X₁, X₂,...,Xₙ be a random sample from a distribution that is b(1, θ). Let the prior of Θ be a beta one with parameters α and β. Show that the posterior pdf k(θ|x₁, x₂,...,xₙ) is exactly the same as k(θ|y) given in Example 11.1.2.

**11.1.3.** Let X₁, X₂,...,Xₙ denote a random sample from a distribution that is N(θ, σ²), where −∞ < θ < ∞ and σ² is a given positive number. Let Y = X̄ be the mean of the random sample. Take the loss function to be L[θ, δ(y)] = |θ − δ(y)|. If θ is an observed value of the random variable Θ that is N(μ, τ²), where τ² > 0 and μ are known numbers, find the Bayes solution δ(y) for a point estimate of θ.

**11.1.4.** Let X₁, X₂,...,Xₙ denote a random sample from a Poisson distribution with mean θ, 0 < θ < ∞. Let Y = Σᵢⁿ Xᵢ. Use the loss function L[θ, δ(y)] = [θ − δ(y)]². Let θ be an observed value of the random variable Θ. If Θ has the prior pdf h(θ) = θ^(α−1)e⁻θ/β / Γ(α)β^α, for 0 < θ < ∞, zero elsewhere, where α > 0, β > 0 are known numbers, find the Bayes solution δ(y) for a point estimate for θ.

**11.1.5.** Let Yₙ be the nth order statistic of a random sample of size n from a distribution with pdf f(x|θ) = 1/θ, 0 < x < θ, zero elsewhere. Take the loss function to be L[θ, δ(y)] = [θ − δ(yₙ)]². Let θ be an observed value of the random variable Θ, which has the prior pdf h(θ) = β^αβ / θ^(β+1), α < θ < ∞, zero elsewhere, with α > 0, β > 0. Find the Bayes solution δ(yₙ) for a point estimate of θ.

**11.1.6.** Let Y₁ and Y₂ be statistics that have a trinomial distribution with parameters n, θ₁, and θ₂. Here θ₁ and θ₂ are observed values of the random variables Θ₁ and Θ₂, which have a Dirichlet distribution with known parameters α₁, α₂, and α₃; see expression (3.3.10). Show that the conditional distribution of Θ₁ and Θ₂ is Dirichlet and determine the conditional means E(Θ₁|y₁, y₂) and E(Θ₂|y₁, y₂).

**11.1.7.** For Example 11.1.6, obtain the 95% credible interval for θ. Next obtain the value of the mle for θ and the 95% confidence interval for θ discussed in Chapter 6.

**11.1.8.** In Example 11.1.2, let n = 30, α = 10, and β = 5, so that δ(y) = (10 + y)/45 is the Bayes estimate of θ.
(a) If Y has a binomial distribution b(30, θ), compute the risk E{[θ − δ(Y)]²}.
(b) Find values of θ for which the risk of part (a) is less than θ(1 − θ)/30, the risk associated with the maximum likelihood estimator Y/n of θ.

**11.1.9.** Let Y₄ be the largest order statistic of a sample of size n = 4 from a distribution with uniform pdf f(x; θ) = 1/θ, 0 < x < θ, zero elsewhere. If the prior pdf of the parameter g(θ) = 2/θ³, 1 < θ < ∞, zero elsewhere, find the Bayesian estimator δ(Y₄) of θ, based upon the sufficient statistic Y₄, using the loss function |δ(y₄) − θ|.

**11.1.10.** Refer to Example 11.2.3; suppose we select σ₀² = dσ², where σ² was known in that example. What value do we assign to d so that the variance of posterior is two-thirds the variance of Y = X̄, namely, σ²/n?