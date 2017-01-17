IClipboard (FMX)
================


Description
-----------

IClipboard is an object which allows you to save and retrieve a *string* value to and from the clipboard.


Object Creation / State
-----------------------

* `New: IClipboard` instantiates the clipboard.


Object Behavior
----------------

* `Copy(Value: String)` copies a string value to the clipboard
* `Paste` retrieves from the clipboard the previously saved value.


Platform Support
----------------

* Known to work: Win32
* Known not to work: n/a


Compiler Support
----------------

* Known to work: Delphi 10 Seattle
* Known not to work: n/a


Dependencies
------------

* *FMX* FireMonkey
* *RTL*


Immutability and Thread Safety
------------------------------

IClipBoard's default implementation is not immutable, since Copy does not create a new instance of the object. However, it is thread safe, since clipboard memory management is handled by the OS.


Usage examples
--------------

```delphi
Clp := TClipBoard.New.Copy('Xpto');
//
ShowMessage(Clp.Paste);
```
> Xpto


Source Code
-----------
https://github.com/nunopicado/Reusable-Objects/blob/master/Obj.FMX.IClipBoard.pas



Back to [Object Index](https://github.com/nunopicado/Reusable-Objects/wiki)
