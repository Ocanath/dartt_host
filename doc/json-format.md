# DARTT Host JSON Format

## Introduction

The following document defines the JSON serialization format for DARTT symbol trees.

The following assumptions are made:

1. DARTT register maps are statically allocated, well defined `structs`. In other words, a DARTT register map is a fixed *symbol tree*, where a given symbol may have children which are also DARTT register maps. 
1. DARTT register maps are trivially serializable, and fit within the hard boundaries built within the DARTT protocol

JSON was chosen because it is common, has well supported tooling, and is inherently suited for defining tree data structures.

## Format Description

DARTT JSON files have the following mimum features:

1. Version code. This is derived from the current `dartt_host` repo hash and verision tag, if present. The git has hash and git tag are obtained via pre-build scripting in CMake and are in a dedicated header as statically defined strings. This is important for traceability in case the standard drifts. There is no expectation that host side tooling will have backwards compatiblity with older versions, but it is helpful for developers to be able to identify which version of the standard they are working with.

1. Each tree node shall have the following minimum information:
	- `name`: The symbol name.
	- DARTT Offset (32-bit aligned)
	- `byte_offset`: Byte offset (absolute). DARTT does not require 32-bit aligned register maps explicitly (although breaking 32-bit alignment does somewhat complicate things due to the indexing scheme), so this is required to indicate misalignment.
	- `type_info`: a subset of type information for the child node. This contains child information if the node is a parent, or type information if the node is a leaf.

## Type Info:

The `type_info` field contains decriptors which indicate key information describing the symbol. It differs depending on whether the symbol has children, or is a leaf node. 

If the node is a parent, it will have a minimum a `fields` parameter, which contains its children. Example:

Example 'fields':
```json
      {
        "byte_offset": 24,
        "dartt_offset": 6,
        "name": "thing1",
        "type_info": {
          "fields": [
            {
              "byte_offset": 24,
              "dartt_offset": 6,
              "name": "v",
              "type_info": {
			.
			.
			.
```


Leaf nodes must contain the following information:

- `encoding`: `signed`, `unsigned`, or `float`
- `size`: number of bytes


### Arrays

It is possible for members to be arrays. This is indicated by the `dimensions` field. e.g.

```json
        "type_info": {
          "dimensions": [
            8
          ],
		"element_type": {
```

