Welcome to the All-Pairs-Shortest-Path wiki!
Here I will be comparing the performance of several implementations of Floyd Warshall on the APSP problem. For the code, please see the jupyter notebook of this repo. 

Progress as of 7/7
- watched lots of SIAM Mathematics of Data Science lecutres on relevant topics. Notes here: https://github.com/Ali-Kazmi/All-Pairs-Shortest-Path/wiki/Lecture-Notes 
- Parallelized the numba code, results below: (note: these were on a weaker machine than the cython versions below due to colab's resource allocation. Just compare them against themselves). (0.88 gb ram). This was on a dense graph with 5590 nodes. 

| implementation   |  speed | notes  |   
|---|---|---|
|  numba |  2 minute 37 seconds |  normal numba code | 
|  numba parallel | 2 minute 1 seconds  | prange| 
|  numba parallel semiring | 1 minute 37 seconds  | prange+semir | 
|  scipy |  2 min 27 seconds | library implementation, uses cython | 
|  cython parallel | 1 min 0 seconds | prange (note: colab allocated a better computer again... 0.9 ram now) | 
|  cython parallel semiring |  45.3 seconds | prange+semir | 

Progress as of 6/24: 
Finished implementing a numba version of FW (fixed bugs). All the relevant correctness checks are done in the notebook. I also cleaned up the notebook significantly by deleting lots of failed trials (most that were detailed below) to make it easier to read.  
As for speed, see the table below, all done for a graph with 5590 nodes and 4495 edges: 

| implementation   |  speed | notes  |   
|---|---|---|
|  scipy |  1 minute 43 seconds |  original scipy. Uses cython | 
|  cython semiring | 1 minute 40 seconds  | Cython and min+ | 
|  cython parallel | 1 minute 5 seconds  | Cython and cython prange | 
|  Numba  | 1 min 36 seconds | Numba implementation  | 
|  numba semiring  | 1 min 35 seconds  | Numba, Min +  | 

Some weird stuff started happening with the parallelism though that was't happening before. On the numba version, the parallel versions took the exact same amount of time (on this and smaller problems) leading me to think that it isn't actually parallelizing on those cases. Will need to look into it further. 

I also cleaned up the notebook to show just the relevant experiments. For documentation of the process, see below for the weekly progress. 

Progress as of 6/18: 
- Took SCIPY's code, parallelized it, and turned it into min, +. Ran expreiments on a graph with 5590 nodes and 4995 edges. Results summarized below 

| implementation   |  speed | notes  |   
|---|---|---|
|  scipy |  59 seconds |  original scipy. Uses cython | 
|  parallel | 51 seconds  | Cython and cython prange | 
|  parallel semiring  | 42 seconds  | Cython and min,+  | 

I also tried different indexing on the parallel numba implementation, but that only sped it up by 3 seconds on what took a minute and 11 seconds before (a graph of 4228 nodes). Details for that graph are below. 

For a graph of 4228 nodes: 

| implementation   |  speed | notes  |   
|---|---|---|
|  numba | 1 minute and 8 seconds  |  I still feel like i'm missing something in my implementation | 
|  scipy |  9.4 seconds |  original scipy. Uses cython | 
|  parallel |  8.7 seconds | Cython and cython prange (my impl.) | 
|  parallel semiring  | 8.3 seconds  | Cython and min,+ (my impl)| 

Progress as of 6/3:
- benchmarked the different implementations on small and medium graphs (results below)
- parallelized the numba version (and did correctness checks to be safe) 
- numba overhead of JIT: it works by compiling it on the first run. Subsequent runs don't need to do the compile. The overhead is noticeable for small problems (on the level of seconds). When it gets into minutes for a problem, the differences due to compilation are small. 

Implementations to compare:
- floyd_warshall (network x) 
- floyd_warshall_numpy (networkX) 
- shortest_path(method='FW') (scipy)  
- floyd_warshall_simple (my implementation, no optimizations) 
- floyd_warshall_nb (my implementation, numba single threaded) 
- floyd_warshall_parallel_nb (my implementation, numba parallel- releases python gil and uses multiple threads) 

I will use the following graphs: 
- small graph: 1695 nodes, 999 edges (taken from california road data, top 1000 rows of the nodes and the edges) 
- medium graph: 4228 nodes, 2998 edges (more rows from the same data above, 3000 of each) 

The chart below summarizes the findings. 
I took the best of 3 runs, using python's timeit magic 

| Implementation of FW  |  Small Graph |  Medium Graph | Notes | | | 
|---|---|---|---|---|---|
| NetworkX FW |  (3 trials didn't finish in 20 minutes) | (tests didn't finish in an hour) | Extremely slow. The implementation returns a dictionary of the shortest paths (it by default also computes predecessors and just doesn't return it. The data type is also a network x graph, which could be slowing it down  |  https://networkx.github.io/documentation/networkx-1.10/_modules/networkx/algorithms/shortest_paths/dense.html#floyd_warshall |   |
|  NetworkX FW numpy  | 18.2 sec  |  4 min 51 sec | This uses the semiring min + implementation. It also returns a numpy matrix   | https://networkx.github.io/documentation/networkx-1.10/_modules/networkx/algorithms/shortest_paths/dense.html#floyd_warshall_numpy  |   |
|  Scipy |  408 ms | 9.7 sec  |  This is the fastest. It uses cython and specifies types, and uses sparse matix representations when possible. It also uses numpy.  |  https://github.com/scipy/scipy/blob/master/scipy/sparse/csgraph/_shortest_path.pyx |   |
|  FW simple | (tests didn't finish in 10 minutes)  | (tests didn't finish in an hour)  |   |   |   |
|  FW numba | 8.25 sec | 2 minutes 9 seconds  | Numba compiling slows down the first run.   |   |   |
|  FW parallel numba |  5.9 sec | 1 min 30 seconds  |  Raw runs for the small graph: [20.062070552000478, 17.761675238000862, 17.823350083999685]. This shows the numba compile time being noticeable. It's less noticeable for the medium graph, as all 3 runs there were approximately the same (275.5 or 275.6 for all).  |   |  | 
FW semiring numba (parallel) | | 1 min 11 seconds  |   |   |   |   |
 FW Cython|   |  :( |   |   |   |   |
|   |   |   |   |   |   |