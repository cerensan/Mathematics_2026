# Exercise 11. Plane Containing a Line and a Point

## Question

Find the equation of the plane containing the line:

$$
(x,y,z)=(1,0,2)+t(1,1,-1)
$$

and the point P = (0, 2, 1).

Check that both the entire line and the given point lie in the plane you obtain.

## Solution

### 1. Finding two direction vectors in the plane

The line passes through:

$$
A=(1,0,2)
$$

Its direction vector is:

$$
v_1=(1,1,-1)
$$

Now construct a second vector using point P:

$$
v_2=P-A
$$

$$
\begin{aligned}
v_2&=(0-1,2-0,1-2)\\
&=\boxed{(-1,2,-1)}
\end{aligned}
$$

These two vectors are not scalar multiples, so they determine a plane.

### 2. Finding the normal vector

We use the cross product:

$$
n=v_1\times v_2
$$

$$
\begin{aligned}
n&=
\begin{vmatrix}
i&j&k\\
1&1&-1\\
-1&2&-1
\end{vmatrix}\\
&=(1,2,3)
\end{aligned}
$$

Therefore:

$$
\boxed{n=(1,2,3)}
$$

### 3. Finding the plane equation

The plane passes through A = (1, 0, 2).

Using the normal vector:

$$
1(x-1)+2(y-0)+3(z-2)=0
$$

Expand:

$$
\begin{aligned}
x-1+2y+3z-6&=0\\
x+2y+3z-7&=0
\end{aligned}
$$

Therefore:

$$
\boxed{x+2y+3z-7=0}
$$

### 4. Checking the entire line

The line is:

$$
x=1+t,\quad y=t,\quad z=2-t
$$

Substitute into the plane equation:

$$
\begin{aligned}
(1+t)+2t+3(2-t)-7
&=1+t+2t+6-3t-7\\
&=0
\end{aligned}
$$

The equation is satisfied for every value of t.

Therefore, the entire line lies in the plane.

### 5. Checking the point P

Substitute P = (0, 2, 1):

$$
\begin{aligned}
0+2(2)+3(1)-7
&=0+4+3-7\\
&=0
\end{aligned}
$$

The point also lies in the plane.

Therefore, the plane contains both the entire line and point P.

$$
\boxed{x+2y+3z-7=0}
$$