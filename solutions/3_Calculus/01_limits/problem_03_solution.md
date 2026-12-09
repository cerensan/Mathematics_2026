## Exercise 3. A Square Root and Removing an Indeterminate Form

Compute the following limit. Use the conjugate expression to remove the indeterminate form and explain why this method works.

$$
\lim_{n\to\infty}
\left(\sqrt{n^2+5n}-n\right).
$$

### Solution

Direct substitution gives an indeterminate form of type $\infty-\infty$.

To remove this indeterminate form, we multiply by the conjugate expression:

$$
\lim_{n\to\infty}
\left(\sqrt{n^2+5n}-n\right)
\cdot
\frac{\sqrt{n^2+5n}+n}
{\sqrt{n^2+5n}+n}.
$$

Using the difference of squares:

$$
=
\lim_{n\to\infty}
\frac{n^2+5n-n^2}
{\sqrt{n^2+5n}+n}.
$$

Simplifying the numerator:

$$
=
\lim_{n\to\infty}
\frac{5n}{\sqrt{n^2+5n}+n}.
$$

We factor out $n$ from the square root:

$$
=
\lim_{n\to\infty}
\frac{5n}{n\sqrt{1+\frac{5}{n}}+n}.
$$

Dividing by $n$:

$$
=
\lim_{n\to\infty}
\frac{5}{\sqrt{1+\frac{5}{n}}+1}.
$$

Taking the limit:

$$
\frac{5}{\sqrt{1+0}+1}
=
\frac{5}{2}.
$$

### Final Answer

$$
\boxed{\frac{5}{2}}
$$

### Explanation

The original expression has the indeterminate form $\infty-\infty$. Multiplying by the conjugate transforms the difference of square roots into a difference of squares. This allows us to simplify the expression and calculate the limit without the original indeterminate form.