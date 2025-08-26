

Task 2: Basic Probabilities and Visualizations (2)

Signature: accda01b8556c2b82e71dcaa79c12749c7166b15
Parameters:
 • ξ₄ = 3
 • ξ₅ = 0.\overline{32}
 • ξ₆ = 9
 • ξ₇ = 0.\overline{67}
 • ξ₈ = 9

⸻

Problem Statement


We're told the probability you hear an owl from your window at any given hour (Y in hours) is defined as:

P(Y > y) = 0.\overline{32} \cdot e^{-9y^2} + 0.\overline{67} \cdot e^{-9y^2}

This can be simplified:

P(Y > y) = (0.\overline{32} + 0.\overline{67}) \cdot e^{-9y^2} = 1 \cdot e^{-9y^2}

P(Y > y) = e^{-9y^2}

A we're looking for the probability of not hearing an owl we define our CDF as:

F_Y(y) = 1 - e^{-9y^2}

Taking the derivative of the CDF gives us the PDF:

f_Y(y) = \frac{d}{dy} F_Y(y) = 18y \cdot e^{-9y^2}

⸻


Next we’re asked to find the probability of waiting between 2 and 4 hours:

P(2 \leq Y \leq 4) = F_Y(4) - F_Y(2)

Substitute into the formula:

F_Y(4) = 1 - e^{-144}, \quad F_Y(2) = 1 - e^{-36}

P(2 \leq Y \leq 4) = (1 - e^{-144}) - (1 - e^{-36}) = e^{-36} - e^{-144}

P(2 \leq Y \leq 4) ≈ 0.0002 

Evidently, owls are often hooting in Germany. As we don't have any Owls in Ireland, I cannot verify if this result is logical. 

⸻

Distribution Definition (Python)

import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import rv_continuous

# Define the PDF
rate = 9
multiplier = 2 * rate  # = 18

hoot_duration_dist = rv_continuous(a=0, b=np.inf, name="hoot_duration")

def hoot_pdf(y):
    return multiplier * y * np.exp(-rate * y**2)

hoot_duration_dist._pdf = hoot_pdf



PDF and CDF Plot

x = np.linspace(0, 6, 500)
pdf_vals = hoot_duration_dist.pdf(x)
cdf_vals = hoot_duration_dist.cdf(x)

plt.figure(figsize=(10, 5))
plt.plot(x, pdf_vals, label="PDF", color="blue")
plt.plot(x, cdf_vals, label="CDF", linestyle="--", color="green")
plt.axvline(2, color="red", linestyle=":")
plt.axvline(4, color="red", linestyle=":")
plt.title("Hoot Duration – PDF and CDF")
plt.xlabel("Time (hours)")
plt.ylabel("Value")
plt.grid(True)
plt.legend()
plt.tight_layout()
plt.show()


⸻

Histogram: Owl Hoot per Minute

minutes = np.arange(0, 361)
hours = minutes / 60
bin_width = 1 / 60
bar_heights = hoot_duration_dist.pdf(hours) * bin_width

plt.figure(figsize=(10, 5))
plt.bar(minutes, bar_heights, width=1, color='orange', edgecolor='black')
plt.title("Chance of Hearing Owl Each Minute (0–6 hrs)")
plt.xlabel("Time (minutes)")
plt.ylabel("Probability")
plt.grid(True)
plt.tight_layout()
plt.show()


⸻

Statistical Summary

mean = hoot_duration_dist.mean()
variance = hoot_duration_dist.var()
q1 = hoot_duration_dist.ppf(0.25)
median = hoot_duration_dist.ppf(0.5)
q3 = hoot_duration_dist.ppf(0.75)

print("Mean ≈", round(mean, 4))
print("Variance ≈", round(variance, 4))
print("Q1 ≈", round(q1, 4))
print("Median ≈", round(median, 4))
print("Q3 ≈", round(q3, 4))

📌 Output:

\begin{aligned}
\mathbb{E}[Y] &\approx 0.3741 \text{ hours} \\
\mathrm{Var}(Y) &\approx 0.0208 \text{ hours}^2 \\
Q_1 &\approx 0.2552 \text{ h} \\
\text{Median} &\approx 0.3471 \text{ h} \\
Q_3 &\approx 0.4542 \text{ h}
\end{aligned}

