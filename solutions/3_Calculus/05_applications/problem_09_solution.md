## Problem 9. Minimizing the Material Used for a Can

### Problem Definition
A closed cylinder has fixed volume $V$.

1. Write the volume constraint.
2. Eliminate one of the variables.
3. Express the surface area as a function of the radius $r$.
4. Find the relation between the height $h$ and the radius $r$ for which the material usage is minimal.

Interpret the obtained relation geometrically.

---

### Detailed Mathematical Solution

#### 1. Write the Volume Constraint
Let $r > 0$ be the radius of the base and $h > 0$ be the height of the closed cylinder. The fixed volume $V$ is given by:

$$
V = \pi r^2 h.
$$

---

#### 2. Eliminate One of the Variables
Solve the volume constraint for the height $h$ in terms of $r$ (and the constant $V$):

$$
h = \frac{V}{\pi r^2}.
$$

---

#### 3. Express the Surface Area as a Function of $r$
A closed cylinder consists of two circular bases (top and bottom, each of area $\pi r^2$) and one lateral surface (area $2\pi r h$). Therefore, the total surface area is:

$$
S = 2\pi r^2 + 2\pi r h.
$$

Substitute $h = \frac{V}{\pi r^2}$ to express $S$ solely as a function of $r$ (with domain $r \in (0, \infty)$):

$$
S(r) = 2\pi r^2 + 2\pi r \left(\frac{V}{\pi r^2}\right) = 2\pi r^2 + \frac{2V}{r}.
$$

---

#### 4. Find the Relation Between $h$ and $r$ for Minimal Material Usage
Differentiate $S(r)$ with respect to $r$:

$$
S'(r) = 4\pi r - \frac{2V}{r^2}.
$$

Set $S'(r) = 0$ to find the critical point:

$$
4\pi r - \frac{2V}{r^2} = 0 \implies 4\pi r = \frac{2V}{r^2} \implies 4\pi r^3 = 2V \implies r^3 = \frac{V}{2\pi}.
$$

So the optimal radius is:

$$
r = \sqrt[3]{\frac{V}{2\pi}}.
$$

Verify that this is a minimum using the second derivative:

$$
S''(r) = 4\pi + \frac{4V}{r^3}.
$$

Since $V > 0$ and $r > 0$, we have $S''(r) > 0$ for all $r \in (0, \infty)$. Thus, $S(r)$ is strictly convex on its entire domain, confirming a unique **global minimum**.

Now substitute $V = 2\pi r^3$ back into the expression for $h$:

$$
h = \frac{V}{\pi r^2} = \frac{2\pi r^3}{\pi r^2} = 2r.
$$

---

#### Geometric Interpretation
Since the diameter of the circular base is $d = 2r$, the relation **$h = 2r$** means that the **height of the can equals its base diameter** ($h = d$). When viewed directly from the side, the cross-section of the optimal closed cylinder is a **perfect square**.

---

### Final Results

- **Volume constraint:** $V = \pi r^2 h$
- **Eliminated variable:** $h = \frac{V}{\pi r^2}$
- **Surface area function:** $S(r) = 2\pi r^2 + \frac{2V}{r}$ ($r > 0$)
- **Optimal relation:** $h = 2r$ (height equals diameter; square side profile)