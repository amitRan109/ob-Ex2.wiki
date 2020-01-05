### fields
graph g. g is object type graph and all function in this class are check on it. 
### public void init(graph g)
make new graph_algo from graph g
### public graph copy()
make a deep copy of this graph_algo
### public void init(String file_name)
make new graph_algo from file
### public void save(String file_name)
save this graph_algo in file
### public boolean isConnected()
return true if this graph is connected
### public double shortestPathDist(int src, int dest)
return the weight of the shortest path between 2 nodes. if there is no path, it returns -1.
### public List<node_data> shortestPath(int src, int dest)
return the shortest path between 2 nodes. if there is no path, it returns null.
### public List<node_data> TSP(List<Integer> targets)
return the shortest path between a list of nodes. if there is no path, it returns null.
### private void clear()
return the node to his starting position
### private int getMin ()
return the key of the node with the minimum weight
### private boolean TwoNodesNoEdge (List<Integer> targets)
return true if there is more then 1 node that don't have edges.