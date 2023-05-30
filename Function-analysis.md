## Thorough analysis of each of the functions created

After generating the data, I defined a series of functions that will be used to implement parts of the algorithm. This will allow me to verify that these different parts work correctly. With subsequent small modifications, I finally merged them into the implementation of the complete algorithm.


### Mutation

***

Define a mutation function called "mutate" that applies Gaussian mutation: for each gene in an individual's genotype, with a probability of p_mut, the value can be modified by adding a random number drawn from a normal distribution centered at 0 with a standard deviation of 𝜎. The function should take 3 arguments: an individual from the "Individual" class, and the parameters p_mut and sigma.


### Fitness Selection

***

Implement a function that, given an array of fitness values, not necessarily in order, selects one of the fitness values using "fitness-proportionate selection": this means that given the fitness values in ascending order [𝑓0, 𝑓1, ⋯, 𝑓𝑛−1], generate a random number 𝑟∈[0, ∑𝑛−1𝑗=0𝑓𝑗] and choose the index 𝑘 such that:
<img width="127" alt="image" src="https://github.com/elisagranadino/Lab1_PCC_ElisaGranadino/assets/132360096/5880d56f-4af9-40eb-80b6-82c6e02310ab">

This are the steps that the "sel_fitness" function follows:
1. Sort the given list fitnesses in ascending order.
2. Create a list with the cumulative sumation of the fitnesses
3. Generate the random number r.
4. Choose the adequate fitness value following the rules given above.


### Selection

***

Implementation of the function called "select" that takes as an argument the list of individuals corresponding to the population and returns two different individuals (which will be the parents in the algorithm) based on the fitness proportionate selection process implemented above.


### Mate

***

Implement the function "mate" that will function as the crossover of the two parents chosen from the previous function. "mate" takes three arguments: two parents (𝑝1, 𝑝2) and 𝜂, and returns two offsprings (𝑓1, 𝑓2).
The genotypes of the offspring are determined using the simulated binary crossover method:
<img width="193" alt="image" src="https://github.com/elisagranadino/Lab1_PCC_ElisaGranadino/assets/132360096/dcbbdb09-4afb-4741-a7f9-b86559f6a716">

Where 𝛽 is chosen from:
<img width="170" alt="image" src="https://github.com/elisagranadino/Lab1_PCC_ElisaGranadino/assets/132360096/5b8e1e63-fa36-481f-9c40-30746ba53416">

and 𝑢 is a random number between [0,1] and 𝜂 is the crowding factor or distribution index.


### Algorisme

***

Implementation of the whole genetic algorithm, with small modifications in the previous functions. The "algorisme" function ensures that the best individual of each generation always passes to the next one. The probability of crossover between two parents is p_crossover, and the mutation of each offspring after crossover is executed only with a probability of p_mut_ind.

A more thorough analysis of the function step by step:
1. Firstly, for every individual in our population, we assign them a random fitness with the "assign_fitness" function created previously.
2. Secondly, we iterate our algorithm 1000 times. All the following steps are executed for every iteration.
3. Our algorithm replaces completely the original poblation with the most fitted offsprings. In order to achieve that, firsly we select the parents with the function "select".
4. With a probability p_crossover, the parents will crossover with the function "mate", generating two offsprings.
5. With a probability p_mut_ind, both offsprings undergo a mutation with the function "mutate", where each of the genes in their genotype may mutate with the probability p_mut. 
6. Both offsprings will belong to the new generation, even if they didn't mutate
7. Steps 3-6 will repeat until the new generation has the same amount of individuals as the previous population.
8. When we have the new generation, we assign each individual their fitness with the "assign_fitness" function. 
9. For every iteration, the maximum and mean fitness of the population must be stored.

The function will return the final population, the matrix containing the mean fitness for every iteration and the matrix containing the maximum fitness for every iteration.