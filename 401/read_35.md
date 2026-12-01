# 401_Read_35 - Graphs

- [Graphs](#graphs)
  - [Quiz](#quiz)
- [Things to Learn More About](#things-to-learn-more-about)

## [Graphs](https://gicw.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-35/resources/graphs.html)

Graphs are a non-linear data structure that are used to represent relationships and connections between different pieces of information.  
Different from linked lists, which follow a sequential chain, or trees, which follow a hierarchical structure; graphs allow nodes to connect in many different ways.  

The parts of a graph are known as `vertices`(*nodes*) and `edges`(*connections*).  
A `neighbor` is vertex that is directly connected to another.  
When a referring to the number of edges connected to a single vertex, we refer to them as `degree`.  
`Weight` is the name of a value assigned to an edge; can be distance or cost.  

Similar to trees however; graph traversal can be either *Breadth-First* (explores neighbors before levels using a *queue*) or *Depth-First* (explores paths using a *stack*). Both still track visited nodes to prevent repeat visits to past nodes.  

Depending on how one would want to organize and access the connections, graphs can be represented using **`adjancency matrices`** or **`adjacency lists`**.  

- **Adjacency Matrix**: A standard, 2D array used to record vertices and their connections; may use `1` or `0` to represent a connection or no connection, respectively, in an unweighted graph.
- **Adjacency List**: Each vertex stores its own list containing its directly connected neighbors. Should use less memory, relative to number of connections. Shares same evaluation of time complexity of **`O(V + E)`**, V = # of vertices, E = # of edges.  

Connections can be directed *or* undirected,  
weighted *or* unweighted,  
and may form "cycles".  

`Cycles` occur when a path is taken and ends at the starting vertex.

Different types of graphs include,  

- **Directed**: Connections have a specific direction, such as a one-way road.
- **Undirected**: Connections work both ways, such as a two-way road.
- **Weighted**: Connections have numerical values, such as travel distance, cost, etc.
- **Complete**: Every vertex connects to every other vertex.
- **Connected**: Every vertex is reachable from every other vertex through some path.
- **Disconnected**: Some vertices cannot be reached from others.
- **Cyclic**: Contains a path that returns to its starting vertex.
- **Acyclic**: Contains no cycles.

### Quiz

1. what is the name for objects that graphs use, similar to nodes in a tree structure?
    <!-- - Vertices -->
2. What are the connections between one graph object and another?
    <!-- - edges -->
3. What's one thing that sets graphs apart from linked lists or trees?
    <!-- - nodes in a graph, or vertices, can connect in many different ways; do not have to be sequential or hierarchical. -->
4. How can graphs be traversed? Is there a particular way that data can or should flow?
    <!-- - either Breadth or Depth-First, but can also be directed or undirected. -->
5. What's an optional piece of data that could be attached to a graph object?
    <!-- - 'Weight' -->
6. What sets apart an adjancency matrix to a list?
    <!-- - matrix uses an array to store vertices, list uses a list. -->
7. What do you call a route that ends at the node it started at?
    <!-- - a cyclic route / a cycle. -->
8. Does a graph have to have all its nodes inter-connected?
    <!-- - no, it can, but it can also be partially or fully disconnected as well. -->
9. When a graph has all its nodes inter connected, it is called a ___?
    <!-- - a complete graph -->
10. What are the 5 methods most used in graphs and what do they do?
    <!-- - `.size` - returns stored value count all of vertices. -->
    <!-- - `.addVertex(vertexName)` - creates vertex, with `vertexName` as argument. -->
    <!-- - `.addEdge(vertexA, vertexB, weight)` - creates edge connection between two vertices and attaches optional weight value to edge. -->
    <!-- - `.getVertices` - returns array with all vertices in graph. -->
    <!-- - `.getNeighbors(vertex)` - returns array with nested objects of all edge connections for specified vertex in argument. -->

## Things to Learn More About

- traversal with disconnected nodes,  
- when to choose adjancency matrix vs list,  
- weight and its incluence on path / route.
