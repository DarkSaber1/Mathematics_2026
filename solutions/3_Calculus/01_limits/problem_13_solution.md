## Exercise 13. Fundamental Trigonometric Limit

### Problem Definition
Using

$$
\lim_{x\to 0}\frac{\sin x}{x} = 1,
$$

compute

$$
\lim_{x\to 0}\frac{\sin 5x}{x},\qquad \lim_{x\to 0}\frac{\sin 2x}{\sin 3x}.
$$

In each case, show how you reduce the expression to the fundamental limit.

---

### Detailed Mathematical Solution

#### Part 1: Compute $\lim_{x\to 0}\frac{\sin 5x}{x}$

##### Step 1: Identify the Indeterminate Form
Direct substitution of $x = 0$ gives $\frac{\sin 0}{0} = \frac{0}{0}$, which is an indeterminate form.

##### Step 2: Match the Denominator to the Argument of Sine
To use the fundamental limit $\lim_{u\to 0}\frac{\sin u}{u} = 1$, the denominator must match the expression inside the sine function ($5x$). Multiply and divide by $5$:

$$
\lim_{x\to 0}\frac{\sin 5x}{x} = \lim_{x\to 0}\left(5 \cdot \frac{\sin 5x}{5x}\right) = 5 \cdot \lim_{x\to 0}\frac{\sin 5x}{5x}.
$$

##### Step 3: Apply Substitution and Evaluate
Let $u = 5x$. As $x \to 0$, we also have $u \to 0$. Therefore:

$$
5 \cdot \lim_{u\to 0}\frac{\sin u}{u} = 5 \cdot 1 = 5.
$$

---

#### Part 2: Compute $\lim_{x\to 0}\frac{\sin 2x}{\sin 3x}$

##### Step 1: Identify the Indeterminate Form
Direct substitution of $x = 0$ gives $\frac{\sin 0}{\sin 0} = \frac{0}{0}$.

##### Step 2: Divide Numerator and Denominator by $x$ (and Match Arguments)
For $x \neq 0$, divide both the numerator and the denominator by $x$:

$$
\lim_{x\to 0}\frac{\sin 2x}{\sin 3x} = \lim_{x\to 0}\frac{\frac{\sin 2x}{x}}{\frac{\sin 3x}{x}}.
$$

Now match each denominator to the argument inside its corresponding sine function by multiplying and dividing the numerator by $2$ and the denominator by $3$:

$$
\lim_{x\to 0}\frac{2 \cdot \frac{\sin 2x}{2x}}{3 \cdot \frac{\sin 3x}{3x}} = \frac{2 \cdot \lim_{x\to 0}\frac{\sin 2x}{2x}}{3 \cdot \lim_{x\to 0}\frac{\sin 3x}{3x}}.
$$

##### Step 3: Apply Substitution and Evaluate
Using $u = 2x \to 0$ in the numerator and $v = 3x \to 0$ in the denominator, both limits reduce to the fundamental limit $1$:

$$
\frac{2 \cdot \lim_{u\to 0}\frac{\sin u}{u}}{3 \cdot \lim_{v\to 0}\frac{\sin v}{v}} = \frac{2 \cdot 1}{3 \cdot 1} = \frac{2}{3}.
$$

---

### Final Results
- $\lim_{x\to 0}\frac{\sin 5x}{x} = 5$
- $\lim_{x\to 0}\frac{\sin 2x}{\sin 3x} = \frac{2}{3}$