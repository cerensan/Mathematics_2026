# Exercise 7. A Line Relative to a Plane

## Question

For the line:

$$
L:(x,y,z)=(1,1,0)+t(1,-1,0)
$$

and the plane:

$$
\Pi:x+y+z=2
$$

Determine whether the line intersects the plane at one point, is parallel to it, or lies in it.

Explain the role of the dot product of the direction vector and the normal vector.

## Solution

### 1. Finding the direction and normal vectors

The direction vector of the line is:

$$
v=(1,-1,0)
$$

The normal vector of the plane is:

$$
n=(1,1,1)
$$

### 2. Calculating the dot product

We calculate:

$$
v\cdot n=1(1)+(-1)(1)+0(1)
$$

$$
=1-1+0
$$

$$
\boxed{v\cdot n=0}
$$

Since the dot product is zero, the direction vector is parallel to the plane.

Therefore, the line either lies in the plane or is parallel without belonging to it.

### 3. Checking the point on the line

The line starts at:

$$
P=(1,1,0)
$$

Substitute this point into the plane equation:

$$
1+1+0=2
$$

The point satisfies the plane equation.

Therefore, the line lies in the plane.

$$
\boxed{\text{The line is contained in the plane.}}
$$

### 4. Explaining the dot product

The dot product tells us the relationship between the line's direction and the plane's normal vector.

If the dot product is zero, the line is parallel to the plane. We then check one point to decide whether the line is contained in the plane or is separate from it.