## Thorough analysis of each of the functions created

***

After generating the data, I defined a series of functions that will be used to implement parts of the algorithm. This will allow me to verify that these different parts work correctly. With subsequent small modifications, I finally merged them into the implementation of the complete algorithm.

### Mutation

Define a mutation function called "mutate" that applies Gaussian mutation: for each gene in an individual's genotype, with a probability of p_mut, the value can be modified by adding a random number drawn from a normal distribution centered at 0 with a standard deviation of 𝜎. The function should take 3 arguments: an individual from the "Individual" class, and the parameters p_mut and sigma.

### Selection

Implement a function that, given an array of fitness values, not necessarily in order, selects one of the fitness values using "fitness-proportionate selection": this means that given the fitness values in ascending order [𝑓0, 𝑓1, ⋯, 𝑓𝑛−1], generate a random number 𝑟∈[0, ∑𝑛−1𝑗=0𝑓𝑗] and choose the index 𝑘 such that:
<img width="127" alt="image" src="https://github.com/elisagranadino/Lab1_PCC_ElisaGranadino/assets/132360096/5880d56f-4af9-40eb-80b6-82c6e02310ab">

This are the steps that the "sel_fitness" function follows:
1. Create a list of