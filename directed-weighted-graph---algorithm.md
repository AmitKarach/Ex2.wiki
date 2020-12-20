# our algorithm
here we will explain our functions on the graph itself here we will use the class DWGraph_Algo thats is in the api package in src file.

## what is it contains?
we have here a few components to our graph:
* graph -first is a directed_weighted_graph which will be our graph/
* wieghts - this ArrayList that contains doubles will help us later to "remember" the distance of each node from a certain node.
* parents - this ArrayList that contains node_data will help us "remember" for each node from how is his previous node in the shortest path to a certain node.

## our functions:
we have here a few:
* init - will initiat our graph.
* copy- will deep copy a graph - meaning will create a new graph and will copy all the nodes and then connect them like in the original graph.
* is connected- checks if from all the nodes of the graph we can get to all the nodes of the graph and here we are using two functions:
1. RCopy which will copy the graph but will reverse all the edges meaning the src is now the dest and vice versa.
2.DJ- dijkstra algorithem to help us map the distance of all the nodes from a certain node (we will explain this later).
and what we we will do we check if u can get to all the nodes from a certain using DJ and then we will reverse the graph using RCopy and check again and if again u can get to all the nodes that means the graph is connected.
* shortestPathDist-  here we will find what is the distance from a certain node to a certain node, we will again use DJ to map all the distances from the given nodes and then simply return the weight that we saved in our arrayList Weights/
*shortestPath - here we will not only return the distance but also a List of nodes that are the shortest path from a from a certain node to a certain node, we will again use here the DJ function and anther function also named shortestPath that will get the dest node and create a List using the info in our parants ArrayList that we mentioned before simply adding for each node his parent from the arrayList.
*save- saves a graph to a json file.
*load- loads a graph from a json file .
*loadGraph- loads a graph from a json string and not a file.
*DJ- this is the heart of our graph algorithm as you saw it is in every function here and this is how it works:
first we start by zeroing our graph meaning we will go to evrey node and write in the info "unvisited" and we will create our weights and parents ArrayLists.
and now we add the given node to a PriorityQueue and set him in weights as 0 and in perents we add him and his parent null.
now we will go on and get out the first object from the PriorityQueue which is the one with the least weight on him and go through his neighbors and giving them weight same as the weight of the object from the queue + the weight of the edge between them and we add the node from the queue in the ArrayList Parents to them as there parent and we add them to the queue and we change the info of the node we were just on to visited.
then we go again and pull a node from the queue until we pulled them all thats means we went through all the nodes and we gave them all a distance. 