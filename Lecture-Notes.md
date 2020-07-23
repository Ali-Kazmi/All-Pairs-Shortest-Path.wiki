Here I will be taking notes on relevant lectures (utilizing linear algebra for graph algorithms). 
These lectures were from a Siam Mathematics for Data Science conference in 2020, for a workshop called Linear Algebraic Tools for Graph Computation. Goal: get more familiar with this area to prepare for my PURA.


1. Mathematical Foundations of the GraphBLAS and big data (Kepner, MIT)  
- Graph Adjacency duality (we can represent graphs as matrices and do operations on them)  
- Edge perspective (looking at two matrices, in vertex out vertex for each edge. Row is the edge number) can make it easier to show hyperedges, which start at one vertex but goes to two other vertices. (This is a common thing, and adjacency matrix representations can't capture these simulatenous communications). The edge perspective can also capture multiple edges starting and ending at the same place w different weights. (closer to the data than adj representation). 
- Edge adjacency duality: transpose of the out edge * in edges = adj list! This was surprising. Common preprocessing step. 
- dense: normal. Spare: nonzero values ~the same as one row. Hypersparse: almost completely empty. 
- (a review of semirings. They all preserve sparsity. What was interesting is that union is a semiring, which i didn't expect) 

2.  SuiteSparse: GraphBlas, a parallel implementation of the graphBlas specification (Davis, TAMU) 
- has matrix vector multipy, unions, submatrix assignment, reduce to vector/scalar, and transpose. All written in linear algebra. It's flexible on which operators you use. 
- (apparently assigning submatrix took 6000 lines of code to get efficient and parallel... wow) 
- sparse implementation: compressed sparse rows are common. Compressed sparse columns happen 
- to implement parallel matrix matrix mult and matrix vector multipy, there are a few options: set unions, dot with mask, dot without mask for dense matrices, or hash method. 
- The mask is common for graph algos because the if statement inside the loops that checks if it's seen becomes represented as a mask operation! Logical indexing. Can reduce computation a lot depending on size of mask. 
- Gatter and Scatter come into play on some of the gustabson method of matr matr multiply. This has multiple threads per column, sharing using atomics. 
- for the hash method, there are collisions potentially. It's fast if these collisions don't happen too often.  
- This library uses concurrent data structures. 
- some finite state machines come into play when thinking about the lock 
- after digging into the user guide, it's possible to interface into this from python... could be a cool thing to try to see what speed I can get. There is also a pygraphblas wrapper library that could help me use it easier. 
3. High performance Linear System Solvers with focus on graph laplacians (Peng, Georgia Tech!!)
- To construct the graph laplacian: use diagonals (degree) and off diagonals (negative = edge weights) 
- connections to symmetric matrices and undirected graphs (dags are more complex) 
- spring mass systems and elliptic matrices somehow relate to learning? Weird. Spectaral clustering for image segmentation, for example. 
- Many iterations of Lx=b (laplacian systems) is linear programming. 
- general linear algebraic tools for linear algebraic systems are an open problem (a thesis by some person showed that for 3d Finite element sims that more linear algebra can't help... he said it looks pessimistic in some areas). Laplacians are an exception: practical results with it in elliptical problems. (matlab already has stuff that works for 10^6 nonzeros with some wizard like command) 
- numerical method: we can look at how long it takes to converge. The precondition methods help a lot (if we know something close to A but less computationally expensive) and made new things practical. Many variations. If we throw away small values (causing errors), we can approximate much larger problems. Graph theory can be used to build preconditions! 
- Lots of new benchmarks are coming (he even specifically mentioned shortest paths as one of this examples)
- tree based solutions can be transformed to a graph solution (using some preconditions and other choices) (at cost) 
- (numerical issues w laplacian solvers): better convergence with increased precision (staying in just doubles hurts the preconditioners because of error). 
4. Sparse Matrices beyond solvers: Graphs, Biology, and Machine learning (Buluc, LBNL) 
- push pull implementations are possible thanks to masks. If the mask is sparse enough, we can change the direction of the search (thus optimizing without even thinking about graphs). 
- GraphBlast is graphblas with automatic direction optimization. Also made a lot of strides with GPU optimizations. (Extensively evaluated on SSSP, where it was shown to be faster than competitors). This could be worth implementing APSP with! 
- kernel methods in machine learning: kernels can get knowledge and exploit infinite dimensionality and nonlinear feature spaces. used in SVM and kPCA. Key technique in AI.   
- Kernel methods can be used in graph theory! They used the inner product betwen two graphs as the average of the inner product and a random walk path on the two graphs. This can be represented as a modified graph laplacian (connecting to talk 3) (used a molecule example, which was cool). This relates to the Kroneker product (defined in a linear algebraic way, relating degree, vertex label, adjacency, and edge labels all at once!) 
- Kronecker product is not usually just defined then solved; that would be reundant. The better way is to use a streaming kronecker product when we do it on the fly (discarding what we don't need). Uses gpu and fancy graph partitioning stuff. (lol he mentions how python was slow using cython. I need to read this paper: A high throughput solver for marginalized graph kernels on GPU). 
- A more applicable example: markov cluster algorithm (used for protein similarity). # edges between any 2 nodes in a cluster is greater than # paths to different clusters. Random walks remain within a cluster, so we can compute probabilities by squaring the matrix. It needs to be pruned to avoid too much density. Boils down to sparse matrix multiply. (these are trillion edge graphs, so we can't materialize the square. We have to do subsets at a time). The HPC version of MCL (this) can do protein foldings that the older algorithm never could. Supercomputer accelerated as well to utilize as many gpu's as possible. 3 of the 5 codes they benchmarked are open sorce, todo: look at this. Paper: optimizing high performance markov clustering for pre-exascale architectures. 
- spGEMM for DNA read overlapping! Long reads, goal is finding overlaps. Matrix multiplications can generate overlap matrix using a semiring and using the algebra a lot. (A*Atranspose). (note: he has a youtube channel with longer talks on these things, hpc for bioinf) 



todo: look at the following 
- https://www.youtube.com/channel/UCy5RC1dUy0OStfM8WzRE5HA/videos
- https://github.com/gunrock/graphblast