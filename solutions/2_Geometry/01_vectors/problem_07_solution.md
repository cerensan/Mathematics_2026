# Exercise 7. Linear Dependence Without Heavy Computation

## Question

Given:

$$
u=(1,2,3),\quad
v=(2,4,6),\quad
w=(0,1,1)
$$

Identify a specific relation between u and v, decide whether the three vectors can be linearly independent, and explain why no long calculation is needed.

## Solution

### 1. Finding the relation between u and v

Compare the components of the two vectors:

$$
u=(1,2,3)
$$

$$
v=(2,4,6)
$$

We can see that every component of v is twice the corresponding component of u.

Therefore:

$$
\boxed{v=2u}
$$

This means that the vectors are scalar multiples of each other.

### 2. Checking linear independence

The three vectors cannot be linearly independent because u and v are already linearly dependent.

We can show this using the relation:

$$
2u-v+0w=0
$$

The coefficients are not all zero, so this is a non-trivial linear relation.

Therefore, the three vectors are linearly dependent.

### 3. Why no long calculation is needed

There is no need to calculate a determinant or use a longer method.

We can see directly that v is twice u. Since one vector is a scalar multiple of another, the set of three vectors is automatically linearly dependent.

### Conclusion

The relation between the first two vectors is:

$$
\boxed{v=2u}
$$

Therefore, the three vectors are linearly dependent and cannot be linearly independent.