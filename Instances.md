Instances are used to create blocks within the hierarchy. The block definition defines what an instance is, and the instance defines where it is in the hierarchy and with any parameters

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
## addressMap: 
An Optional key (**True**|False) to define if the instance is included in the address map. If false other address fields are optional and are ignored
## addressGroup: 
An Optional key that should match a valid AddressGroups defined in the addressControl file
## addressMultiples: 
An Optional key that can be used to use multiple address groups (ie more address space) for a block. If a block contains large memories it might be necessary to consume multiple address group spaces
## instGroup: 
An Optional key that should match a valid AddressGroups defined in the addressControl file
## offset: 
An Optional key that can override by address generation (not recommended)
## registerLeafInstance:
An Optional key (True|**False**) that indicates if this block is a register decoder block.

# Example
```yaml
instances:
  uCPU: {container: top, instanceType: cpu, addressMap: False, instGroup: top}
```
