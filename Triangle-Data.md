Triangles are stored in a vertex-index array above the vertex block. There are at least 2 types of models: simple and complex. Simple models are low-poly and only reference mesh data. In-game they're probably collision meshes.

For simple models, the data can be extracted with a "sliding window" that steps through every possible triple of short until it reaches the last value. However, this produces some incorrect triangles with little discernible pattern. I speculate there may be bitvector that denotes correct and incorrect triangles in the array. 

For complex models, the triangle array seems to be packed with additional data that is currently unknown and makes the "sliding window" break. 

Both types contain some negative valid vert-index values. These may be intentional and act as some sort of logical marker.
