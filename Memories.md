# Overview
Memories are defined by data structure and number of rows and the block they belong in. Additionally the memory can be configured as FW accessible, addresses are automatically calculated based on Address map. Most of the keys are self explanatory.
# Keys
## memory:
To define the name the memory is accessed by
## block:
Which block contains the memory
## structure:
The structure used for every word line
## wordLines:
How many rows of the memory structure are contained
## addressStruct:
What structure or type is used to index into the memory rows
## regAccess:
Optional field (true|**false**) - defines if memory should consume address space and be accessible through the register interface.
## count:
Optional key defines arrays of memories
## offset:
Optional key allows modifying address generation in register space
## local:
Optional key (true|**false**) for memories that need to be in flops with fast array access
## memoryType:
Optional key to define memory (singlePort|**dualPort**|register) to define memory tpye

# Example
```yaml
memories:
  - {memory: myName, block: blockA, structure: aMemSt, wordLines: MEMORYA_WORDS, addressStruct: aMemAddrSt, regAccess: true, desc: "memory access from cpu"}
```
