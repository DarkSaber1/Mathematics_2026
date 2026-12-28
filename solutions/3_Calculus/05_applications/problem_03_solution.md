## Problem 3. A Box Made from Cardboard

### Problem Definition
From a $30\,\mathrm{cm} \times 40\,\mathrm{cm}$ sheet, squares of side length $x$ are cut from the corners and the edges are folded up to form an open box.

Write the volume as a function of $x$, determine the physically meaningful domain, and find the value of $x$ for which the volume is greatest.

---

### Detailed Mathematical Solution

#### Step 1: Build the Volume Function
When squares of side length $x$ (in $\mathrm{cm}$) are cut from all four corners and the flaps are folded up:

- **Height of the box:** $h = x$
- **Width of the base:** $w = 30 - 2x$
- **Length of the base:** $l = 40 - 2x$

The volume $V(x) = l \cdot w \cdot h$ is:

$$
V(x) = x(30 - 2x)(40 - 2x).
$$

Expand the expression into standard polynomial form:

$$
V(x) = x\left(1200 - 60x - 80x + 4x^2\right) = x\left(4x^2 - 140x + 1200\right)
$$

$$
V(x) = 4x^3 - 140x^2 + 1200x.
$$

---

#### Step 2: Determine the Physically Meaningful Domain
All three dimensions of the box must be strictly positive:

1. $x > 0$
2. $30 - 2x > 0 \implies x < 15$
3. $40 - 2x > 0 \implies x < 20$

Taking the intersection of all three inequalities gives the domain:

$$
D_V = (0, 15).
$$

---

#### Step 3: Find the Critical Points
Differentiate $V(x)$ with respect to $x$:

$$
V'(x) = 12x^2 - 280x + 1200.
$$

Set $V'(x) = 0$ and divide by $4$:

$$
3x^2 - 70x + 300 = 0.
$$

Solve using the quadratic formula $x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$ with $a = 3$, $b = -70$, and $c = 300$:

$$
\Delta = (-70)^2 - 4(3)(300) = 4900 - 3600 = 1300 = 100 \cdot 13
$$

$$
\sqrt{\Delta} = 10\sqrt{13} \approx 36.0555.
$$

Thus, the two roots are:

$$
x = \frac{70 \pm 10\sqrt{13}}{6} = \frac{35 \pm 5\sqrt{13}}{3}.
$$

Evaluate both roots numerically:

$$
x_1 = \frac{35 - 5\sqrt{13}}{3} \approx \frac{35 - 18.0278}{3} \approx 5.66\,\mathrm{cm}
$$

$$
x_2 = \frac{35 + 5\sqrt{13}}{3} \approx \frac{35 + 18.0278}{3} \approx 17.68\,\mathrm{cm}
$$

Since $x_2 \approx 17.68 \notin (0, 15)$, we discard $x_2$. The only physically meaningful critical point is:

$$
x_1 = \frac{35 - 5\sqrt{13}}{3} \approx 5.66\,\mathrm{cm}.
$$

---

#### Step 4: Verify the Maximum
Compute the second derivative of $V(x)$:

$$
V''(x) = 24x - 280.
$$

Evaluate $V''(x)$ at $x_1 = \frac{35 - 5\sqrt{13}}{3}$:

$$
V''(x_1) = 24 \cdot \frac{35 - 5\sqrt{13}}{3} - 280 = 8(35 - 5\sqrt{13}) - 280
$$

$$
= 280 - 40\sqrt{13} - 280 = -40\sqrt{13} < 0.
$$

Since $V''(x_1) < 0$, the point $x_1$ corresponds to a **local (and global on $(0, 15)$) maximum**.

---

#### Step 5: Compute the Dimensions and Maximum Volume
At $x_1 \approx 5.66\,\mathrm{cm}$:

- **Height:** $x_1 \approx 5.66\,\mathrm{cm}$
- **Width:** $30 - 2x_1 \approx 18.69\,\mathrm{cm}$
- **Length:** $40 - 2x_1 \approx 28.69\,\mathrm{cm}$
- **Maximum volume:** $V(x_1) \approx 5.66 \times 18.69 \times 28.69 \approx 3032.3\,\mathrm{cm}^3$

---

### Final Results

- **Volume function:** $V(x) = x(30 - 2x)(40 - 2x) = 4x^3 - 140x^2 + 1200x$
- **Domain:** $(0, 15)$ (in $\mathrm{cm}$)
- **Optimal cut size:** $x = \frac{35 - 5\sqrt{13}}{3} \approx 5.66\,\mathrm{cm}$
- **Maximum volume:** $V_{\max} \approx 3032.3\,\mathrm{cm}^3$