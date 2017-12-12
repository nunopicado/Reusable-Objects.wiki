`IValue<T>`
===========


### Description

**`IValue<T>`** is a generic object to hold a single value, of a given type.
It also predicts the possibility of refreshing that value.


### Ancestors

`IValue<T>` inherits from `IInvokable`


### Methods and Properties

* `function Value: T` returns the stored value
* `function Refresh: IValue<T>` refreshes the stored value


### Alias

* `IBoolean`    = `IValue<Boolean>`
* `IChar`       = `IValue<Char>`
* `IString`     = `IValue<string>`
* `IAnsiString` = `IValue<AnsiString>`
* `IByte`       = `IValue<Byte>`
* `IWord`       = `IValue<Word>`
* `ILongWord`   = `IValue<LongWord>`
* `IInteger`    = `IValue<Integer>`
* `IInt64`      = `IValue<Int64>`
* `IReal`       = `IValue<Real>`
* `ISingle`     = `IValue<Single>`
* `IDouble`     = `IValue<Double>`

***

Implementations
---------------

### **`TValue<T>`** 
Default implementation. Allows setting a value directly or using lazy initialization, caching the value until `Refresh` is called

##### Usage
```delphi
  v := TValue<string>.New(
    function : string
    begin
      Result := 'Some string value';
    end
  );
```

```delphi
  v := TValue<string>.New('Some string value'');
```

```delphi
function SomeStringFunction: string;
begin
  Result := 'Some string value';
end;

begin
  v := TValue<string>.NewDelayed(SomeStringFunction);
```

##### Alias

* `TBoolean`    = `TValue<Boolean>`
* `TChar`       = `TValue<Char>`
* `TString`     = `TValue<string>`
* `TAnsiString` = `TValue<AnsiString>`
* `TByte`       = `TValue<Byte>`
* `TWord`       = `TValue<Word>`
* `TLongWord`   = `TValue<LongWord>`
* `TInteger`    = `TValue<Integer>`
* `TInt64`      = `TValue<Int64>`
* `TReal`       = `TValue<Real>`
* `TSingle`     = `TValue<Single>`
* `TDouble`     = `TValue<Double>`