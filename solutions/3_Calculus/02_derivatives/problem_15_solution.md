## Problem 15. A Classic Trap with the Absolute Value Function

### Problem Definition
Investigate the function

$$
f(x) = |x|
$$

at $x = 0$. Prove that it is continuous at $x = 0$, compute its left-hand and right-hand derivatives at $x = 0$, and explain why it is not differentiable there.

---

### Detailed Mathematical Solution

#### Step 1: Rewrite as a Piecewise Function
By definition of the absolute value:

$$
f(x) = |x| = \begin{cases} x, & x \ge 0 \\ -x, & x < 0. \end{cases}
$$

---

#### Step 2: Prove Continuity at $x = 0$
Check the function value and both one-sided limits at $x = 0$:

1. **Function value:**

$$
f(0) = |0| = 0.
$$

2. **Right-hand limit:**

$$
\lim_{x\to 0^+} |x| = \lim_{x\to 0^+} x = 0.
$$

3. **Left-hand limit:**

$$
\lim_{x\to 0^-} |x| = \lim_{x\to 0^-} (-x) = 0.
$$

Since $\lim_{x\to 0^-} f(x) = \lim_{x\to 0^+} f(x) = f(0) = 0$, the function $f(x) = |x|$ is **continuous at $x = 0$**.

---

#### Step 3: Compute the One-Sided Derivatives at $x = 0$
Using the limit definition of the derivative at $x = 0$:

$$
f'(0) = \lim_{h\to 0}\frac{f(0+h) - f(0)}{h} = \lim_{h\to 0}\frac{|h|}{h}.
$$

1. **Right-hand derivative ($h \to 0^+$):** When $h > 0$, $|h| = h$:

$$
f'_+(0) = \lim_{h\to 0^+}\frac{h}{h} = \lim_{h\to 0^+} 1 = 1.
$$

2. **Left-hand derivative ($h \to 0^-$):** When $h < 0$, $|h| = -h$:

$$
f'_-(0) = \lim_{h\to 0^-}\frac{-h}{h} = \lim_{h\to 0^-} (-1) = -1.
$$

---

#### Step 4: Explain Why $f(x) = |x|$ Is Not Differentiable at $x = 0$
For $f'(0)$ to exist, the left-hand and right-hand derivatives must exist and be equal. Here:

$$
f'_-(0) = -1 \neq 1 = f'_+(0).
$$

Therefore, the limit $\lim_{h\to 0}\frac{|h|}{h}$ **does not exist**, and $f(x) = |x|$ is **not differentiable at $x = 0$**.

**Geometric interpretation:** The graph of $y = |x|$ forms a sharp **V-shaped corner** at the origin $(0, 0)$. Approaching from the left, the slope is constantly $-1$; leaving to the right, the slope suddenly jumps to $+1$. Because there is no single unique tangent line at $(0, 0)$, the derivative does not exist there—making $|x|$ the classic counterexample showing that continuity does not imply differentiability.

---

### Final Results

- **Continuity at $x = 0$:** Continuous ($\lim_{x\to 0^-} f(x) = \lim_{x\to 0^+} f(x) = f(0) = 0$)
- **One-sided derivatives:** $f'_-(0) = -1$ and $f'_+(0) = 1$
- **Differentiability at $x = 0$:** Not differentiable, because $f'_-(0) \neq f'_+(0)$