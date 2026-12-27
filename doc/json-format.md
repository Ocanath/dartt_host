# DARTT Host JSON Format

The following document defines the JSON serialization format for DARTT symbol trees.

The following assumptions are made:

1. DARTT register maps are statically allocated, well defined `structs`. In other words, a DARTT register map is a fixed *symbol tree*, where a given symbol may have children which are also DARTT register maps. 
1. DARTT register maps are trivially serializable, and fit within the hard boundaries built within the DARTT protocol

JSON was chosen because it is common, has well supported tooling, and is inherently suited for defining tree data structures.

DARTT JSON files have the following mimum features:

1. Version code. This is derived from the current `dartt_host` repo hash and verision tag, if present. The git has hash and git tag are obtained via pre-build scripting in CMake and are in a dedicated header as statically defined strings. This is important for traceability in case the standard drifts. There is no expectation that host side tooling will have backwards compatiblity with older versions, but it is helpful for developers to be able to identify which version of the standard they are working with.

1. Each tree node shall have the following minimum information:
	- Symbol name
	- Size (number of bytes)
	- DARTT Offset (32-bit aligned)
	- Byte offset (absolute)
