## Problem 3. Recognizing Basic Antiderivatives

### Problem Definition
Compute

$$
\int\left(2e^x + 3\cos x - 4\sin x\right)\,dx.
$$

Match each term with a known derivative and verify the entire result with one differentiation.

---

### Detailed Mathematical Solution

#### Step 1: Match Each Term with a Known Derivative
Use the linearity of the integral to consider each term separately and recall the corresponding differentiation rule:

1. **Exponential term ($2e^x$):** We know that $\frac{d}{dx}(e^x) = e^x$, so an antiderivative of $e^x$ is $e^x$.
2. **Cosine term ($3\cos x$):** We know that $\frac{d}{dx}(\sin x) = \cos x$, so an antiderivative of $\cos x$ is $\sin x$.
3. **Sine term ($-4\sin x$):** We know that $\frac{d}{dx}(\cos x) = -\sin x$, so an antiderivative of $-\sin x$ is $+\cos x$.

---

#### Step 2: Compute the Integral
Apply the constant multiple rule and combine the antiderivatives with the constant of integration $C \in \mathbb{R}$:

$$
\int\left(2e^x + 3\cos x - 4\sin x\right)\,dx = 2\int e^x\,dx + 3\int \cos x\,dx - 4\int \sin x\,dx
$$

$$
= 2e^x + 3\sin x + 4\cos x + C.
$$

---

#### Step 3: Verify by One Differentiation
Differentiate the entire result with respect to $x$:

$$
\frac{d}{dx}\left(2e^x + 3\sin x + 4\cos x + C\right) = 2e^x + 3\cos x + 4(-\sin x) + 0
$$

$$
= 2e^x + 3\cos x - 4\sin x.
$$

Since this matches the original integrand exactly, the result is verified.

---

### Final Result

$$
\int\left(2e^x + 3\cos x - 4\sin x\right)\,dx = 2e^x + 3\sin x + 4\cos x + C
$$