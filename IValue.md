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

___
### **`TDecorableIString`**
Facilitates using the [Fast Decorators](https://github.com/nunopicado/FastDecorators) technique on IString

___
### **`TGetHTTP`**
Creates an IString from the content of an HTTP page, using the Http GET method

##### Usage

```delphi
  memo1.Text := TGetHTTP.New(
    'http://www.ctt.pt/pdcp/xml_pdcp?incodpos=3750143'
  ).Value;
```

___
### **`TSafeNodeText`**
Creates an IString from the Text field of an IXMLNode if the node is valid, or with a default content if it is not

##### Usage

```delphi
  edit1.Text := TSafeNodeText.New(
    SomeIXMLNode,
    'Default Value'
  ).Value;
```

***

Decorators
----------

### **`TAES128`** 
Decorates IString, encrypting its value with AES128 protocol

___
### **`TBase64`** 
Decorates IAnsiString, encrypting its value in Base64

___
### **`TCheckedValue`** 
Extends TValue<T> with support for ICheckedValue<T>


### **`TCut`** 
Decorates IString, cutting its characters except the specified number (from the left)

___
### **`TDefault`** 
Decorates IString, applying a default value if the origin value is empty

___
### **`TGroupDigits`** 
Decorates IString, splitting its characters into groups of a specified size

___
### **`TInitialCaps`** 
Decorates IString, capitalizing the first letter of every word

___
### **`TNextAlphaNumber`** 
Returns the next 'number' in an alphabetic numbering system based on A-Z values


### **`TNumbersOnly`** 
Decorates IString, stripping its value of any non numeric character

___
### **`TUnBase64`** 
Decorates IAnsiString, decrypting its value from Base64

___
### **`TUnZipString`** 
Decorates IAnsiString, unzipping its value

___
### **`TZipString`** 
Decorates IAnsiString, zipping its value

___
