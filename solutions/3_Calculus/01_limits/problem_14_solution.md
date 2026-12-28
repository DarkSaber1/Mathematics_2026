## Exercise 14. A $0/0$ Limit with Trigonometry

### Problem Definition
Compute

$$
\lim_{x\to 0}\frac{1-\cos x}{x^2}.
$$

Justify the result without using l'Hôpital's rule, using a trigonometric identity and the fundamental limit.

---

### Detailed Mathematical Solution

#### Step 1: Identify the Indeterminate Form
Direct substitution of $x = 0$ gives:

$$
\frac{1 - \cos 0}{0^2} = \frac{1 - 1}{0} = \frac{0}{0}.
$$

This is an indeterminate form, so we must rewrite the expression using a trigonometric identity before evaluating the limit.

#### Step 2: Apply the Half-Angle Trigonometric Identity
Recall the double-angle identity for cosine:

$$
\cos(2\theta) = 1 - 2\sin^2\theta \implies 1 - \cos(2\theta) = 2\sin^2\theta.
$$

Setting $2\theta = x$ (so $\theta = \frac{x}{2}$), we obtain the half-angle identity:

$$
1 - \cos x = 2\sin^2\left(\frac{x}{2}\right).
$$

#### Step 3: Substitute into the Limit and Rearrange
Substitute $1 - \cos x = 2\sin^2\left(\frac{x}{2}\right)$ into the limit:

$$
\lim_{x\to 0}\frac{1-\cos x}{x^2} = \lim_{x\to 0}\frac{2\sin^2\left(\frac{x}{2}\right)}{x^2} = 2\lim_{x\to 0}\left(\frac{\sin(x/2)}{x}\right)^2.
$$

To match the denominator to the argument $\frac{x}{2}$ inside the sine function, rewrite $x = 2 \cdot \frac{x}{2}$:

$$
2\lim_{x\to 0}\left(\frac{1}{2}\cdot\frac{\sin(x/2)}{x/2}\right)^2 = 2\cdot\frac{1}{4}\lim_{x\to 0}\left(\frac{\sin(x/2)}{x/2}\right)^2 = \frac{1}{2}\left(\lim_{x\to 0}\frac{\sin(x/2)}{x/2}\right)^2.
$$

#### Step 4: Apply the Fundamental Trigonometric Limit
Let $u = \frac{x}{2}$. As $x \to 0$, we also have $u \to 0$. Using the fundamental limit $\lim_{u\to 0}\frac{\sin u}{u} = 1$:

$$
\frac{1}{2}\left(\lim_{u\to 0}\frac{\sin u}{u}\right)^2 = \frac{1}{2}(1)^2 = \frac{1}{2}.
$$

---

### Final Result
$$
\lim_{x\to 0}\frac{1-\cos x}{x^2} = \frac{1}{2}
$$