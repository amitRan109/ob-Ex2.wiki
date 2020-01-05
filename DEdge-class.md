### fields
int src, int dest, double weight, string info, int tag.

src, dest: the edge is from node src to node dest (represent by their keys).

weight: the cost cross this edge

info, tag: helps to algorithms action (used in algorithms class).

### public DEdge () 
default constructor that create new edge
### public DEdge (int src, int dest, double weight) 
constructor that make new edge from src to dest and update the weight.
### public DEdge (int src, int dest, double weight, String info)
constructor that make new edge from src to dest, and update the weight and info.
### getters and setters
let you get the fields, and to update them.
