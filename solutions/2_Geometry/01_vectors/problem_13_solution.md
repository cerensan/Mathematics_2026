# Exercise 13. Do Four Points Lie in One Plane?

## Question

Given four points:

$$
A=(0,0,0),\quad B=(1,2,0)
$$

$$
C=(0,1,1),\quad D=(2,5,1)
$$

1. Construct the vectors AB and AC.
2. Find the normal vector n = AB × AC.
3. Construct AD and check whether AD · n = 0.
4. Based on this result, decide whether D lies in the plane determined by A, B, and C, and justify the criterion.

## Solution

### 1. Constructing the vectors AB and AC

First, calculate the vector AB:

$$
\begin{aligned}
\overrightarrow{AB}
&=B-A\\
&=(1-0,2-0,0-0)\\
&=\boxed{(1,2,0)}
\end{aligned}
$$

Now calculate AC:

$$
\begin{aligned}
\overrightarrow{AC}
&=C-A\\
&=(0-0,1-0,1-0)\\
&=\boxed{(0,1,1)}
\end{aligned}
$$

### 2. Finding the normal vector

We calculate the cross product of AB and AC.

$$
\begin{aligned}
n&=\overrightarrow{AB}\times\overrightarrow{AC}\\
&=
\begin{vmatrix}
i&j&k\\
1&2&0\\
0&1&1
\end{vmatrix}\\
&=(2,-1,1)
\end{aligned}
$$

Therefore, the normal vector is:

$$
\boxed{n=(2,-1,1)}
$$

### 3. Constructing AD and checking the dot product

First, calculate AD:

$$
\begin{aligned}
\overrightarrow{AD}
&=D-A\\
&=(2-0,5-0,1-0)\\
&=\boxed{(2,5,1)}
\end{aligned}
$$

Now calculate the dot product with the normal vector:

$$
\begin{aligned}
\overrightarrow{AD}\cdot n
&=(2,5,1)\cdot(2,-1,1)\\
&=2(2)+5(-1)+1(1)\\
&=4-5+1\\
&=\boxed{0}
\end{aligned}
$$

### 4. Checking whether the four points are coplanar

The dot product is zero, which means that AD is perpendicular to the normal vector n.

The vectors AB and AC define the plane through A, B, and C. Their cross product gives a normal vector to this plane.

A point D lies in this plane if the vector AD is perpendicular to the normal vector.

Since:

$$
\overrightarrow{AD}\cdot n=0
$$

point D lies in the same plane as A, B, and C.

Therefore:

$$
\boxed{\text{The four points are coplanar.}}
$$

This criterion works because the normal vector is perpendicular to every direction lying in the plane. If AD is also perpendicular to the normal vector, it lies in the plane.