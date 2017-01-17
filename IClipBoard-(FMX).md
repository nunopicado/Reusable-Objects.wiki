IClipBoard (FMX)
================


Description
-----------

IClipBoard is an object which allows you to save and retrieve a *string* value to and from the clipboard.


Object Creation / State
-----------------------

* `New(Value: String): IClipboard` accepts a *string* value which will be saved to the clipboard.
* `Copy(Value: String): IClipboard` is just an alias to `New(Value: String): IClipboard`.


Object Behaviour
----------------

* `Paste` retrives from the clipboard the previously saved value.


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

IClipBoard's default implementation, TClipBoard, is immutable and thread safe


Usage examples
--------------

```delphi
Clp := TClipBoard.Copy('Xpto');
//
ShowMessage(Clp.Paste);
```
> Xpto


Source Code
-----------
https://github.com/nunopicado/Reusable-Objects/blob/master/Obj.FMX.IClipBoard.pas



Back to [Object Index](https://github.com/nunopicado/Reusable-Objects/wiki)
