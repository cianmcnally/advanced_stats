
# **EXAMINATION OFFICE – IU.ORG**

## **ADDITIONAL INFORMATION**

**Course:** DLMDSAS01 – Advanced Statistics

---

### **1. Structure of the Workbook**

* The workbook should follow a **logical, linear progression** and be a **coherent whole**.
* Use **clear transitions** between sections and refer to previous facts, theorems, or calculations.
* Each assignment:

  * Can be solved in isolation.
  * Should be presented in a **single section**.
  * Must include **references** to any lemmas, theorems, or data used (e.g. “see equation 3.17”).
* Solutions must be created individually using a **parameter generator**.

  * The generator assigns values to variables: 𝝃₁, … , 𝝃ₙ.
  * Example:

    > “Over a long period of time, the production of 1000 high-quality hammers in a factory seems to have reached a weight with an average of **973 g** and a standard deviation of **88.2 g**.”

**Important:**
Include the **generated signature string** and the **parameter values** in your assignment.
Submissions without them are **not valid**.

---

### **2. Mathematical Argumentation**

* Exercises require **mathematical reasoning** and **documented argumentation**.

* A helpful refresher:
  Hutchings, M. (2003): *Introduction to mathematical arguments*.
  [https://math.berkeley.edu/\~hutching/teach/proofs.pdf](https://math.berkeley.edu/~hutching/teach/proofs.pdf)

* Use **proper mathematical notation**:

  * Exponents
  * Fractions
  * Brackets
  * Roots
  * Large operators (e.g. ∫)
  * Tables (e.g. matrices)
  * Variable decorations (e.g. arrows or hats)
  * Commutative diagrams

> You must use **2D mathematical notation**. Declare any custom notation used.

---

### **3. Formatting**

* Use the provided **Word or LaTeX templates** from myCampus.

  * LaTeX templates often produce **higher quality PDFs**.
* Use proper math formatting tools:

  * In Word: **Insert > Equation**
  * In LaTeX: Use `$...$` or `$$...$$`
* **Detail all calculations**, including steps.
* If using tools (e.g. R, WolframAlpha):

  * Include **source code or URL**.
  * Ensure code is **copyable** from the PDF (no PNGs).

---

### **4. Creating Graphs**

* Use **any plotting or drawing tool** based on:

  * Hand calculations
  * Software programs
* A guide to using **Plotly** is available on myCampus.

---

### **Example (From Libbrecht, 2020)**

Transformation of a bivariate χ-distribution

---

### **Example Volume Formula (From André, 1895)**

Volume of a truncated pyramid:

```latex
V = \frac{1}{3} h \left( B + b + \sqrt{Bb} \right)
```

or:

```latex
V = \frac{1}{3} hB \left( 1 + \frac{a}{A} + \frac{a^3}{A^3} \right)
```

If:

* h = 23 m
* b = 2.2
* B = 0.7 m

Then:

```latex
V = \frac{1}{3} \cdot 23 \cdot \left( 2.22 + 0.702 + \sqrt{2.22 \cdot 0.702} \right)
```

---

### **1. Statement**

Let $X$ and $Y$ be independent random variables distributed as $\Gamma(2, 5)$.
Let $f_X$ and $f_Y$ be their respective density functions.
**Compute the density function of** $T = X + Y$.

---

### **2. Straight from the Theory**

* $X, Y : S \rightarrow \mathbb{R}^+$
* Gamma variables with parameters $\alpha = 2$, $\beta = 5$

From \[Ano21]:

$$
P(X \in E) = P(Y \in E) = \int_{t \in E} \frac{\beta^\alpha}{\Gamma(\alpha)} t^{\alpha - 1} e^{-\beta t} dt
$$

$$
= \int_{t \in E} 25t e^{-5t} dt
$$

So:

$$
f_X(t) = f_Y(t) = 25t e^{-5t}
$$

---
