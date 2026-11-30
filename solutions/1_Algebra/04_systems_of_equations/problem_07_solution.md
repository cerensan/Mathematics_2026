# Exercise 7. Choosing a Method Deliberately

## Question

Do not solve all of the following systems completely. For each situation, choose the method that best uses its structure and justify your choice.

### 1. One system with a triangular coefficient matrix

\[
\begin{cases}
2x-y=3,\\
4y=8.
\end{cases}
\]

### 2. Three systems with the same invertible matrix

Three systems \(Ax=b_i\) with the same invertible matrix \(A\), when \(A^{-1}\) is already known.

### 3. One 3 × 3 system

One \(3 \times 3\) system for which the inverse matrix is not given and the goal is only to find one solution vector.

For case 1, carry out the chosen method completely. For cases 2 and 3, describe the plan and indicate which part of the computation would be reusable or unnecessary.

Do not judge a method by its name alone. Refer to the number of right-hand sides and the structure of the matrix.

## Solution

### 1. Triangular coefficient matrix – Back substitution

The given system is:

\[
\begin{cases}
2x-y=3,\\
4y=8.
\end{cases}
\]

The coefficient matrix is upper triangular. Therefore, back substitution is the best method because we can start with the last equation and find the variables step by step.

First, solve the second equation:

\[
4y=8
\]

\[
y=2
\]

Now substitute \(y=2\) into the first equation:

\[
2x-2=3
\]

\[
2x=5
\]

\[
x=\frac{5}{2}
\]

The final solution is:

\[
\boxed{x=\frac{5}{2},\quad y=2}
\]

### 2. Three systems with the same invertible matrix – Reusing the inverse

We have three systems:

\[
Ax_1=b_1,\quad Ax_2=b_2,\quad Ax_3=b_3
\]

The coefficient matrix \(A\) is the same and its inverse \(A^{-1}\) is already known.

We can find each solution using:

\[
x_1=A^{-1}b_1
\]

\[
x_2=A^{-1}b_2
\]

\[
x_3=A^{-1}b_3
\]

The same inverse matrix can be reused for all three systems. We only need to multiply it by each right-hand side vector.

There is no need to calculate \(A^{-1}\) again. This saves time because the coefficient matrix does not change.

### 3. One 3 × 3 system – Gaussian elimination

In this case, the inverse matrix is not given, and we only need one solution vector.

I would choose Gaussian elimination because it directly finds the solution using row operations on the augmented matrix.

Calculating the inverse matrix first would require extra work. Since we only need one solution vector, finding the inverse is unnecessary.

### Conclusion

The best method depends on the structure of the matrix and the number of right-hand sides.

- Case 1: Back substitution is suitable because the coefficient matrix is upper triangular.
- Case 2: The known inverse matrix can be reused for all three right-hand sides.
- Case 3: Gaussian elimination is more direct because only one solution vector is needed.