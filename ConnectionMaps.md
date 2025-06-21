ConnectionMaps are used to create a hierarchical connection. Where a connection is defined between two instances a mapping of that connection to a lower level in the hierarchy can be made to an instance defined within the block
eg
```yaml
instances:
  uCPU:         {container: top,        instanceType: cpu,        addressMap: False,  instGroup: top}
  uSomeRapper:  {container: top,        instanceType: someRapper, addressMap: False,  instGroup: top}
  uAPBDecode:   {container: someRapper, instanceType: apbDecode,  addressMap: False,  instGroup: top}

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

