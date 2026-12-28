## Problem 10. A Cable Through Water and Land

### Problem Definition
Point $A$ lies on one bank of a river of width $100$ m, and point $B$ lies on the other bank, $500$ m along the bank from the point directly opposite $A$.

The cost per meter of cable underwater is twice the cost per meter of cable on land.

Build a cost function depending on the point where the cable comes out of the water, determine the domain, and find the solution that minimizes the cost.

---

### Detailed Mathematical Solution

#### Step 1: Set Up Variables and Geometry
Let $P$ be the point directly opposite $A$ on the other bank of the river, so the segment $AP$ has length $100\,\mathrm{m}$ and is perpendicular to the bank. Point $B$ lies on that same bank at a distance of $500\,\mathrm{m}$ from $P$.

Let $Q$ be the point between $P$ and $B$ where the cable comes out of the water onto the land, and define:

- $x =$ distance from $P$ to $Q$ along the bank (in meters).
- **Length of cable on land ($QB$):** $500 - x$
- **Length of cable underwater ($AQ$):** by the Pythagorean theorem on the right triangle $\triangle APQ$:

$$
AQ = \sqrt{x^2 + 100^2} = \sqrt{x^2 + 10\,000}.
$$

---

#### Step 2: Build the Cost Function and Determine the Domain
Let $k > 0$ be the cost per meter of laying cable on land. Then the cost per meter underwater is $2k$.

The total cost $C(x)$ is the sum of the underwater cost and the land cost:

$$
C(x) = 2k\sqrt{x^2 + 10\,000} + k(500 - x).
$$

Since $k > 0$ is a constant factor, minimizing $C(x)$ is equivalent to minimizing the scaled cost function:

$$
f(x) = 2\sqrt{x^2 + 10\,000} + (500 - x).
$$

**Domain:** The landing point $Q$ must lie somewhere between $P$ (going straight across the river, $x = 0$) and $B$ (going entirely underwater, $x = 500$):

$$
D_C = [0, 500].
$$

---

#### Step 3: Differentiate and Find the Critical Point
Compute $C'(x)$ using the Chain Rule:

$$
C'(x) = 2k \cdot \frac{2x}{2\sqrt{x^2 + 10\,000}} - k = k\left(\frac{2x}{\sqrt{x^2 + 10\,000}} - 1\right).
$$

Set $C'(x) = 0$ (since $k > 0$, divide by $k$):

$$
\frac{2x}{\sqrt{x^2 + 10\,000}} = 1 \implies 2x = \sqrt{x^2 + 10\,000}.
$$

Since $x \ge 0$, both sides are nonnegative, so we can square both sides:

$$
4x^2 = x^2 + 10\,000 \implies 3x^2 = 10\,000 \implies x^2 = \frac{10\,000}{3}.
$$

Taking the positive square root (since $x \ge 0$):

$$
x = \frac{100}{\sqrt{3}} = \frac{100\sqrt{3}}{3} \approx 57.74\,\mathrm{m}.
$$

Note that $x \approx 57.74 \in [0, 500]$, so it is inside the domain.

---

#### Step 4: Verify the Global Minimum
Compute the scaled cost $f(x) = 2\sqrt{x^2 + 10\,000} + 500 - x$ at the critical point and both endpoints of $[0, 500]$:

- **Left endpoint ($x = 0$, straight across):**

$$
f(0) = 2\sqrt{10\,000} + 500 = 200 + 500 = 700.
$$

- **Right endpoint ($x = 500$, all underwater):**

$$
f(500) = 2\sqrt{500^2 + 10\,000} + 0 = 2\sqrt{260\,000} \approx 1019.80.
$$

- **Critical point ($x = \frac{100\sqrt{3}}{3} \approx 57.74$):**

$$
f\!\left(\frac{100\sqrt{3}}{3}\right) = 2\sqrt{\frac{10\,000}{3} + 10\,000} + 500 - \frac{100\sqrt{3}}{3} = 2 \cdot \frac{200}{\sqrt{3}} + 500 - \frac{100}{\sqrt{3}}
$$

$$
= 500 + \frac{300}{\sqrt{3}} = 500 + 100\sqrt{3} \approx 673.21.
$$

Since $673.21 < 700 < 1019.80$, the critical point gives the unique **global minimum** on $[0, 500]$.

---

### Final Results

- **Cost function:** $C(x) = 2k\sqrt{x^2 + 10\,000} + k(500 - x)$
- **Domain:** $[0, 500]$ (in meters)
- **Optimal landing point:** $x = \frac{100\sqrt{3}}{3} \approx 57.74\,\mathrm{m}$ from the point directly opposite $A$
- **Minimum cost:** $C_{\min} = k\left(500 + 100\sqrt{3}\right) \approx 673.21k$