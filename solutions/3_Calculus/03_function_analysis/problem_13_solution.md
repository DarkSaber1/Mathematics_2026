## Problem 13. A Logarithm and an Asymptote

### Problem Definition
Perform a complete analysis of

$$
f(x) = \frac{\ln x}{x}, \qquad x > 0.
$$

Find the maximum and the behavior at the ends of the domain. Explain which information is necessary for a correct sketch.

---

### Detailed Mathematical Solution

#### Step 1: Domain, Zero, and Sign
The domain is given (and required by $\ln x$):

$$
D_f = (0, \infty).
$$

Find the zero by setting $f(x) = 0$:

$$
\frac{\ln x}{x} = 0 \implies \ln x = 0 \implies x = 1.
$$

Since $x > 0$ everywhere on the domain, the sign of $f(x)$ matches the sign of $\ln x$:
- $f(x) < 0$ for $0 < x < 1$
- $f(1) = 0 \implies$ **$(1, 0)$**
- $f(x) > 0$ for $x > 1$

---

#### Step 2: Behavior at the Ends of the Domain (Asymptotes)
1. **As $x \to 0^+$:** The numerator $\ln x \to -\infty$, while the denominator $x \to 0^+$ (positive and approaching zero):

$$
\lim_{x\to 0^+} \frac{\ln x}{x} = \frac{-\infty}{0^+} = -\infty.
$$

   Therefore, **$x = 0$** (the negative $y$-axis) is a **vertical asymptote**.

2. **As $x \to +\infty$:** This is an indeterminate form $\frac{\infty}{\infty}$. Apply **L'Hôpital's Rule**:

$$
\lim_{x\to +\infty} \frac{\ln x}{x} = \lim_{x\to +\infty} \frac{1/x}{1} = \lim_{x\to +\infty} \frac{1}{x} = 0.
$$

   Since $f(x) > 0$ for all $x > 1$, the line **$y = 0$** (the positive $x$-axis) is a **horizontal asymptote** approached from above.

---

#### Step 3: First Derivative, Monotonicity, and Maximum
Differentiate $f(x) = \frac{\ln x}{x}$ using the **Quotient Rule**:

$$
f'(x) = \frac{\frac{1}{x} \cdot x - (\ln x) \cdot 1}{x^2} = \frac{1 - \ln x}{x^2}.
$$

Set $f'(x) = 0$:

$$
1 - \ln x = 0 \implies \ln x = 1 \implies x = e \approx 2.718.
$$

Evaluate $f(x)$ at $x = e$:

$$
f(e) = \frac{\ln e}{e} = \frac{1}{e} \approx 0.368.
$$

Since $x^2 > 0$ for all $x > 0$, the sign of $f'(x)$ depends only on $1 - \ln x$:

| Interval / Point | Sign of $1 - \ln x$ | Sign of $f'(x)$ | Behavior of $f(x)$ |
| :--- | :---: | :---: | :--- |
| $(0, e)$ | Positive ($+$) | **Positive ($+$)** | Strictly increasing |
| $x = e$ | $0$ | **$0$** | **Global maximum** at $\left(e, \frac{1}{e}\right)$ |
| $(e, \infty)$ | Negative ($-$) | **Negative ($-$)** | Strictly decreasing |

- **Strictly increasing on:** $(0, e)$
- **Strictly decreasing on:** $(e, \infty)$
- **Global maximum:** **$\left(e, \frac{1}{e}\right)$**

---

#### Step 4: Second Derivative, Convexity, and Inflection Point (for Sketching)
Differentiate $f'(x) = \frac{1 - \ln x}{x^2}$ using the **Quotient Rule**:

$$
f''(x) = \frac{\left(-\frac{1}{x}\right)x^2 - (1 - \ln x)(2x)}{x^4} = \frac{-x - 2x + 2x\ln x}{x^4} = \frac{2\ln x - 3}{x^3}.
$$

Set $f''(x) = 0$:

$$
2\ln x - 3 = 0 \implies \ln x = \frac{3}{2} \implies x = e^{3/2} \approx 4.482.
$$

Evaluate $f(e^{3/2})$:

$$
f(e^{3/2}) = \frac{3/2}{e^{3/2}} = \frac{3}{2e^{3/2}} \approx 0.335.
$$

- On $(0, e^{3/2})$: $f''(x) < 0$ (**concave down**)
- On $(e^{3/2}, \infty)$: $f''(x) > 0$ (**concave up**)
- **Inflection point:** $\left(e^{3/2}, \frac{3}{2e^{3/2}}\right)$

---

#### Step 5: Which Information Is Necessary for a Correct Sketch
To sketch $f(x) = \frac{\ln x}{x}$ accurately, you must combine:
1. **Domain $(0, \infty)$:** ensures the graph exists strictly in the right half-plane.
2. **Vertical asymptote $x = 0$ ($\to -\infty$):** shows the curve plunges downward along the $y$-axis as $x \to 0^+$.
3. **Zero $(1, 0)$:** marks where the curve crosses from negative to positive values.
4. **Global maximum $\left(e, \frac{1}{e}\right)$:** locates the unique peak where the curve stops rising and begins falling.
5. **Horizontal asymptote $y = 0$ ($\to 0^+$ as $x \to +\infty$):** prevents mistakenly drawing the curve dropping below the $x$-axis again; instead, it flattens out above the positive $x$-axis.
6. **Inflection point $\left(e^{3/2}, \frac{3}{2e^{3/2}}\right)$:** shows where the curve switches from bending downward around the peak to flattening upward along the horizontal asymptote.

---

### Final Results

- **Domain:** $(0, \infty)$
- **Zero:** $(1, 0)$
- **Asymptotes:** Vertical at $x = 0$ ($\lim_{x\to 0^+} f(x) = -\infty$); horizontal at $y = 0$ ($\lim_{x\to\infty} f(x) = 0^+$)
- **Increasing / Decreasing:** Increasing on $(0, e)$; decreasing on $(e, \infty)$
- **Global maximum:** $\left(e, \frac{1}{e}\right)$
- **Inflection point:** $\left(e^{3/2}, \frac{3}{2e^{3/2}}\right)$