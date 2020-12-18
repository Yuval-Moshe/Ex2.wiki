# Pokemon Game Algorithm
In order to gain as much as we can in each level, we came up with the following algorithm which will determine the next node our agents needs to move to in any given moment, in order to make sure the most pokemon are being collected, the algorithm is described in the following steps.

## Step 1 
build a 2d matrix, where the num of rows equals to the number of agents and the number of columns is equal to the number of pokemons, for example: if in the current graph we have 4 agents and 7 pokemons, the matrix will be as follow: 
|  | 0| 1| 2| 3| 4| 5| 6|
|:-|:-|:-|:-|:-|:-|:-|:-|
| 0|  |  |  |  |  |  |  |
| 1|  |  |  |  |  |  |  |
| 2|  |  |  |  |  |  |  |
| 3|  |  |  |  |  |  |  |

## Step 2
for each cell [i][j] in the matrix, let the value of the cell to be the distance of the shortest path between agent i (i = index in the list of all the agents) and pokemon j (j = index in the list of all the pokemons), for example:
- **Note:** SPD[i][j] = shortestPathDist(agents_list.get(i), pokemons_list.get(j))


## Resource list:
- 

|  | 0| 1| 2| 3| 4| 5| 6|
|:-|:-|:-|:-|:-|:-|:-|:-|
| **0**|_SPD[0][0]_|_SPD[0][1]_|_SPD[0][2]_|_SPD[0][3]_|_SPD[0][4]_|_SPD[0][5]_|_SPD[0][6]_|
| **1**|_SPD[1][0]_|_SPD[1][1]_|_SPD[1][2]_|_SPD[1][3]_|_SPD[1][4]_|_SPD[1][5]_|_SPD[1][6]_|
| **2**|_SPD[2][0]_|_SPD[2][1]_|_SPD[2][2]_|_SPD[2][3]_|_SPD[2][4]_|_SPD[2][5]_|_SPD[2][6]_|
| **3**|_SPD[3][0]_|_SPD[3][1]_|_SPD[3][2]_|_SPD[3][3]_|_SPD[3][4]_|_SPD[3][5]_|_SPD[3][6]_|

**Numerical Example:**
|  | 0| 1| 2| 3| 4| 5| 6|
|:-|:-|:-|:-|:-|:-|:-|:-|
| **0**| 2.3 | 7.8 | 8.1 | 3.7 | 1.4 | 2.7 | 11.2 |
| **1**| 3.4 | 2.4 | 6.3 | 2.4 | 0.3 | 5.1 | 1.7 |
| **2**| 9.1 | 3.4 | 2.2 | 0.7 | 0.4 | 4.4 | 2.1 |
| **3**| 0.6 | 5.2 | 5.7 | 3.0 | 7.2 | 6.3 | 3.8 |

## Step 3
Fill the 2d matrix with 0's to create a n*n squared matrix, when n = max(number_of_agents, number_of_pokeoms), for example:
|  | 0| 1| 2| 3| 4| 5| 6|
|:-|:-|:-|:-|:-|:-|:-|:-|
| **0**| 2.3 | 7.8 | 8.1 | 3.7 | 1.4 | 2.7 | 11.2 |
| **1**| 3.4 | 2.4 | 6.3 | 2.4 | 0.3 | 5.1 | 1.7 |
| **2**| 9.1 | 3.4 | 2.2 | 0.7 | 0.4 | 4.4 | 2.1 |
| **3**| 0.6 | 5.2 | 5.7 | 3.0 | 7.2 | 6.3 | 3.8 |
| **4**| 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| **5**| 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| **6**| 0 | 0 | 0 | 0 | 0 | 0 | 0 |

## Step 4 
In this step, we used [https://github.com/aalmi ](https://github.com/aalmi ) implementation of the Hungarian Algorithm, which is an algorithm invented by [Harold Kuhn](https://en.wikipedia.org/wiki/Hungarian_algorithm) which is used on a squared n*n matrix to find the cells which create the combination with the smallest sum of cells values, but in a way such as there are no 2 cells in the selection which have the same row or columns. For further explanation about this algorithm please view the attached resources. 

for example, in the following matrix: 
|  | 0| 1| 2| 3| 4| 5| 6|
|:-|:-|:-|:-|:-|:-|:-|:-|
| **0**| 2.3 | 7.8 | 8.1 | 3.7 | 1.4 | 2.7 | 11.2 |
| **1**| 3.4 | 2.4 | 6.3 | 2.4 | 0.3 | 5.1 | 1.7 |
| **2**| 9.1 | 3.4 | 2.2 | 0.7 | 0.4 | 4.4 | 2.1 |
| **3**| 0.6 | 5.2 | 5.7 | 3.0 | 7.2 | 6.3 | 3.8 |
| **4**| 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| **5**| 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| **6**| 0 | 0 | 0 | 0 | 0 | 0 | 0 |

The Hungarian Algorithm will return the following cells:
|  | 0| 1| 2| 3| 4| 5| 6|
|:-|:-|:-|:-|:-|:-|:-|:-|
| **0**| 2.3 | 7.8 | 8.1 | 3.7 | 1.4 | **<2.7>**| 11.2 |
| **1**| 3.4 | 2.4 | 6.3 | 2.4 | **<0.3>**| 5.1 | 1.7 |
| **2**| 9.1 | 3.4 | 2.2 | **<0.7>** | 0.4 | 4.4 | 2.1 |
| **3**| **<0.6>**| 5.2 | 5.7 | 3.0 | 7.2 | 6.3 | 3.8 |
| **4**| 0 | **<0>**| 0 | 0 | 0 | 0 | 0 |
| **5**| 0 | 0 | **<0>** | 0 | 0 | 0 | 0 |
| **6**| 0 | 0 | 0 | 0 | 0 | 0 | **<0>**|

## Step 5
Now, we've got the combination of paths that will get all of our agents to the pokemons in such a way that will be the shortest way, when taking into considerations all the agents and pokemons in the graph and their locations. Now, all that is left is to move agent[i] in the direction towards pokemon[j] and ignore all the cells we padded with 0's, for example:
In the following matrix:
|  | 0| 1| 2| 3| 4| 5| 6|
|:-|:-|:-|:-|:-|:-|:-|:-|
| **0**| 2.3 | 7.8 | 8.1 | 3.7 | 1.4 | **<2.7>**| 11.2 |
| **1**| 3.4 | 2.4 | 6.3 | 2.4 | **<0.3>**| 5.1 | 1.7 |
| **2**| 9.1 | 3.4 | 2.2 | **<0.7>** | 0.4 | 4.4 | 2.1 |
| **3**| **<0.6>**| 5.2 | 5.7 | 3.0 | 7.2 | 6.3 | 3.8 |
| **4**| 0 | **<0>**| 0 | 0 | 0 | 0 | 0 |
| **5**| 0 | 0 | **<0>** | 0 | 0 | 0 | 0 |
| **6**| 0 | 0 | 0 | 0 | 0 | 0 | **<0>**|

The following actions will be taken: 
- **agents_list.get(0).send_To_Pokemon(pokemons_list.get(5))** 
- **agents_list.get(1).send_To_Pokemon(pokemons_list.get(4))**
- **agents_list.get(2).send_To_Pokemon(pokemons_list.get(3))**
- **agents_list.get(3).send_To_Pokemon(pokemons_list.get(0))** 

**_Ignore the assignment of rows 4-6 - those are not real agents_** 



# Resource List:
- [The Hungarian Algorithm Implementation We Used](https://github.com/aalmi/HungarianAlgorithm)
- [The Hungarian Algorithm Steps - Explanation](https://www.geeksforgeeks.org/hungarian-algorithm-assignment-problem-set-1-introduction/)
- [The Hungarian Algorithm - Visualizer](http://www.hungarianalgorithm.com/solve.php)