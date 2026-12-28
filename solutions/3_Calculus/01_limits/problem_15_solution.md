## Exercise 15. Observation Versus Proof

### Problem Definition
Choose one sequence and one function from this set. For the sequence, compute several values for increasingly large $n$. For the function, prepare a table of values with arguments approaching the limit point from the left and right. Sketch the behavior of both objects.

Compare the observation with the analytical result and explain why a finite number of calculations or a sketch does not constitute a proof that the limit exists.

---

### Part 1: Sequence Analysis — $a_n = \frac{4n^2 - 3n + 1}{2n^2 + 5n - 7}$ (from Exercise 1)

#### Numerical Table for Increasingly Large $n$

| $n$ | Numerator $4n^2 - 3n + 1$ | Denominator $2n^2 + 5n - 7$ | $a_n$ (approx.) |
| :---: | :---: | :---: | :---: |
| $10$ | $371$ | $243$ | $1.52675$ |
| $50$ | $9{,}851$ | $5{,}243$ | $1.87889$ |
| $100$ | $39{,}701$ | $20{,}493$ | $1.93730$ |
| $1{,}000$ | $3{,}997{,}001$ | $2{,}004{,}993$ | $1.99352$ |
| $10{,}000$ | $399{,}970{,}001$ | $200{,}049{,}993$ | $1.99935$ |

#### Sketch of Behavior
As $n$ increases along the horizontal axis, the discrete points $(n, a_n)$ rise steadily from below and cluster closer and closer to the horizontal line $y = 2$.

```text
  a_n
  2.0 + - - - - - - - - - - - - - * - - * - - - *  (limit y = 2)
      |                     *
  1.8 +               *
      |
  1.5 +         *
      +---------+-----+-----+-----+-----+-----> n
               10    50    100  1,000 10,000
```

#### Comparison with Analytical Result
In Exercise 1, we proved analytically that:

$$\lim_{n\to\infty}\frac{4n^2 - 3n + 1}{2n^2 + 5n - 7} = 2.$$

The numerical values ($1.52675 \to 1.87889 \to 1.93730 \to 1.99352 \to 1.99935$) strongly agree with the exact limit $2$.

---

### Part 2: Function Analysis — $f(x) = \frac{x^2 - 4x + 3}{x - 3}$ as $x \to 3$ (from Exercise 7)

#### Numerical Table Approaching $x = 3$ from Left and Right

| Approach | $x$ | $f(x) = \frac{x^2 - 4x + 3}{x - 3}$ |
| :--- | :---: | :---: |
| From the left ($x \to 3^-$) | $2.9$ | $1.9$ |
| From the left ($x \to 3^-$) | $2.99$ | $1.99$ |
| From the left ($x \to 3^-$) | $2.999$ | $1.999$ |
| **At the limit point** | **$3$** | **Undefined ($\frac{0}{0}$)** |
| From the right ($x \to 3^+$) | $3.001$ | $2.001$ |
| From the right ($x \to 3^+$) | $3.01$ | $2.01$ |
| From the right ($x \to 3^+$) | $3.1$ | $2.1$ |

#### Sketch of Behavior
For all $x \neq 3$, $f(x) = x - 1$, which is a straight line with slope $1$ and $y$-intercept $-1$. At $x = 3$, there is an open circle ("hole") at $(3, 2)$ because $f(3)$ is undefined.

```text
   y
   3 +                  /
     |                /
   2 + - - - - - - - o  (hole at (3, 2))
     |             / |
   1 +           /   |
     |         /     |
   0 +-------/-------+----> x
     0      1        3
```

#### Comparison with Analytical Result
In Exercise 7, factoring and canceling $(x - 3)$ for $x \neq 3$ proved analytically that:

$$
\lim_{x\to 3}\frac{x^2 - 4x + 3}{x - 3} = 2.
$$

Both the left-hand values ($1.9, 1.99, 1.999$) and right-hand values ($2.1, 2.01, 2.001$) converge toward $2$, matching the analytical result.

---

### Why Finite Calculations or a Sketch Do Not Constitute a Proof

1. **Behavior beyond tested values is unknown:** Computing a finite number of terms for a sequence (even up to $n = 10{,}000$) leaves infinitely many values unchecked. A sequence can appear to settle near $2$ for the first million terms and then jump to another value or diverge later.
2. **Microscopic behavior near a point can be hidden:** A table around $x = 3$ only samples isolated points. A function could oscillate wildly, jump, or have a sudden spike between $x = 2.999$ and $x = 3$ that a finite table or hand-drawn sketch completely misses.
3. **Finite precision cannot distinguish close limits:** Numerical tables alone cannot prove whether a sequence approaches exactly $2$ or a nearby value such as $2.00001$.
4. **Role of intuition vs. proof:** Tables and sketches are valuable tools for building intuition, spotting patterns, and double-checking answers. However, a **mathematical proof** must cover *all* sufficiently large $n$ (or *all* $x \neq c$ inside an entire neighborhood of $c$) using algebraic manipulation, limit laws, or the formal $\varepsilon\text{-}N$ / $\varepsilon\text{-}\delta$ definitions.