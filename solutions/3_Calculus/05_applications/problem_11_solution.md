## Problem 11. Volume of a Solid of Revolution

### Problem Definition
The region under the graph

$$
y = \sqrt{x}, \qquad x \in [0, 4],
$$

is rotated about the $x$-axis.

1. Construct the integral describing the volume using the disk method.
2. Compute the volume.
3. Explain where the factor $\pi y^2$ in the integral comes from.

---

### Detailed Mathematical Solution

#### 1. Construct the Integral Using the Disk Method
When the region under a nonnegative curve $y = f(x)$ on $[a, b]$ is rotated about the $x$-axis, the volume $V$ is given by the disk method formula:

$$
V = \int_{a}^{b} \pi \bigl[f(x)\bigr]^2\,dx.
$$

Here, $a = 0$, $b = 4$, and $y = f(x) = \sqrt{x}$ (so $y^2 = (\sqrt{x})^2 = x$). Substituting these into the formula gives:

$$
V = \int_{0}^{4} \pi (\sqrt{x})^2\,dx = \pi \int_{0}^{4} x\,dx.
$$

---

#### 2. Compute the Volume
Find the antiderivative of $x$ and evaluate from $0$ to $4$:

$$
V = \pi \left[\frac{x^2}{2}\right]_{0}^{4} = \pi \left(\frac{4^2}{2} - \frac{0^2}{2}\right) = \pi \left(\frac{16}{2} - 0\right) = 8\pi.
$$

---

#### 3. Where the Factor $\pi y^2$ Comes From
Slice the solid of revolution perpendicular to the $x$-axis at an arbitrary position $x \in [0, 4]$ into very thin slices of thickness $\Delta x$.

Because the region is rotated about the $x$-axis, each cross-section is a **circular disk** whose radius equals the height of the curve at that point:

- **Radius of the disk:** $r = y = \sqrt{x}$
- **Cross-sectional area of the disk:** $A(x) = \pi r^2 = \pi y^2$
- **Volume of one thin disk:** $\Delta V \approx A(x)\,\Delta x = \pi y^2\,\Delta x$

Summing the volumes of infinitely many such disks as $\Delta x \to 0$ produces the definite integral:

$$
V = \int_{0}^{4} \pi y^2\,dx.
$$

---

### Final Results

- **Volume integral:** $V = \int_{0}^{4} \pi (\sqrt{x})^2\,dx = \pi \int_{0}^{4} x\,dx$
- **Volume:** $V = 8\pi$
- **Origin of $\pi y^2$:** The area of a circular cross-section (disk) of radius $r = y$ perpendicular to the $x$-axis