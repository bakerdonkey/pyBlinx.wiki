Vertices for simple meshes are stored in blocks. Most blocks are composed of 16-byte lines, each containing 3 32-bit floats and a 32-bit delimiter. This fourth delimiting value is currently unknown. The three floats denote 3d coordinates for each vertex.

Vertices for more complex meshes seem to be stored similarly, but some vertices are repeated.