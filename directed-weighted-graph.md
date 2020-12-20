#our graph!
here we will explain what is inside each graph:

## nodes
we will first explain how each node is Represented
we created a class in the package api that is in src file called NodeData, evey node contains a few things
* key - this int is the id of the node.
* info - this String we will use later in the algorithm. 
* gl- a geo location wich is a object that will represent the location of our node on the screen.
and we also did an equals function to check if two nodes are the same.

## edges 
now we will explain how we conected between two nodes -with the class EdgeData that we created in the package api in the file src,  each edge contains a few things:
*src - the key of the source node from him the edge is going out
*dest - the key of the destination node that this edge is connected to.
*weight - the weight of the edge.
we also did here a equals function to check if two edges are the same 

## our graph
now the main reason we are here the graph!
our graph is build from two hashmaps one is called Vertices and the other is called Edges (you can see that in the code in api.DWGraph_DS).
* Vertices - contains all of the graph nodes (each node is an object of NodeData ) when the key is the id and the value of the hashmap is the node itself
* Edges - will represent for us our edges in the graph - the key value is the id of the node that we are looking at now and the value will contain anther hashmap there the key is the dest of the edge and the value is the edge itself-so when you are looking for all the edges from a certain node you only need to look for the key of the node in the hashmap Edges and this will get you a hashmap with all the neighboring nodes.

where we have a few functions like:
* getNode- returns the specific node from the graph.
* addNode- will add a node to the graph.
* connect- will connect between two given nodes with an edge with the given weight, if there is an edge between this two nodes it will update the weight of their edge with the given weight.
* getV -will return all the nodes that are in the graph as a Collection of nodes
*getE- will return all the edges that are coming out of a specific node as a collection of edges.
* removeNode - will delete a node completely from the graph.
and so on ... we have a great number of functions here you can see them all in our java doc.

on the next page we will explain our algorithms on the graph.    

