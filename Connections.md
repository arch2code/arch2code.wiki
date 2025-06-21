Connections are how different instances in a design communicate. Connection are based on interface definitions and indicate how one instance communicates with another instance. Connections must be defined between instances that share a common container. Hierarchical connections require connectionMaps through the hierarchy (see connectionMaps)

## interface:
This specifies what interface definition is used for the connection. If name: is omitted it is also use for the port name in the block
## name: 
An optional key that allows override of the interface name and if used the ports and channels will follow this name. The use case for this is when multiple connections are using the same interface and require disambiguation. 
## src:
Instance name that will drive the interface
## srcport: 
An optional key that can force the naming of the port to allow it to be different each end. Typical use case is where a common block is instanced multiple times to drive an interface, where the other end will arbitrate the interface. The precedence of the port name is srcport: if defined, then name: if defined, and interface if not.
## dst:
Instance name that will be on the receiver end of an interface and will be the responder
## dstport:
An optional key, similar to srcport: that can force the naming of the port to allow it to be different each end. Typical use case is where a common block is instanced multiple times to drive an interface, where the other end will arbitrate the interface. The precedence of the port name is srcport: if defined, then name: if defined, and interface if not.
## interfaceName:
An optional key to force the interface instance name for HW case. This is to allows the array case to instead use names for the array instances
## maxTransferSize: 
An optional key for multiCycle operation, overrides the interface maxTransferSize definition
## tracker:
An optional key that indicates that an interface will see the first or last use of a tracker tag, and interface should manage the tracker instead of generate error (this key will be deprecated). The use case is to allow automation of tracker when HW implimentation is performing allocation or deallocation. 

 