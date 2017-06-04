# Pathfinding

See [this](https://github.com/Clarksj4/Pathfind) link for the pathfinding code used in this project

Human and AI characters in video games are frequently required to move intelligently from place to place. Intelligently refers to finding a path that is not unduely long and avoids obstacles. It can harm immersion to have a character navigate senselessly or not at all; bumping into what ever lies in front of them.

## [Djikstra's algorithm](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm)

![Dijstra's Algorithm](https://upload.wikimedia.org/wikipedia/commons/5/57/Dijkstra_Animation.gif)

Dijkstra's algorithm is concerned with finding the shortest path between two nodes in a graph structure. It evaluates each node prioritized by cost, iterating outwards from the beginning node. Djikstra's algorithm is a form of non-informed A* pathfinding: it involves no heuristic for which path nodes are best to evaluate first, other than their cost

### [Graphs](https://en.wikipedia.org/wiki/Graph_(abstract_data_type))

![A graph that has a cost associated with each edge](https://i-msdn.sec.s-msft.com/dynimg/IC76956.gif)

A graph data structure consists of a finite set of nodes connected by edges. Dijkstra's algorithm associates a cost with each edge in the graph, such that, the shortest path, is the path whose sum of edge costs is the least.

### [Fibonacci Heap](https://en.wikipedia.org/wiki/Fibonacci_heap)

To find a path from one node to another, each node in the graph must be touched until a path has been constructed. It is most efficient to touch nodes in order of least cost, so that when the first path to the destination is found it is the shortest. To evaluate nodes in order of cost a priority queue data structure is used. During Dijkstra's algorithm the priority of nodes in the queue needs to be decreased as better paths to them are found. The following operations are required from the priority queue:

Operation        | Binary Heap | Fibonacci Heap
-----------------|:-----------:|:--------------:
insert           | O(log n)    | O(1)
findMin          | O(1)        | O(1)
deleteMin        | O(log n)    | O(log n)
decreasePriority | O(log n)    | O(1)

A fibonacci heap is an implementation of a priority queue designed with Dijkstra's algorithm in mind. It provides better time complexity than a binary heap by lazily defering consolidation of its internal tree structure until the deleteMin operation.

Here are some resources to help you understand a Fibonacci heap:
- https://www.cs.princeton.edu/~wayne/teaching/fibonacci-heap.pdf
- https://www.cs.princeton.edu/courses/archive/spring13/cos423/lectures/FibonacciHeaps-2x2.pdf

## Caller-defined Traversability and Cost

Dijkstra's algorithm requires a cost associated with each edge in the graph. The above images make the cost inherent to the edges themselves. This means that each object traversing the graph will travel the same path given the same beginning and end node. Alternately, the object doing the traversing could define their own rules for which edges can be traversed and the cost of each edge. This provides for greater flexibility in pathfinding across different types of objects.

<p align="center">
  <img src="https://drive.google.com/uc?export=view&id=0B9MQaq0nXQvCaXFBSWVDZDAzYkU" width="75%">
</p>