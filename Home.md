## Welcome to the wiki!

Information here is speculative and subject to change as research progresses. Binary data snippets are little endian.


#### Definitions:
__xbe__ - Xbox executable format. More info [here](http://xboxdevwiki.net/Xbe). This contains most of Blinx's asset data.

__Data Section__ - Sections of the xbe that (pretty much) only contain data.

__Chunk__ - A region of a data section that contains vertices, adjacency (triangles), and other data. There seem to be different formats for chunks, but they all contain at least three distinct data fields:
* __Header__ - a region containing pointers and floats. Some headers have an array of 32-byte strings with names of texture files in the `./Media` folder. This is likely metadata for the model in the chunk.
* __Tripart List__ - Every model contains a list of one or more __triparts__. Has its own header that (sometimes) defines the number of triparts.
  * __Tripart__ - A structure that defines a section of the model that shares a single texture. A tripart has a header and a list of __tristrips__. The header defines the number of tristrips.
  * __Tristrip__ - A structure that has a short int defining its length and a list of short ints defining a [triangle strip](https://en.wikipedia.org/wiki/Triangle_strip).
* __Vertex List__ - A region that contains all usable vertex data for the model defined by the chunk. Has a header and an array of vertex structures. The header is 16 bytes and contains the number of vertices and some other unknown data. The vertex list is composed of 16-byte vertex structures.
  * __Vertex structure__- Three 4-byte floats and a 4-byte unknown value.