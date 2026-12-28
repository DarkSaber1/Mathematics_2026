## Problem 5. An Exponential Function with a Maximum

### Problem Definition
Analyze the monotonicity and extrema of

$$
f(x) = xe^{-x}.
$$

Also examine the behavior as $x \to \infty$ and explain how the limit affects the shape of the graph on the right-hand side.

---

### Detailed Mathematical Solution

#### Step 1: Domain and Zero
Both $x$ and $e^{-x}$ are defined for all real numbers, so the domain is:

$$
D_f = \mathbb{R}.
$$

Since $e^{-x} > 0$ for all $x \in \mathbb{R}$, the function is zero only when $x = 0$:

$$
f(x) = 0 \iff x = 0 \implies (0, 0).
$$

Moreover, $f(x) < 0$ for $x < 0$ and $f(x) > 0$ for $x > 0$.

---

#### Step 2: First Derivative and Critical Point
Differentiate $f(x) = xe^{-x}$ using the **Product Rule** and **Chain Rule**:

$$
f'(x) = 1 \cdot e^{-x} + x \cdot (-e^{-x}) = (1 - x)e^{-x}.
$$

Set $f'(x) = 0$. Since $e^{-x} > 0$ everywhere, we get:

$$
1 - x = 0 \implies x = 1.
$$

Evaluate $f(x)$ at $x = 1$:

$$
f(1) = 1 \cdot e^{-1} = \frac{1}{e} \approx 0.368.
$$

---

#### Step 3: Sign Analysis of $f'(x)$ and Monotonicity
Because $e^{-x} > 0$ for all $x$, the sign of $f'(x) = (1 - x)e^{-x}$ is determined solely by $(1 - x)$:

| Interval / Point | Sign of $1 - x$ | Sign of $f'(x)$ | Behavior of $f(x)$ |
| :--- | :---: | :---: | :--- |
| $(-\infty, 1)$ | Positive ($+$) | **Positive ($+$)** | Strictly increasing |
| $x = 1$ | $0$ | **$0$** | **Global maximum** at $\left(1, \frac{1}{e}\right)$ |
| $(1, \infty)$ | Negative ($-$) | **Negative ($-$)** | Strictly decreasing |

- **Strictly increasing on:** $(-\infty, 1)$
- **Strictly decreasing on:** $(1, \infty)$
- **Extrema:** Since $f$ increases on $(-\infty, 1)$ and decreases on $(1, \infty)$, it attains a **local (and global) maximum** at $\left(1, \frac{1}{e}\right)$.

---

#### Step 4: Behavior as $x \to \infty$ (and $x \to -\infty$)
1. **As $x \to \infty$:** Rewrite $f(x) = \frac{x}{e^x}$. This yields an indeterminate form $\frac{\infty}{\infty}$, so we apply **L'Hôpital's Rule**:

$$
\lim_{x\to\infty} \frac{x}{e^x} = \lim_{x\to\infty} \frac{1}{e^x} = 0.
$$

   Since $f(x) > 0$ for all $x > 0$, the line **$y = 0$** (the positive $x$-axis) is a **horizontal asymptote** as $x \to \infty$.

2. **As $x \to -\infty$:** As $x \to -\infty$, $-x \to +\infty$, so $e^{-x} \to +\infty$:

$$
\lim_{x\to -\infty} xe^{-x} = (-\infty)(+\infty) = -\infty.
$$

---

#### Step 5: How the Limit Affects the Graph on the Right-Hand Side
After crossing the origin $(0, 0)$ and reaching its peak at $\left(1, \frac{1}{e}\right)$, the graph starts decreasing for all $x > 1$. Because $\lim_{x\to\infty} xe^{-x} = 0$ and $f(x) > 0$ for $x > 0$, the curve **does not cross the $x$-axis again** and does not drop toward $-\infty$. Instead, it flattens out and approaches the positive $x$-axis from above as a horizontal asymptote. (Exponential decay $e^{-x}$ dominates the linear growth of $x$.)

---

### Final Results

- **Domain:** $\mathbb{R}$
- **Zero:** $(0, 0)$
- **Increasing:** $(-\infty, 1)$
- **Decreasing:** $(1, \infty)$
- **Global maximum:** $\left(1, \frac{1}{e}\right)$
- **Limit as $x \to \infty$:** $\lim_{x\to\infty} xe^{-x} = 0$ (horizontal asymptote $y = 0$ from above)