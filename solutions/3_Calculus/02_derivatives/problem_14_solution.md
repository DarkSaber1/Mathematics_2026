## Problem 14. Continuity and Differentiability of a Piecewise Function

### Problem Definition
Investigate the behavior at $x = 0$ of

$$
f(x) = \begin{cases} x^2, & x \ge 0 \\ ax, & x < 0 \end{cases}
$$

For which values of $a$ is the function continuous? For which values do the one-sided derivatives exist and agree? For which value of $a$ is the function differentiable? Explain why continuity alone is not sufficient.

---

### Detailed Mathematical Solution

#### Step 1: Continuity at $x = 0$
For $f(x)$ to be continuous at $x = 0$, the left-hand limit, right-hand limit, and function value must all be equal:

1. **Function value:** Since $0 \ge 0$, we use $f(x) = x^2$:

$$
f(0) = 0^2 = 0.
$$

2. **Right-hand limit:**

$$
\lim_{x\to 0^+} f(x) = \lim_{x\to 0^+} x^2 = 0.
$$

3. **Left-hand limit:**

$$
\lim_{x\to 0^-} f(x) = \lim_{x\to 0^-} (ax) = a \cdot 0 = 0.
$$

Since all three quantities equal $0$ **regardless of the value of $a$**, the function $f(x)$ is continuous at $x = 0$ for **all real numbers $a \in \mathbb{R}$**.

---

#### Step 2: One-Sided Derivatives at $x = 0$
Using the limit definition of the derivative at $x = 0$:

$$
f'(0) = \lim_{h\to 0}\frac{f(0+h) - f(0)}{h} = \lim_{h\to 0}\frac{f(h)}{h}.
$$

1. **Right-hand derivative ($h \to 0^+$):** For $h > 0$, $f(h) = h^2$:

$$
f'_+(0) = \lim_{h\to 0^+}\frac{h^2}{h} = \lim_{h\to 0^+} h = 0.
$$

2. **Left-hand derivative ($h \to 0^-$):** For $h < 0$, $f(h) = ah$:

$$
f'_-(0) = \lim_{h\to 0^-}\frac{ah}{h} = \lim_{h\to 0^-} a = a.
$$

Both one-sided derivatives exist for **all $a \in \mathbb{R}$**. They agree if and only if:

$$
f'_-(0) = f'_+(0) \implies a = 0.
$$

---

#### Step 3: Differentiability at $x = 0$
A function is differentiable at $x = 0$ if and only if both one-sided derivatives exist and are equal. Therefore, $f(x)$ is differentiable at $x = 0$ if and only if:

$$
a = 0.
$$

---

#### Step 4: Why Continuity Alone Is Not Sufficient
For any $a \neq 0$, the graph of $f(x)$ has no break or jump at $x = 0$ (it is continuous), because both pieces meet at $(0, 0)$. However, from the left the graph approaches $(0, 0)$ along a line of slope $a \neq 0$, while from the right it leaves $(0, 0)$ with slope $0$. This creates a **sharp corner** at the origin where no unique tangent line exists. Thus, continuity guarantees the graph is connected, whereas differentiability additionally requires it to be **smooth** (matching slopes from both sides).

---

### Final Results

- **Continuous at $x = 0$:** For all $a \in \mathbb{R}$
- **One-sided derivatives:** $f'_+(0) = 0$ and $f'_-(0) = a$ (both exist for all $a \in \mathbb{R}$; they agree only when $a = 0$)
- **Differentiable at $x = 0$:** Only for $a = 0$