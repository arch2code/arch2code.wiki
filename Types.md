Types are used in all the platforms as a building block for data structures. Types are defined to have a fixed bit width. Types are also used to create enums. The `width:` field defines the number of bits and can either be a number or a predefined constant.

## Enums
For the SystemC platform, there are generated print functions to print an enum as the enum name

## Examples 
```yaml
types:
  byteT:
    width: BYTE_LOG2
    desc: Example byte size
  validT:
    desc: Example enum Valid bit-width automatically calculated from enum
    enum:
      - {enumName: VALID_VALID,   desc: Entry is valid,   value: 1}
      - {enumName: VALID_INVALID, desc: Entry is invalid, value: 0}
  wordT:
    desc: Example word size
    width: WORD_LOG2
```