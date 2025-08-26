# EXAMINATION OFFICE  
**IU.ORG**  

## ADVANCED WORKBOOK  
**Task for: DLMDSAS01– Advanced Statistics**  

---

### Note on copyright and plagiarism:  

Please take note that IU Internationale Hochschule GmbH holds the copyright to the examination tasks. We expressly object to the publication of tasks on third-party platforms. In the event of a violation, IU Internationale Hochschule is entitled to injunctive relief.  

We would like to point out that every submitted written assignment is checked using a plagiarism software. We therefore suggest not to share solutions under any circumstances, as this may give rise to the suspicion of plagiarism.  

The workbook bases on the output of the parameter generator. The produced numbers are 𝜉₁ to 𝜉₂₀ and are used in the assignment. This gives each student a personal set of numbers. In the tasks below, several parts start with sentences such as “If 𝜉₉ is 5”: Do not perform tasks if the corresponding value is different in your parameters (e.g., if you have 𝜉₉ = 3).  

---

## Task 1: Basic Probabilities and Visualizations (1)  

Please provide the requested visualization as well as the numerical results. In both cases, please either prove or cite any computation of the proof steps (calculations, code, steps, etc.), and justify why you trust the tools you used. Do not forget to include the scale of each graphics so that the reader can interpret the numbers represented.  

As indicated in the remark above, only perform one of the following tasks based on your personal value of 𝜉₁:  

- **If 𝜉₁ is 0:**  
  A vote with the outcome *for* or *against* follows a Bernoulli distribution where  
  **P(vote = "for") = 𝜉₂**.  
  Represent the proportion of “for” and “against” in this single Bernoulli trial using a graphic and a percentage. Can an expectation be calculated? Justify your answer with all necessary hypotheses.  

- **If 𝜉₁ is between 1 and 3:**  
  The number of meteorites falling into an ocean in a given year can be modeled by one of the following distributions. Provide a graphic showing the probability of one, two, three, etc., meteorites falling (until the probability remains less than 0.5% for any higher number of meteorites; you should also prove it). Calculate the expectation and median and present them in this graphic:  
  - **If 𝜉₁ is 1:** Poisson distribution with expectation λ = 𝜉₂  
  - **If 𝜉₁ is 2:** Negative binomial distribution with k = 𝜉₂ and p = 𝜉₃  
  - **If 𝜉₁ is 3:** Geometric distribution counting the number of Bernoulli trials with p = 𝜉₂ until it succeeds.  

---

## Task 2: Basic Probabilities and Visualizations (2)  

Let **Y** be the random variable with the time it takes to hear an owl from your room’s open window (in hours).  
Assume that the probability that you still need to wait to hear the owl after *y* hours is one of the following functions:  

- **If 𝜉₄ is 0:** 𝜉₅e^(−𝜉₆𝑦) + 𝜉₇e^(−𝜉₈𝑦)  
- **If 𝜉₄ is 1:** 𝜉₅e^(−𝜉₆𝑦²) + 𝜉₇e^(−𝜉₈𝑦⁸)  
- **If 𝜉₄ is 2:** 𝜉₅e^(−𝜉₆√𝑦) + 𝜉₇e^(−𝜉₈√𝑦³)  
- **If 𝜉₄ is 3:** 𝜉₅e^(−𝜉₆𝑦²) + 𝜉₇e^(−𝜉₈𝑦²)  

Find the probability that you need to wait between two and four hours to hear the owl, and compute and display:  
- The probability density function graph  
- A histogram where each bar represents the probability of hearing the owl at any particular minute  

Compute and display in the graphics the **mean**, **variance**, and **quartiles** of the waiting times.  

**Note:** Please pay attention to the various units of time and make sure that the parameters you receive are such that 𝜉₅ + 𝜉₇ = 1.  

---

## Task 3: Transformed Random Variables  

A type of network router has a bandwidth total to first hardware failure called **S**, expressed in terabytes.  
The random variable S is modeled by an exponential distribution whose density is given by one of the following:  

- **If 𝜉₉ = 0:**  
  f_S(s) = (1/θ) e^(−s/θ)  
- **If 𝜉₉ = 1:**  
  f_S(s) = (1 / 24θ⁵) s⁴ e^(−s/θ)  
- **If 𝜉₉ = 2:**  
  f_S(s) = (1 / 120θ⁷) s⁶ e^(−s/θ)  

With a single parameter **θ**.  

Consider the total bandwidth to failure **T** of the sequence of two routers of the same type (one being brought up automatically when the first is broken).  

- Express **T** in terms of **S₁** and **S₂**.  
- Formulate realistic assumptions about these random variables.  
- Calculate the density function of **T**.  

Given a sample **T₁, T₂, …, Tₙ**, calculate:  
- The **likelihood function** for θ  
- A **transformation** of this likelihood function whose maximum is the same and can be computed easily  

An actual experiment is performed, and the infrastructure team has obtained the bandwidth totals to failure given by the sequence 𝜉₁₀.  
- Estimate the model-parameter using **maximum likelihood**  
- Compute the **expectation** of the bandwidth total to failure of the dual-router-system  

---

## Task 4: Hypothesis Test  

Over a long period, the production of 1,000 high-quality hammers in a factory seems to have reached a weight with:  
- Average: 𝜉₁₁ (in g)  
- Standard deviation: 𝜉₁₂ (in g)  

Propose a model for the weight of the hammers including:  
- A probability distribution  
- All necessary assumptions for this model to hold  

Depending on 𝜉₁₃, answer one of the following:  
- If 𝜉₁₃ = 0: Does the new system make more constant weights?  
- If 𝜉₁₃ = 1: Does the new system make lower weights?  
- If 𝜉₁₃ = 2: Does the new system make higher weights?  
- If 𝜉₁₃ = 3: Does the new system make less constant weights?  

You’re given a random sample of newly produced hammers: 𝜉₁₄  

Answer:  
- What hypotheses can you propose?  
- What test and decision rule can you apply?  
- Express decision rules as **logical statements** with **critical values**  
- Suggest and calculate **error probabilities**  
- Perform the test and draw the conclusion  

---

## Task 5: Regularized Regression  

Given the values of an unknown function **f: ℝ → ℝ** at selected points, calculate parameters of a model using OLS with ridge regularization:  

- **If 𝜉₁₅ = 0:** polynomial of 12 αᵢ parameters:  
  f(x) = α₀ + α₁x + α₂x² + ... + α₁₂x¹²  
- **If 𝜉₁₅ = 2:** polynomial of 10 αᵢ parameters:  
  f(x) = α₀ + α₁x + α₂x² + ... + α₁₀x¹⁰  

Given the values (x, y) in 𝜉₁₆:  
- Calculate OLS estimate and **ridge-regularized estimates**  
- Specify **penalty weight**  
- Comment on the **quality** of each solution  

**Note:** Include all steps. If using software, cite core functions and explain mathematical logic.  

---

## Task 6: Bayesian Estimates  

Following Hogg et al. (2020), exercise 11.2.2:  
Let x₁, x₂, …, x₁₀ be a random sample from a gamma distribution with:  
- α = 3  
- β = 1/θ  

Assume θ follows a gamma distribution with:  
- α = 𝜉₁₇  
- β = 𝜉₁₈  

Given a trial (x₁, …, xₙ) with observed mean x̄ = 𝜉₁₉:  

a) Find the **posterior distribution** of θ  
b) Find the **Bayes point estimate** using **square-error loss**  
c) Find the **Bayes point estimate** using the **mode** of the posterior distribution  

---