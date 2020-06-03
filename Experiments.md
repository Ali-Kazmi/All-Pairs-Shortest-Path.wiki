Welcome to the All-Pairs-Shortest-Path wiki!
Here I will be comparing the performance of several implementations of Floyd Warshall on the APSP problem. For the code, please see the jupyter notebook of this repo. These will all use the floyd warshall algorithm (note other algorithms can also do this, like networkX's all pairs bellman ford. But we won't worry about those here) 

Progress as of 6/3:
- benchmarked the different implementations on small and medium graphs (results below)
- parallelized the numba version (and did correctness checks to be safe) 



- floyd_warshall (network x) 
- floyd_warshall_numpy (networkX) 
- shortest_path(method='FW') (scipy)  
- floyd_warshall_simple (my implementation, no optimizations) 
- floyd_warshall_nb (my implementation, numba single threaded) 
- floyd_warshall_parallel_nb (my implementation, numba parallel- releases python gil and uses multiple threads) 
- (todo) floyd_warshall_semiring (min, + semiring implementation) 

I will use the following graphs: 
- small graph: 1695 nodes, 999 edges (taken from california road data, top 1000 rows of the nodes and the edges) 
- medium graph: 4228 nodes, 2998 edges (more rows from the same data above, 3000 of each) 
- big graph: 
The chart below summarizes the findings. 
I took the best of 3 runs, using python's timeit magic 

| Implementation of FW  |  Small Graph |  Medium Graph | Notes | | | 
|---|---|---|---|---|---|
| NetworkX FW |  (3 trials didn't finish in 20 minutes) | N/A | Extremely slow. The implementation returns a dictionary of the shortest paths. The data type is also a network x graph, which could be slowing it down  |   |   |
|  NetworkX FW numpy  | 18.2 sec  |  4 min 51 sec | This uses the semiring min + implementation. It also returns a numpy matrix   | https://networkx.github.io/documentation/networkx-1.10/_modules/networkx/algorithms/shortest_paths/dense.html#floyd_warshall_numpy  |   |
|  Scipy |  408 ms | 9.7 sec  |  This is the fastest. It uses cython and specifies types, and uses sparse matix representations when possible.  |   |   |
|  FW simple | (tests didn't finish in 10 minutes)  | (tests didn't finish in an hour)  |   |   |   |
|  FW numba | 8.25 sec | 2 minutes 9 seconds  | Numba compiling slows down the first run.   |   |   |
|  FW parallel numba |  fastest: 5.9 sec | 1 min 30 seconds (all runs about the same time)  |  Raw runs for the small graph: [20.062070552000478, 17.761675238000862, 17.823350083999685]. This shows the numba compile time being noticeable. It's less noticeable for the medium graph, as all 3 runs there were approximately the same.  |   |   |
| |   |   |   |   |   |
|   |   |   |   |   |   |
|   |   |   |   |   |   |