## The BFS algorithm-
Breadth first search is a general technique of traversing a graph. Breadth first search will always find the shortest path first. In this type of search the state space is represented in form of a tree. The nodes of the tree represent the start value, various intermediate states, and the final state. In this search a queue data structure is used, and it is level by level traversal. Breadth first search expands nodes in order of their distance from the root. It is a path finding algorithm that is capable of always finding the solution if one exists. The solution which is found is always the optional solution. 
Algorithm:
Step 1: Place the root node inside the queue.
Step 2: If the queue is empty then stops and return failure.
Step 3: If the front node of the queue is a goal node then stop and return success.
Step 4: Remove the front node from the queue. Process it and find all its neighbors that are in ready state then place them inside the queue in any order.
Step 5: Go to Step 3.
Step 6: Exit.
![](https://www.google.com/search?q=bfs+algorithm+gif&tbm=isch&ved=2ahUKEwjiwMGysd3tAhWM0uAKHTj_ANoQ2-cCegQIABAA&oq=bfs+algorithm+gif&gs_lcp=CgNpbWcQAzIECAAQQzoCCAA6BggAEAgQHjoECAAQGFDuyQFY6NMBYJ3VAWgAcAB4AIABowGIAZsDkgEDMC4zmAEAoAEBqgELZ3dzLXdpei1pbWfAAQE&sclient=img&ei=S7LfX6LvHYylgwe4_oPQDQ&bih=610&biw=1280#imgrc=vGH3kMUPHMCTPM)

## The Dijkstra algorithm-
The Dijkstra function receives the source node and the destination node and is sets the weight of every edge in the path between them as the distance from the source node. Until the algorithm finds all the ways to get to the destination node, and sets the weight of destination node with the distance of the shortest path.
 Then this function returns the smallest weight of the destination node.


## Where are we using this?
The **BFS** algorithm is used to check if the graph is connected. By going from a random node and checking if he can reach all of the other nodes. After that we run the algorithm from the same node again, just this time we go only on edges that we are their dest node. Only if both test succeed is the graph indeed connected.

The **Dijkstra** is used in order to find the shortest path between two nodes.

The Dijkstra algorithm is extremely important in this project, it is how the agents decide who their next target is!!!


