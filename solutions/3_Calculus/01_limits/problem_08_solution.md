## Exercise 8. A Square Root in a Function Limit

Compute the following limit by rationalizing the numerator. Compare this method with the conjugate method used in Exercise 3, which involved a sequence limit.

$$
\lim_{x\to 4}
\frac{\sqrt{x}-2}{x-4}.
$$

### Solution

Direct substitution gives

$$
\frac{\sqrt{4}-2}{4-4}
=
\frac{0}{0}.
$$

This is an indeterminate form.

We multiply the numerator and denominator by the conjugate expression:

$$
=
\lim_{x\to 4}
\frac{\sqrt{x}-2}{x-4}
\cdot
\frac{\sqrt{x}+2}{\sqrt{x}+2}.
$$

Using the difference of squares:

$$
=
\lim_{x\to 4}
\frac{x-4}{(x-4)(\sqrt{x}+2)}.
$$

For $x\neq 4$, we cancel the common factor:

$$
=
\lim_{x\to 4}
\frac{1}{\sqrt{x}+2}.
$$

Substituting $x=4$:

$$
=
\frac{1}{2+2}
=
\frac{1}{4}.
$$

### Final Answer

$$
\boxed{\frac{1}{4}}
$$

### Explanation

Multiplying by the conjugate transforms the difference of square roots into a difference of squares. This removes the indeterminate form and allows us to simplify the expression.

The same technique was used in Exercise 3. The difference is that Exercise 3 involved a sequence limit with the variable $n$, while this exercise involves a function limit with the real variable $x$. In both cases, rationalizing with the conjugate makes the expression easier to evaluate.