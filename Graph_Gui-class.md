we used Jframe to display the graph.
### fields
DGraph gr, Graph_Algo ga, boolean showGraph.
### public Graph_GUI()
default constructor that create new Graph_GUI.
### public Graph_GUI(graph g)
constructor that create new Graph_GUI and update gr to the given graph.
### public void setGraph_Algo(Graph_Algo ga)
gets Graph_Algo and update ga to the given one.
### private void initGUI()
makes frame and  calls setManu.
### public void setMenu()
adds manu bar and manues to the frame.
### public void actionPerformed(ActionEvent e)
prints results of the algorithms in class Algo_Graph. The function also can save, upload and show the graph.
### public void paint(Graphics g)
paint gr graph to the screen.


