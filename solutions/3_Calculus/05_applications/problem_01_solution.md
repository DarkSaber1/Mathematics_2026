## Problem 1. Motion — from Position to Velocity

### Problem Definition
The position of a point is described by

$$
s(t) = t^3 - 6t^2 + 9t + 2, \qquad t \ge 0.
$$

1. Determine the velocity and acceleration.
2. Find the times at which the point stops.
3. Determine on which intervals the point moves in the positive direction of the axis and on which intervals it moves in the negative direction.

---

### Detailed Mathematical Solution

#### 1. Determine the Velocity and Acceleration
The **velocity** $v(t)$ is the first derivative of position with respect to time $t$:

$$
v(t) = s'(t) = \frac{d}{dt}\left(t^3 - 6t^2 + 9t + 2\right) = 3t^2 - 12t + 9.
$$

The **acceleration** $a(t)$ is the first derivative of velocity (the second derivative of position):

$$
a(t) = v'(t) = s''(t) = \frac{d}{dt}\left(3t^2 - 12t + 9\right) = 6t - 12.
$$

---

#### 2. Find the Times at Which the Point Stops
The point stops momentarily when its velocity is zero, $v(t) = 0$:

$$
3t^2 - 12t + 9 = 0.
$$

Factor out $3$ and then factor the quadratic:

$$
3(t^2 - 4t + 3) = 0
$$

$$
3(t - 1)(t - 3) = 0 \implies t = 1 \quad \text{or} \quad t = 3.
$$

Both values satisfy the domain condition $t \ge 0$. Therefore, the point stops at **$t = 1$** and **$t = 3$**.

---

#### 3. Direction of Motion (Sign Analysis of $v(t)$)
The sign of $v(t) = 3(t - 1)(t - 3)$ determines the direction of motion on $[0, \infty)$:

- **When $v(t) > 0$:** the point moves in the **positive** direction.
- **When $v(t) < 0$:** the point moves in the **negative** direction.

Since $v(t)$ is an upward-opening parabola with roots at $t = 1$ and $t = 3$:

| Time Interval / Point | Sign of $t - 1$ | Sign of $t - 3$ | Sign of $v(t)$ | Motion |
| :--- | :---: | :---: | :---: | :--- |
| $[0, 1)$ | Negative ($-$) | Negative ($-$) | **Positive ($+$)** | Positive direction |
| $t = 1$ | $0$ | Negative ($-$) | **$0$** | Momentarily stops |
| $(1, 3)$ | Positive ($+$) | Negative ($-$) | **Negative ($-$)** | Negative direction |
| $t = 3$ | Positive ($+$) | $0$ | **$0$** | Momentarily stops |
| $(3, \infty)$ | Positive ($+$) | Positive ($+$) | **Positive ($+$)** | Positive direction |

---

### Final Results

- **Velocity:** $v(t) = 3t^2 - 12t + 9$
- **Acceleration:** $a(t) = 6t - 12$
- **Stopping times:** $t = 1$ and $t = 3$
- **Moving in the positive direction:** $[0, 1)$ and $(3, \infty)$
- **Moving in the negative direction:** $(1, 3)$