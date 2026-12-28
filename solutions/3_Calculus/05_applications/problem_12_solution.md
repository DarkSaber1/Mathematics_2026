## Problem 12. Complete Model and Computer Verification

### Problem Definition
A museum wants to create a rectangular exhibition room next to an existing straight wall. The side along the wall does not need to be built. The remaining three sides are to be constructed to two different standards: the two sides perpendicular to the wall cost $300\ \mathrm{PLN/m}$ each, while the side parallel to the wall costs $500\ \mathrm{PLN/m}$. The budget is $30\,000\ \mathrm{PLN}$.

Build a model that maximizes the area of the room and prepare a complete analysis containing:

- definition of variables and units,
- mathematical model,
- domain resulting from the problem statement,
- computation of the derivative,
- determination and verification of the optimum,
- interpretation of the result,
- graph of the objective function,
- numerical verification of several values near the optimum found.

Finally, indicate which part of the solution required modeling the problem and which part was only the execution of the calculation. Produce the graph and computer calculations only after completing the mathematical solution, and treat them as verification.

---

### Detailed Mathematical Solution

#### 1. Definition of Variables and Units
- $x$: length of each of the two sides **perpendicular** to the existing wall (in meters, $\mathrm{m}$).
- $y$: length of the single side **parallel** to the existing wall (in meters, $\mathrm{m}$).
- $A$: area of the rectangular exhibition room (in square meters, $\mathrm{m}^2$).

---

#### 2. Mathematical Model
The **objective function** to maximize is the area:

$$
A = x \cdot y.
$$

The **budget constraint** uses the entire $30\,000\ \mathrm{PLN}$ budget (two sides of length $x$ at $300\ \mathrm{PLN/m}$, and one side of length $y$ at $500\ \mathrm{PLN/m}$):

$$
2 \cdot 300x + 500y = 30\,000
$$

$$
600x + 500y = 30\,000.
$$

Divide the constraint equation by $100$ and solve for $y$:

$$
6x + 5y = 300 \implies 5y = 300 - 6x \implies y = 60 - \frac{6}{5}x = 60 - 1.2x.
$$

Substitute $y = 60 - 1.2x$ into the area formula to obtain the single-variable objective function:

$$
A(x) = x(60 - 1.2x) = 60x - 1.2x^2.
$$

---

#### 3. Domain Resulting from the Problem Statement
Both dimensions must be strictly positive for a real room:

1. $x > 0$
2. $y = 60 - 1.2x > 0 \implies 1.2x < 60 \implies x < 50$.

Therefore, the domain of $A(x)$ is:

$$
D_A = (0, 50).
$$

---

#### 4. Computation of the Derivative
Differentiate $A(x) = 60x - 1.2x^2$ with respect to $x$:

$$
A'(x) = 60 - 2.4x.
$$

---

#### 5. Determination and Verification of the Optimum
Set $A'(x) = 0$ to find the critical point:

$$
60 - 2.4x = 0 \implies 2.4x = 60 \implies x = \frac{60}{2.4} = 25\,\mathrm{m}.
$$

Since $25 \in (0, 50)$, compute the corresponding side $y$:

$$
y = 60 - 1.2(25) = 60 - 30 = 30\,\mathrm{m}.
$$

Compute the maximum area:

$$
A(25) = 25 \times 30 = 750\,\mathrm{m}^2.
$$

**Verification of the maximum:**
Compute the second derivative:

$$
A''(x) = -2.4 < 0 \quad \text{for all } x \in (0, 50).
$$

Since $A''(x) < 0$ everywhere on $(0, 50)$, $A(x)$ is strictly concave down (a downward-opening parabola). Thus, **$x = 25\,\mathrm{m}$** yields the unique **global maximum** on $(0, 50)$.

*(First Derivative check: for $x < 25$, $A'(x) > 0$ so $A$ increases; for $x > 25$, $A'(x) < 0$ so $A$ decreases.)*

---

#### 6. Interpretation of the Result
To maximize the exhibition space within the $30\,000\ \mathrm{PLN}$ budget, the museum should build a room measuring **$25\,\mathrm{m} \times 30\,\mathrm{m}$** (with the $30\,\mathrm{m}$ side parallel to the existing wall), achieving a maximum area of **$750\,\mathrm{m}^2$**.

Check the budget allocation:

- Cost of the two perpendicular sides: $2 \times 25 \times 300 = 15\,000\ \mathrm{PLN}$
- Cost of the parallel side: $30 \times 500 = 15\,000\ \mathrm{PLN}$
- Total cost: $15\,000 + 15\,000 = 30\,000\ \mathrm{PLN}$

*(Notice that at the optimum, the budget is split **50% / 50%** between the two types of sides.)*

---

#### 7. Graph of the Objective Function (Qualitative Description)
The graph of $A(x) = 60x - 1.2x^2$ on $[0, 50]$ is a symmetric, downward-opening parabola:

- Starts at $(0, 0)$ (zero width, zero area).
- Rises steeply at first, passes through $(10, 480)$ and $(20, 720)$.
- Reaches its unique peak (vertex) at **$(25, 750)$**.
- Falls symmetrically through $(30, 720)$ and $(40, 480)$ back to $(50, 0)$ (zero length along the wall, zero area).

---

#### 8. Numerical Verification Near the Optimum

| $x$ ($\mathrm{m}$) | $y = 60 - 1.2x$ ($\mathrm{m}$) | Cost ($600x + 500y$, $\mathrm{PLN}$) | Area $A(x) = xy$ ($\mathrm{m}^2$) |
| :---: | :---: | :---: | :---: |
| $20$ | $36.0$ | $30\,000$ | $720.00$ |
| $24$ | $31.2$ | $30\,000$ | $748.80$ |
| **$25$** | **$30.0$** | **$30\,000$** | **$750.00$ (max)** |
| $26$ | $28.8$ | $30\,000$ | $748.80$ |
| $30$ | $24.0$ | $30\,000$ | $720.00$ |

Every value on either side of $x = 25$ produces a strictly smaller area, confirming our analytical result numerically.

---

#### 9. Modeling vs. Execution of the Calculation
- **Modeling (conceptual work):** Defining the variables ($x, y$) and units; recognizing that only three sides need to be built; translating the unequal costs ($300$ and $500\ \mathrm{PLN/m}$) and the $30\,000\ \mathrm{PLN}$ budget into the constraint $600x + 500y = 30\,000$; reducing the area to a single-variable function $A(x)$; and determining the physically meaningful domain $(0, 50)$.
- **Execution (computational work):** Differentiating $A(x)$ to get $A'(x) = 60 - 2.4x$, solving $A'(x) = 0$ for $x = 25$, checking $A''(x) = -2.4 < 0$, and plugging numbers into the table for verification.

---

### Final Results

- **Model:** Maximize $A(x) = 60x - 1.2x^2$ on $D_A = (0, 50)$
- **Optimal dimensions:** $x = 25\,\mathrm{m}$ (perpendicular to wall), $y = 30\,\mathrm{m}$ (parallel to wall)
- **Maximum area:** $A_{\max} = 750\,\mathrm{m}^2$
- **Budget check:** $15\,000\ \mathrm{PLN} + 15\,000\ \mathrm{PLN} = 30\,000\ \mathrm{PLN}$