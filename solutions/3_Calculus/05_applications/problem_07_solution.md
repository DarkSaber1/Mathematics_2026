## Problem 7. Exponential Growth

### Problem Definition
Assume the model

$$
N(t) = N_0 e^{kt}, \qquad k > 0.
$$

1. Verify by differentiation that the model satisfies the relation $N'(t) = kN(t)$.
2. Find the population doubling time.
3. Explain why the doubling time does not depend on $N_0$.

---

### Detailed Mathematical Solution

#### 1. Verify That $N'(t) = kN(t)$
Differentiate $N(t) = N_0 e^{kt}$ with respect to $t$ using the **Chain Rule** (treating $N_0$ and $k$ as constants):

$$
N'(t) = \frac{d}{dt}\left(N_0 e^{kt}\right) = N_0 \cdot e^{kt} \cdot \frac{d}{dt}(kt) = N_0 e^{kt} \cdot k = k\left(N_0 e^{kt}\right).
$$

Since $N(t) = N_0 e^{kt}$, substituting this back gives:

$$
N'(t) = kN(t).
$$

This confirms that the rate of growth at any time $t$ is directly proportional to the current population size $N(t)$, with proportionality constant $k$.

---

#### 2. Find the Population Doubling Time
The doubling time $T_d$ is the time required for the population to reach twice its initial value, i.e., $N(T_d) = 2N_0$ (assuming $N_0 > 0$):

$$
N_0 e^{kT_d} = 2N_0.
$$

Divide both sides by $N_0$:

$$
e^{kT_d} = 2.
$$

Take the natural logarithm of both sides:

$$
\ln\left(e^{kT_d}\right) = \ln 2 \implies kT_d = \ln 2.
$$

Solve for $T_d$:

$$
T_d = \frac{\ln 2}{k}.
$$

---

#### 3. Explain Why the Doubling Time Does Not Depend on $N_0$
In the equation $N_0 e^{kT_d} = 2N_0$, the initial population $N_0$ appears as a common factor on both sides and **cancels out immediately**.

Conceptually, exponential growth operates on **constant relative (percentage) growth** rather than constant absolute growth. Because the growth rate $N'(t) = kN(t)$ is proportional to the current size $N(t)$, a larger population grows proportionally faster than a smaller one. As a result, whether you start with $10$ individuals or $10\,000$ individuals, it takes the exact same amount of time $T_d = \frac{\ln 2}{k}$ for the population to double.

---

### Final Results

- **Verification:** $N'(t) = k N_0 e^{kt} = kN(t)$
- **Doubling time:** $T_d = \frac{\ln 2}{k}$
- **Reason for independence from $N_0$:** $N_0$ cancels out in $N_0 e^{kT_d} = 2N_0$ because exponential growth has a constant relative growth rate $k$.