### Component dependency diagram

![Component Dependency Diagram](https://github.com/mangh/unitsofmeasurement/wiki/Component-Dependency-Diagram.png)
* Each component has a separate solution folder: _Core_, _Units_, ~~_Catalog_,~~ _Parsers_, _RuntimeLoader_.
* _RuntimeLoader_ and/or ~~_Catalog_~~ _Parsers_ can be safely removed from the solution without breaking the remaining functionality.
* External _Man.UnitsOfMeasurement.Parser.dll_ is required for parsing unit/scale text definitions at design-time. _RuntimeLoader_ component (if not removed) requires the parser also at run-time. The parser can be found in `%LOCALAPPDATA%\Microsoft\VisualStudio\nn.n\Extensions\<VSIX_install_folder>\`.

### Core

* _Dimension_ provides dimensional aspect (sense) of units (_Length_, _Time_, _Mass_, _Temperature_ etc.)
* _SymbolCollection_ supports multiple unit symbols (e.g.: "m", "meter", "metre" for _Meter_ unit).
* _IQuantity\<T\>_ and _ILevel\<T\>_ interfaces to be implemented by unit & scale types correspondingly.
* _Unit\<T\>_ and _Scale\<T\>_ proxy types for handling unit & scale types as individual variables and their collections.

> **Change as of relase 2.0**: _Unit\<T\>_, _Scale\<T\>_ proxies (and the underlying base type _Measure_) have been significantly changed toward eliminating Reflection. Specific proxies are generated directly from template (_\_generator.tt_) together with their corresponding unit/scale types (i.e. at design time). Reflection mechanism is not used at all to create or operate them. The changes allowed also to simplify _IQuantity\<T\>_ and _ILevel\<T\>_ interfaces.

### Units

* _\_definitions.txt_ : user definitions for unit & scale types and their relationship (input for _\_generator.tt_).
* _\_generator.tt_ : T4 text template for generating unit & scale types and (as of release 2.0) their proxies. You can customize generated units and scales by modifying _ProcessUnit_ and/or _ProcessScale_ methods within this template.
* _\_generator.txt_ : report from generating units & scales.
* _\*.cs files_ dependent on _\_generator.tt_ (attached to generator tree): unit & scale types generated at each run of the generator.
* _\*.cs files_ independent of _\_generator.tt_ (disconnected from generator tree): user .cs files for extending functionality of generated types.

> **New as of relase 2.0**: _Catalog.Populate.cs_ (dependent on generator) and _Catalog.cs_ (independent of generator) are two _.cs_ files that together establish functionality of a static _Catalog_ class. The first one populates the _Catalog_ with generated (proxy) types and the latter provides its functionality as a collection. The single _Catalog_ class has replaced _UnitCatalog(s)_ and _ScaleCatalog(s)_ classes (heavily dependent on Reflection) in previous releases.

### Parsers

* _QuantityParser\<T\>_ for parsing text input into _IQuantity\<T\>_ values.
* _LevelParser\<T\>_ for parsing text input into _ILevel\<T\>_ values.

Sample usage:
```C#
string input = "1 km";
var parser = new QuantityParser<double>(Meter.Family);
IQuantity<double> length;
if (!parser.TryParse(input, out length))
{
    Console.WriteLine("{0}: invalid number or unit other than any the following: \"{1}\".", 
        input, string.Join("\", \"", parser.Units.SelectMany(m => m.Symbol)));
}
else
{
    int i = 0;
    foreach (var unit in parser.Units)
    {
        string unitinfo = string.Format("{0,2}. {1}", ++i, unit);
        IQuantity<double> output = unit.From(length);
        Console.WriteLine("{0,-40}  {1} -> {2}", unitinfo, input, output);
    }
}
```
Sample output:
```
  1. [L] Meter {"m"}                       1 km -> 1000 m
  2. [L] Centimeter {"cm"}                 1 km -> 100000 cm
  3. [L] Millimeter {"mm"}                 1 km -> 1000000 mm
  4. [L] Kilometer {"km"}                  1 km -> 1 km
  5. [L] Inch {"in"}                       1 km -> 39370,0787401575 in
  6. [L] Foot {"ft"}                       1 km -> 3280,83989501312 ft
  7. [L] Yard {"yd"}                       1 km -> 1093,61329833771 yd
  8. [L] Mile {"mil"}                      1 km -> 0,621371192237334 mil
```
### RuntimeLoader

* To load (late) units and scales from a definition text file (or string) at run-time. Late definitions have the same syntax as compile-time definitions and may refer to compile-time units exactly the same way as if they were specified at compile time.
* You can customize types generated for late units by modifying _ProcessUnit_ and/or _ProcessScale_ methods within [_RuntimeLoader\\Generator.tt_](https://github.com/mangh/unitsofmeasurement/blob/master/Demo/UnitsOfMeasurement/RuntimeLoader/Generator.tt) (preprocessed/run-time) template.
* Reflection mechanism is applied here but only to retrieve new units from the compiled late definitions and it is not used at all for operating them.
* The loader requires _Man.UnitsOfMeasurement.Parser.dll_ at runtime (apart from _Core_ types it requires at compile-time).

Sample definitions of late units:
```
// LateUnits.txt
// Note: the definitions below refer to compile-time units Foot and Meter:
unit Fathom "ftm" = Foot / 6;
unit Cable "cb" = Meter / 185.2;
unit NauticalMile "nmi" = Meter / 1852;
```
Sample usage:
```C#
RuntimeLoader ldr = new RuntimeLoader();
if (!ldr.LoadFromFile(Path.Combine(Path.GetDirectoryName(typeof(Program).Assembly.Location), "LateUnits.txt")))
{
    Console.WriteLine("\nInvalid definitions:");
    foreach (var e in ldr.Errors) Console.WriteLine(e);
    return;
}

string input = "1 nmi";
var parser = new QuantityParser<double>(Meter.Family);
IQuantity<double> length;
if (!parser.TryParse(input, out length))
{
    Console.WriteLine("{0}: invalid number or unit other than any the following: \"{1}\".", 
        input, string.Join("\", \"", parser.Units.SelectMany(m => m.Symbol)));
}
else
{
    int i = 0;
    foreach (var unit in parser.Units)
    {
        string unitinfo = string.Format("{0,2}. {1}", ++i, unit);
        IQuantity<double> output = unit.From(length);
        Console.WriteLine("{0,-40}  {1} -> {2}", unitinfo, input, output);
    }
}
```

Sample output:
```
 1. [L] Meter {"m"}                       1 nmi -> 1852 m
 2. [L] Centimeter {"cm"}                 1 nmi -> 185200 cm
 3. [L] Millimeter {"mm"}                 1 nmi -> 1852000 mm
 4. [L] Kilometer {"km"}                  1 nmi -> 1,852 km
 5. [L] Inch {"in"}                       1 nmi -> 72913,3858267717 in
 6. [L] Foot {"ft"}                       1 nmi -> 6076,1154855643 ft
 7. [L] Yard {"yd"}                       1 nmi -> 2025,37182852143 yd
 8. [L] Mile {"mil"}                      1 nmi -> 1,15077944802354 mil
 9. [L] Fathom {"ftm"}                    1 nmi -> 1012,68591426072 ftm
10. [L] Cable {"cb"}                      1 nmi -> 10 cb
11. [L] NauticalMile {"nmi"}              1 nmi -> 1 nmi
```
See [`Demo/RuntimeUnits`](https://github.com/mangh/unitsofmeasurement/blob/master/Demo/RuntimeUnits/Program.cs) and [`Demo/UnitsOfMeasurement.Test/CatalogTest`](https://github.com/mangh/unitsofmeasurement/blob/master/Demo/UnitsOfMeasurement.Test/CatalogTest.cs) for more samples on runtime units and parsing.
