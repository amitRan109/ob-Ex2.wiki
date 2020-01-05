### fields
int key, string info, point3D location, double weight, int tag, hashMap map.

key, location: the name of the node, and it's location on the graph (represent by object of type point3D).

info, weight, tag: helps to algorithms action (used in algorithms class).

map: hashmap that saves all the edges going out this node.
### public DNode ()
default constructor that create new node.
### public DNode (int key, String info, Point3D location)
constructor that make new node and update the relevant fields.
### public DNode (int k)
constructor that make new node and update it's name.
### public void add(int dest, edge_data e)
add edge to the hashmap.
### public edge_data removeEdge(int dest) 
remove edge from the hashmap.
### public int getSize ()
return the number of edges going out this node.
### public Collection <edge_data> getE()
return collection of the edges going out this node.
### getters and setters
let you get the fields, and to update them.




