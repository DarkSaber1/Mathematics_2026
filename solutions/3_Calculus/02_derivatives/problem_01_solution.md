## Problem 1. Derivative of a Polynomial and the Slope of a Tangent Line

### Problem Definition
For

$$
f(x) = 3x^5 - 2x^3 + 7x - 4
$$

find $f'(x)$. Then compute $f'(0)$ and $f'(1)$, determine the signs of the obtained values, and explain what they say about the slope of the tangent line to the graph at these two points.

---

### Detailed Mathematical Solution

#### Step 1: Differentiate Term by Term
Apply the **Sum/Difference Rule**, **Constant Multiple Rule**, and **Power Rule** ($\frac{d}{dx}[x^n] = nx^{n-1}$):

- $\frac{d}{dx}[3x^5] = 3 \cdot 5x^4 = 15x^4$
- $\frac{d}{dx}[-2x^3] = -2 \cdot 3x^2 = -6x^2$
- $\frac{d}{dx}[7x] = 7 \cdot 1 = 7$
- $\frac{d}{dx}[-4] = 0$

Combining these terms gives the derivative:

$$
f'(x) = 15x^4 - 6x^2 + 7.
$$

---

#### Step 2: Evaluate $f'(0)$ and $f'(1)$

1. **At $x = 0$:**

$$
f'(0) = 15(0)^4 - 6(0)^2 + 7 = 0 - 0 + 7 = 7.
$$

2. **At $x = 1$:**

$$
f'(1) = 15(1)^4 - 6(1)^2 + 7 = 15 - 6 + 7 = 16.
$$

---

#### Step 3: Signs and Geometric Interpretation

- **At $x = 0$:** $f'(0) = 7 > 0$ (**positive**). The tangent line to the graph of $f$ at $x = 0$ slopes **upward** from left to right with a slope of $7$, meaning the function is increasing at $x = 0$.
- **At $x = 1$:** $f'(1) = 16 > 0$ (**positive**). The tangent line to the graph of $f$ at $x = 1$ also slopes **upward** from left to right, and it is **steeper** than at $x = 0$ (slope $16$ compared to slope $7$), meaning the function is increasing faster at $x = 1$.

---

### Final Results

- $f'(x) = 15x^4 - 6x^2 + 7$
- $f'(0) = 7$ (positive, upward tangent slope)
- $f'(1) = 16$ (positive, steeper upward tangent slope)