## Problem 5. Distance from Velocity

### Problem Definition
The velocity of a car during the first five seconds is described by the function

$$
v(t) = 4t + 2 \quad [\mathrm{m/s}].
$$

Compute the distance traveled and explain why the integral of velocity gives the change in position.

Then answer what would have to be changed in the reasoning if the velocity also took negative values.

---

### Detailed Mathematical Solution

#### Step 1: Check the Sign of the Velocity
On the interval $t \in [0, 5]$:

$$
v(t) = 4t + 2 \ge 2 > 0.
$$

Because $v(t) \ge 0$ throughout the entire interval $[0, 5]$, the car moves strictly in the positive direction without turning back. Therefore, the **total distance traveled** equals the **displacement** (change in position).

---

#### Step 2: Compute the Distance Traveled
Integrate $v(t)$ from $t = 0$ to $t = 5$:

$$
s = \int_{0}^{5} v(t)\,dt = \int_{0}^{5} (4t + 2)\,dt.
$$

Find the antiderivative and evaluate at the limits:

$$
s = \left[2t^2 + 2t\right]_{0}^{5} = \left(2(5)^2 + 2(5)\right) - \left(2(0)^2 + 2(0)\right)
$$

$$
= (50 + 10) - 0 = 60\,\mathrm{m}.
$$

---

#### Step 3: Why the Integral of Velocity Gives the Change in Position
Velocity is the instantaneous rate of change of position, i.e., $v(t) = s'(t)$. By the **Fundamental Theorem of Calculus**:

$$
\int_{a}^{b} v(t)\,dt = \int_{a}^{b} s'(t)\,dt = s(b) - s(a).
$$

Intuitively, over a very small time interval $\Delta t$, the car moves at an almost constant velocity $v(t)$, so its change in position is $\Delta s \approx v(t)\,\Delta t$. The definite integral sums infinitely many of these infinitesimal displacements over $[0, 5]$ to give the total change in position $s(5) - s(0)$.

---

#### Step 4: What Changes If Velocity Also Takes Negative Values?
If $v(t)$ takes negative values on some subintervals (meaning the car reverses direction), the plain definite integral $\int_{a}^{b} v(t)\,dt$ **no longer equals the total distance traveled**:

- **Displacement (net change in position):** still given by the signed integral $\int_{a}^{b} v(t)\,dt$, because forward and backward motions cancel out.
- **Total distance traveled:** must be computed by integrating the **speed** $|v(t)|$:

$$
\text{Distance} = \int_{a}^{b} |v(t)|\,dt.
$$

In practice, you would first find the times where $v(t) = 0$, split the integral into subintervals where $v(t)$ does not change sign, integrate $v(t)$ on each subinterval, and sum the **absolute values** of the results.

---

### Final Results

- **Distance traveled on $[0, 5]$:** $60\,\mathrm{m}$
- **Key distinction:** $\int_{a}^{b} v(t)\,dt$ always gives **displacement**; **total distance** equals $\int_{a}^{b} |v(t)|\,dt$ (which coincides with $\int_{a}^{b} v(t)\,dt$ only when $v(t) \ge 0$).