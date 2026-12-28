## Problem 1. Antiderivative and Verification

### Problem Definition
For

$$
f(x) = 3x^2 - 4x + 5
$$

find one antiderivative $F(x)$. Write the entire family of antiderivatives, verify the result by differentiation, and explain the meaning of the constant $C$.

---

### Detailed Mathematical Solution

#### Step 1: Find One Antiderivative $F(x)$
Use the Power Rule for integration, $\int x^n \, dx = \frac{x^{n+1}}{n+1}$ (for $n \neq -1$), term by term:

$$
\int 3x^2 \, dx = 3 \cdot \frac{x^3}{3} = x^3
$$

$$
\int (-4x) \, dx = -4 \cdot \frac{x^2}{2} = -2x^2
$$

$$
\int 5 \, dx = 5x
$$

Combining these terms gives one particular antiderivative (choosing $C = 0$):

$$
F(x) = x^3 - 2x^2 + 5x.
$$

---

#### Step 2: Write the Entire Family of Antiderivatives
Adding the arbitrary constant of integration $C \in \mathbb{R}$ gives the indefinite integral (the complete family of antiderivatives):

$$
\int (3x^2 - 4x + 5) \, dx = x^3 - 2x^2 + 5x + C.
$$

---

#### Step 3: Verify by Differentiation
Differentiate the entire family with respect to $x$:

$$
\frac{d}{dx}\left(x^3 - 2x^2 + 5x + C\right) = 3x^2 - 4x + 5 + 0 = 3x^2 - 4x + 5 = f(x).
$$

Because the derivative matches the original function $f(x)$, the antiderivative is verified.

---

#### Step 4: Meaning of the Constant $C$
The derivative of any constant is $0$. Therefore, if $F(x)$ is an antiderivative of $f(x)$, then $F(x) + C$ is also an antiderivative of $f(x)$ for every real number $C$.

Geometrically, the constant $C$ represents a **vertical shift** of the graph of $F(x)$. All curves in the family $y = x^3 - 2x^2 + 5x + C$ are parallel to one another—at any given $x$-value, they have the exact same slope $f(x) = 3x^2 - 4x + 5$.

---

### Final Results

- **One antiderivative:** $F(x) = x^3 - 2x^2 + 5x$
- **Family of antiderivatives:** $\int (3x^2 - 4x + 5) \, dx = x^3 - 2x^2 + 5x + C$ ($C \in \mathbb{R}$)
- **Meaning of $C$:** Accounts for all vertical shifts of $F(x)$, since $\frac{d}{dx}[C] = 0$