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
- 

4. Sparse Matrices beyond solvers: Graphs, Biology, and Machine learning (Buluc, LBNL) 
5. Q/A  