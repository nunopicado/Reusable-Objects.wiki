`IShiftKeys`
===========


### Description

**`IShiftKeys`** is an object that represents the current state of a computer's shift keys


### Ancestors

`IShiftKeys` inherits from `IInvokable`


### Methods and Properties

* `function ShiftDown: Boolean` returns the state of the Shift key
* `function CtrlDown: Boolean` returns the state of the Ctrl key
* `function AltDown: Boolean` returns the state of the Alt key


***

Implementations
---------------

### **`TShiftKeys`** 
Default implementation.

##### Usage
```delphi
  CtrlKey := TShiftKeys.New.CtrlDown;
```