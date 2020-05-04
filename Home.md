# ICP 13 (Graph Frames and GraphXAlgorithms)
## Introduction
Graph processing is an important aspect of analysis that applies to a lot of use cases. In this ICP, I worked on GraphFrames. I implemented different algorithms on a graphframe like Breath-First search (BFS), PageRank, triangle count, Label propagation algorithm etc. Triangle counts computes the number of triangles passing through each vertices. Shortest path algorithm finds the shortest path between two landmarks. PageRank is a algorithm used by lot of search engines and works by counting the number and quality of links to a page to determine a rough estimate of how important is the website. BFS finds the shortest path(s) from one vertex (or a set of vertices) to another vertex (or a set of vertices). Label Propagation Algorithm is an iterative algorithm where we assign labels to unlabelled points by propagating labels through the dataset.
 
### Input
1. Importing the datasets(station_data, trips_data) and creating DataFrames directly. Creating new a DataFrame station_vertices that only have 1 cols id, and crating another dataFrame trip_edges that has 2 cols (Start Station as src and End Station as dst) and creating a GraphFrame with this two DFs 
![](https://github.com/paul-gmz/BDP-ICP13/blob/master/Documentation/1.PNG)
1. Triangle counts computes the number of triangles passing through each vertices. Here I am calculating the triangle count of the graph frame created in the previous step.
![](https://github.com/paul-gmz/BDP-ICP13/blob/master/Documentation/2.PNG)
1. Shortest path algorithm finds the shortest path between two landmarks. Here I am calculating the shortest path between 'MLK Library' and 'Townsend at 7th'.
![](https://github.com/paul-gmz/BDP-ICP13/blob/master/Documentation/3.PNG)
1. PageRank is a algorithm used by lot of search engines and works by counting the number and quality of links to a page to determine a rough estimate of how important is the website. Here I am utilizing pageRank algorithm and displaying results.
![](https://github.com/paul-gmz/BDP-ICP13/blob/master/Documentation/4.PNG)
1. Saving graphs to a file 
![](https://github.com/paul-gmz/BDP-ICP13/blob/master/Documentation/5.PNG)

Bonus
1. Label Propagation Algorithm is an iterative algorithm where we assign labels to unlabelled points by propagating labels through the dataset. BFS finds the shortest path(s) from one vertex (or a set of vertices) to another vertex (or a set of vertices). Here I am implementing label propagation algorithm & BFS in the above created graph frame.
![](https://github.com/paul-gmz/BDP-ICP13/blob/master/Documentation/bonus.PNG) 
### Output
1. Output of step 1
![](https://github.com/paul-gmz/BDP-ICP13/blob/master/Documentation/out1.PNG)
1. Result of step 2 (triangle count)
![](https://github.com/paul-gmz/BDP-ICP13/blob/master/Documentation/out2.PNG)
1. Result of step 3 (Shortest path)
![](https://github.com/paul-gmz/BDP-ICP13/blob/master/Documentation/out3.PNG)
1. Result of step 4 (PageRank)
![](https://github.com/paul-gmz/BDP-ICP13/blob/master/Documentation/out4.PNG)
1. Result of step 5 (saving graph frame to a file)
![](https://github.com/paul-gmz/BDP-ICP13/blob/master/Documentation/out5.PNG)

Bonus
1. Result of bonus questions (label propagation & BFS)
![](https://github.com/paul-gmz/BDP-ICP13/blob/master/Documentation/bonus1.PNG)
## Issues/Limitations
I haven't encountered any issues in this ICP. It wasn't very complicated and went pretty smooth.
## References
https://towardsdatascience.com/label-propagation-demystified-cd5390f27472

