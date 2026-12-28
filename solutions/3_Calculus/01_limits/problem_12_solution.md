## Exercise 12. Exponential Function Limit

### Problem Definition
Compute

$$
\lim_{x\to 0}(1+3x)^{1/x}.
$$

Connect the result with the limit from Exercise 5 and show the appropriate transformation.

---

### Detailed Mathematical Solution

#### Step 1: Identify the Indeterminate Form and the Classical Pattern
As $x \to 0$:
- The base $1 + 3x \to 1$.
- The exponent $\frac{1}{x} \to \pm\infty$.

This gives the indeterminate form $1^\infty$. Recall the classical limit from Exercise 5, written in its continuous form (substituting $u = \frac{1}{n}$, so $u \to 0$ as $n \to \infty$):

$$
\lim_{u\to 0}(1+u)^{1/u} = e.
$$

#### Step 2: Apply a Substitution
Let $u = 3x$. Then:
- $x = \frac{u}{3}$, so $\frac{1}{x} = \frac{3}{u}$.
- As $x \to 0$, we also have $u \to 0$.

Substitute these into the original limit:

$$
\lim_{x\to 0}(1+3x)^{1/x} = \lim_{u\to 0}(1+u)^{3/u}.
$$

#### Step 3: Rewrite Using Exponent Rules
Use the power-of-a-power property $a^{m\cdot n} = (a^m)^n$ to isolate the classical pattern $(1+u)^{1/u}$:

$$
\lim_{u\to 0}(1+u)^{3/u} = \lim_{u\to 0}\left[(1+u)^{1/u}\right]^3.
$$

#### Step 4: Evaluate the Limit
Because the function $t \mapsto t^3$ is continuous everywhere, we can pass the limit inside the cube:

$$
\left[\lim_{u\to 0}(1+u)^{1/u}\right]^3 = e^3.
$$

---

### Connection to Exercise 5
In Exercise 5, we studied the discrete limit:

$$
\lim_{n\to\infty}\left(1+\frac{1}{n}\right)^n = e.
$$

If we replace $n$ by a continuous variable $t$ and let $u = \frac{1}{t}$, the expression becomes $(1+u)^{1/u}$ as $u \to 0$. In this exercise, the inner term is $3x$ instead of $x$, so the substitution $u = 3x$ matches the exponent to the base ($\frac{1}{3x}$) and brings out an extra outer exponent of $3$, yielding $e^3$.

---

### Final Result
$$
\lim_{x\to 0}(1+3x)^{1/x} = e^3
$$