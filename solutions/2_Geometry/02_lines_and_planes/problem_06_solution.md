# Exercise 6. Angle Between Planes

## Question

Given:

$$
\Pi_1:x+y+z=1
$$

$$
\Pi_2:x-y=2
$$

First use the normal vectors to decide whether the planes are parallel. If not, compute the angle between them and explain why the normal vectors alone are enough for this calculation.

## Solution

### 1. Finding the normal vectors

From the plane equations, the normal vectors are:

$$
n_1=(1,1,1)
$$

$$
n_2=(1,-1,0)
$$

### 2. Checking whether the planes are parallel

Two planes are parallel if their normal vectors are scalar multiples of each other.

Here, the vectors are not scalar multiples.

Therefore, the planes are not parallel.

### 3. Computing the angle

We use the formula:

$$
\cos\theta=
\frac{|n_1\cdot n_2|}
{|n_1||n_2|}
$$

First, calculate the dot product:

$$
n_1\cdot n_2=1(1)+1(-1)+1(0)
$$

$$
=1-1+0=0
$$

Now calculate their lengths:

$$
|n_1|=\sqrt{1+1+1}=\sqrt3
$$

$$
|n_2|=\sqrt{1+1}=\sqrt2
$$

Substitute:

$$
\cos\theta=\frac{0}{\sqrt3\sqrt2}=0
$$

Therefore:

$$
\boxed{\theta=90^\circ}
$$

### 4. Explaining the role of normal vectors

The normal vector determines the orientation of a plane.

The angle between two planes can be found using the angle between their normal vectors. We do not need to construct the intersection line.

Since the normal vectors are perpendicular, the two planes are also perpendicular.