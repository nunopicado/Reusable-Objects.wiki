IIF
===


Description
-----------

IIF is an object which allows you to use an ***if*** statement inside an expression.
Its *generic* nature allows usage with several data types for different expressions.


Object Creation / State
-----------------------

* `New(const Condition: Boolean; const ValueIfTrue, ValueIfFalse: T): IIF<T>;` accepts a **Boolean** condition as its first argument, and two *generic* arguments with whichever data type the object is initialized with.


Object Behaviour
----------------

* `Eval` returns one of the *generic* values passed as argument to the constructor, accordingly with the evaluation of the condition.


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
* *Generics*


Immutability and Thread Safety
------------------------------

IIF's default implementation, TIF, is immutable and thread safe


Usage examples
--------------

```delphi
ShowMessage(
  TIF<String>.New(2 = 2, 'True', 'False')
             .Eval
);
```
> True


```delphi
ShowMessage(
  TIF<Integer>.New(2 = 5, 1, 0)
              .Eval
);
```
> 0


```delphi
var Num1, Num2: Integer;
//
Num1 := 18;
Num2 := 23;
//
Max := TIF<Integer>.New(
                        Num1 > Num2, 
                        Num1, 
                        Num2 
                       )
                   .Eval;
```
> 23


Source Code
-----------
https://github.com/nunopicado/Reusable-Objects/blob/master/Obj.SSI.IIF.pas



Back to [Object Index](https://github.com/nunopicado/Reusable-Objects/wiki)
