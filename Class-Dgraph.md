# The Graph Object class: 
This class in charge of the creation of the graph itself and will be using a data structure that will contain vertexes and edges between them. 

## Graph fields: 

* Private static final long serialVersionUID = 4L;
will set the serial version of the graph to a constant state; 

* HashMap<Integer,node_data> vertex; 
will hold the vertexes in a hash map data structure by the vertexes IDs. 

* HashMap<Integer, HashMap<Integer, edge_data>> edges; 
edges hold the edges in a hash map data structure in which the first Integer segment is the key id of the source point. 
and for each key, the sub hash map will represent all the edges going from it to the other vertexes.