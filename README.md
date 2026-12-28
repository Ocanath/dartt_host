# DARTT Host

This repository is a host-side dependency for DARTT devices.

It consists of two separate modules (names subject to change): 
1. `dartt_extract`: tooling for creating a .json file from a .elf file, and generate a `.h` C header from a `.json`. This is the code generation and code extraction utility which creates well defined struct memory map, and is the fundamental serialization tool which allows for peripheral defined memory maps directly from compiled C structures.

1. `DarttHost`: A statically linkable class which consumes a `.json` symbol tree definition and provides a communication link on the host system. It shall support cross platform UDP, TCP and serial communication through a transport layer and provide a simple interface (read, write, and sync) to a given target.

## DarttHost

The `DarttHost` class will consume a DARTT `.json` file on init as a required constructor argument. The `json` will be checked for validity - if invalid, all members will fail with a code indicating initialization failure.

The class will, at minimum contain a traversable symbol tree composed of DARTT symbol elements, and a dict allowing each member to be accessed by name.

The host class, via the transport layer, will have `write`, `read`, and `sync` communication primitives. 
Each of these methods will have overloaded definitions. The most basic two will have either a symbol name or dartt offset as input arguments. 

Example:

- `.write(dartt_offset, array, size)`
- `.write("symbol_name", &value)`

The most basic write overload is essentially a wrapper for `write_multi`. 

Reads shall have the dual functionality. Example:
- `.read(dartt_offset)`
- `.read("symbol_name")`

Internally, dartt elements in the symbol tree will have `dartt_mem` references into the internal `dartt_sync` class member. 

The class shall include accessor functions which allow manipulation of the controller and shadow copy 
elements by name. I.e. the controller and shadow memory will each have a getter and setter by symbol name. 

Blocking serial reads will rely on the `read_until_valid` method in [serial_cross_platform](external/serial_cross_platform). The callback will be registered based on the active transport layer (i.e. cobs/hdlc) and a DARTT CRC verification call.

Callback registration will be set based on the active transport settings. The class shall have a mode setting function which will switch between communication modes, which will contain all bookeeping for init, deinit and callback registration.


## Communication Layer

`dartt_host` will include a transport layer to handle communications. The following communication modes will be used to start:

- Serial, via the serial cross platform dependency
- TCP and UDP, via tinycsocket
- raw socket (AF_PACKET) 

The physical layer selection will be switchable and selected with a member function of the `DarttHost` class. Serial also will have at least two byte stuffing options, as implemented in the [byte stuffing](external/byte-stuffing/) dependency (COBS and HDLC).

Underneath DARTT there shall be two independent layers which define the communication stack. These are:
- Framing layer 
- 'Physical layer'

The framing layer will consist of: COBS, HDLC byte stuffing and None. All DARTT frames shall pass through the framing layer. If None is active they will pass through unaltered. The default shall be COBS. I.e. it is perfectly acceptable to pass a COBS frame to a UDP datagram.

The 'Physical layer' shall switch between Serial, UDP, TCP, and raw sockets.

## Dartt Extract

The primary goal of the extraction utility is to create a single source of truth for `.json` formats to be shared across multiple tools (command line tools, dashboards, etc).

## DARTT Dashboard

This code currently owns the functionality of DWARF symbol tree extraction as non-portable internal functionality. One of the core objectives of this project is to extract that functionality into a standalone project with a linkable library core. The dashboard will then link against this library core for symbol extraction. The eventual goal is to take out all DARTT and comms logic from the dashboard and leave it basically as a graphical handler which depends on `dartt_host` - however, this will happen gradually. 

1. First, and most importantly, the symbol extraction to `.json` tool will migrate to `dartt_host`. The dashboard can still inject plotting specific settings into the `.json`, and it shall be written into the `.json` spec that additional symbol specific settings may be added so long as the minimum basic parameters per symbol are undisturbed. The critical goal here is to have one source of truth for the .json format so it's exchangable between projects - this means that the .json format has a single external source of truth
1. Communication will be refactored to rely on this class over the hand rolled communication link in the dashboard. This is a low priority since dashboard comms work well currently and are specifically suited to that application. 

Once this project is built and linkable, the dashboard should link it as a submodule and the submoduled dependencies (elfio, json, libdwarf, and dartt-protocol) can be removed from the dashboard parent.



## Gtest

This project should include Gtest C++ unit testing. I don't currently know how to set up that boilerplate - we'll start with a couple of simple tests (DFS of an example symbol tree with node order confirmation) and build from there. 
