Structures are the highest-level data structure element. Higher-level architectural objects typically use structures in there definition.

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
There are some additional optional keys that may be specified in the variable definition. `external:` allows passing of parameters to the template files.