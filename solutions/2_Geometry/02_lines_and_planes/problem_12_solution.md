# Exercise 12. Intersection Line of Two Planes

## Question

Find a parametric equation of the line that is the intersection of:

$$
x+y+z=3
$$

$$
x-y+z=1
$$

Find its direction vector in two ways: from the system of equations and from the cross product of the normal vectors. Compare the results.

## Solution

### 1. Finding the direction vector from the system

We have:

$$
x+y+z=3
$$

$$
x-y+z=1
$$

Subtract the second equation from the first:

$$
\begin{aligned}
2y&=2\\
y&=1
\end{aligned}
$$

Substitute y = 1 into the first equation:

$$
\begin{aligned}
x+1+z&=3\\
x+z&=2
\end{aligned}
$$

Let z = t. Then:

$$
x=2-t
$$

Therefore, the parametric equation is:

$$
\boxed{
\begin{cases}
x=2-t\\
y=1\\
z=t
\end{cases}}
$$

A point on the line is:

$$
A=(2,1,0)
$$

The direction vector is:

$$
\boxed{v_1=(-1,0,1)}
$$

### 2. Finding the direction vector using the cross product

The normal vectors of the planes are:

$$
n_1=(1,1,1)
$$

$$
n_2=(1,-1,1)
$$

The direction vector of the intersection line is perpendicular to both normal vectors.

Therefore, we calculate:

$$
v_2=n_1\times n_2
$$

$$
\begin{aligned}
v_2&=
\begin{vmatrix}
i&j&k\\
1&1&1\\
1&-1&1
\end{vmatrix}\\
&=(2,0,-2)
\end{aligned}
$$

### 3. Comparing the results

The first method gives:

$$
v_1=(-1,0,1)
$$

The second method gives:

$$
v_2=(2,0,-2)
$$

These vectors are scalar multiples:

$$
v_2=-2v_1
$$

Therefore, they describe the same direction.

Both methods give the same intersection line.

The algebraic method uses the system of equations, while the geometric method uses the normal vectors and their cross product.