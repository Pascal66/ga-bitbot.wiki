This page outlines the editable configuration options available in the /config/gene_def.conf file.

Introduction
The system uses a JSON formatted configuration file, /config/gene_def.conf, to load the internal genetic class variables and to define the genetic content.

Gene Definition
In order to minimize the gene length a non-standard data type is used.

The descriptions below use the genetic.py add_numvar function to define the names, range and resolution for the gene variables used in the system.

add_numvar function

"VARIABLE NAME",bits,decimal,offset

Name - Variable name

bits - Bit resolution of the number (2^n)

decimal - Shifts the decimal point n places

offset - optional constant value offset

example #1: "anumber",8,2

creates a variable called anumber which can contain values from 0-

2.55 with 8 bits of resolution (2.55/255 = 0.01 step size)

example #2: "anumber",8,2,1.5

same as above but with a constant offset of 1.5 which changes the range to 1.5 - 4.05 with a resolution of 0.01.

Genetic Class Configuration
Pruning

"prune_threshold" : 0.30

"max_prune_threshold" : 0.20

"min_prune_threshold" : 0.03

"step_prune_threshold_rate" : 0.03

Configuration for variable pruning.
Mutation

"mutate" : 0.10

"max_mutate" : 0.20

"min_mutate" : 0.00

"step_mutate_rate" : 0.0001

Configuration for variable mutation rates
Mating

"multiple_parent" : 0.05

"max_multiple_parents" : 7

Probability and max number for multiple parent mating.
Filters

"niche_trigger" : 3

"niche_min_iteration" : 7

Filter for removing similar genes to maintain genetic diversity.
Searches

"bit_sweep_rate" : 0.99

"bit_sweep_min_iteration" : 3

The rate and hold off for the bit sweep hill climbing algorithm
Population

"pool_size" : 500

Initial pool size only. When the system is running the population sizes will adapt to guarantee a set iteration cycle time.
"pool_family_ratio" : 0.99

"pool_max_survivor_ratio" : 0.3

"kill_score" : -10000

Score threshold where a gene will always be removed from the gene pool.
"max_iteration" : 60000

Maximum number of population iterations before the entire population is automatically killed off and reseeded with new genes.
Limits

"local_optima_trigger" : 10

Defines the number of population iterations where no increase in score will set the local_optima flag. The local optima flag lets the host script know when a particular gene pool is no longer producing higher scoring genes.