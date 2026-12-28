## Problem 4. A Function with Two Vertical Asymptotes

### Problem Definition
Analyze

$$
f(x) = \frac{1}{x^2 - 1}.
$$

Determine the domain, asymptotes, sign, and monotonicity on the intervals of the domain. Explain why each interval must be analyzed separately.

---

### Detailed Mathematical Solution

#### Step 1: Domain
The denominator cannot be zero:

$$
x^2 - 1 = (x - 1)(x + 1) \neq 0 \implies x \neq -1 \quad \text{and} \quad x \neq 1.
$$

Therefore, the domain consists of three disjoint open intervals:

$$
D_f = (-\infty, -1) \cup (-1, 1) \cup (1, \infty).
$$

---

#### Step 2: Asymptotes
1. **Vertical asymptotes:** Check the one-sided limits at $x = -1$ and $x = 1$:

   - At $x = -1$:
     $$
     \lim_{x\to -1^-} \frac{1}{(x-1)(x+1)} = \frac{1}{(-2)(0^-)} = +\infty, \qquad \lim_{x\to -1^+} \frac{1}{(x-1)(x+1)} = \frac{1}{(-2)(0^+)} = -\infty.
     $$
   - At $x = 1$:
     $$
     \lim_{x\to 1^-} \frac{1}{(x-1)(x+1)} = \frac{1}{(0^-)(2)} = -\infty, \qquad \lim_{x\to 1^+} \frac{1}{(x-1)(x+1)} = \frac{1}{(0^+)(2)} = +\infty.
     $$

   Thus, the vertical asymptotes are **$x = -1$** and **$x = 1$**.

2. **Horizontal asymptote:** Evaluate the limits as $x \to \pm\infty$:

$$
\lim_{x\to \pm\infty} \frac{1}{x^2 - 1} = 0.
$$

   Thus, the horizontal asymptote is **$y = 0$** (the $x$-axis).

---

#### Step 3: Sign of $f(x)$
Since the numerator is always positive ($1 > 0$), the sign of $f(x)$ matches the sign of $x^2 - 1 = (x - 1)(x + 1)$:

| Interval | Sign of $x^2 - 1$ | Sign of $f(x)$ | Position Relative to $x$-Axis |
| :--- | :---: | :---: | :--- |
| $(-\infty, -1)$ | Positive ($+$) | **Positive ($+$)** | Above the $x$-axis |
| $(-1, 1)$ | Negative ($-$) | **Negative ($-$)** | Below the $x$-axis |
| $(1, \infty)$ | Positive ($+$) | **Positive ($+$)** | Above the $x$-axis |

Note that $f(x)$ has **no zeros** (since $1 \neq 0$) and is an **even function** ($f(-x) = f(x)$), so its graph is symmetric with respect to the $y$-axis.

---

#### Step 4: Derivative and Monotonicity
Rewrite $f(x) = (x^2 - 1)^{-1}$ and differentiate using the Chain Rule:

$$
f'(x) = -(x^2 - 1)^{-2} \cdot 2x = -\frac{2x}{(x^2 - 1)^2}.
$$

Since $(x^2 - 1)^2 > 0$ for all $x \in D_f$, the sign of $f'(x)$ is determined entirely by $-2x$:

- For $x < 0$ (in the domain): $-2x > 0 \implies f'(x) > 0$
- At $x = 0$: $f'(0) = 0$
- For $x > 0$ (in the domain): $-2x < 0 \implies f'(x) < 0$

Combining this with the three disjoint intervals of the domain:

| Interval / Point | Sign of $f'(x)$ | Behavior of $f(x)$ |
| :--- | :---: | :--- |
| $(-\infty, -1)$ | Positive ($+$) | Strictly increasing |
| $(-1, 0)$ | Positive ($+$) | Strictly increasing |
| $x = 0$ | $0$ | **Local maximum** at $(0, -1)$ |
| $(0, 1)$ | Negative ($-$) | Strictly decreasing |
| $(1, \infty)$ | Negative ($-$) | Strictly decreasing |

- **Strictly increasing on:** $(-\infty, -1)$ and $(-1, 0)$
- **Strictly decreasing on:** $(0, 1)$ and $(1, \infty)$
- **Local maximum:** At $x = 0$, $f(0) = -1$, giving **$(0, -1)$**

---

#### Step 5: Why Each Interval Must Be Analyzed Separately
The vertical asymptotes $x = -1$ and $x = 1$ break the domain into three **disconnected** pieces. Across a vertical asymptote, the function is not even defined, let alone continuous—its value jumps from $+\infty$ to $-\infty$ (at $x = -1$) or from $-\infty$ to $+\infty$ (at $x = 1$). Therefore, we cannot say that $f(x)$ is "increasing on $(-\infty, 0)$" because for example $-2 < -0.5$, yet $f(-2) = \frac{1}{3} > -\frac{4}{3} = f(-0.5)$. Monotonicity statements and sign conclusions only hold reliably within each individual connected interval of the domain.

---

### Final Results

- **Domain:** $(-\infty, -1) \cup (-1, 1) \cup (1, \infty)$
- **Asymptotes:** Vertical at $x = -1$ and $x = 1$; horizontal at $y = 0$
- **Sign:** Positive on $(-\infty, -1) \cup (1, \infty)$; negative on $(-1, 1)$
- **Monotonicity:** Increasing on $(-\infty, -1)$ and $(-1, 0)$; decreasing on $(0, 1)$ and $(1, \infty)$
- **Extrema:** Local maximum at $(0, -1)$