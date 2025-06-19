# Overview
Structures are the highest-level data structure element. Higher-level architectural objects typically use structures in there definition.

# Basic use
Structure definitions are a list of member names followed by a definition of the type and description. If there is no type definition and it matches a named variable that it used. The `varType:` key is used to specify a predefined type. `subStruct:` references a previously defined structure. `arraySize:` defines an array, and the value can be a number or a predefined constant.

```yaml
structures:
  exampleSt: 
    byte: {}
    otherBytes: {varType: byteT, arraySize: 2, desc: "Example array of bytes"}
    myWord:     {varType: wordT, desc: "Example word"}
    valid:      {varType: validT, desc: "Example valid bit"}
  nestedSt:
    byte: {}
    example: {subStruct: exampleSt, desc: "Example nested structure"}

```
# Generator key
There are some additional optional keys that may be specified in the variable definition. `generator:` allows passing of parameters to the template files.
## Tracker
`generator: tracker(xxx)` allows the automatic linkage of a field in the structure to the `xxx` tracker object. This allow the logging of additional context information in an interface. See tracker. For this automated usage the variable that identifies the tracker value internal to the structure must be identified to the system.
## Register
`generator: register` on any of the fields identifies that this structure has additional optional generated functionality 
