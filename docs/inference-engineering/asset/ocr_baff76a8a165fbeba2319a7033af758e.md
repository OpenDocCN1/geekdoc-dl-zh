To calculate the total compute, sum the second column:

```
# Total compute in floating point operations
= ((2*d)*(N*N)) +
  (3*(N*N)) +
  ((2*N)*(N*d))
= 4(N^2)d + 3N^2 ops
```

**Figure 2.17:** The total compute for the kernel is the sum of operations across the three steps.

To calculate the arithmetic intensity, compare the work (total compute) to the memory traffic:

```
# Arithmetic intensity
= 4(N^2)d + 3N^2 ops / 8N^2 + 8Nd bytes
= 62 ops:byte
```

**Figure 2.18:** The arithmetic intensity of a kernel is the total work (number of compute operations) divided by the memory movement

For this example, the arithmetic intensity of 62 is much lower than the H100 GPU's ops:byte ratio of 295. The exact numbers vary by model, sequence length, and hardware, but this example illustrates the general principle that decode is memory bound.

Calculating arithmetic intensity like this is an academic exercise, not a routine task for inference engineers. But seeing it once is useful for building intuition.