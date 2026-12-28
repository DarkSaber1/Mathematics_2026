## Problem 8. Number of Requests Handled by a Server

### Problem Definition
The rate at which requests arrive at a server during the first 5 minutes is described by the function

$$
r(t) = 100 + 20t \quad [\mathrm{requests/min}], \qquad 0 \le t \le 5.
$$

1. Compute the total number of requests that arrived during this time.
2. Compute the average rate of incoming requests over this interval.
3. Compare the average rate with the values $r(0)$ and $r(5)$.

---

### Detailed Mathematical Solution

#### 1. Compute the Total Number of Requests
Since $r(t)$ is the arrival **rate** (in requests per minute), the total number of requests $N$ arriving during the interval $[0, 5]$ is the definite integral of $r(t)$ over $[0, 5]$:

$$
N = \int_{0}^{5} r(t)\,dt = \int_{0}^{5} (100 + 20t)\,dt.
$$

Find the antiderivative and evaluate at the limits:

$$
N = \left[100t + 10t^2\right]_{0}^{5} = \left(100(5) + 10(5)^2\right) - \left(0 + 0\right)
$$

$$
= 500 + 250 = 750\,\mathrm{requests}.
$$

*(Geometric check: the region under $r(t) = 100 + 20t$ on $[0, 5]$ is a trapezoid with parallel sides $r(0) = 100$ and $r(5) = 200$ and width $5$, giving area $\frac{100 + 200}{2} \cdot 5 = 750$.)*

---

#### 2. Compute the Average Rate of Incoming Requests
The average rate $r_{\text{avg}}$ over the interval $[0, 5]$ is the total number of requests divided by the duration of the interval:

$$
r_{\text{avg}} = \frac{1}{5 - 0}\int_{0}^{5} r(t)\,dt = \frac{750}{5} = 150\,\mathrm{requests/min}.
$$

---

#### 3. Compare $r_{\text{avg}}$ with $r(0)$ and $r(5)$
Evaluate the arrival rate at both endpoints of the interval:

- At $t = 0$: $r(0) = 100 + 20(0) = 100\,\mathrm{requests/min}$
- At $t = 5$: $r(5) = 100 + 20(5) = 200\,\mathrm{requests/min}$

Compare the average rate with the arithmetic mean of the endpoint values:

$$
\frac{r(0) + r(5)}{2} = \frac{100 + 200}{2} = 150\,\mathrm{requests/min} = r_{\text{avg}}.
$$

Because $r(t)$ is a **linear function**, the average rate over $[0, 5]$ lies **exactly halfway** between $r(0)$ and $r(5)$, and it is attained precisely at the midpoint $t = 2.5\,\mathrm{min}$:

$$
r(2.5) = 100 + 20(2.5) = 150\,\mathrm{requests/min}.
$$

---

### Final Results

- **Total number of requests:** $750\,\mathrm{requests}$
- **Average arrival rate:** $150\,\mathrm{requests/min}$
- **Comparison:** $r(0) = 100 < r_{\text{avg}} = 150 < r(5) = 200$; since $r(t)$ is linear, $r_{\text{avg}}$ is the exact arithmetic mean of $r(0)$ and $r(5)$