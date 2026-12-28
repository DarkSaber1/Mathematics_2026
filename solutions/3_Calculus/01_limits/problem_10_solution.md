## Exercise 10. Continuity of a Piecewise Function

### Problem Definition
Find $a$ so that

$$
f(x) =
\begin{cases}
ax + 1, & x < 2, \\
x^2 - 1, & x \ge 2
\end{cases}
$$

is continuous at $x = 2$. Explicitly compare the left-hand limit, right-hand limit, and function value.

---

### Detailed Mathematical Solution

#### Step 1: Recall the Definition of Continuity at a Point
A function $f(x)$ is continuous at $x = c$ if and only if three conditions hold and all three quantities are equal:
1. $f(c)$ is defined,
2. $\lim_{x\to c^-} f(x)$ and $\lim_{x\to c^+} f(x)$ both exist and are equal (so $\lim_{x\to c} f(x)$ exists),
3. $\lim_{x\to c^-} f(x) = \lim_{x\to c^+} f(x) = f(c)$.

Here, $c = 2$.

---

#### Step 2: Compute the Three Quantities

1. **Function value at $x = 2$:**
   Since $x = 2$ satisfies the condition $x \ge 2$, we use the second branch $x^2 - 1$:
   $$
   f(2) = 2^2 - 1 = 4 - 1 = 3.
   $$

2. **Right-hand limit as $x \to 2^+$:**
   For $x > 2$, we use the branch $x^2 - 1$:
   $$
   \lim_{x\to 2^+} f(x) = \lim_{x\to 2^+} (x^2 - 1) = 2^2 - 1 = 3.
   $$

3. **Left-hand limit as $x \to 2^-$:**
   For $x < 2$, we use the branch $ax + 1$:
   $$
   \lim_{x\to 2^-} f(x) = \lim_{x\to 2^-} (ax + 1) = 2a + 1.
   $$

---

#### Step 3: Set All Three Quantities Equal and Solve for $a$
For continuity at $x = 2$, we require:

$$
\lim_{x\to 2^-} f(x) = \lim_{x\to 2^+} f(x) = f(2).
$$

Substituting the three expressions gives:

$$
2a + 1 = 3.
$$

Solve for $a$:

$$
2a = 3 - 1 \implies 2a = 2 \implies a = 1.
$$

---

#### Step 4: Verification with $a = 1$
When $a = 1$:
- **Left-hand limit:** $\lim_{x\to 2^-} (1\cdot x + 1) = 2 + 1 = 3$.
- **Right-hand limit:** $\lim_{x\to 2^+} (x^2 - 1) = 4 - 1 = 3$.
- **Function value:** $f(2) = 2^2 - 1 = 3$.

Since all three quantities equal $3$, the function $f(x)$ is continuous at $x = 2$.

---

### Final Result
$$
a = 1
$$