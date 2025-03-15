Artificial Intelligence (AI) covers a range of techniques that appear as sentient behavior by the computer.  Some of the ideas that make AI possible include:
- Search
Finding a solution to a problem, like a navigator app that finds the best route from your origin to the destination, or like playing a game and figuring out the next move.

- Knowledge
Representing information and drawing inferences from it.

- Uncertainty
Dealing with uncertain events using probability.

- Optimization
Finding not only a correct way to solve a problem, but a better—or the best—way to solve it.

- Learning
Improving performance based on access to data and experience. For example, your email is able to distinguish spam from non-spam mail based on past experience.

- Neural Networks
A program structure inspired by the human brain that is able to perform tasks effectively.

- Language
Processing natural language, which is produced and understood by humans.

# 1. SEARCH
Search problems involve an agent that is given an initial state and a goal state, and it returns a solution of how to get from the former to the latter. A navigator app uses a typical search process, where the agent (the thinking part of the program) receives as input your current location and your desired destination, and, based on a search algorithm, returns a suggested path. However, there are many other forms of search problems, like puzzles or mazes.

### TERMINOLOGY
- #### AGENT
  An entity that perceives its environment and acts upon that environment. In a navigator app, for example, the agent would be a representation of a car that needs to decide on which actions to take to arrive at the destination.

- #### STATE
  For example, in a 15 puzzle, a state is any one way that all the numbers are arranged on the board

- #### INITIAL STATE
  The state from which the search algorithm starts. In a navigator app, that would be the current location.

- #### ACTIONS
  Choices that can be made in a state. More precisely, actions can be defined as a function. Upon receiving state s as input, `Actions(s)` returns as output the set of actions that can be executed in state s. For example, in a 15 puzzle, the actions of a given state are the ways you can slide squares in the current configuration (4 if the empty square is in the middle, 3 if next to a side, 2 if in the corner).

- #### TRANSITION MODEL
  A description of what state results from performing any applicable action in any state. More precisely, the transition model can be defined as a function. Upon receiving state s and action a as input, `Results(s, a)` returns the state resulting from performing action a in state s. For example, given a certain configuration of a 15 puzzle (state s), moving a square in any direction (action a) will bring to a new configuration of the puzzle (the new state).
![image](https://github.com/user-attachments/assets/bdb85741-2cef-4a04-90e9-50ad7191425d)


- #### STATE SPACE
  The set of all states reachable from the initial state by any sequence of actions. For example, in a 15 puzzle, the state space consists of all the 16!/2 configurations on the board that can be reached from any initial state. The state space can be visualized as a directed graph with states, represented as nodes, and actions, represented as arrows between nodes.
![image](https://github.com/user-attachments/assets/81b5b99d-b857-4217-9831-ab13903bd0a5)

- #### GOAL TEST
  The condition that determines whether a given state is a goal state. For example, in a navigator app, the goal test would be whether the current location of the agent (the representation of the car) is at the destination. If it is — problem solved. If it’s not — we continue searching.

- #### PATH COST
  A numerical cost associated with a given path. For example, a navigator app does not simply bring you to your goal; it does so while minimizing the path cost, finding the fastest way possible for you to get to your goal state.
![image](https://github.com/user-attachments/assets/a1283f7c-8634-498f-8e16-1f64fda3e521)


## Solving Search Problems
- #### Solution
  A sequence of actions that leads from the initial state to the goal state.

- #### Optimal Solution
  A solution that has the lowest path cost among all solutions.

In a search process, data is often stored in a `node`, a data structure that contains the following data:
- A state
- Its parent node, through which the current node was generated
- The action that was applied to the state of the parent to get to the current node
- The path cost from the initial state to this node

Nodes contain information that makes them very useful for the purposes of search algorithms. They contain a state, which can be checked using the goal test to see if it is the final state. If it is, the node’s path cost can be compared to other nodes’ path costs, which allows choosing the optimal solution. Once the node is chosen, by virtue of storing the parent node and the action that led from the parent to the current node, it is possible to trace back every step of the way from the initial state to this node, and this sequence of actions is the solution.

However, nodes are simply a data structure — they don’t search, they hold information. To actually search, we use the `frontier`, the mechanism that “manages” the nodes. The frontier starts by containing an initial state and an empty set of explored items, and then repeats the following actions until a solution is reached:

1. If the frontier is empty,
   - Stop. There is no solution to the problem.
2. Remove a node from the frontier. This is the node that will be considered.
3. If the node contains the goal state,
   - Return the solution. Stop.
4. Else:
   - Expand the node (find all the new nodes that could be reached from this node), and 
     add resulting nodes to the frontier.
   - Add the current node to the explored set.

In the previous description of the frontier, one thing went unmentioned. At stage 2 in the pseudocode above, which node should be removed? This choice has implications on the quality of the solution and how fast it is achieved. There are multiple ways to go about the question of which nodes should be considered first, two of which can be represented by the data structures of stack (in depth-first search) and queue (in breadth-first search).

### Depth-First Search (DFS)
A depth-first search algorithm exhausts each one direction before trying another direction. In these cases, the frontier is managed as a stack data structure. The catchphrase you need to remember here is “last-in first-out.” After nodes are being added to the frontier, the first node to remove and consider is the last one to be added. This results in a search algorithm that goes as deep as possible in the first direction that gets in its way while leaving all other directions for later.

- Pros:
  - At best, this algorithm is the fastest. If it “lucks out” and always chooses the 
    right path to the solution (by chance), then depth-first search takes the least 
    possible time to get to a solution.

- Cons:
  - It is possible that the found solution is not optimal.
  - At worst, this algorithm will explore every possible path before finding the 
    solution, thus taking the longest possible time before reaching the solution.

Code Example:
```python
    # Define the function that removes a node from the frontier and returns it.
    def remove(self):
    	# Terminate the search if the frontier is empty, because this means that there 
        is no solution.
        if self.empty():
            raise Exception("empty frontier")
        else:
            # Save the last item in the list (which is the newest node added)
            node = self.frontier[-1]
            # Save all the items on the list besides the last node (i.e. removing the 
            last node)
            self.frontier = self.frontier[:-1]
            return node
```

### Breadth-First Search (BFS)
The opposite of depth-first search would be breadth-first search (BFS).

A breadth-first search algorithm will follow multiple directions at the same time, taking one step in each possible direction before taking the second step in each direction. In this case, the frontier is managed as a queue data structure. The catchphrase you need to remember here is “first-in first-out.” In this case, all the new nodes add up in line, and nodes are being considered based on which one was added first (first come first served!). This results in a search algorithm that takes one step in each possible direction before taking a second step in any one direction.

- Pros:
  - This algorithm is guaranteed to find the optimal solution.

- Cons:
  - This algorithm is almost guaranteed to take longer than the minimal time to run.
  - At worst, this algorithm takes the longest possible time to run.

```python
    # Define the function that removes a node from the frontier and returns it.
    def remove(self):
    	 # Terminate the search if the frontier is empty, because this means that there 
        is no solution.
        if self.empty():
            raise Exception("empty frontier")
        else:
            # Save the oldest item on the list (which was the first one to be added)
            node = self.frontier[0]
            # Save all the items on the list besides the first one (i.e. removing the 
            first node)
            self.frontier = self.frontier[1:]
            return node
```

### Greedy Best-First Search
Breadth-first and depth-first are both uninformed search algorithms. That is, these algorithms do not utilize any knowledge about the problem that they did not acquire through their own exploration. However, most often is the case that some knowledge about the problem is, in fact, available. For example, when a human maze-solver enters a junction, the human can see which way goes in the general direction of the solution and which way does not. AI can do the same. A type of algorithm that considers additional knowledge to try to improve its performance is called an informed search algorithm.
Greedy best-first search expands the node that is the closest to the goal, as determined by a heuristic function `h(n)`. As its name suggests, the function estimates how close to the goal the next node is, but it can be mistaken. The efficiency of the greedy best-first algorithm depends on how good the heuristic function is. For example, in a maze, an algorithm can use a heuristic function that relies on the Manhattan distance between the possible nodes and the end of the maze. The Manhattan distance ignores walls and counts how many steps up, down, or to the sides it would take to get from one location to the goal location. This is an easy estimation that can be derived based on the (x, y) coordinates of the current location and the goal location.
![image](https://github.com/user-attachments/assets/2c8bc156-9e24-4d2e-a175-89ec20f41632)

However, it is important to emphasize that, as with any heuristic, it can go wrong and lead the algorithm down a slower path than it would have gone otherwise. It is possible that an uninformed search algorithm will provide a better solution faster, but it is less likely to do so than an informed algorithm.