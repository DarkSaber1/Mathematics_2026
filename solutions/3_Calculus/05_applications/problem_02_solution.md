## Problem 2. Maximum Area of a Rectangle

### Problem Definition
A rectangle has perimeter $40$.

1. Write its area as a function of the length of one side.
2. Determine the domain of this function resulting from the geometry of the problem.
3. Find the dimensions that give the maximum area.
4. Justify that the point found actually gives a maximum.

---

### Detailed Mathematical Solution

#### 1. Write the Area as a Function of One Side
Let $x$ be the length of one side of the rectangle and $y$ be the length of the adjacent side.

The perimeter constraint is:

$$
2x + 2y = 40 \implies x + y = 20 \implies y = 20 - x.
$$

Substitute $y = 20 - x$ into the area formula $A = x \cdot y$:

$$
A(x) = x(20 - x) = 20x - x^2.
$$

---

#### 2. Determine the Domain
For a valid rectangle, both side lengths must be strictly positive:

$$
x > 0 \quad \text{and} \quad y = 20 - x > 0 \implies x < 20.
$$

Combining both inequalities gives the geometric domain:

$$
D_A = (0, 20).
$$

---

#### 3. Find the Dimensions That Give the Maximum Area
Compute the first derivative of $A(x)$:

$$
A'(x) = 20 - 2x.
$$

Set $A'(x) = 0$ to find the critical point:

$$
20 - 2x = 0 \implies x = 10.
$$

Note that $x = 10 \in (0, 20)$. Find the corresponding second side $y$:

$$
y = 20 - 10 = 10.
$$

Compute the maximum area:

$$
A(10) = 10 \cdot 10 = 100.
$$

Thus, the dimensions are **$10 \times 10$** (a square).

---

#### 4. Justify That This Point Gives a Maximum
We can verify this in two ways:

1. **First Derivative Test:**
   - For $x \in (0, 10)$: $A'(x) = 20 - 2x > 0$, so $A(x)$ is strictly increasing.
   - For $x \in (10, 20)$: $A'(x) = 20 - 2x < 0$, so $A(x)$ is strictly decreasing.

2. **Second Derivative Test:**

$$
A''(x) = -2 < 0 \quad \text{for all } x \in (0, 20).
$$

Since $A''(x) < 0$ everywhere on the domain, $A(x)$ is strictly concave down (a downward-opening parabola), confirming that $x = 10$ gives the unique **global maximum** on $(0, 20)$.

---

### Final Results

- **Area function:** $A(x) = x(20 - x) = 20x - x^2$
- **Domain:** $(0, 20)$
- **Optimal dimensions:** $10 \times 10$ (a square)
- **Maximum area:** $100$