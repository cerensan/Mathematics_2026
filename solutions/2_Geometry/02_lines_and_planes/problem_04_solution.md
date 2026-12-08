# Exercise 4. Plane Through Three Points

## Question

Find the equation of the plane through:

$$
A=(1,0,0),\quad B=(0,1,0),\quad C=(0,0,1)
$$

First construct two vectors lying in the plane, and then use the cross product.

Check the resulting equation on all three points.

## Solution

### 1. Constructing two vectors in the plane

First, calculate AB:

$$
\begin{aligned}
\overrightarrow{AB}
&=B-A\\
&=(-1,1,0)
\end{aligned}
$$

Now calculate AC:

$$
\begin{aligned}
\overrightarrow{AC}
&=C-A\\
&=(-1,0,1)
\end{aligned}
$$

Therefore:

$$
\boxed{\overrightarrow{AB}=(-1,1,0)}
$$

$$
\boxed{\overrightarrow{AC}=(-1,0,1)}
$$

### 2. Finding the normal vector

We calculate the cross product:

$$
\begin{aligned}
n&=\overrightarrow{AB}\times\overrightarrow{AC}\\
&=
\begin{vmatrix}
i&j&k\\
-1&1&0\\
-1&0&1
\end{vmatrix}\\
&=(1,1,1)
\end{aligned}
$$

Therefore:

$$
\boxed{n=(1,1,1)}
$$

### 3. Finding the plane equation

Using point A = (1, 0, 0) and the normal vector:

$$
1(x-1)+1(y-0)+1(z-0)=0
$$

$$
\boxed{x+y+z-1=0}
$$

### 4. Checking all three points

For A = (1, 0, 0):

$$
1+0+0-1=0
$$

For B = (0, 1, 0):

$$
0+1+0-1=0
$$

For C = (0, 0, 1):

$$
0+0+1-1=0
$$

All three points satisfy the equation.

Therefore, the final plane equation is:

$$
\boxed{x+y+z=1}
$$