# EXP 1: Mean and variance of a discrete distribution

**Date:** 21/10/2026

## Aim

To find mean and variance of arrival of objects from the feeder using probability distribution

## Software Required

Python and Visual components tool

## Theory

The expectation or the mean of a discrete random variable is a weighted average of all possible values of the random variable. The weights are the probabilities associated with the corresponding values. It is calculated as,

$$
E(X) = \mu = \sum_i x_i p_i, \quad i = 1, 2, \dots, n
$$

$$
E(X) = x_1 p_1 + x_2 p_2 + \dots + x_n p_n
$$

The variance of a random variable shows the variability or the scatterings of the random variables. It shows the distance of a random variable from its mean. It is calculated as

$$
\sigma_x^2 = \text{Var}(X) = \sum_i (x_i - \mu)^2 p(x_i) = E(X - \mu)^2 \quad \text{or,} \quad \text{Var}(X) = E(X^2) - [E(X)]^2
$$

$$
E(X^2) = \sum_i x_i^2 p(x_i), \quad \text{and} \quad [E(X)]^2 = \left[\sum_i x_i p(x_i)\right]^2 = \mu^2
$$

## Procedure

1. Construct frequency distribution for the data
2. Find the probability distribution from frequency distribution.
3. Calculate mean using

   $$
   E(X) = \mu = \sum_i x_i p_i, \quad i = 1, 2, \dots, n
   $$

4. Find

   $$
   E(X^2) = \sum_i x_i^2 p(x_i)
   $$

5. Calculate variance using

   $$
   \text{Var}(X) = E(X^2) - [E(X)]^2
   $$

## Program

**Name:** 

**Register Number:** 

```python
import numpy as np
L=[int(i) for i in input().split()]
N=len(L); M=max(L)
x=list();f=list()
for i in range (M+1):
    c = 0
    for j in range(N):
        if L[j]==i:
            c=c+1
    f.append(c)
    x.append(i)
sf=np.sum(f)
p=list()
for i in range(M+1):
    p.append(f[i]/sf)
mean=np.inner(x,p)
EX2=np.inner(np.square(x),p)
var=EX2-mean**2
SD=np.sqrt(var)
print("The Mean arrival rate is %.3f "%mean)
print("The Variance of arrival from feeder is %.3f "%var)
print("The Standard deviation of arrival from feeder is %.3F "%SD)
```

## Output

```text
5 0 1 5 2 3 7 5 3 5 5 7 7 2 3 3 5 3 6 1
The Mean arrival rate is 3.900
The Variance of arrival from feeder is 4.190
The Standard deviation of arrival from feeder is 2.047
```

<!-- Paste output screenshot here if needed -->

## Results

The mean and variance of arrivals of objects from feeder using probability distribution are calculated.
