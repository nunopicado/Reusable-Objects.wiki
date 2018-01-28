Reusable Objects
================

As the name of this repository suggests, here-in you will find a collection of
objects with very distinct responsabilities, but with the capability of working
toguether as a whole.

Some of these are entirely stand-alone objects, but some have some dependency on
others. `rtl` in particular is often required by the other objects as this 
collection contains a great deal of small, highly re-usable classes.

In each unit you will find as a preffix the list of dependencies, so you can 
quickly evaluate if it suits your needs.

Under **Test** there is a test project using the **DUnitX** testing framework.


Installation
------------

The only 'installation' required for using these objects is that you add the 
project folder to your compiler search path either on a per project basis or in
your IDE Library settings (recommended).


Documentation
-------------

In addition to the **README.MD** file which may be found in the root of the 
**Reusable Objects** repository, additional documentation might be available 
in each unit when necessary.
There is also this wiki, yours truly, to guide you with a per-object info.


External Dependencies
---------------------

There is no common dependency for every object class. Each one will have different
requirements, and will state them in the unit itself.
Still, it will be common across several objects the dependency on other Reusable
Objects, so adding a single unit is not recommended. The entire **Reusable Objects**
source path is the preferred method.
Some objects may be so specific as to require third party components and libraries,
even some commercial licences. This means those specific RO's will not be available
for anyone who does not own those licenses. Keep in mind that these objects are 
stand-alone, and you can still use any of the other objects.

One of the objectives of this project is to encapsulate dependencies, so you don't 
have to have those dependencies spread across your code base. With this in mind, 
all dependencies will, hopefully, be stringed to the **implementation** section 
of the units holding the implementation of each object (the Classes).
Sometimes this is not possible without creating proxies for some of those
dependencies, which will be created as needed or as time allows it.


Use Guide
---------

Each object will have its own how-to documentation. There is however some 
guidelines that will be usefull for every one of them.

All these objects are interface based, which means object memory is always
managed and freed automatically. You don't ever have to call `Free` or `FreeAndNil`
on any of these objects.

Another important issue is that you should not ever instantiate any of them 
with its constructors. Any constructor you may find are for internal use only.
Every object has one (or more) class functions named `New` (or some derivative of
that) that act in fact as a constructor.
The idea behind this approach is to force an interface instance, instead of a 
implementation class instance, thus avoiding memory leaks even when you don't 
have a variable to hold that instance.
This method and all its advantages I owe to **Marcos Douglas Santos**, a great 
**Object Pascal** developer which came up with this elegant approach.
If you do use the constructors of each object, you accept responsibility to use
them as you would any other class, freeing memory if and when required.

Seldom will you find procedures or properties in these objects.
All methods will tend to be functions, and most of these will return the object
itself, which means you will be able to chain method calls in one single 
statement.

Some objects are merely interfaced versions of existing components, and aim to
allow a more streamlined runtime creation, without the need to free it's memory
when it stops being needed.


Licence Agreement
-----------------

All the code in this object collection falls under the GNU LGPLv3, which you
can read here: http://www.gnu.org/licenses/lgpl-3.0.html

The licence agreement applies to the code in this collection of components.
It does not apply to any of its dependencies, which have their own licence 
agreement and to which you must comply in their terms.


Contributions
-------------

You may contribute for this project if you feel so inclined, either with bug 
fixes, enhancements or completely new objects.
It is required however that the code you submit complies with the guidelines.
Always interfaced, no constructors required, using the `New` class function to
instantiate, no destructors needed, functions return the object itself whenever
possible, etc.
Just create a pull request on the main repository whenever you want to submit.


Interfaces vs Classes
---------------------

Not every object in this repository is made upon a interface/class duality. 
There are several objects that might have more than one implementation, fitting
different purposes, when doing so is coherent with the spirit of the project.
This means you will have more classes than interfaces. At the prefix disclaimer
of each unit, some information will be given as to what purpose it fits.


Decorators and Helpers
----------------------

The fact that all these objects are interface-based also means they are decorable.
Some objects will include some decorators for specific tasks. You can always add 
more of them, if you require.
There are also some Helpers. Helpers do fall out of scope of the spirit of this 
project, but they are nonetheless sometimes needed, for instance, for compatibility
with older versions of Delphi.


Sections
--------

Even if, hopefully, every interface is free of dependencies of any kind, its
implementations are not. Different implementations may target different platforms,
frameworks, or even the dependencies themselves.
This means that the implementations of the objects will be divided in categories 
whenever they are incompatible with the main branch of the project.
So the source code folder has the following sub-folders:

* **Android** (implementations targeting specifically the Android platform)
* **FMX** (implementations based on the FireMonkey framework)
* **SSI** (this is the main branch, where most object implementations are based)
* **VCL** (implementations based on the Visual Component Library framework)
* **DB** (This is a special case that will be eradicated in the future. These are
database connection and access objects, that belong in the main branch, but are
separated for convenience because there are several units targeting the same
group of objects)

* **Intf** is the folder where all interface units are located


Object index (Interfaces)
-------------------------

* [IBitmap](https://github.com/nunopicado/Reusable-Objects/wiki/IBitmap) represents a VCL Bitmap
* [IBoolean](https://github.com/nunopicado/Reusable-Objects/wiki/IValue) represents a Boolean value
* [IByte](https://github.com/nunopicado/Reusable-Objects/wiki/IValue) represents a Byte value
* [IByteSequence](https://github.com/nunopicado/Reusable-Objects/wiki/IByteSequence) represents a byte sequence
* [ICase](https://github.com/nunopicado/Reusable-Objects/wiki/ICase) represents a Case statement for any given type
* [ICertificate](https://github.com/nunopicado/Reusable-Objects/wiki/ICertificate) represents a security certificate
* [IChar](https://github.com/nunopicado/Reusable-Objects/wiki/IValue) represents a Char value
* [ICharRange](https://github.com/nunopicado/Reusable-Objects/wiki/IRange) represents a range of Char values
* [ICheckedValue](https://github.com/nunopicado/Reusable-Objects/wiki/ICheckedValue) extends IValue with an aggregated boolean field
* [IClipboard](https://github.com/nunopicado/Reusable-Objects/wiki/IClipboard) represents the OS clipboard area
* [IColor](https://github.com/nunopicado/Reusable-Objects/wiki/IColor) represents a VCL TColor
* [ICOMPort](https://github.com/nunopicado/Reusable-Objects/wiki/ICOMPort) represents a COM port
* [IConstraint](https://github.com/nunopicado/Reusable-Objects/wiki/IConstraints) represents a validation constraint
* [IConstraintResult](https://github.com/nunopicado/Reusable-Objects/wiki/IConstraints) represents the result output of a validation constraint
* [IConstraints](https://github.com/nunopicado/Reusable-Objects/wiki/IConstraints) represents a list of validation constraints
* [ICryptString](https://github.com/nunopicado/Reusable-Objects/wiki/ICryptString) represents a cryptable/decryptable string
* [ICryptStringFactory](https://github.com/nunopicado/Reusable-Objects/wiki/ICryptString) represents a factory that builds ICryptString objects
* [ICSVString](https://github.com/nunopicado/Reusable-Objects/wiki/ICSVString) represents a comma delimited string
* [ICurrency](https://github.com/nunopicado/Reusable-Objects/wiki/ICurrency) represents a monetary value
* [IDataStream](https://github.com/nunopicado/Reusable-Objects/wiki/IDataStream) represents non-classified data
* [IDate](https://github.com/nunopicado/Reusable-Objects/wiki/IDate) represents a date
* [IDisplay](https://github.com/nunopicado/Reusable-Objects/wiki/IDisplay) represents a serial POS client display
* [IDouble](https://github.com/nunopicado/Reusable-Objects/wiki/IValue) represents a Float value
* [IEmailAddress](https://github.com/nunopicado/Reusable-Objects/wiki/IEmailAddress) represents an email address
* [IEnum](https://github.com/nunopicado/Reusable-Objects/wiki/IEnum) represents an enumerator
* [IError](https://github.com/nunopicado/Reusable-Objects/wiki/IConstraints) represents a validation constraint error
* [IErrorList](https://github.com/nunopicado/Reusable-Objects/wiki/IConstraints) represents a list of validation constraint errors
* [IFactory](https://github.com/nunopicado/Reusable-Objects/wiki/IFactory) represents an abstract object factory
* [IFile](https://github.com/nunopicado/Reusable-Objects/wiki/IFile) represents a file
* [IFloatRange](https://github.com/nunopicado/Reusable-Objects/wiki/IRange) represents a range of Extended values
* [IGeoCoordinate](https://github.com/nunopicado/Reusable-Objects/wiki/IGeoCoordinate) represents a geographical coordinate
* [IHideable](https://github.com/nunopicado/Reusable-Objects/wiki/IHideable) represents an hideable visual object
* [IIcon](https://github.com/nunopicado/Reusable-Objects/wiki/IIcon) represents a VCL-based Icon
* [IIf](https://github.com/nunopicado/Reusable-Objects/wiki/IIf) represents a conditional value
* [IIfFactory](https://github.com/nunopicado/Reusable-Objects/wiki/IIf) represents a factory that created the IIf object
* [IInt64](https://github.com/nunopicado/Reusable-Objects/wiki/IValue) represents an Int64 value
* [IInteger](https://github.com/nunopicado/Reusable-Objects/wiki/IValue) represents an Integer value
* [IIntegerRange](https://github.com/nunopicado/Reusable-Objects/wiki/IRange) represents a range of Integer values
* [ILongWord](https://github.com/nunopicado/Reusable-Objects/wiki/IValue) represents a LongWord value
* [IMailMessage](https://github.com/nunopicado/Reusable-Objects/wiki/IMailMessage) represents an email message
* [IMailServer](https://github.com/nunopicado/Reusable-Objects/wiki/IMailMessage) represents an email sender
* [IMatrix](https://github.com/nunopicado/Reusable-Objects/wiki/IMatrix) represents a matrix of generic values
* [IMBReference](https://github.com/nunopicado/Reusable-Objects/wiki/IMBReference) represents a Portuguese ATM payment reference
* [INetworkNode](https://github.com/nunopicado/Reusable-Objects/wiki/INetworkNode) represents a network device
* [IPostalAddress](https://github.com/nunopicado/Reusable-Objects/wiki/IPostalAddress) represents a Postal Address
* [IPostalCode](https://github.com/nunopicado/Reusable-Objects/wiki/IPostalCode) represents a Postal Code
* [IPrinters](https://github.com/nunopicado/Reusable-Objects/wiki/IPrinters) represents the list of system printers
* [IRandomKey](https://github.com/nunopicado/Reusable-Objects/wiki/IRandomKey) represents a random key password
* [IRange](https://github.com/nunopicado/Reusable-Objects/wiki/IRange) represents a generic range of values
* [IReal](https://github.com/nunopicado/Reusable-Objects/wiki/IValue) represents a Real value
* [IRSASignature](https://github.com/nunopicado/Reusable-Objects/wiki/IRSASignature) represents a RSA signature
* [IScale](https://github.com/nunopicado/Reusable-Objects/wiki/IScale) represents a serial POS scale
* [IScaleOutput](https://github.com/nunopicado/Reusable-Objects/wiki/IScale) represents the output of a serial POS scale
* [IShell](https://github.com/nunopicado/Reusable-Objects/wiki/IShell) represents a shell session
* [IShellOutput](https://github.com/nunopicado/Reusable-Objects/wiki/IShell) represents a shell session output
* [IShiftKeys](https://github.com/nunopicado/Reusable-Objects/wiki/IShiftKeys) represents the current state of a computer's shift keys
* [ISingle](https://github.com/nunopicado/Reusable-Objects/wiki/IValue) represents a Single value
* [ISMS](https://github.com/nunopicado/Reusable-Objects/wiki/ISMS) represents a SMS
* [ISMSReport](https://github.com/nunopicado/Reusable-Objects/wiki/ISMSReport) represents the SMS sending report processor in Android
* [ISMSReportOutput](https://github.com/nunopicado/Reusable-Objects/wiki/ISMSReportOutput) represents the output of the SMS sending report processor in Android
* [ISNTPTime](https://github.com/nunopicado/Reusable-Objects/wiki/ISNTPTime) represents a SMTP based date
* [ISoapRequest](https://github.com/nunopicado/Reusable-Objects/wiki/ISoapRequest) represents a SOAP request
* [IString](https://github.com/nunopicado/Reusable-Objects/wiki/IValue) represents a String value
* [IStringList](https://github.com/nunopicado/Reusable-Objects/wiki/IStringList) represents a list of strings
* [IStringMask](https://github.com/nunopicado/Reusable-Objects/wiki/IStringMask) represents a string mask
* [IStringStat](https://github.com/nunopicado/Reusable-Objects/wiki/IStringStat) represents a string statistics agent
* [ITimer](https://github.com/nunopicado/Reusable-Objects/wiki/ITimer) represents a timer
* [IURL](https://github.com/nunopicado/Reusable-Objects/wiki/IURL) represents an URL
* [IValue](https://github.com/nunopicado/Reusable-Objects/wiki/IValue) represents a generic value
* [IVATNumber](https://github.com/nunopicado/Reusable-Objects/wiki/IVATNumber) represents a VAT number
* [IXPath](https://github.com/nunopicado/Reusable-Objects/wiki/IXPath) represents a XPath browser
* [IWord](https://github.com/nunopicado/Reusable-Objects/wiki/IValue) represents a Word value
* [IZDate](https://github.com/nunopicado/Reusable-Objects/wiki/IZDate) represents a XML formatted date 


Implementation index (Classes)
------------------------------

* [TBitmapFromFile, implements IBitmap](https://github.com/nunopicado/Reusable-Objects/wiki/IBitmap) opens an image file into its bitmap representation
* [TBoolean, implements IValue](https://github.com/nunopicado/Reusable-Objects/wiki/IValue) holds a Boolean value
* [TByte, implements IValue](https://github.com/nunopicado/Reusable-Objects/wiki/IValue) holds a Byte value
* [TByteSequence, implements IByteSequence](https://github.com/nunopicado/Reusable-Objects/wiki/IByteSequence) creates a list of bytes from a string or decimal sequence
* [TCase, implements ICase](https://github.com/nunopicado/Reusable-Objects/wiki/ICase) tests a reference value against a list and performs the  **)
(**                 correspondent action
* [TCertificate, implements ICertificate](https://github.com/nunopicado/Reusable-Objects/wiki/ICertificate) handles a security certificate data using WinCrypt
* [TChar, implements IValue](https://github.com/nunopicado/Reusable-Objects/wiki/IValue) holds a Char value
* [TCharRange, implements ICharRange](https://github.com/nunopicado/Reusable-Objects/wiki/IRange) handles a range of Char ordinal values
* [TCheckedValue, implements ICheckedValue](https://github.com/nunopicado/Reusable-Objects/wiki/ICheckedValue) extends TValue with an aggregated boolean field
* [TConstraintResult, implements IConstraintResult](https://github.com/nunopicado/Reusable-Objects/wiki/IConstraints) handles the result output of a validation constraint
* [TConstraints, implements IConstraints](https://github.com/nunopicado/Reusable-Objects/wiki/IConstraints) handles a list of validation constraints
* [TCryptString, implements ICryptString](https://github.com/nunopicado/Reusable-Objects/wiki/ICryptString) encrypts and decrypts a string
* [TCSVString, implements ICSVString](https://github.com/nunopicado/Reusable-Objects/wiki/ICSVString) handles a comma delimited string
* [TCurrency, implements ICurrency](https://github.com/nunopicado/Reusable-Objects/wiki/ICurrency) holds a currency value
* [TDataStream, implements IDataStream](https://github.com/nunopicado/Reusable-Objects/wiki/IDataStream) holds a datastream, created from and saved to various formats and sources
* [TDate, implements IDate](https://github.com/nunopicado/Reusable-Objects/wiki/IDate) handles a date/time value
* [TDecorableCurrency, implements ICurrency](https://github.com/nunopicado/Reusable-Objects/wiki/ICurrency) allows fast decorating ICurrency
* [TDecorableDate, implements IDate](https://github.com/nunopicado/Reusable-Objects/wiki/IDate) allows fast decorating IDate
* [TDecorableIString, implements IString](https://github.com/nunopicado/Reusable-Objects/wiki/IValue) allows fast decorating IString
* [TDecorablePostalCode, implements IPostalCode](https://github.com/nunopicado/Reusable-Objects/wiki/IPostalCode) allows fast decorating IPostalCode
* [TDisplay, implements IDisplay](https://github.com/nunopicado/Reusable-Objects/wiki/IDisplay) handles communication with a Client Display
* [TDouble, implements IValue](https://github.com/nunopicado/Reusable-Objects/wiki/IValue) holds a Double value
* [TEmailAddress, implements IEmailAddress](https://github.com/nunopicado/Reusable-Objects/wiki/IEmailAddress) handles email address string values
* [TEnum, implements IEnum](https://github.com/nunopicado/Reusable-Objects/wiki/IEnum) retrieves available information to and from an enumerated value
* [TError, implements IError](https://github.com/nunopicado/Reusable-Objects/wiki/IConstraints) handles a validation constraint error
* [TErrorList, implements IErrorList](https://github.com/nunopicado/Reusable-Objects/wiki/IConstraints) handles a
validation constraint error list
* [TFactory, implements IFactory](https://github.com/nunopicado/Reusable-Objects/wiki/IFactory) implements a generic object factory
* [TFile, implements IFile](https://github.com/nunopicado/Reusable-Objects/wiki/IFile) opens a file for reading, gets its content and info
* [TFloatRange, implements IFloatRange](https://github.com/nunopicado/Reusable-Objects/wiki/IRange) handles a range of Float ordinal values
* [TGenericConstraint, implements IConstraint](https://github.com/nunopicado/Reusable-Objects/wiki/IConstraints) handles a validation constraint
* [TGeoCoordinate, implements IGeoCoordinate](https://github.com/nunopicado/Reusable-Objects/wiki/IGeoCoordinate) holds a geographical coordinate
* [TGetHTTP, implements IString](https://github.com/nunopicado/Reusable-Objects/wiki/IValue) performs a GET action on a given URL
* [THexColor, implements IColor](https://github.com/nunopicado/Reusable-Objects/wiki/IColor) converts from a Hex color string to a VCL TColor
* [TIconFromBitmap, implements IIcon](https://github.com/nunopicado/Reusable-Objects/wiki/IIcon) converts a bitmap into an icon
* [TIf, implements IIf](https://github.com/nunopicado/Reusable-Objects/wiki/IIf) returns one of two values based on a condition
* [TInt64, implements IValue](https://github.com/nunopicado/Reusable-Objects/wiki/IValue) holds an Int64 value
* [TInteger, implements IValue](https://github.com/nunopicado/Reusable-Objects/wiki/IValue) holds an Integer value
* [TIntegerList, implements Spring.Collections.IEnumerable<T>](https://github.com/nunopicado/Reusable-Objects/wiki/TIntegerList) generates a list of integers based on a criteria string
* [TIntegerRange, implements IIntegerRange](https://github.com/nunopicado/Reusable-Objects/wiki/IRange) handles a range of Integer ordinal values
* [TString, implements IValue](https://github.com/nunopicado/Reusable-Objects/wiki/IValue) returns the name of the DLL executing this object
* [TLongWord, implements IValue](https://github.com/nunopicado/Reusable-Objects/wiki/IValue) holds a LongWord value
* [TMailMessage, implements IMailMessage](https://github.com/nunopicado/Reusable-Objects/wiki/IMailMessage) creates an email message
* [TMailServer, implements IMailServer](https://github.com/nunopicado/Reusable-Objects/wiki/IMailMessage) handles sending email messages through an email server
* [TMatrix, implements IMatrix](https://github.com/nunopicado/Reusable-Objects/wiki/IMatrix) generic Bidimensional List of items
* [TMBReference, implements IMBReference](https://github.com/nunopicado/Reusable-Objects/wiki/IMBReference) generates an MB (Portuguese ATM) payment reference
* [TNetworkNode, implements INetworkNode](https://github.com/nunopicado/Reusable-Objects/wiki/INetworkNode) handles a network device node
* [TPipedShell, implements IShell](https://github.com/nunopicado/Reusable-Objects/wiki/IShell) allows running commands in a shell session, sending the output result to an IShellResult
* [TPostalAddress, implements IPostalAddress](https://github.com/nunopicado/Reusable-Objects/wiki/IPostalAddress) handles postal address values
* [TPTPostalCode, implements IPostalCode](https://github.com/nunopicado/Reusable-Objects/wiki/IPostalCode) handles portuguese postal codes
* [TPTVATNumber, implements IVATNumber](https://github.com/nunopicado/Reusable-Objects/wiki/IVATNumber) handles a portuguese VAT number
* [TRandomKey, implements IRandomKey](https://github.com/nunopicado/Reusable-Objects/wiki/IRandomKey) generates a random key with a determined number of bits
* [TRange, implements IIntegerRange, IFloatRange, ICharRange](https://github.com/nunopicado/Reusable-Objects/wiki/IRange) handles a range of Integer, Float or Char ordinal values
* [TReal, implements IValue](https://github.com/nunopicado/Reusable-Objects/wiki/IValue) holds a Real value
* [TRSASignature, implements IRSASignature](https://github.com/nunopicado/Reusable-Objects/wiki/IRSASignature) signs a string with RSA protocol
* [TSafeNodeText, implements IString](https://github.com/nunopicado/Reusable-Objects/wiki/IValue) returns a XML Node Text, or a default value if Node is not valid
* [TScale, implements IScale](https://github.com/nunopicado/Reusable-Objects/wiki/IScale) handles communication with a serial scale
* [TShell, implements IShell](https://github.com/nunopicado/Reusable-Objects/wiki/IShell) allows running commands in a shell session
* [TShiftKeys, implements IShiftKeys](https://github.com/nunopicado/Reusable-Objects/wiki/IShiftKeys) returns the current state of the computer's shift keys
* [TSingle, implements IValue](https://github.com/nunopicado/Reusable-Objects/wiki/IValue) holds a Single value
* [TSNTPTime, implements ISNTPTime](https://github.com/nunopicado/Reusable-Objects/wiki/ISNTPTime) fetches a date/time value from a specified NTP server
* [TSNTPTimePool, implements ISNTPTime](https://github.com/nunopicado/Reusable-Objects/wiki/ISNTPTime) fetches a date/time value from a list of NTP servers
* [TSoapRequest, implements ISoapRequest](https://github.com/nunopicado/Reusable-Objects/wiki/ISoapRequest) handles a SOAP request, and its response
* [TString, implements IValue](https://github.com/nunopicado/Reusable-Objects/wiki/IValue) holds a String value
* [TStringList, implements IStringList](https://github.com/nunopicado/Reusable-Objects/wiki/IStringList) holds several strings as a enumerable list
* [TStringMask, implements IStringMask](https://github.com/nunopicado/Reusable-Objects/wiki/IStringMask) applies a mask to a given string
* [TStringStat, implements IStringStat](https://github.com/nunopicado/Reusable-Objects/wiki/IStringStat) returns statistics for a string
* [TValue, implements IValue](https://github.com/nunopicado/Reusable-Objects/wiki/IValue) holds a generic value
* [TURL, implements IURL](https://github.com/nunopicado/Reusable-Objects/wiki/IURL) holds an URL, allows its validation
* [TWord, implements IValue](https://github.com/nunopicado/Reusable-Objects/wiki/IValue) holds a Byte value
* [TXPath, implements IXPath](https://github.com/nunopicado/Reusable-Objects/wiki/IXPath) browses for XML nodes using XPath
* [TZDate, implements IZDate](https://github.com/nunopicado/Reusable-Objects/wiki/IZDate) returns a date converted to XML ready date format


Decorators index
----------------

* [TAES128, decorates IString](https://github.com/nunopicado/Reusable-Objects/wiki/IValue) encrypts an IString with AES128 protocol
* [TAggregatedCharRange, implements ICharRange](https://github.com/nunopicado/Reusable-Objects/wiki/IRange) allows using ICharRange as an aggregated value
* [TAggregatedFloatRange, implements IFloatRange](https://github.com/nunopicado/Reusable-Objects/wiki/IRange) allows using IFloatRange as an aggregated value
* [TAggregatedIntegerRange, decorates IIntegerRange](https://github.com/nunopicado/Reusable-Objects/wiki/IRange) allows using IIntegerRange as an aggregated value
* [TAutoRequest, decorates IScale](https://github.com/nunopicado/Reusable-Objects/wiki/IScale) performs a timed repetitive request to a scale, initiated upon connection
* [TBase64, decorates IAnsiString](https://github.com/nunopicado/Reusable-Objects/wiki/IValue) encodes an IValue<AnsiString> to Base64
* [TCut, decorates IString](https://github.com/nunopicado/Reusable-Objects/wiki/IValue) cuts from the end of a string value a specified number of characters
* [TDaysAge, decorates IDate](https://github.com/nunopicado/Reusable-Objects/wiki/IDate) returns number of days spanned between an IDate and the current date
* [TDefault, decorates IString](https://github.com/nunopicado/Reusable-Objects/wiki/IValue) returns a default string value when the decorated string is empty
* [TDiscount, decorates ICurrency](https://github.com/nunopicado/Reusable-Objects/wiki/ICurrency) performs a discount calculation on an ICurrency object
* [TFormattedDate, decorates IDate](https://github.com/nunopicado/Reusable-Objects/wiki/IDate) returns a date in a specified format
* [TFullDateTime, decorates IDate](https://github.com/nunopicado/Reusable-Objects/wiki/IDate) returns a date in a full sortable format 'yyyy-mm-dd hh:nn:ss'
* [TGroupDigits, decorates IString](https://github.com/nunopicado/Reusable-Objects/wiki/IValue) groups characters on a string in a specified number of characters per group
* [TInitialCaps, decorates IString](https://github.com/nunopicado/Reusable-Objects/wiki/IValue) capitalizes the first letter of each word
* [TMonthsAge, decorates IDate](https://github.com/nunopicado/Reusable-Objects/wiki/IDate) returns number of months spanned between an IDate and the current date
* [TNextAlphaNumber, decorates IString](https://github.com/nunopicado/Reusable-Objects/wiki/IValue) returns the next 'number' in an alphabetic numbering system based on A-Z values
* [TNumbersOnly, decorates IString](https://github.com/nunopicado/Reusable-Objects/wiki/IValue) strips an IString of any non numeric characters
* [TPTCP3, decorates IPostalCode](https://github.com/nunopicado/Reusable-Objects/wiki/IPostalCode) returns only the sub part of a portuguese postal code
* [TPTCP4, decorates IPostalCode](https://github.com/nunopicado/Reusable-Objects/wiki/IPostalCode) returns only the main part of a portuguese postal code
* [TPTCP7, decorates IPostalCode](https://github.com/nunopicado/Reusable-Objects/wiki/IPostalCode) returns both main and sub parts of a portuguese postal code without the separator
* [TResize, decorates IBitmap](https://github.com/nunopicado/Reusable-Objects/wiki/IBitmap) resizes a given bitmap
* [TTax, decorates ICurrency](https://github.com/nunopicado/Reusable-Objects/wiki/ICurrency) performs a tax calculation on an ICurrency object
* [TUnBase64, decorates IAnsiString](https://github.com/nunopicado/Reusable-Objects/wiki/IValue) decodes an IValue<AnsiString> from Base64
* [TUnZipString, decorates IString](https://github.com/nunopicado/Reusable-Objects/wiki/IValue) decompresses an IString with ZIP algorithm
* [TUTC, decorates IDate](https://github.com/nunopicado/Reusable-Objects/wiki/IDate) returns a date converted to UTC timezone
* [TWeeksAge, decorates IDate](https://github.com/nunopicado/Reusable-Objects/wiki/IDate) returns number of weeks spanned between an IDate and the current date
* [TXMLTime, decorates IDate](https://github.com/nunopicado/Reusable-Objects/wiki/IDate) returns a date converted to XML ready date format
* [TZipString, decorates IString](https://github.com/nunopicado/Reusable-Objects/wiki/IValue) compresses an IString with ZIP algorithm


Utility classes index
---------------------

* [Using](https://github.com/nunopicado/Reusable-Objects/wiki/Using) allows performing a set of instructions on an un-interfaced class, while handling freeing that class memory automatically when all instructions are completed


Null Objects index
------------------

* [TNullCoordinate, implements IGeoCoordinate](https://github.com/nunopicado/Reusable-Objects/wiki/IGeoCoordinate) 
* [TNullPostalCode, implements IPostalCode](https://github.com/nunopicado/Reusable-Objects/wiki/IPostalCode) 


Records
-------

* [TTriplet](https://github.com/nunopicado/Reusable-Objects/wiki/TTriplet) is a generic three field record
