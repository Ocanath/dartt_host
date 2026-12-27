# DARTT Host

This repository is a host-side dependency for DARTT devices.

It consists of two separate modules (names subject to change): 
1. `dartt_extract`: tooling for creating a .json file from a .elf file, and generate a `.h` C header from a `.json`. This is the code generation and code extraction utility which creates well defined struct memory map, and is the fundamental serialization tool which allows for peripheral defined memory maps directly from compiled C structures.

1. `DarttHost`: A statically linkable class which consumes a `.json` symbol tree definition and provides a communication link on the host system. It shall support cross platform UDP, TCP and serial communication through a transport layer and provide a simple interface (read, write, and sync) to a given target.

## DarttHost

The `DarttHost` class will consume a DARTT `.json` file on init as a required constructor argument. The `json` will be checked for validity - if invalid, all members will fail with a code indicating initialization failure.

The class will, at minimum contain a traversable symbol tree composed of DARTT symbol elements, and a dict allowing each member to be accessed by name.

The host class, via the transport layer, will have `write`, `read`, and `sync` communication primitives. 


## Transport Layer

`dartt_host` will include a transport layer to handle communications. The following communication modes will be used to start:

- Serial, via the serial cross platform dependency
- TCP and UDP, via tinycsocket

The physical layer selection will be switchable and selected with a member function of the `DarttHost` class. Serial also will have at least two byte stuffing options, as implemented in the [byte stuffing](external/byte-stuffing/) dependency (COBS and HDLC).


## Dartt Extract

The primary goal of the extraction utility is to create a single source of truth for `.json` formats to be shared across multiple tools (command line tools, dashboards, etc).

## DARTT Dashboard

This code currently owns the functionality of DWARF symbol tree extraction as non-portable internal functionality. One of the core objectives of this project is to extract that functionality into a standalone project with a linkable library core. The dashboard will then link against this library core for symbol extraction. The eventual goal is to take out all DARTT and comms logic from the dashboard and leave it basically as a graphical handler which depends on `dartt_host` - however, this will happen gradually. 

1. First, and most importantly, the symbol extraction to `.json` tool will migrate to `dartt_host`. The dashboard can still inject plotting specific settings into the `.json`, and it shall be written into the `.json` spec that additional symbol specific settings may be added so long as the minimum basic parameters per symbol are undisturbed. The critical goal here is to have one source of truth for the .json format so it's exchangable between projects - this means that the .json format

Once this project is built and linkable, the dashboard should link it as a submodule and the submoduled dependencies (elfio, json, libdwarf, and dartt-protocol) can be removed from the dashboard parent.



## Gtest

This project should include Gtest C++ unit testing. I don't currently know how to set up that boilerplate - we'll start with a couple of simple tests (DFS of an example symbol tree with node order confirmation) and build from there. 
