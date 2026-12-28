## Problem 4. Area Between Curves

### Problem Definition
Find the area of the region bounded by the graphs

$$
y = x
$$

and

$$
y = x^2.
$$

First find the intersection points and justify which function is greater on the relevant interval.

---

### Detailed Mathematical Solution

#### Step 1: Find the Intersection Points
Set the two functions equal to each other:

$$
x^2 = x \implies x^2 - x = 0 \implies x(x - 1) = 0.
$$

This gives two intersection points:

- At $x = 0$: $y = 0 \implies (0, 0)$
- At $x = 1$: $y = 1 \implies (1, 1)$

Thus, the relevant integration interval is **$[0, 1]$**.

---

#### Step 2: Determine Which Function Is Greater on $[0, 1]$
Consider the difference $x - x^2 = x(1 - x)$ on $(0, 1)$:

- Since $x > 0$ and $1 - x > 0$ for every $x \in (0, 1)$, we have $x - x^2 > 0$.
- Equivalently, pick a test point $x = \frac{1}{2} \in (0, 1)$:

$$
y_1 = \frac{1}{2} = 0.5, \qquad y_2 = \left(\frac{1}{2}\right)^2 = \frac{1}{4} = 0.25.
$$

Since $0.5 > 0.25$, the line **$y = x$** lies **above** the parabola **$y = x^2$** on the entire interval $(0, 1)$.

---

#### Step 3: Set Up and Compute the Integral
The area between two curves is the integral of the upper function minus the lower function:

$$
A = \int_{0}^{1} (x - x^2)\,dx.
$$

Find the antiderivative and evaluate at the limits:

$$
A = \left[\frac{x^2}{2} - \frac{x^3}{3}\right]_{0}^{1} = \left(\frac{1^2}{2} - \frac{1^3}{3}\right) - \left(0 - 0\right)
$$

$$
= \frac{1}{2} - \frac{1}{3} = \frac{3 - 2}{6} = \frac{1}{6}.
$$

---

### Final Results

- **Intersection points:** $(0, 0)$ and $(1, 1)$
- **Upper function on $[0, 1]$:** $y = x$ (since $x \ge x^2$ for $x \in [0, 1]$)
- **Area of the bounded region:** $A = \frac{1}{6}$