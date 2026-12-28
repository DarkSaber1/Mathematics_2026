## Problem 6. Average Value of a Function

### Problem Definition
Compute the average value of the function

$$
f(x) = x^2
$$

on the interval $[0, 3]$.

Find a point $c \in [0, 3]$ for which $f(c)$ is equal to this average value, and interpret the result geometrically.

---

### Detailed Mathematical Solution

#### Step 1: Compute the Average Value
The average value $f_{\text{avg}}$ of a continuous function $f(x)$ on $[a, b]$ is given by:

$$
f_{\text{avg}} = \frac{1}{b - a}\int_{a}^{b} f(x)\,dx.
$$

Here, $a = 0$, $b = 3$, and $f(x) = x^2$:

$$
f_{\text{avg}} = \frac{1}{3 - 0}\int_{0}^{3} x^2\,dx = \frac{1}{3}\left[\frac{x^3}{3}\right]_{0}^{3}
$$

$$
= \frac{1}{3}\left(\frac{3^3}{3} - \frac{0^3}{3}\right) = \frac{1}{3}\left(\frac{27}{3} - 0\right) = \frac{1}{3} \cdot 9 = 3.
$$

Thus, the average value of $f(x) = x^2$ on $[0, 3]$ is **$3$**.

---

#### Step 2: Find the Point $c \in [0, 3]$
Set $f(c) = f_{\text{avg}}$:

$$
c^2 = 3 \implies c = \pm\sqrt{3}.
$$

Since we require $c \in [0, 3]$, we discard $-\sqrt{3}$. Therefore:

$$
c = \sqrt{3} \approx 1.732.
$$

*(This is guaranteed to exist by the **Mean Value Theorem for Integrals**.)*

---

#### Step 3: Geometric Interpretation
The definite integral $\int_{0}^{3} x^2\,dx = 9$ represents the area under the parabola $y = x^2$ on $[0, 3]$.

The average value $f_{\text{avg}} = 3$ is the **height of a rectangle** with the same base $[0, 3]$ (width $3$) that has the **exact same area** as the region under the curve:

$$
\text{Area of rectangle} = \text{width} \times \text{height} = 3 \times 3 = 9 = \int_{0}^{3} x^2\,dx.
$$

The point $c = \sqrt{3}$ is the exact $x$-coordinate where the parabola $y = x^2$ crosses the horizontal line $y = 3$ (the top edge of that rectangle). Geometrically, the small area where the rectangle extends *above* the curve on $[0, \sqrt{3}]$ exactly balances the area where the curve rises *above* the rectangle on $[\sqrt{3}, 3]$.

---

### Final Results

- **Average value on $[0, 3]$:** $f_{\text{avg}} = 3$
- **Point $c \in [0, 3]$:** $c = \sqrt{3} \approx 1.732$
- **Geometric meaning:** A rectangle of base $[0, 3]$ and height $3$ has the same area ($9$) as the region under $y = x^2$ on $[0, 3]$.