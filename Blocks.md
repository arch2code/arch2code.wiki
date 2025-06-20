Blocks are the basic architectural container of behavior. Block contain registers, memories, and ports, and instances. Ports are extrapolated from the connections defined. Blocks are instantiated through instances. There may be multiple instances of a block. As a good architectural rule it is recommended that a block be considered as a hierarchical block containing just instances of other blocks - ie a container block, or it be considered a design block.

# block:
Name of block and class definition
# blockGroup: 
This field is used for address generation to indicate the group the block belongs to
# hasVl:
Optional key (true|**false**). Used to determine if a System Verilog wrapper should be generated with the arch2code --newModule operation
# hasTb: 
Optional key (true|**false**). Used to determine if a standalone test bench should be generated 
# hasMdl:
Optional key (**true**|false). Used to determine if a model definition file should be generated
# hasRtl: optional(true)
Optional key (**true**|false). Used to determine if a System Verilog file should be generated with the arch2code --newModule operation
# params:
Parameters are used to define parameters that a block can be instantiated with (see parameters)

