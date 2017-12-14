`IByteSequence`
===============


### Description

**`IByteSequence`** is an object that represents a sequence of bytes.


### Ancestors

`IByteSequence` inherits from `IInvokable`


### Methods and Properties

* `function AsEnumerable: IEnumerable<Byte>` returns a collection of enumerated byte values
* `function AsString: AnsiString` returns a string with the byte sequence


***

Implementations
---------------

### **`TByteSequence`** 
Default implementation

##### Usage
```delphi
  Sequence := TByteSequence.NewFromDecimal('068087049').AsString;
```

```delphi
  List := TByteSequence.NewFromString('abc').AsEnumerable;
```

```delphi
  Sequence := TByteSequence.New(List).AsString;
```
