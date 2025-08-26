Here is the verbatim rewritten version of the Advanced Workbook, with all irrelevant options removed and your specific parameter values inserted directly from your .txt file.

⸻


# EXAMINATION OFFICE  
**IU.ORG**  

## ADVANCED WORKBOOK  
**Task for: DLMDSAS01– Advanced Statistics**  
**Signature: accda01b8556c2b82e71dcaa79c12749c7166b15**  

---

## Task 1: Basic Probabilities and Visualizations (1)  

The number of meteorites falling into an ocean in a given year can be modeled by a **negative binomial distribution** with:  
- Number of successes: **k = 71**  
- Probability of success: **p = 0.35**

Provide a graphic showing the probability of one, two, three, etc., meteorites falling (until the probability remains less than 0.5% for any higher number of meteorites; you should also prove it).  
Calculate the **expectation** and **median**, and present them in this graphic.

---

## Task 2: Basic Probabilities and Visualizations (2)  

Let **Y** be the random variable representing the time it takes to hear an owl from your room’s open window (in hours).  

The probability that you still need to wait to hear the owl after *y* hours is given by:  
**0.(32)·e^(−9·y²) + 0.(67)·e^(−9·y²)**  

Find the probability that you need to wait **between two and four hours** to hear the owl, and compute and display:
- The **probability density function** graph  
- A **histogram** where each bar represents the probability of hearing the owl at any particular minute  

Compute and display in the graphics the **mean**, **variance**, and **quartiles** of the waiting times.  

Note: Make sure that the parameters satisfy **𝜉₅ + 𝜉₇ = 1**, which is true here.

---

## Task 3: Transformed Random Variables  

A type of network router has a bandwidth total to first hardware failure **S** expressed in terabytes.The random variable 𝑆 is modeled by an exponential distribution whose density is given by the following
function:

**f_S(s) = (1 / 24θ⁵) · s⁴ · e^(−s/θ)**  

with parameter **θ**.  Consider the bandwidth total to failure 𝑇 of the sequence of the two routers of the same type (one being brought up automatically when the first is broken).
Express 𝑇 in terms of the bandwidth total to failure of single routers 𝑆1 and 𝑆2. Formulate realistic assumptions about these random variables. Calculate the density function of the variable 𝑇.
Given an experiment with the dual-router-system yielding a sample 𝑇1 , 𝑇2 , …, 𝑇𝑛  calculate the likelihood function for 𝜃. Propose a transformation of this likelihood function whose maximum is the same and can be computed easily.
An actual experiment is performed, and the infrastructure team has obtained the bandwidth totals to failure given by the sequence **287, 38, 138, 63, 143** of numbers.
Estimate the model-parameter with the maximum likelihood and compute the expectation of the bandwidth total to failure of the dual-router-system.
---

## Task 4: Hypothesis Test  

Over a long period of time, the production of 1,000 high-quality hammers in a factory seems to have reached a weight with an average of **887g**(in 𝑔) and standard deviation of **71.8g** (in 𝑔). Propose a model for the weight of the hammers including a probability distribution for the weight. Provide all the assumptions needed for this model to hold (even the uncertain ones). What parameters does this model have?

We want to investigate whether the **new production system makes less constant weights**.

To answer this question, a random sample of newly produced hammers is evaluated yielding the weights in **924, 856, 884, 887, 877, 893, 892, 915, 894, 850**

What hypotheses can you propose to test the question? What test and decision rule can you make to estimate whether the new system answers the given question? Express the decision rules as logical statements involving critical values. What error probabilities can you suggest and calculate? Perform the test and draw the conclusion to answer the question.

---

## Task 5: Regularized Regression  

Given the values of an unknown function 𝑓: ℝ → ℝ at some selected points, we try to calculate the parameters
of a model function using OLS as a distance and a ridge regularization:

**f(x) = α₀ + α₁x + α₂x² + ⋯ + α₁₂x¹²**

Calculate the OLS estimate, and the OLS ridge-regularized estimates for the parameters given the sample points
of the graph of 𝑓 given that the values are (𝑥, 𝑦) each of the elements of:

(0, -6), (-8, 638052148283.08), (11, 23471691988018.24), (10, 7307384941921.77),
(-9, 2418366361079.49), (-6, 21071804738.51), (-10, 8662651763622.99), (7, 95796021110.31),
(2, 21571.13), (9, 2033757799478.7), (-3, 5525815.42), (5, 1536623707.24), (12, 66374775825199.31),
(-11, 27125390362281.94), (-12, 81176575751471.52), (-5, 2409618191.75), (-13, 209698083807881.9),
(13, 175121556670833.47), (-1, 19.27), (-7, 133028165594.12), (-17, 4959006614250901),
(-14, 469110835862009.44), (8, 501505458567.72), (-4, 167226402.76), (3, 2910798.27), (1, 8.65)

What weight do you give to the
penalties? What are the qualities of each of the solutions?

Remember to include the steps of your computation, which are more important than the actual computations. If
you calculate the solution with a program, make sure that you trust and cite the core functions used and that you
sketch the mathematical path in a way that is coherent with the program.

## Task 6: Bayesian Estimates  

Given:  

Following Hogg et al. (2020), exercise 11.2.2:
Let  x₁, x₂, …, x₁₀ be a random sample from a gamma distribution with 𝛼 = 3 and 𝛽 = 1/𝜃. Suppose we believe
that 𝜃 follows a gamma-distribution with (α = 45, β = 44) and suppose we have a trial (𝑥1, … , 𝑥𝑛) with an
observed **x̄ = 51.85** 


Tasks:
a) Find the posterior distribution of 𝜃.
b) What is the Bayes point estimate of 𝜃 associated with the square-error loss function?
c)What is the Bayes point estimate of 𝜃 using the mode of the posterior distribution?
