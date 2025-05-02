Constants are needed for all platforms, as well as architectural definitions within arch2code yaml files.

Constants are either discrete values themselves or calculated from other constants. For discrete values, the `value:` key is used. For values calculated from other constants the `eval:` key is used. To reference another defined constant, the name is prefixed by **$**. The eval statement will accept any valid Python statement.

## Examples
```yaml
constants:
  BYTE_MAX:  {value: 0xFF, desc: "Example Maximum value of a byte"}
  BYTE_LOG2: {eval: "($BYTE_MAX).bit_length()", desc: "Example Number bits in a byte"}
  WORD_LOG2: {eval: "((2^16)-1).bit_length()", desc: "Example word size"}
```
