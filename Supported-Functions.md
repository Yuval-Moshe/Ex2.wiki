# Supported Functions 
This project consists of 4 public classes:
1. NodeData - representation of the nodes in a weighted directed graph. 
2. EdgeData - representation of the edges in a weighted directed graph. 
3. DWGraph_DS - representation of the weighted graph itself
4. DWGraph_Algo - representations of the algorithmic queries on the graph.
 
the classes supports the following functions: 

## NodeData 
- getKey() - returns the unique key assigned to this node.<br/>
- getLocation() - returns the geographic location of this node in 3D space. <br/>
- setLocation() - sets the geographic location of this node.<br/>
- getWeight() - returns the weight of this node. <br/>
- setWeight() - sets the weight of this node. <br/>
- getInfo() - returns the info stored in this node. <br/>
- setInfo() - sets the info of this node. <br/>
- getTag() - returnes the tag assigned to this node. <br/>
- setTag() - sets the tag assigned to this node. <br/>
- equal() - returns true if this node and the provided node_data are equals.  <br/>

## EdgeData 
- getSrc() - returns the key of the source node of this edge.<br/>
- getDest() - returns the key of the destination node of this edge.<br/>
- getWeight() - returns the weight of this edge. <br/>
- getInfo() - returns the info stored in this edge. <br/>
- setInfo() - sets the info of this edge. <br/>
- getTag() - returnes the tag assigned to this edge.<br/>
- setTag() - sets the tag assigned to this edge. <br/>
- equal() - returns true if this edge and the provided edge_data are equals. <br/>

## DWGraph_DS
- getNode() - returns the node in the graph which is assigned to the provided key. <br/>
- getEdge() - return the weight of the edge between 2 nodes (if exists).<br/>
- addNode() - adds the provided node_data param to the graph.<br/>
- conncet() - connects two vertices in the graph by an edge from src to dest with a provided weight.<br/>
- getV() - returns all the vertices, in O(1) time complexity.<br/>
- getE() - return all the edge which are from the provided node. <br/>
- hasEdge() - checks if 2 nodes are connected in the graph, in O(1) time complexity.<br/>
- removeNode() - removes a node from the graph.<br/>
- removeEdge() - removes the edge from src to dest in the graph .<br/>
- toString() - returns a string representation of the graph.
- nodeSize() - returns the number of nodes in the graph .<br/>
- edgeSize() - returns the number of edges in the graph .<br/>
- getMC() - returns the number of actions preformed on this graph. <br/>

## DWGraph_Algo
- isConnected() - check if the graph is A strongly connected graph, meaning that for each 2 nodes in the graph, node_a and node_b there is a path from - - node_a to node_b and a path from node_b to node_a.
- shortestPath() - returns the shortest path by weight (if exists) between 2 nodes in the graph by preforming the Dijkstra Algorithm <br/>
- shortestPathDist() - returns the distance of the shortest path by weight (if exists) between 2 nodes in the graph by using the shortestPath() function - to find the weight of the returned path.<br/>
- save() - allows saving the current DWGA's graph in a JSON format that can be later loaded back. <br/>
- load() - allows loading a graph from a JSON  formated file, and initialize them if loaded successfully to the DWGA. <br/>