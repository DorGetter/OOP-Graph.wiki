# The Edge Object class: 
This class in charge of the creation of the edges in the graph.
 
##Edge fields: 

this class will create the edges of the graph, each edge will contain the following meta-data: 

* node_data src   >> the source vertex of the edge

* node_data dest  >> the destenation vertex of the edge

* double w        >> the "cost" of taking the travel on the edge.

## Constructors: 
the program support the following constructors for a creates a new edge:

1. input: node_data src, node_data dest, double w, graph g
