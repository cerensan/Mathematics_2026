# Exercise 10. Triangle Area from Vectors

## Question

The points A = (0, 0, 0), B = (2, 1, 0), and C = (1, 3, 2) form a triangle.

1. Construct AB and AC.
2. Compute the area of the parallelogram using the cross product.
3. Find the area of the triangle.
4. Explain why the triangle area is one half of the parallelogram area.

## Solution

### 1. Constructing the vectors AB and AC

To find the vectors, subtract the coordinates of A from B and C.

$$
\overrightarrow{AB}=B-A
$$

$$
=(2-0,1-0,0-0)
$$

$$
\boxed{\overrightarrow{AB}=(2,1,0)}
$$

Similarly:

$$
\overrightarrow{AC}=C-A
$$

$$
=(1-0,3-0,2-0)
$$

$$
\boxed{\overrightarrow{AC}=(1,3,2)}
$$

### 2. Computing the cross product

The cross product is:

$$
\overrightarrow{AB}\times\overrightarrow{AC}
=
\begin{vmatrix}
i&j&k\\
2&1&0\\
1&3&2
\end{vmatrix}
$$

$$
=(2,-4,5)
$$

The length of this vector is:

$$
|(2,-4,5)|=\sqrt{2^2+(-4)^2+5^2}
$$

$$
=\sqrt{4+16+25}
$$

$$
=\sqrt{45}=3\sqrt5
$$

Therefore, the area of the parallelogram is:

$$
\boxed{A_p=3\sqrt5}
$$

### 3. Computing the area of the triangle

The area of a triangle is half the area of the parallelogram formed by the same two vectors.

$$
A_t=\frac12 A_p
$$

$$
A_t=\frac12(3\sqrt5)
$$

$$
\boxed{A_t=\frac{3\sqrt5}{2}}
$$

### 4. Explaining the factor 1/2

The parallelogram can be divided into two equal triangles by drawing a diagonal.

Both triangles have the same area because they have equal bases and heights.

Therefore, the area of one triangle is half the area of the parallelogram.

This is why we multiply the cross product length by 1/2 when calculating the triangle area.