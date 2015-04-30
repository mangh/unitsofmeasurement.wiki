Assume you have prepared the following definitions in a text file:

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
The text file specifies required units, their naming, underlying value type (_float_, _double_, _decimal_) as well as conversion and arithmetic (operator) relationships between units. The following units would be generated (as C# _structs_) from the above definitions:

* length units: *Meter*, *Kilometer*, *Inch*, *Foot*, *Yard*, *Mile*
* time units: *Second*, *Minute*, *Hour*
* velocity units: *Meter_Sec*, *Kilometer_Hour*.
* currency units: *EUR*, *USD*, *GBP*, *PLN*.

Each _struct_ implements the corresponding unit as well as arithmetic and conversion relationships with other units as specified in the above definitions. See [demo definitions](https://github.com/mangh/unitsofmeasurement/blob/master/Demo/UnitsOfMeasurement/Units/_definitions.txt) for more extensive sample and [demo units](https://github.com/mangh/unitsofmeasurement/tree/master/Demo/UnitsOfMeasurement/Units) for the corresponding, generated _structs_.

See [Definition Syntax](https://github.com/mangh/unitsofmeasurement/wiki/Definition-syntax) for details on definition syntax and [Definitions Explained](https://github.com/mangh/unitsofmeasurement/wiki/Definitions-explained) for details on their semantics. 

Note that _struct_ content (unit source text) is generated from [T4 text template](https://github.com/mangh/unitsofmeasurement/blob/master/Demo/UnitsOfMeasurement/Units/_generator.tt) that you can modify (within _ProcessUnit_ and _ProcessScale_ methods) to fit structure and functionality of generated units to your needs.
