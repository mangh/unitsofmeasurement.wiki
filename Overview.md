Assume you have prepared the following definitions in a text file (_\_definitions.txt_):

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

Next you run template transformation (_"Run Custom Tool"_ on _\_generator.tt_). It takes the above definitions as input and generates the following units (as C# _partial structs_ in _\_generator.cs_ output file):

* length units: *Meter*, *Kilometer*, *Inch*, *Foot*, *Yard*, *Mile*
* time units: *Second*, *Minute*, *Hour*
* velocity units: *Meter_Sec*, *Kilometer_Hour*.
* currency units: *EUR*, *USD*, *GBP*, *PLN*.

That's all. Now you can compile the project and make use of generated units in your application.

Note that _struct_ content is generated from [T4 text template](https://github.com/mangh/unitsofmeasurement/blob/master/Demo/UnitsOfMeasurement/Units/_generator.tt) that you can modify (within _ProcessUnit_ and _ProcessScale_ methods) to fit structure and functionality of generated units to your needs. You can further extend functionality of generated _partial structs_ by writing your own extensions.

See [demo definitions](https://github.com/mangh/unitsofmeasurement/blob/master/Demo/UnitsOfMeasurement/Units/_definitions.txt) for more extensive sample and [demo units](https://github.com/mangh/unitsofmeasurement/tree/master/Demo/UnitsOfMeasurement/Units) for the corresponding, generated _structs_. See also:

* [Definition Syntax](https://github.com/mangh/unitsofmeasurement/wiki/Definition-syntax) for details on definition syntax,
* [Definitions Explained](https://github.com/mangh/unitsofmeasurement/wiki/Definitions-explained) on its semantics,
* [Project components](https://github.com/mangh/unitsofmeasurement/wiki/Project-%28source%29-components) to understand Units of Measurement project structure.
