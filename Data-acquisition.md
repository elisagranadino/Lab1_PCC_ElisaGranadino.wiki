## Creation of the original line and acquisition of the population data

### Firstly, we must create the original line that we will compare our extracted coefficients.

***

Line equation: 𝑦=𝑎𝑥+𝑏

To create the data I followed this steps:
1. Define the initial coefficients (𝑎0, 𝑏0) by choosing values within the interval [-5, 5] (𝑎0 ∈ [−5, 5], 𝑏0 ∈ [−5, 5]).
2. Generate 10 equidistant points between 1 and 10 and store them in the variable 𝑥.
3. Create the regression line with the initial coefficients and the variable vector 𝑥 with the line equation given above.
4. Add Gaussian noise to each point (mean 0, standard deviation 1). These will be your observations (𝑦𝑜𝑏𝑠 in the MSE formula below).
5. Visualize the observations together with the initial line.


### Moreover, we must define our population. For achieving that, firstly I created the class "Individual" to assign it to each individual in my population.

***

The class has to contain this characteristics:
* Must have three attributes: "ngenes," the number of genes (int), "genotype" (numpy array) and "fitness". 
* The number of genes defaults to 1 and the value of the fitness to 0, if no other value is specified.
* Method called "set_random_genotype" to randomly define a binary genotype: with a probability of 0.5, assign a value of 1 or 0 to each gene, and the number of genes in the genotype is defined by the attribute "ngenes".
* If the genotype is not passed as an argument during initialization, the method set_random_genotype is applied.


### Lastly, we must define a function called "assign_fitness"  that takes an individual from the "Individual" class as an argument and assigns the corresponding fitness (1/MSE) to the "fitness" attribute.

***

The formula for MSE: <img width="147" alt="image" src="https://github.com/elisagranadino/Lab1_PCC_ElisaGranadino/assets/132360096/e0469a81-b41d-4fa6-b389-60af35cb4cb6">

In order to create this function, I followed this procedure:

1. Choose the mean squared error (MSE) cost function as the error function implemented in the calculus. 𝑛 is the number of observations, the subscript 𝑖 denotes the observation 𝑖, 𝑦′𝑖 is the predicted value calculated with the coefficient parameters, and 𝑦𝑖 is the observed value (values of the regression line with Gaussian noise, 𝑦𝑜𝑏𝑠).
2. Define a function named "f_distances" that, given a set of parameters (a value for 𝑎, a value for 𝑏), calculates the vector of differences between y_i' and y_i (each entry of the vector corresponds to the difference for the point with index 𝑖, 𝑖=[0,1,2,⋯,9]).
3. Define a second function named "get_error" that uses f_distances to calculate the MSE associated with that set of parameters.
4. Create the "assign_fitness" function that, given an individual with two genes (one for parameter 𝑎 and one for 𝑏), assigns it the fitness (1/MSE) to the "fitness" attribute, using the "get_error" function to calculate the MSE.