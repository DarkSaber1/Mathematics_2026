## Problem 13. A Multi-Layer Composition

### Problem Definition
For

$$
f(x) = e^{\sin(x^2)}
$$

compute the derivative. First write the layers

$$
x \longrightarrow x^2 \longrightarrow \sin(x^2) \longrightarrow e^{\sin(x^2)}
$$

and explain why differentiation moves through them in the reverse order.

---

### Detailed Mathematical Solution

#### Step 1: Identify the Layers
The composition builds $f(x)$ from the inside out:

$$
x \xrightarrow{\quad u = x^2 \quad} x^2 \xrightarrow{\quad v = \sin u \quad} \sin(x^2) \xrightarrow{\quad f = e^v \quad} e^{\sin(x^2)}
$$

- **Innermost layer:** $u(x) = x^2 \implies \frac{du}{dx} = 2x$
- **Middle layer:** $v(u) = \sin u \implies \frac{dv}{du} = \cos u$
- **Outermost layer:** $f(v) = e^v \implies \frac{df}{dv} = e^v$

---

#### Step 2: Why Differentiation Moves in the Reverse Order
By the **Chain Rule**, the total rate of change of $f$ with respect to $x$ is the product of the rates of change of each layer:

$$
\frac{df}{dx} = \frac{df}{dv} \cdot \frac{dv}{du} \cdot \frac{du}{dx}.
$$

When we evaluate $f(x)$, we start with $x$, then square it, then take the sine, and finally exponentiate. When we **differentiate**, we must peel off the layers from the **outside in** (reverse order):
- First, differentiate the outermost operation ($e^v$) while keeping everything inside ($\sin(x^2)$) unchanged.
- Next, multiply by the derivative of the middle operation ($\sin u$) while keeping $x^2$ unchanged.
- Finally, multiply by the derivative of the innermost operation ($x^2$).

---

#### Step 3: Compute the Derivative
Applying the Chain Rule from the outside in:

$$
f'(x) = e^{\sin(x^2)} \cdot \cos(x^2) \cdot 2x.
$$

Reordering the factors into standard form:

$$
f'(x) = 2x\cos(x^2)\,e^{\sin(x^2)}.
$$

---

### Final Result

$$
f'(x) = 2x\cos(x^2)\,e^{\sin(x^2)}
$$