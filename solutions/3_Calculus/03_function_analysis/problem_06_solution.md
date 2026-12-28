## Problem 6. A Logarithmic Function

### Problem Definition
Analyze the domain, zero, and monotonicity of

$$
f(x) = \ln x - x + 1.
$$

Explain why the analysis must begin with the domain.

---

### Detailed Mathematical Solution

#### Step 1: Domain
The natural logarithm $\ln x$ is defined only for strictly positive arguments:

$$
x > 0.
$$

Therefore, the domain of $f(x)$ is:

$$
D_f = (0, \infty).
$$

---

#### Step 2: Why the Analysis Must Begin with the Domain
Before computing any derivatives, zeros, or sign charts, we must know where $f(x)$ actually exists:
1. The derivative $f'(x) = \frac{1}{x} - 1$ is algebraically defined for all $x \neq 0$, including negative numbers ($x < 0$). Without restricting to $D_f = (0, \infty)$ first, one might mistakenly include the interval $(-\infty, 0)$ in the sign chart and claim that $f(x)$ is decreasing there—even though $f(x)$ does not exist for $x \le 0$.
2. The domain tells us where to check boundary behavior (only as $x \to 0^+$ and $x \to +\infty$, not $x \to -\infty$).

---

#### Step 3: Derivative and Monotonicity
Differentiate $f(x)$ on $D_f = (0, \infty)$:

$$
f'(x) = \frac{1}{x} - 1 = \frac{1 - x}{x}.
$$

Set $f'(x) = 0$:

$$
\frac{1 - x}{x} = 0 \implies 1 - x = 0 \implies x = 1.
$$

Since $x > 0$ on the entire domain, the denominator is always positive. Thus, the sign of $f'(x)$ depends only on the numerator $1 - x$:

| Interval / Point | Sign of $1 - x$ | Sign of $f'(x)$ | Behavior of $f(x)$ |
| :--- | :---: | :---: | :--- |
| $(0, 1)$ | Positive ($+$) | **Positive ($+$)** | Strictly increasing |
| $x = 1$ | $0$ | **$0$** | **Global maximum** at $(1, 0)$ |
| $(1, \infty)$ | Negative ($-$) | **Negative ($-$)** | Strictly decreasing |

- **Strictly increasing on:** $(0, 1)$
- **Strictly decreasing on:** $(1, \infty)$
- **Extrema:** Since $f$ strictly increases on $(0, 1)$ and strictly decreases on $(1, \infty)$, it attains a **global maximum** at $x = 1$:

$$
f(1) = \ln 1 - 1 + 1 = 0 - 1 + 1 = 0.
$$

---

#### Step 4: Find the Zero
From Step 3, we found that $f(1) = 0$ is the **unique global maximum** of $f(x)$ on $(0, \infty)$. Because the function is strictly increasing on $(0, 1)$ and strictly decreasing on $(1, \infty)$, we have:

$$
f(x) < 0 \quad \text{for all } x \in (0, \infty) \setminus \{1\}.
$$

Therefore, the **only zero** of $f(x)$ is:

$$
x = 1 \implies (1, 0).
$$

*(This also proves the classic inequality $\ln x \le x - 1$ for all $x > 0$, with equality if and only if $x = 1$.)*

---

### Final Results

- **Domain:** $(0, \infty)$
- **Zero:** $(1, 0)$ (unique)
- **Increasing:** $(0, 1)$
- **Decreasing:** $(1, \infty)$
- **Global maximum:** $(1, 0)$
- **Why start with the domain:** Because $\ln x$ is undefined for $x \le 0$, even though $f'(x) = \frac{1}{x} - 1$ exists for negative $x$; restricting to $(0, \infty)$ prevents invalid monotonicity claims on $(-\infty, 0)$.