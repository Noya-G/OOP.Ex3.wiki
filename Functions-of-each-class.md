# Introduction
Welcome to the **Functions** section. 

Here you will find:

- Each function explanation
- A table that contains every class variables

**For a deeper look please check each class at [*our git!*](https://github.com/Noya-G/OOP.Ex3/tree/master/src)**

## GNode: 

### A table of variables: 

| Variable | Definition |
| ------ | ------ |
| key | key of each vertex |
| info | info of each vertex |
| pos | a tuple that contains every position of a vertex |
| tag | visited or unvisited vertex - will be used in graph algo class |


#### Methods:

| Method | Definition | Returns |
| ------ | ------ | ------ | 
| get_key | key of each vertex | int |
| set_key | sets the key of each vertex | nothing |
| set_info | sets the info of each vertex | nothing |
| get_info | gets the info of each vertex | String |
| set_tag | sets the tag of each vertex | nothing |
| get_tag | gets the tag of each vertex | Int |
| set_pos | sets the position of each vertex within a tuple -> <x,y,z> a coordination for later usage in the graph | nothing |
| get_pos | gets the position of each vertex | tuple |

## DiGraph: 

### A table of variables: 

| Variable | Definition |
| ------ | ------ |
| mc | holds the modification that been done on the graph |
| edges | holds a list of each edge as tuples |
| vertices | a dictionary of vertices on the graph |



#### Methods:

| Method | Definition | Returns |
| ------ | ------ | ------ | 
| v_size | Number of vertices in this graph | int |
| e_size | Number of edges in this graph | int |
| get_mc | Number of modification done on this graph | int |
| add_edge | Adds an edge to the graph | boolean - **True** if edge added successfully or **False** if not  |
| has_edge | Graph has an edge by given a source and a destination | boolean - **True** if there is or **False** if not |
| add_node | Adds a vertex to the graph | boolean - **True** if there is or **False** if not |
| get_edge_weight | Gets the weight of an edge | float - if there isn't will return -1 else returns the weight |
| remove_node | Removes a node from the graph  | boolean - **True** if there is or **False** if not |
| remove_edge | Removes an edge from the graph | boolean - **True** if there is or **False** if not |
| get_node | A method that returns a GNode object by given a specific node | GNode |
| all_out_edges_of_node | All the nodes connected from node_id , each node is represented using a pair | dictionary |
| all_in_edges_of_node | All the nodes connected to (into) node_id ,each node is represented using a pair (other_node_id, weight) | dictionary |
| get_all_v | All the nodes in the Graph, each node is represented using a pair (node_id, node_data) | dictionary |

## GraphAlgo: 

### A table of variables: 

| Variable | Definition |
| ------ | ------ |
| graph | A graph that all the methods will work on. will be initiated was graph algo |



#### Methods:

| Method | Definition | Returns |
| ------ | ------ | ------ | 
| get_graph | The directed graph on which the algorithm works on | DiGraph |
| load_from_json | A method that loads the current graph from a json file | boolean - **True** if saved or **False** if not |
| save_to_json | A method that saves the current graph to a json file | boolean - **True** if saved or **False** if not |
| shortest_path | The shortest path from node id1 to node id2 using Dijkstra's Algorithm (as a different method) | A tuple of (float, list). If there isn't a path will return (float('inf'),[])  |
| connected_component | Finds the Strongly Connected Component(SCC) that node id1 is a part of. based on two helping functions below and compare them | list, if the given node does not exists will return an empty list |
| connected_components | Finds all the Strongly Connected Component(SCC) in the graph. | The list all SCC, If the graph is None the function should return an empty list []   |
| plot_graph | Plots the graph | None |


        Contains other methods that wasn't declared in the API. For further interest please take a peek at the GraphAlgo class! 
