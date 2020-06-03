Welcome to the All-Pairs-Shortest-Path wiki!
Here I will be comparing the performance of several implementations of Floyd Warshall on the APSP problem. For the code, please see the jupyter notebook of this repo. These will all use the floyd warshall algorithm (note other algorithms can also do this, like networkX's all pairs bellman ford. But we won't worry about those here) 

- floyd_warshall (network x) 
- floyd_warshall_numpy (networkX) 
- shortest_path(method='FW') (scipy)  
- floyd_warshall_simple (my implementation, no optimizations) 
- floyd_warshall_nb (my implementation, numba single threaded) 
- floyd_warshall_parallel_nb (my implementation, numba parallel- releases python gill and uses multiple threads) 
- (todo) floyd_warshall_semiring (min, + semiring implementation) 

I will use the following graphs: 
- small graph: 1695 nodes, 999 edges (taken from california road data) 
- 
The chart below summarizes the findings. 
I took the best of 3 runs, using python's timeit magic 

| Implementation of FW  |  Small Graph |  Medium Graph | Notes | | | |
|---|---|---|---|---|---|
| NetworkX FW |  (3 trials didn't finish in 20 minutes) | n/a  |  |   |   |
|  NetworkX FW numpy  |   |   |   |   |   |
|  Scipy |   |   |   |   |   |
|  FW simple |   |   |   |   |   |
|  FW numba |   |   |   |   |   |
|  FW parallel numba |   |   |   |   |   |
|  FW semiring |   |   |   |   |   |
|   |   |   |   |   |   |
|   |   |   |   |   |   |