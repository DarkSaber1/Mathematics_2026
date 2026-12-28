## Problem 15. Find the Error in the Monotonicity Analysis

### Problem Definition
For the function

$$
f(x) = x^3 - 3x
$$

the derivative was correctly computed as

$$
f'(x) = 3(x - 1)(x + 1).
$$

However, a student wrote the following conclusion:

> The derivative is positive between its zeros and negative outside them. Therefore, the function is decreasing on $(-\infty, -1) \cup (1, \infty)$, increasing on $(-1, 1)$, has a local minimum at $x = -1$, and a local maximum at $x = 1$.

1. Without differentiating again, explain why merely identifying the zeros of the derivative does not justify the stated sign chart, and find the error in the student's reasoning.
2. Construct the correct sign chart for $f'(x)$.
3. Give the correct intervals of monotonicity and the character of the extrema.
4. In each of the three intervals, choose one simple test point and show that the sign of the derivative confirms your classification.

---

### Detailed Mathematical Solution

#### 1. Why Merely Identifying Zeros Is Not Enough (Finding the Error)
The zeros $x = -1$ and $x = 1$ only tell us **where** $f'(x)$ equals zero (and where it *might* change sign); they do **not** determine whether $f'(x)$ is positive or negative in each interval.

**The student's error:** The student assumed that the quadratic $f'(x) = 3(x - 1)(x + 1)$ is positive between its roots and negative outside them—which is only true for a **downward-opening** parabola (negative leading coefficient). However, expanding $f'(x)$ gives:

$$
f'(x) = 3x^2 - 3,
$$

whose leading coefficient is **$+3 > 0$**. Therefore, $f'(x)$ is an **upward-opening** parabola: it is **positive outside** its roots and **negative between** them. The student reversed the entire sign chart, which flipped every interval of monotonicity and swapped the local maximum with the local minimum.

---

#### 2. Correct Sign Chart for $f'(x)$
Analyze the signs of each factor of $f'(x) = 3(x - 1)(x + 1)$:

| Interval / Point | Sign of $x + 1$ | Sign of $x - 1$ | Sign of $f'(x) = 3(x - 1)(x + 1)$ | Behavior of $f(x)$ |
| :--- | :---: | :---: | :---: | :--- |
| $(-\infty, -1)$ | Negative ($-$) | Negative ($-$) | **Positive ($+$)** | Strictly increasing |
| $x = -1$ | $0$ | Negative ($-$) | **$0$** | **Local maximum** |
| $(-1, 1)$ | Positive ($+$) | Negative ($-$) | **Negative ($-$)** | Strictly decreasing |
| $x = 1$ | Positive ($+$) | $0$ | **$0$** | **Local minimum** |
| $(1, \infty)$ | Positive ($+$) | Positive ($+$) | **Positive ($+$)** | Strictly increasing |

---

#### 3. Correct Intervals of Monotonicity and Extrema
- **Strictly increasing on:** $(-\infty, -1)$ and $(1, \infty)$
- **Strictly decreasing on:** $(-1, 1)$
- **Local maximum:** At $x = -1$, where $f(-1) = (-1)^3 - 3(-1) = -1 + 3 = 2 \implies$ **$(-1, 2)$**
- **Local minimum:** At $x = 1$, where $f(1) = 1^3 - 3(1) = 1 - 3 = -2 \implies$ **$(1, -2)$**

---

#### 4. Verification Using Test Points
Choose one simple test point in each of the three open intervals and evaluate $f'(x) = 3(x - 1)(x + 1)$:

1. **Interval $(-\infty, -1)$ — test $x = -2$:**

$$
f'(-2) = 3(-2 - 1)(-2 + 1) = 3(-3)(-1) = 9 > 0.
$$

   Since $f'(-2) > 0$, $f(x)$ is **strictly increasing** on $(-\infty, -1)$.

2. **Interval $(-1, 1)$ — test $x = 0$:**

$$
f'(0) = 3(0 - 1)(0 + 1) = 3(-1)(1) = -3 < 0.
$$

   Since $f'(0) < 0$, $f(x)$ is **strictly decreasing** on $(-1, 1)$.

3. **Interval $(1, \infty)$ — test $x = 2$:**

$$
f'(2) = 3(2 - 1)(2 + 1) = 3(1)(3) = 9 > 0.
$$

   Since $f'(2) > 0$, $f(x)$ is **strictly increasing** on $(1, \infty)$.

These signs confirm that $f$ switches from increasing to decreasing at $x = -1$ (local maximum) and from decreasing to increasing at $x = 1$ (local minimum).

---

### Final Results

- **Error:** The student reversed the sign chart, treating an upward-opening parabola (leading coefficient $+3 > 0$) as if it opened downward.
- **Increasing:** $(-\infty, -1)$ and $(1, \infty)$
- **Decreasing:** $(-1, 1)$
- **Extrema:** Local maximum at $(-1, 2)$; local minimum at $(1, -2)$
- **Test points:** $f'(-2) = 9 > 0$, $f'(0) = -3 < 0$, $f'(2) = 9 > 0$