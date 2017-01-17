IDate
=====


Description
-----------

IDate is an object which represents a date.
It can be created from a TDateTime or a variant field which it will try to convert to a date (an exception will be thrown if the conversion is not possible).
Its behaviour will allow to use the date as a TDateTime, a String (formatted as per your regional profile), a custom formatted string, or as a number of days, weeks, months or years until the current date.


Object Creation / State
-----------------------

* `New(aDate: TDateTime): IDate` accepts a **TDateTime** argument
* `New(aDate: String): IDate` accepts a **string** argument, and will try to convert it to a **TDateTime**


Object Behaviour
----------------

* `Value` returns the date itself as a **TDateTime**
* `AsString` returns the date formatted accordingly to the devices regional profile
* `AsFormattedString(Mask: String)` takes a string argument with a date mask and returns the date accordingly to that format
* `Days` returns the number of days between now and the date
* `Weeks` returns the number of weeks between now and the date
* `Months` returns the number of months between now and the date
* `Years` returns the number of years between now and the date


Exceptions
----------

* `EVariantTypeCastError` when an invalid date is passed as a **string** argument in the constructor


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


Immutability and Thread Safety
------------------------------

IDate's default implementation, TDate, is immutable and thread safe


Usage examples
--------------

```delphi
ShowMessage(
  TDate.New('01-16-2017')
       .AsFormattedString('yy.mm.dd')
);
```
> 17.01.16


```delphi
ShowMessage(
  TDate.New('01-16-2017')
       .AsString
);
```
> 16-01-2017


```delphi
ShowMessage(
  TDate.New('27-07-1977')
       .Years.ToString
);
```
> 39


```delphi
var BirthDay: TDateTime;
//
ShowMessage(
  TDate.New(BirthDay)
       .Years.ToString
);
```
> 39


Source Code
-----------
https://github.com/nunopicado/Reusable-Objects/blob/master/Obj.SSI.IDate.pas


------------
[Object Index](https://github.com/nunopicado/Reusable-Objects/wiki)
------------