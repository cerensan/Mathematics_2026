## Exercise 9. One-Sided Limits and an Asymptote

Analyze the left-hand and right-hand limits of the function

$$
f(x)=\frac{1}{x-2}
$$

as $x\to 2$. Determine whether the two-sided limit exists, interpret the one-sided limits, and identify the vertical asymptote. Draw the graph showing both branches and the vertical asymptote.

### Solution

**1. Left-hand limit:**

When $x$ approaches $2$ from the left, $x-2$ is a small negative number.

Therefore,

$$
\lim_{x\to 2^-}\frac{1}{x-2}=-\infty.
$$

**2. Right-hand limit:**

When $x$ approaches $2$ from the right, $x-2$ is a small positive number.

Therefore,

$$
\lim_{x\to 2^+}\frac{1}{x-2}=+\infty.
$$

**3. Two-sided limit:**

Since the left-hand and right-hand limits are different, the two-sided limit does not exist.

$$
\boxed{\lim_{x\to 2}\frac{1}{x-2}
\text{ does not exist.}}
$$

**4. Vertical asymptote:**

The function has a vertical asymptote at

$$
\boxed{x=2}.
$$

### Final Answer

$$
\lim_{x\to 2^-}f(x)=-\infty,
\qquad
\lim_{x\to 2^+}f(x)=+\infty.
$$

The two-sided limit does not exist, and the vertical asymptote is $x=2$.

### Explanation

As $x$ approaches $2$ from the left, the function decreases without bound. As $x$ approaches $2$ from the right, it increases without bound. Therefore, the graph has two separate branches on opposite sides of the vertical asymptote. The graph illustrates why the two-sided limit does not exist.


### Graph of the Function

Function: $f(x)=\frac{1}{x-2}$

```text
                         y
                         ↑
                         |       ⋮  ****
                         |       ⋮      ****
                         |       ⋮          ***
                         |       ⋮             **
-------------------------+-------⋮----------------→ x
                         |       ⋮
                         |       ⋮
                         |       ⋮
                         |       ⋮
                         |     **⋮
                         |   **  ⋮
                         | **    ⋮
                         |*      ⋮
                                 x=2
```

- Blue curve: $f(x)=\frac{1}{x-2}$
- Vertical asymptote: $x=2$
- Horizontal asymptote: $y=0$
- Left-hand limit: $-\infty$
- Right-hand limit: $+\infty$
```