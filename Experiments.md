Welcome to the All-Pairs-Shortest-Path wiki!
Here I will be comparing the following algorithm's performance for the APSP problem. For the code, please see the jupyter notebook of this repo. 

- all pairs djikstra path (networkx) 
- all pairs bellman ford path (network x)  
- floyd_warshall (network x) 
- floyd_warshall_numpy (networkX) 
- shortest_path(method='FW') (scipy)  
- floyd_warshall_simple (my implementation, no optimizations) 
- floyd_warshall_nb (my implementation, numba single threaded) 
- floyd_warshall_parallel_nb (my implementation, numba parallel- releases python gill and uses multiple threads) 
- (todo) floyd_warshall_semiring (min, + semiring implementation) 

| Algorithm  |  Small Graph (1700x1700 adj matrix,  |  Medium Graph |   |   |   |
|---|---|---|---|---|---|
|   |   |   |   |   |   |
|   |   |   |   |   |   |
|   |   |   |   |   |   |
|   |   |   |   |   |   |
|   |   |   |   |   |   |
|   |   |   |   |   |   |
|   |   |   |   |   |   |
|   |   |   |   |   |   |
|   |   |   |   |   |   |