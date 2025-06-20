Instances are used to create blocks within the hierarchy. The block definition defines what an instance is, and the instance defines where it is in the hierarchy and with any parameters
instances:
  instance: key
  instanceType:
    _type: required
    _validate:
      section: blocks
      field: block
  variant: optional
  color: optional
  count: optional(1)
  container:
    _type: auto(container)
    _validate:
      section: blocks
      field: block
      scope: global  # override the normal context search space to global
  addressMap: auto(addressMap)    #True|False to define if they are included in the address map (defaults to True). If false other address fields are optional and are ignored
  addressGroup: auto(addressGroup) #this field needs to be one of the valid AddressGroups defined in the addressControl file
  addressID: auto(addressID) #note that even if specified in instances section, will be overridden
  addressMultiples: auto(addressMultiples) #optional field to get multiple address groups
  instGroup: auto(instanceGroup) # this field needs to be one of the valid AddressGroups defined in the addressControl file
  instID: auto(instanceID)  #note that even if specified in instances section, will be overridden
  offset: optional(0)  #overridden by address generation
  registerLeafInstance: auto(registerLeafInstance) #True to define, defaults to False / None if not defined
