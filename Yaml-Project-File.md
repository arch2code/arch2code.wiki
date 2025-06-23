# Overview
The yaml project file is the top level definition of the project. It references the data schema as well as other configuration information for the project. The project file can be included in higher level project files. In this case, only the `projectFiles:` key is parsed


## projectName: 
The project name is used in multiple places in the project

## projectFiles:
The projectFiles are a list of the regular yaml files that are parsed to generate the database. Note that lower level yaml files can add attitional yaml files to be parsed
relative path names are resolved based on location of project file (this includes sub projects)

## addressControl: 
The addressControl file contains all the information to resolve all the addresses 

## topInstance: 
This key indicates the top level block of the design

## dirs: 
This is list of locations that can be referenced as base path in fileMap section. The only required key is root.
An additional key a2c is automatically created and is the path to the arch2code directory structure. A path can be started with `$<key>` to perform path substitution
```yaml
dirs:
  root: ../..    # project root directory relative to project file - required  
  base: $root/includes  
  model: $root/model
```
## Template configuration
There is a per generated language mapping file that defines how sections->generator templates are handled. These config files are used to link generated sections to the python. 
The set of template configuration files are optional. These should only be used if you need to
override the default settings. The main reason to override is if you
have added your own custom template files
### docConfig:
Optional key to specify the document template config. Default value is `$a2c/pro/config/docConfig.yaml`
### cppConfig: 
Optional key to specify the SystemC template config. Default value is `$a2c/pro/config/cppConfig.yaml`
### svConfig:
Optional key to specify the System Verilog template config. Default value is `$a2c/pro/config/svConfig.yaml`

## fileGeneration:
The fileGeneration section provides information about project directory structure to simplify the maintenance of the project. This allows generation of files for new blocks. Note that directory structure will mirror 
architecture hierarchy.
### template: 
This is the path to template for file generation, typically this is
`$a2c/templates/fileGen/fileGen.py`

### fileMap:
fileMap provides information for how to create all the appropriate implementation files. The fileMap section 
contains a set of keys, one per file type. The keys correspond to different file types understood by the fileGen 
process. Valid keys are as follows
| key | Ext | Mode | Description   |
| ------ | -- | -- | ------------- |
| blockBase  | hdr,src   | block | C++ interface base classes for a block | 
| block      | hdr,src   | block | C++ block implementation shell | 
| rtlModule  | sv        | block | RTL block implementation shell | 
| vlSvWrap   | sv,hdr    | block | Verilator wrapper | 
| vlSvWrap   | svVariant | block | Verilator varient wrapper | 
| tandem     | hdr,src   | block | a2cPro Tandem wrappers | 
| tbConfig   | src       | block | C++ standalone testbench configuration | 
| testBench  | hdr,src   | block | C++ testbench implementation shell | 
| tbExternal | hdr,src   | block | C++ testbench interface wrappers | 
| include    | hdr,src   | context | C++ include files | 
| includeFW  | hdr,src   | context |  C++ Firmware include files | 
| package    | sv        | context | RTL include files | 

Each key contains a list of parameters that drive the
file generation. File names generated `[basePath]\[objectPath]\[objectName][name].[ext]`
#### mode:
Generation has 2 modes, `block` and `context`.

Block mode creates a file per design block. The design block name becomes the `objectName` part of the filename.
The `objectPath` reflects the block heirarchy
In block mode the `cond:` depend on the block definition.

Context mode creates a file per yaml file. The yaml file name becomes the `objectName` part of the filename.
The `objectPath` reflects the yaml heirarchy
In context mode the `cond:` field depend on yaml file data.
Context mode is typically used for includes/packages

#### name:
This is part of the file after the object name.

#### basePath:
This is the path to the file based on the `dirs:` section

#### ext:
This contains a set of keys appropriate for the various file extensions generated as per table above

#### fileCopyrightStatement:
This is a copyright statement that is added to all generated files. This should conform to whatever your 
project or company requires

### fileMap Example
```yaml
fileGeneration:
  template: $a2c/templates/fileGen/fileGen.py
  fileMap:
    blockBase: 
      name: "_base" 
      ext: {hdr: "h"} 
      cond: {hasMdl: true} #if the block has the attribute hasMdl: true then generate the block
      mode: block 
      basePath: base 
      desc: "Module Base class header file"
    block: 
      name: ""
      ext: {hdr: "h", src: "cpp"}
      cond: {hasMdl: true}
      mode: block
      basePath: model
      desc: "Model implementation file"
    include: 
      name : "Includes"
      ext: {hdr: "h", src: "cpp"}
      cond: {smartInclude: true} # only add includes based on dependency
      mode: context
      basePath: model
      desc: "yaml based include file"
   # standard copyright statement to be added to all generated files - change to suite your company
  fileCopyrightStatement: "copyright the arch2code project contributors, see https://github.com/arch2code/arch2code/src/main/LICENSE"

```
# Address generation
The arch2code provides the capability to manage all the addresses used in the system. The address generation is defined by the addressControl file specified in the project file 

The address generation is intended to work in a hierarchically decoded design. Note however the basic address generation works regardless of the decode scheme in the design. The addressing scheme is in two parts. 

The first part is calculating 
all the address offsets within a block. Register and Memories (assuming regAccess: True in the memory definition) all consume space in the block level address scheme.

Memories consume space based on a power of 2 rounded up number of bytes (with a minimum) per wordline. Eg a 5 byte per wordline memory will consume 8 bytes per wordline. Registers similary consume space based on their size and a power of 2 rounded up number of bytes.

The second part is the calculation of the architectural level addresses of the blocks. These are calculated based on keys in this file. Note that the gross allocation of space is managed in the yaml design files, in that blocks must be directly identified as requiring address space, and the number of address space multiples are specified in the yaml design files
and are not automatically calculated (but they are checked)

Finally, the address generation also creates some enums used that can be used in the design.

The address calculation work on the premise of address groups. Consider a design as follows

```mermaid
graph TB
    subgraph top["top"]
        direction TB
        subgraph ip3["ip3<br>0x02000000"]
            direction TB
            block1_3["block1_3<br>0x02000000"]
            block2_3["block2_3<br>0x02100000"]
        end
        
        subgraph ip2["ip2<br>0x01000000"]
            direction TB
            block1_2["block1_2<br>0x01000000"]
        end
        
        subgraph ip1["ip1<br>0x00000000"]
            direction TB
            block1_1["block1_1<br>0x00000000"]
            block2_1["block2_1<br>0x00100000"]
            block3_1["block3_1<br>0x00200000"]
        end
    end
```
```
top
  ip1        0x00000000 <-- first offset inside top group
    block1_1 0x00000000 <---- first offset inside ip1 group
    block2_1 0x00100000 <---- second offset inside ip1 group (consumes 2 address mult)
    block3_1 0x00300000 <---- third offset inside ip1 group   
  ip2        0x01000000 <-- first offset inside top group
    block1_2 0x01000000 <---- first offset inside ip2 group
  ip3        0x02000000 <-- first offset inside top group
    block1_3 0x02000000 <---- first offset inside ip3 group
    block2_3 0x02100000 <---- second offset inside ip3 group
```
In this example different blocks exist inside separate address groups
The address group is specified in the `instances:` table using the `addressGroup:` key

Assuming the blocks are instanced as follows
```yaml
instances:
  uTop: {container: top, instanceType: top, instGroup: all, addressGroup: top, addressMap: False}
  uip1: {container: top, instanceType: ip1, instGroup: all, addressGroup: top, addressMap: True}
  uip2: {container: top, instanceType: ip2, instGroup: all, addressGroup: top, addressMap: True}
  uip3: {container: top, instanceType: ip3, instGroup: all, addressGroup: top, addressMap: True}
  ublock1_1: {container: top, instanceType: block1_1, instGroup: all, addressGroup: ip1, addressMap: True}
  ublock2_1: {container: top, instanceType: block2_1, instGroup: all, addressGroup: ip1, addressMap: True, addressMultiples: 2}
  ublock3_1: {container: top, instanceType: block3_1, instGroup: all, addressGroup: ip1, addressMap: True}
  ublock1_2: {container: top, instanceType: block1_2, instGroup: all, addressGroup: ip2, addressMap: True}
  ublock1_3: {container: top, instanceType: block1_1, instGroup: all, addressGroup: ip1, addressMap: True}
  ublock2_3: {container: top, instanceType: block2_1, instGroup: all, addressGroup: ip1, addressMap: True}
```
So ip1-ip3 all belong in the top address group
The lower level blocks all exist in block groups associated with their ip

## AddressGroups:
This key is used to define the independent address groups. Each key inside this is the address group

### addressIncrement:
For each block in the design that is instanced with `addressMap: True`, the instance will consume an `addressIncrement:` of space multiplied by `addressMultiples:`
### maxAddressSpaces:
How many address spaces exist in this group
### varType:
Create a variable type - ie an auto generated type similar to `types:` section that can hold the number of address
### varTypeContext:
Ensure that the type created matches an existing yaml file so that it goes into an approriate include file
If omitted then use the same as file that declares the container block for the decoder
### enumPrefix:
Used to create an enum of the addresses per block.
### decoderInstance:
name of the block that performs the decode
### primaryDecode:
Optional key to specify whether this is the top most decode block - effects interface generation

```yaml

# a var and enum is automatically generated for each address group eg
# var:  address_group_top_id
# enum: ADDRESS_GROUP_TOP_IP1=0x0, ADDRESS_GROUP_TOP_IP2=0x1, ADDRESS_GROUP_TOP_IP2=0x2
#
# instances definition have a couple of fields to allow control.
#  AddressMap: True|False to define if they are included in the address map (defaults to True)
#  AddressGroup: this field needs to be one of the valid AddressGroups defined in the addressControl file
#  AddressID: this is the same as the value in the address group enum above
#  AddressMultiples: this is used to get multiple address increments, if omitted, assumed to be 1
# the schema is used to indicate which fields are used for what
 
AddressGroups:
  top:
    addressIncrement: 0x01000000
    maxAddressSpaces: 16
    varType: addr_id_top
    varTypeContext: top/top.yaml  # which file context should be used for generated type. If omitted then same as file that declares the container block for the decoder
    enumPrefix: ADDR_ID_TOP_
    decoderInstance: uAPBDecode # what instance is used to decode and route the address bus for this address group
    primaryDecode: True         # this is the primary address group for this design
  ip1:
    addressIncrement: 0x00100000 # note that 16 address spaces fit inside the top address increment
    maxAddressSpaces: 16
    varType: addr_id_ip1
    varTypeContext: ip1/ip1.yaml  # which file context should be used for generated type
    enumPrefix: ADDR_ID_IP1_
    decoderInstance: uAPBDecodeIP1
  ip2:
    addressIncrement: 0x00100000
    maxAddressSpaces: 16
    varType: addr_id_ip2
    varTypeContext: ip2/ip2.yaml  # which file context should be used for generated type
    enumPrefix: ADDR_ID_IP2_
    decoderInstance: uAPBDecodeIP2
  ip3:
    addressIncrement: 0x00100000
    maxAddressSpaces: 16
    varType: addr_id_ip3
    varTypeContext: ip3/ip3.yaml  # which file context should be used for generated type
    enumPrefix: ADDR_ID_IP3_
    decoderInstance: uAPBDecodeIP3
 
 
# instanceId's are simlar to addressID, with the exception that address space is not tied to them
# typical use cases might include error reporting to FW where an id is needed to be assigned
# a var and enum is automatically generated for each address group eg
# var:  instance_group_top_id
# enum: INSTANCE_GROUP_TOP_IP1=0x0, INSTANCE_GROUP_TOP_IP2=0x1, INSTANCE_GROUP_TOP_IP2=0x2
#
# instances definition have a couple of fields to allow control.
#  InstanceGroup: this field needs to be one of the valid InstanceGroups defined in the addressControl file
#  InstanceID: this is the same as the value in the address group enum above
 
# in the example below all instances will have a unique id across entire design
 
InstanceGroups:
  all:
    varType: inst_allInstances
    enumPrefix: INST_ALL_INSTANCES

AddressObjects:
  memories: # note order is important as it controls address generation. Memories first as they are typically bigger and have alignment restrictions
    alignment: memsize    #options are memsize or number of bytes memsize means always aligned to memory size ie internally can decode the lower bits directly
    sizeRoundUpPowerOf2: True
    sortDescending: True  
  registers:
    alignment: 8          
    sortDescending: True  
```
 

 