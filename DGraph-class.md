### fields
hashMap gmap, int count.

gmap:  hashmap that saves all the nodes in this graph.

count: count the changes in the graph.
### public DGraph ()
default constructor that create new graph.
### public node_data getNode(int key)
return node with the key that given.
### public edge_data getEdge(int src, int dest)
return node with the given source.
### public void addNode(node_data n) 
adds new node to the graph.
### public void connect(int src, int dest, double w)
adds new edge from src to dest.
### public Collection <node_data> getV()
returns all the nodes in the graph.
### public Collection <edge_data> getE(int node_id)
returns all the edges in the graph.
### public node_data removeNode(int key) 
removes the node with the given key.
### public edge_data removeEdge(int src, int dest)
removes the edge with the given src and dest.
### public int nodeSize()
returns the number of nodes in the graph.
### public int edgeSize()
returns the number of edges in the graph.
### public int getMC()
returns the field count.






