# Data Structure
We used hashmaps to contain the graph data:
* nodes in a <Integer, node_data> hashmap - Integer contains the node id/key, node_data contains a pointer to the node object.

* edges in a <Integer, HashMap<Integer, edge_data>> hashmap - Integer contains the source node id/key, HashMap<Integer, edge_data> contains the the destination node id/key and a pointer to the edge object.


We implemented the DS using the following Classes:
* Node_Data - implements node_data interface to support all the data needed for a node in a directed weighted graph. also contains an inner GeoLocation class that implements geo_location interface to support all the data needed for a location in a directed weighted graph.

* EdgeData -  implements edge_data interface to support all the data needed for an edge in a directed weighted graph.

* DWGraph_DS- implements directed_weighted_graph interface to support all the methods needed for creating and changing a directed weighted graph.

# Algorithms
 We creaeted DWGraph_Algo class to implement dw_graph_algorithms interface, using the following methods:
> * Dijkstra(int src, int dest, directed_weighted_graph gr) - this method gets a src node, dest node and a graph and returns (by using Dijkstra's Algorithm)  a list of the shortest path between the two given nodes.
> * isConnected() - this method returns true if and only if there is a valid path from every node to each other.
> * shortestPathDist(int src, int dest) - this method gets a src node and a dest node and returns (by using Dijkstra method) the length of the shortest
 path between src to dest.
> * shortestPath(int src, int dest) - this method gets a src node and a dest node and returns (by using Dijkstra method)  a list of the shortest path between the two given nodes.
> * save/load (String file) - this methods save/load a directed weighted graph in JSON format. 
