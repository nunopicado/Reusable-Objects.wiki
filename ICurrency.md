ICurrency
=========


Description
-----------

ICurrency is an object which represents a monetary value.
It has basic functionality to add and subtract to the held value.


Object Creation / State
-----------------------

* `New(InitialValue: Currency): ICurrency` accepts a *currency* value


Object Behavior
----------------

* `Value` returns the currency value itself
* `AsString` returns the currency value formatted accordingly to the device regional profile
* `Add` returns a new object representing the sum of the current value plus the added value
* `Sub` returns a new object representing the difference between the current value and the subtracted value
* `Reset` returns a new object with the value 0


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

ICurrency's default implementation, *TCurrency*, is immutable and thread safe


Decorators
----------

* `TDiscount.New(Origin: ICurrency; const Discount: Single)` applies a discount percentage to the value
* `TTax.New(Origin: ICurrency; const Tax: Single)` applies or removes a tax percentage to the value


Usage examples
--------------

```delphi
ShowMessage(
  TCurrency.New(150)
           .Add(200)
           .Sub(50)
           .AsString
);
```
> 300.00 €


```delphi
ShowMessage(
  TCurrency.New(150)
           .Add(200)
           .Sub(50)
           .Reset
           .AsString
);
```
> 0.00 €


```delphi
ShowMessage(
  TDiscount.New(
    TCurrency.New(100),
    20
  )
  .AsString
);
```
> 80.00 €


```delphi
ShowMessage(
  TTax.New(
    TCurrency.New(100),
    23
  )
  .AsString
);
```
> 123.00 €


```delphi
ShowMessage(
  TTax.New(
    TCurrency.New(123),
    -23
  )
  .AsString
);
```
> 100.00 €


Source Code
-----------
https://github.com/nunopicado/Reusable-Objects/blob/master/Obj.SSI.ICurrency.pas



Back to [Object Index](https://github.com/nunopicado/Reusable-Objects/wiki)
