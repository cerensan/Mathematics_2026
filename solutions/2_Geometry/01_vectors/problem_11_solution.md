# Exercise 11. Decomposition into Parallel and Perpendicular Components

## Question

Decompose u = (3, 4) into components parallel and perpendicular to v = (1, 2).

Check:

$$
u=u_{\parallel}+u_{\perp}
$$

and

$$
u_{\perp}\cdot v=0
$$

Explain why these are two independent checks of correctness.

## Solution

### 1. Finding the parallel component

The parallel component is the projection of u onto v.

We use the projection formula:

$$
u_{\parallel}=
\frac{u\cdot v}{v\cdot v}v
$$

First, calculate the dot products:

$$
\begin{aligned}
u\cdot v&=3(1)+4(2)\\
&=11
\end{aligned}
$$

$$
\begin{aligned}
v\cdot v&=1^2+2^2\\
&=5
\end{aligned}
$$

Now substitute:

$$
u_{\parallel}=\frac{11}{5}(1,2)
$$

Therefore:

$$
\boxed{
u_{\parallel}=
\left(\frac{11}{5},\frac{22}{5}\right)
}
$$

### 2. Finding the perpendicular component

We subtract the parallel component from the original vector.

$$
u_{\perp}=u-u_{\parallel}
$$

$$
u_{\perp}=(3,4)-\left(\frac{11}{5},\frac{22}{5}\right)
$$

$$
\begin{aligned}
u_{\perp}
&=\left(\frac{15}{5}-\frac{11}{5},
\frac{20}{5}-\frac{22}{5}\right)\\
&=\boxed{\left(\frac45,-\frac25\right)}
\end{aligned}
$$

### 3. Checking the reconstruction

We check whether the two components give back the original vector.

$$
\begin{aligned}
u_{\parallel}+u_{\perp}
&=\left(\frac{11}{5},\frac{22}{5}\right)
+\left(\frac45,-\frac25\right)\\
&=\left(\frac{15}{5},\frac{20}{5}\right)\\
&=\boxed{(3,4)=u}
\end{aligned}
$$

The reconstruction is correct.

### 4. Checking orthogonality

Now we check whether the perpendicular component is perpendicular to v.

$$
\begin{aligned}
u_{\perp}\cdot v
&=\left(\frac45,-\frac25\right)\cdot(1,2)\\
&=\frac45-\frac45\\
&=\boxed{0}
\end{aligned}
$$

Since the dot product is zero, the perpendicular component is perpendicular to v.

### 5. Why are these two independent checks?

The reconstruction check confirms that the parallel and perpendicular components add up to the original vector.

The orthogonality check confirms that the perpendicular component really forms a right angle with v.

These checks are independent because one only checks the sum of the components, while the other checks their geometric relationship.

Both conditions are necessary to confirm that the decomposition is correct.