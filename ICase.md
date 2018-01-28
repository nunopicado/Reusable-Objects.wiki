`ICase<T>`
==========


### Description

**`ICase<T>`** is an object which represents a Case statement for any given type.


### Ancestors

`ICase<T>` inherits from `IInvokable`


### Methods and Properties

* `function SetupReferenceValue(const ReferenceValue: T): ICase<T>` defines a new reference value, replacing the one indicated at object creation
* `function AddCase(const Value: T; const Action: TProc<T>): ICase<T>` adds a test case, in the form of a value and its respective action
* `function AddCase(const Values: array of T; const Action: TProc<T>): ICase<T>` adds a test case, in the form of an array of values and their respective action
* `function AddElse(const DefaultAction: TProc<T>): ICase<T>` adds a default action, to be performed if the reference value is not available in the test cases
* `function Perform: ICase<T>` performs the appropriate action for the given reference value


### Dependencies

* *RTL*
* Spring4D


***

Implementations
---------------

### **`TCase<T>`** 
Default implementation

##### Usage
```delphi
  TCase<string>
    .New(SomeStringVar)
    .AddCase(
      'Case 1',
      procedure (Value: string)
      begin
        // Do something if SomeStringVar equals 'Case 1'
      end
    )
    .AddCase(
      'Case 2',
      procedure (Value: string)
      begin
        // Do something if SomeStringVar equals 'Case 2'
      end
    )
    .AddElse(
      procedure (Value: string)
      begin
        // Do something when SomeStringVar matches no test case
      end
    )
    .Perform;
```


```delphi
var
  CaseTesting : ICase<string>;
begin
  CaseTesting := TCase<string>
    .New(SomeStringVar)  // SomeStringVar is now the reference value
    .AddCase(
      'Case 1',
      procedure (Value: string)
      begin
        // Do something if reference value equals 'Case 1'
      end
    )
    .AddCase(
      'Case 2',
      procedure (Value: string)
      begin
        // Do something if reference value equals 'Case 2'
      end
    )
    .AddElse(
      procedure (Value: string)
      begin
        // Do something when SomeStringVar matches no test case
      end
    )
    .Perform;

  CaseTesting
    .SetupReferenceValue(SomeOtherStringVar)  // Now SomeOtherStringVar is the reference value
    .Perform;                                 // The same actions will be tested against the new reference value
```
