# Checkpoint Algorithms

This workspace contains two algorithm exercises:

## Problem 1: Sum of Distinct Elements

This algorithm takes two arrays, treats them like sets, and computes the sum of all values that appear in only one of the two arrays.

It works in two passes:

- It checks each value in the first array and adds it to the sum only if it does not appear in the second array.
- It then checks each value in the second array and adds it only if it does not appear in the first array.

The final result is the total of all non-shared elements.

## Problem 2: Check Orthogonal Pairs

This algorithm reads several pairs of vectors and determines whether each pair is orthogonal.

For each pair:

- It reads the vector dimension.
- It reads the elements of the two vectors.
- It computes the dot product of the vectors.
- If the dot product is `0`, the vectors are orthogonal; otherwise, they are not.

In short, the first problem focuses on comparing array values and summing the unique ones, while the second focuses on vector math and orthogonality.
