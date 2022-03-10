Flow Fields are a type of pathfinding for units in a game, generally referred to as agents, to use in order to reach a set goal or destination. Flow fields are best demonstrated with crowd based groups of agents, as it optimizes moving large groups of agents to a single destination. Because of their crowd pathfinding efficiency, flow fields are frequently used in RTS types of games, where large groups of characters are often found. This type of pathfinding works off of a grid based system. Each grid in the system is assigned a vector value that points to the most optimal neighboring node for an agent to move into in order to reach its destination. 

# The three parts of creating a flow field:

## Create Cost Field / Setup Grid

Setting up the grid for the flow field should in some way including creating a cost field. The cost field here are the values assigned to each square in the grid, which helps in determining the direction for each grid square vector to point to. The cost field also involves assigning values that the flow field will consider "impassible" meaning the units will never try to path find through the specific grid squares with an impassible value. A common practice when creating the cost field is to use values from 1 to 255, where any value from 1 to 254 is possible to traverse through, though lower values represent a more efficient path, whereas a value of 255 is impassible. The idea behind using varying values is to help assign more costly movement through areas of the grid that might be shown as a muddy swamp in the actual gameplay, and thus the agents will want to find a way around this mud, if one exists. In regards to the direction vectors of the grid, vectors will point to its neighbor with the lowest value compared to all other neighbors in the direction of the goal / destination of the agents. 

## The Integration Field

The integration field does the most amount of work towards getting the actual flow field to function as intended. The integration field used here is a somewhat similar algorithm to Dijkstra's algorithm. Each cell in the grid is treated as a Node with a cost, with the goal node having a cost of 0. The goal node is added to the queue. Then the current node is added to the start of the open list and then removed. Then each of the current nodes neighbors are checked and the neighbor with the next best cost is added to the open list. This process is repeated until a path to the goal node is revealed. The integration field works with the cost field to find the best path to the destination.

## Generate the Flow Field

Finally, the main job of the flow field is to use the information provided by the integration field and set a vector direction for each cell in the grid.