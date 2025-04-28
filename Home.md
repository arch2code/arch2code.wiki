# Introduction
Arch2code is a toolchain and methodology to create and manage architecture for hardware design. It is intended to improve productivity for Architects, Designers, Modellers, Verification, and Firmware Engineers. The toolchain supports the generation of all headers for SystemVerilog, SystemC, UVM, and FW platforms. It manages all interconnections between instances, allowing developers to focus on design implementation and eliminating engineering effort on plumbing.
The toolchain is extendible and customizable for specific use cases. 
Out of the box, arch2code supports [Verilator](https://www.veripool.org/verilator/), however, other simulators are supported.

# Arch2Code Pro
A Licensable closed-source extrension is available that adds additional functionality, such as tape-out ready hardware components, and verification addons such as tandem mode that allow cross verification between model and RTL.

# Install
# Examples
# Documentation
Architecture consists of three elements.
* High-Level - Hierarchical elements such as blocks, instances, and connections
* Mid-Level - Design objects that make up a block, such as memories, registers
* Low-Level - Data structure elements, such as interfaces, structures, types, and constants
