IBase64
=======


Description
-----------

IBase64 is an object which represents a Base64 conversion machine. It can convert a value to and from Base64.


Object Creation / State
-----------------------

* `New(Text: String): IBase64` accepts a *string* value that may or may not be in Base64


Object Behavior
----------------

* `Encode` returns the value encoded in Base64
* `Decode` returns the value decoded from Base64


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

* *RTL*
* Indy Internet Direct


Immutability and Thread Safety
------------------------------

IBase64's default implementation, *TBase64*, is immutable and thread safe


Usage examples
--------------

```delphi
ShowMessage(
  TBase64.New('Hello World')
         .Encode
);
```
> SGVsbG8gV29ybGQ=


```delphi
ShowMessage(
  TBase64.New('SGVsbG8gV29ybGQ=')
         .Decode
);
```
> Hello World


Source Code
-----------
https://github.com/nunopicado/Reusable-Objects/blob/master/Obj.SSI.IBase64.pas



Back to [Object Index](https://github.com/nunopicado/Reusable-Objects/wiki)
