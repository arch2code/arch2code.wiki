# Introduction
Arch2code is a toolchain and methodology to create and manage architecture for hardware design. 
The tool chain allows the management of a single source of truth definition of an architecture.
It is intended to improve productivity for Architects, Designers, Modellers, Verification, and Firmware Engineers. The toolchain supports the generation of all headers for SystemVerilog, SystemC, UVM, and FW platforms. It manages all interconnections between instances, allowing developers to focus on design implementation and eliminating engineering effort on plumbing.
The toolchain is extendible and customizable for specific use cases. 
Out of the box, arch2code supports [Verilator](https://www.veripool.org/verilator/), however, other simulators are supported.

# Arch2Code Pro
A Licensable closed-source extension is available that adds additional functionality, such as tape-out ready hardware components, and verification addons such as tandem mode that allow cross verification between model and RTL.

# Install & Test
 
## Install and Run in Docker Container Environment
1. Create / update the local user docker image from the generic `a2c-prod` image, with current user credentials  
`make -f docker/Makefile dockerImage`
1. Start the docker container from the local user docker image  
`make -f docker/Makefile dockerRun`
1. From the running docker container prompt, start the `hello_world` test in `/work` directory  
`make hello_world`

# Examples
# Documentation
Architecture consists of three elements.
* High-Level - Hierarchical elements such as blocks, instances, and connections
* Mid-Level - Design objects that make up a block, such as memories, registers
* Low-Level - Data structure elements, such as interfaces, structures, types, and constants
