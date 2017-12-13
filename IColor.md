`IColor`
===========


### Description

**`IColor`** is an object that represents a VCL TColor.


### Ancestors

`IColor` inherits from `IInvokable`


### Methods and Properties

* `function AsTColor: TColor` returns the stored value


***

Implementations
---------------

### **`THexColor`** 
Allows converting an hex string color to a VCL TColor

##### Usage
```delphi
  Color := THexColor.New('AA18BC').AsTColor;
```
