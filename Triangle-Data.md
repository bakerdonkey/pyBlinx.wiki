Triangles are stored in a vertex-index array above the vertex block. There are at least 2 types of models: simple and complex. Simple models are low-poly and only reference mesh data. In-game they're probably collision meshes. For both types the models seem to be defined like triangle strips.

For simple models, the data can be converted to an .obj with a "sliding window" that steps through every possible triple of shorts until it reaches the last value (can be arbitrary). However, this produces some incorrect triangles with little discernible pattern.

For complex models, the triangle array seems to be packed with additional data that is currently unknown and makes the naive "sliding window" break. There is an extra 4 bytes of data, two shorts 0 <= x <= 256, between each entry (uv?). However, there are additional 2-byte shorts peppered in the array. These may denote beginning and ends of strips.

Both types contain some negative valid vert-index values. These may be intentional and act as some sort of logical marker.
