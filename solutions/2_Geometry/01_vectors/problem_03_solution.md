# Exercise 3. Vector Normalization

## Question

For v = (3, 4), find a unit vector e with the same direction and orientation.

1. Check that |e| = 1.
2. Reconstruct v in the form v = |v|e.
3. Explain what changes during normalization and what remains unchanged.

## Solution

### 1. Finding the length of v

First, calculate the length of the vector:

$$
|v|=\sqrt{3^2+4^2}
$$

$$
=\sqrt{9+16}
$$

$$
|v|=5
$$

### 2. Finding the unit vector

To normalize the vector, divide each component by its length.

$$
e=\frac{v}{|v|}
$$

$$
e=\left(\frac35,\frac45\right)
$$

The unit vector is:

$$
\boxed{e=\left(\frac35,\frac45\right)}
$$

### 3. Checking the length of the unit vector

We check that its length is equal to 1.

$$
|e|=\sqrt{\left(\frac35\right)^2+
\left(\frac45\right)^2}
$$

$$
=\sqrt{\frac9{25}+\frac{16}{25}}
$$

$$
=\sqrt{\frac{25}{25}}=1
$$

Therefore, e is a unit vector.

### 4. Reconstructing the original vector

Using the formula v = |v|e:

$$
v=5\left(\frac35,\frac45\right)
$$

$$
=(3,4)
$$

This gives the original vector.

### 5. What changes and what remains unchanged?

During normalization, the length of the vector changes from 5 to 1.

However, its direction and orientation remain unchanged because we divide both components by the same positive number.

So, normalization changes the length but keeps the vector pointing in the same direction.