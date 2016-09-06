UnitsOfMeasurement project provides you with [the source components](https://github.com/mangh/unitsofmeasurement/wiki/Project-%28source%29-components) (C# source files and T4 text templates) for creating and managing unit of measurement types that you may need in your C# application.

Basically what is left for you to do - after the project is created from the template - is to specify required units in a text file (_\_definitions.txt_) and generate corresponding unit types according to T4 text template ([_\_generator.tt_](https://github.com/mangh/unitsofmeasurement/blob/master/Demo/UnitsOfMeasurement/Units/_generator.tt)). Target unit types may be created either in a single .cs file (_\_generator.cs_) or in multiple .cs files (one for each unit: _Meter.cs_, _Second.cs_, ...), depending on boolean variable (_\__one_cs_file_) specified in the template. The process is shown on the below diagram:

![Overview](https://github.com/mangh/unitsofmeasurement/wiki/overview.png)

**Sample**

Assume you have prepared the following text definitions:

```
///////////////////////////////////////////////////////
//
//  Length
//
unit Meter "m" = <Length>; 
unit Kilometer "km" = Meter / 1000;
unit Inch "in" = 100 * Meter / 2.54;
unit /* international */ Foot "ft" = Inch / 12;
unit /* international */ Yard "yd" = Foot / 3;
unit /* international */ Mile "mil" = Yard / 1760;

///////////////////////////////////////////////////////
//
//  Time
//
unit Second "s" = <Time>;
unit Minute "min" = Second / 60;
unit Hour "h" = Minute / 60;

///////////////////////////////////////////////////////
//
//  Velocity
//
unit Meter_Sec "m/s" = Meter / Second;
unit Kilometer_Hour "km/h" = Kilometer / Hour | Meter_Sec * (1/1000) / ((1/60)/60);

///////////////////////////////////////////////////////
// 
//  Currency
//  Note: the rates (conversion factors) below are
//  to be updated on application startup. 
//
unit<decimal> EUR "EUR" = <Money>;          // Euro 
unit<decimal> USD "USD" = 1.3433 * EUR;     // US Dollar 
unit<decimal> GBP "GBP" = 0.79055 * EUR;    // British Pound 
unit<decimal> PLN "PLN" = 4.1437 * EUR;     // Polish Zloty 

```
The text specifies required units (_Meter_, _Meter\_Sec_ etc.), unit symbols (_"m"_, _"m/s"_), underlying value type (_double_ as a default, _float_, _decimal_) as well as conversion (e.g. _Hour = Minute / 60_) and/or arithmetic (e.g. _Meter\_Sec = Meter / Second_) relationships between units.

Next you run template transformation (_"Run Custom Tool"_ on _\_generator.tt_). It takes the above definitions as input and generates the following units (as C# _partial structs_):

* length units: *Meter*, *Kilometer*, *Inch*, *Foot*, *Yard*, *Mile*
* time units: *Second*, *Minute*, *Hour*
* velocity units: *Meter_Sec*, *Kilometer_Hour*.
* currency units: *EUR*, *USD*, *GBP*, *PLN*.

That's all. Now you can compile the project and make use of generated units in your application.

Note that you can modify [the template](https://github.com/mangh/unitsofmeasurement/blob/master/Demo/UnitsOfMeasurement/Units/_generator.tt) (within _ProcessUnit_ and _ProcessScale_ methods) to fit structure and functionality of generated units to your needs. You can further extend functionality of generated _partial structs_ by writing your own extensions.

**See also**

See [demo definitions](https://github.com/mangh/unitsofmeasurement/blob/master/Demo/UnitsOfMeasurement/Units/_definitions.txt) for more extensive sample and [demo units](https://github.com/mangh/unitsofmeasurement/tree/master/Demo/UnitsOfMeasurement/Units) for the corresponding, generated _structs_. See also:

* [Definition Syntax](https://github.com/mangh/unitsofmeasurement/wiki/Definition-syntax) for details on definition syntax,
* [Definitions Explained](https://github.com/mangh/unitsofmeasurement/wiki/Definitions-explained) on its semantics,
* [Project components](https://github.com/mangh/unitsofmeasurement/wiki/Project-%28source%29-components) to understand Units of Measurement project structure.
