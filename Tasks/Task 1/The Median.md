
Comment on Estimating the Median of the Negative Binomial Distribution

My next task was to find the median but in the IU course textbook there was no mention of how to calculate the median of a Negative Binomial Distribution — only the expectation and variance were defined. To verify this, I checked Wikipedia and found the following remark in the article’s discussion section:

“I realize the median of this distribution is hard to find (papers exist on the bounds).”
— Wikipedia Talk: Negative Binomial Distribution (https://en.wikipedia.org/wiki?title=Talk%3ANegative_binomial_distribution&utm_source=chatgpt.com#Median_is_hard_to_find)

This highlights that the median is the subject of ongoing research. I found one research paper titled “Bounds for the Median of the Negative Binomial Distribution” (Springer, 1993)(https://link.springer.com/article/10.1007/BF02613677), but unfortunately, access to the full article is restricted behind a paywall.

In the absence of strong academic literature, I explored practical approximations. Two stood out:

⸻

1. Cscheid.net Heuristic Approximation

Carlos Scheidegger (2018) proposed a rough estimate based on observed distributions. He noted:

“The median seems to be somewhere between 0.64 and 0.69 times the mean.”
— cscheid.net

This gives a quick estimate using the formula:

\text{median} \approx c \cdot \frac{r(1 - p)}{p}, \quad \text{where } c \in [0.64, 0.69]

For my parameters r = 71, p = 0.35, this yields:

\text{mean} = \frac{71 \cdot (1 - 0.35)}{0.35} = 131.86
\text{median} \in [84.39,\ 90.98]

⸻

2. StackExchange Analytical Bounds

In an answer on stats.stackexchange.com, a user provided bounds for the median when r > 1:

\left\lfloor \frac{(r - 1)(1 - p)}{p} \right\rfloor < \text{median} < \frac{r(1 - p)}{p}

Using my parameters:

\left\lfloor \frac{(71 - 1)(1 - 0.35)}{0.35} \right\rfloor = \left\lfloor 130 \right\rfloor
\frac{71(1 - 0.35)}{0.35} = 131.86

So the median must lie between 130 and 131.86.
As I suspect these bounds were taken from some academic source i find them more reliable than the Csheid result. But the large difference in the results is cause for concern.


⸻

✅ Conclusion

Since no analytical formula for the median exists, I calculated it numerically by summing the PMF until the cumulative probability reached 0.5. This approach is aligned with statistical convention and is appropriate given the lack of direct theoretical tools.

I included the StackExchange bounds and the Cscheid heuristic as alternative perspectives to demonstrate the spread of possible values and to acknowledge the limitations of estimating the median analytically.

⸻

Let me know if you’d like this styled differently or incorporated directly into the Task 1 solution.