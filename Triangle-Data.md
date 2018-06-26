Triangles are stored in a vertex-index array above the vertex block. Each array has a header starting after value 0xfffff05 with an unknown short (offset?) and the size of the array in shorts.

For simple models, the data can be extracted with a "sliding window" that steps through every possible triple of short until it reaches the last value. However, this produces some incorrect triangles with little discernible pattern. I speculate there may be bitvector that denotes correct and incorrect triangles in the array.

For complex models, the triangle array seems to be packed with additional data that is currently unknown and makes the "sliding window" break. The values 0xFF00 and 0x0001 show up a lot, even in models with <255 vertices, so I speculate they may have some significance.
