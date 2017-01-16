IDate
=====


Description
-----------

IDate is an object which represents a date.
It can be created from a TDateTime or a variant field which it will try to convert to a date (an exception will be thrown if the conversion is not possible).
Its behaviour will allow to use the date as a TDateTime, a String (formatted as per your regional profile), a custom formatted string, or as a number of days, weeks, months or years until the current date.


Immutability and Thread Safety
------------------------------

IDate's default implementation, TDate, is immutable and thread safe


Usage example
-------------

```
ShowMessage(
  TDate.New('01-16-2017')
       .AsFormattedString('yy.mm.dd')
);
```
> 17.01.16


Source Code
-----------
https://github.com/nunopicado/Reusable-Objects/blob/master/Obj.SSI.IDate.pas