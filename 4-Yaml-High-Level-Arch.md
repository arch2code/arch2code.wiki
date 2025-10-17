# Overview
These are the high level elements of an architectural definition in arch2code and are defined in the yaml files

# Blocks
Blocks are the basic architectural container of behavior. Block contain registers, memories, and ports, and instances. 
Ports are extrapolated from the connections defined. Blocks are instantiated through instances. 
There may be multiple instances of a block. As a good architectural rule it is recommended that a block be considered 
as a hierarchical block containing just instances of other blocks - ie a container block, or it be considered a design block.
## block:
Name of block and class definition
## hasVl:
Optional key (true|**false**). Used to determine if a System Verilog wrapper should be generated with the arch2code --newModule operation
## hasTb: 
Optional key (true|**false**). Used to determine if a standalone test bench should be generated 
## hasMdl:
Optional key (**true**|false). Used to determine if a model definition file should be generated
## hasRtl: optional(true)
Optional key (**true**|false). Used to determine if a System Verilog file should be generated with the arch2code --newModule operation
## isRegHandler:
An Optional key (True|**False**) that indicates if this block is a register decoder block. A block with this key can automatically generate all the 
address decode logic. Any registers that are defined in the container are mapped to this block. 
## params:
Parameters are used to define parameters that a block can be instantiated with (see parameters)
## connections
Connections are how different instances in a design communicate. Connection are based on interface definitions 
and indicate how one instance communicates with another instance. Connections must be defined between 
instances that share a common container. Hierarchical connections require connectionMaps through the hierarchy (see connectionMaps)

# Instances
Instances are used to create blocks within the hierarchy. The block definition defines what an instance is, 
and the instance defines where it is in the hierarchy and with any parameters
## instance: 
Instance name
## instanceType:
What block is this an instance or
## variant: 
An Optional key to indicate a variant definition
## count: 
An Optional key to indicate number of instances (not fully supported yet)
## container:
Identifies which block is the parent of the instance. This is the definition of where in the hierarchy the instance lives
## addressGroup: 
An Optional key that should match a valid AddressGroups defined in the addressControl file
## addressMultiples: 
An Optional key that can be used to use multiple address groups (ie more address space) for a block. 
If a block contains large memories it might be necessary to consume multiple address group spaces
## offset: 
An Optional key that can override by address generation (not recommended)
## Instance Example
```yaml
instances:
  uCPU: {container: top, instanceType: cpu, addressMap: False}
```
# Connections
Connections are how different instances in a design communicate. Connection are based on interface definitions 
and indicate how one instance communicates with another instance. Connections must be defined between instances 
that share a common container. Hierarchical connections require connectionMaps through the hierarchy (see connectionMaps)
## interface:
This specifies what interface definition is used for the connection. If name: is omitted it is also use for the port name in the block
## name: 
An optional key that allows override of the interface name and if used the ports and channels will follow this name. 
The use case for this is when multiple connections are using the same interface and require disambiguation.
The precedence of the channel name is `name` if defined, else `srcport` if defined, and `interface` if not.
## src:
Instance name that will drive the interface
## srcport: 
An optional key that can force the naming of the port to allow it to be different each end. Typical use case 
is where a common block is instanced multiple times to drive an interface, where the other end will arbitrate 
the interface.
The precedence of the port name is `srcport` if defined, then `name` if defined, and `interface` if not.
## dst:
Instance name that will be on the receiver end of an interface and will be the responder
## dstport:
An optional key, similar to srcport: that can force the naming of the port to allow it to be different each end. 
Typical use case is where a common block is instanced multiple times to drive an interface, where the other end will arbitrate the interface. 
The precedence of the port name is `dstport` if defined, then `name` if defined, and `interface` if not.
## interfaceName:
An optional key to force the interface instance name for HW case or channel name for SystemC. 
This is to allows the array case to instead use names for the array instances.
The precedence of the interface instance or channel name is `interfaceName` if defined, then `srcport` if defined, 
then `name` if defined, and `interface` if not.
## maxTransferSize: 
An optional key for multiCycle operation, overrides the interface maxTransferSize definition
## tracker:
An optional key that indicates that an interface will see the first or last use of a tracker tag, and interface 
should manage the tracker instead of generate error (this key will be deprecated). The use case is to 
allow automation of tracker when HW implementation is performing allocation or deallocation. 

# connectionMaps 
ConnectionMaps are used to create a hierarchical connection. Where a connection is defined between 
two instances a mapping of that connection to a lower level in the hierarchy can be made to an instance defined within the block
eg
```yaml
instances:
  uCPU:         {container: top,        instanceType: cpu,        addressMap: False}
  uSomeRapper:  {container: top,        instanceType: someRapper, addressMap: False}
  uAPBDecode:   {container: someRapper, instanceType: apbDecode,  addressMap: False}

connections:
  - {interface: apbReg, src: uCPU, dst: uSomeRapper}

connectionMaps:
  - {interface: apbReg, block: someRapper, direction: dst, instance: uAPBDecode, instancePort: apbReg}
```

## interface:
The interface definition to use. This must match the connection definition
## name: 
An optional key that should match the connection definition
## direction:
Is this hierarchical mapping for a source or destination port (src|dst)
## port: 
An optional field that should match either srcport or dstport in the connection definition
## block:
The block that is the container of the instance where the higher level interface is
## instance:
Which instance is the remapping going to
## instancePort: 
An optional key to allow definition of the port in the instance

# Connection / ConnectionMap Example 1

Here's a visual representation of a simple `connections:` with a `connectionMap:`
More examples can be found in the examples directory

```yaml
blocks:
  top:   {...}
  adam:  {...}
  bob:   {...}
  colin: {...}

instances:
  u_top:   {container: top,   instanceType: top}
  u_adam:  {container: top,   instanceType: adam }
  u_bob:   {container: top,   instanceType: bob  }
  u_colin: {container: colin, instanceType: colin}

connections:
  - {interface: xxx, src: u_bob, dst: u_adam}

connectionMaps:
  - {interface: xxx, block: adam, direction: dst, instance: u_colin} 
```
![Connection2](images/a2c_connection.png)

# Connection / ConnectionMap Example with named ports

Here's a visual representation of a more complex `connections:` with a `connectionMap:`
Note that the port definition in `connectionMap` must match the connection port specification

```yaml
blocks:
  top:   {...}
  adam:  {...}
  bob:   {...}
  colin: {...}

instances:
  u_top:   {container: top,   instanceType: top}
  u_adam:  {container: top,   instanceType: adam }
  u_bob:   {container: top,   instanceType: bob  }
  u_colin: {container: colin, instanceType: colin}

connections:
  - {interface: xxx, src: u_bob, srcport: dave, dst: u_adam, dstport: eric}

connectionMaps:
  - {interface: xxx, block: adam, direction: dst, port: eric, instance: u_colin, instancePort: fred} 
```
<img alt="a2c connection2" src="https://github.com/user-attachments/assets/c78c0d7b-4546-47a4-bdb0-68f833c6a876" />

