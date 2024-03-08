# Source Research

## Evolution of organisms and genetic algorithms

There is much in common between biology and computer science in understanding the similarities between the evolution of organisms and genetic algorithms.

### Genetic Information Transmission

Biology: Living organisms contain DNA or RNA, their genetic material. This material carries an organism's genetic code and is used to transmit genetic information from one generation to the next.

- DNA (Deoxyribonucleic Acid):

  DNA is found in eukaryotic cells, usually within the nucleus.

  It has a double-stranded structure and consists of structural units called nucleotides. Nucleotides contain a sugar molecule, a phosphate group and a base.

  DNA carries genetic information consisting of four bases called adenine (A), thymine (T), guanine (G) and cytosine (C) arranged in a specific order.

  DNA replication refers to the copying of DNA during cell division. This process divides a cell's genetic material into two equal copies.

- RNA (Ribonucleic Acid):

  RNA is found in prokaryotic and eukaryotic cells, usually in the cytoplasm.

  RNA has a single-stranded structure and consists of nucleotides. The sugar molecule of RNA, ribose, contains uracil (U) instead of the thymine found in DNA.

  RNA carries genetic information from DNA to ribosomes.
  This process is called transcription.

Computer Science: Genetic algorithms use genetic information to represent the solution to a problem. This genetic information is usually exchanged among individuals within a population and passed on to new generations through various genetic operators (crossover, mutation).

- Population:

  A genetic algorithm contains a population representing solution candidates. These solution candidates contain genetic information (genotype) and represent potential solutions to solve a problem.

- Fitness Function:

  Each solution candidate is evaluated by a fitness function. The fitness function measures how good the solution is, and this evaluation determines the adaptability of the solution.

- Crossover:

  The genetic information of two or more solution candidates is combined to increase diversity and combine good traits. This process occurs in a manner similar to biological crossover.

- Mutation:

  It is a process applied to increase genetic diversity by making changes in randomly selected genes. Mutation helps introduce new traits into the population.

- Selection:

  Among the solution candidates evaluated by the fitness function, those with the best adaptation are selected. This is based on the principles of natural selection.

- New generation:

  Solution candidates obtained using crossover and mutation operators are used to create the next generation. This process allows better solution candidates to emerge in new generations.

### Selection and Adaptation

Biology: Natural selection allows individuals best adapted to environmental conditions to survive and pass their genes on through generations. This process leads organisms to become better adapted to their environments over time.

- Genetic Variation:

  There are genetic differences between individuals within a species. These differences arise when the genetic material (DNA) changes through mutations, recombination, and other processes.

- Environmental Pressures:

  There are certain pressures in the environment in which an organism lives. These include various factors such as access to food sources, hunting, and climatic conditions.

- Struggle for Survival and Reproduction:

  There is competition between individuals to adapt to environmental pressures and increase their chances of survival. This competition concerns the ability of organisms to access, prey on, avoid, or become prey for certain resources.

- Choosing the Best Fits:

  Natural selection ensures that individuals best adapted to environmental conditions have a better chance of surviving and reproducing. These individuals often have characteristics that enable them to adapt better to their environment.

- Transfer of Genes from Generation to Generation:

  Individuals who survive and reproduce as a result of natural selection pass on their genetic characteristics that are effective in adaptation to the next generation. This leads organisms to become better adapted to their environment over time.

Computer Science: Genetic algorithms select individuals within a population to solve a specific problem. Adaptation represents the ability of genetic algorithms to find the best solutions within the population.

### Diversity and Change

Biology: Genetic diversity helps species adapt to various environmental pressures. Genetic mutations and processes such as sexual reproduction can increase genetic diversity.

Computer Science: Genetic algorithms replace individuals within a population with various genetic operators. This increases diversity and generates new solution candidates.

### Generational Process

Biology: Living organisms undergo evolutionary processes over successive generations. Each new generation inherits genetic information from the previous ones.

Computer Science: Genetic algorithms create populations that carry genetic information between generations. Each generation evolves by applying genetic operators.

## Concrete concepts

### Biology Example

Let's imagine that a species in a population has to adapt to a certain environmental condition. Individuals in this species show genetic diversity. For example, a bird species may have beaks of different lengths to better reach their prey in that area. This genetic diversity continues by being passed on to the next generation.

### Computer Science (Genetic Algorithms) Example

Let's consider an optimization problem, for example optimizing a production process. Each solution candidate represents a production plan, and these solution candidates form a population. The genetic information of each solution candidate includes the parameters of the production plan.

Initial Population (Population): An initial population is created. Each individual represents different combinations of production parameters.

Fitness Function (Adaptation): Each solution candidate is evaluated with a fitness function that measures how effective it is in the production process.

Crossover: New solution candidates are produced by combining the genetic information of high-performing solution candidates.

Mutation: Increases genetic diversity by making changes in the genetic information of randomly selected solution candidates.

Selection: Among the solution candidates evaluated by the fitness function, the best performers are selected and the next generation is created.

## Scenario

### Problem definition

A species needs genetic changes to adapt to a particular environmental change. For example, a bird species must evolve to better adapt to its food sources due to a particular climate change.

### Genetic Evolution Simulation

Genetic Variation:

Genetic variations occur in individuals within the population. This may be the result of natural mutations or genetic recombinations.
Environmental Change:

Environmental change creates pressure that causes organisms to evolve to adapt. For example, climate change may affect how organisms access food sources.
Natural Selection:

Individuals that adapt to this environmental change will have better chances to survive and reproduce. This happens under the influence of natural selection.
Reproduction and Genetic Transmission:

Surviving individuals pass their genetic material on to the next generation. The genes of individuals with better-adapted characteristics are more likely to be passed on to future generations.
Evolution of the Population:

Over time, the genetic composition of the population changes. These changes help organisms better adapt to their environment and survive.

### Development

Problem definition:
Let's say we want a plant species to best adapt to environmental conditions in a particular region. The genotype of this plant will be represented to include its specific characteristics (e.g. leaf length, root depth, flower colour).

Genetic Algorithm

```python
# best_plant_genome.py
import numpy as np

# Plant Genome Identification
# For example, [leaf_length, root_depth, flower_color]
plant_genome_length = 3

# Genetic Algorithm Parameters
pop_size = 20
num_generations = 100
mutation_rate = 0.1

# Create Population
def create_population(population_size, genome_length):
     return np.random.rand(population_size, genome_length)

# Compatibility Function (Adaptation to environmental conditions)
def fitness(plant_genome):
     # An example fitness function: leaf length + root depth - flower color
     return plant_genome[0] + plant_genome[1] - plant_genome[2]

# Uniform Crossover
def crossover(parent1, parent2):
     crossover_mask = np.random.randint(0, 2, len(parent1), dtype=bool)
     child1 = np.where(crossover_mask, parent1, parent2)
     child2 = np.where(crossover_mask, parent2, parent1)
     return child1, child2

# Mutation
def mutate(plant_genome, mutation_rate):
     mutation_mask = np.random.rand(len(plant_genome)) < mutation_rate
     plant_genome[mutation_mask] += np.random.normal(scale=0.1, size=np.sum(mutation_mask))
     return plant_genome

# Genetic Algorithm
def genetic_algorithm(pop_size, num_generations, mutation_rate):
     population = create_population(pop_size, plant_genome_length)

     for generation in range(num_generations):
         fitness_scores = np.array([fitness(individual) for individual in population])
         selected_indices = np.random.choice(range(pop_size), pop_size, p=fitness_scores/fitness_scores.sum())
         selected_population = population[selected_indices]

         new_population = []

         for _ in range(pop_size // 2):
             parent1, parent2 = np.random.choice(selected_population, 2, replace=False)
             child1, child2 = crossover(parent1, parent2)

             child1 = mutate(child1, mutation_rate)
             child2 = mutate(child2, mutation_rate)

             new_population.extend([child1, child2])

         population = np.array(new_population)

     best_individual = population[np.argmax([fitness(individual) for individual in population])]

     return best_individual

# Run Genetic Algorithm
best_plant_genome = genetic_algorithm(pop_size, num_generations, mutation_rate)

print("Best plant genome:", best_plant_genome)

```

This example is an example of an organism made imagining that you are trying to optimize certain traits of a plant species with a genetic algorithm. To more closely resemble real biological systems, the fitness function and genetic operators can be made more complex.

---

https://pubchem.ncbi.nlm.nih.gov/docs/elements
https://pubchem.ncbi.nlm.nih.gov/ptable/
https://pubchem.ncbi.nlm.nih.gov/rest/pug/periodictable/CSV?response_type=display
https://pubchem.ncbi.nlm.nih.gov/docs/atomic-mass
https://pubchem.ncbi.nlm.nih.gov/
https://pdg.lbl.gov/2023/listings/contents_listings.html
![Universe](Universe.png)
