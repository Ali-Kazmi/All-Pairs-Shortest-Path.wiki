Here I will be taking notes on relevant lectures (utilizing linear algebra for graph algorithms). 
These lectures were from a Siam Mathematics for Data Science conference in 2020, for a workshop called Linear Algebraic Tools for Graph Computation. Goal: get more familiar with this area to prepare for my PURA.


1. Mathematical Foundations of the GraphBLAS and big data (Kepner, MIT)  
- Graph Adjacency duality (we can represent graphs as matrices and do operations on them)  
- Edge perspective (looking at two matrices, in vertex out vertex for each edge. Row is the edge number) can make it easier to show hyperedges, which start at one vertex but goes to two other vertices. (This is a common thing, and adjacency matrix representations can't capture these simulatenous communications). The edge perspective can also capture multiple edges starting and ending at the same place w different weights. (closer to the data than adj representation). 
- Edge adjacency duality: transpose of the out edge * in edges = adj list! This was surprising. Common preprocessing step. 
- 

2.  SuiteSparse: GraphBlas, a parallel implementation of the graphBlas specification (Davis, TAMU) 
3. High performance Linear System Solvers with focus on graph laplacians (Peng, Georgia Tech)
4. Sparse Matrices beyond solvers: Graphs, Biology, and Machine learning (Buluc, LBNL) 
5. Q/A  