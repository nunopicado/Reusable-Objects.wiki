ICryptString
============


Description
-----------

ICryptString is an object which represents an encryption machine. It can encrypt or decrypt a *string* value.


Object Creation / State
-----------------------

* `New(Text: String): ICryptString` accepts a *string* value that may or may not be encrypted
* `New(Text: String; Password: AnsiString): ICryptString` accepts a *string* value that may or may not be encrypted and a custom encryption password


Object Behavior
----------------

* `Crypt` returns an encrypted text
* `Decrypt` returns a decrypted text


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
* Jedi WinAPI
* Reusable Objects ([IBase64](https://github.com/nunopicado/Reusable-Objects/wiki/IBase64))


Immutability and Thread Safety
------------------------------

ICryptString's default implementation, *TCryptString*, is immutable and thread safe


Usage examples
--------------

```delphi
ShowMessage(
  TCryptString.New('Hello World')
              .Encode
);
```
> ZMTn0ozudfXVWO8=


```delphi
ShowMessage(
  TCryptString.New('ZMTn0ozudfXVWO8=')
              .Decode
);
```
> Hello World


Source Code
-----------
https://github.com/nunopicado/Reusable-Objects/blob/master/Obj.SSI.ICryptString.pas



Back to [Object Index](https://github.com/nunopicado/Reusable-Objects/wiki)
