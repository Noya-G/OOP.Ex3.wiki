# Introduction
In this section you will find an explanation of the Dijkstra's Shortest path problem which we implemented in our [project](https://github.com/Noya-G/OOP.Ex3)  

## Let's get started!

In our assignment we faced and were asked to find a solution finding the shortest path on a directed weighted graph.
 
As we know - in graph theory, the shortest path problem is the problem of finding a path between two vertices (or nodes) in a graph (or a directed weighted graph) such that the additional of the weights of its constituent edges is minimized.

in addition - The problem of finding the shortest path between two intersections on a road map may be modeled as a special case of the shortest path problem in graphs, where the vertices correspond to intersections and the edges correspond to road segments, each weighted by the length of the segment.


### _**Dijkstra's Shortest-Path algorithm:**_
   
    function Dijkstra(Graph,source):

   	 create vertex set Q

   	 for each vertex v in Graph:		//Initialization
   		dist[v] <- INFINITY		//Unknown distance from source to V
   		prev[v] <- UNDEFINED		//Previous node in optimal path from source
   		add v to Q			//All nodes initially in Q (unvisited nodes)

         dist[source] <- 0			//Distance from source to source

   	 while Q is not empty:
   		u <- vertex in Q with min dist[u] //Source node will be selected first
   		remove u from Q


   		for each neighbor v of u:        // where v is still in Q
  			alt <- dist[u] + length(u,v)
  			if alt < dist[v]:	 // A shorter path to v has been found
   			dist[v] <- alt
   			prev[v] <- u

       return dist[], prev[]

