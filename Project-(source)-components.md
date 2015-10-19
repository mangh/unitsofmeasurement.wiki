#### Component dependency diagram
```
   +----------- project boundary ----------+
   |                                       |
   |   Core                                |
   |     ^                                 |
   |     |                                 |
   |     +---------+------------+          |
   |     |         |            |          |
   |   Units    Catalog    RuntimeLoader   |
   |     |                      |          |
   +---------------------------------------+
         |                      | 
         |                      v
         +---> Man.UnitsOfMeasurement.Parser
```
* Each component has a separate solution folder: _Core_, _Units_, _Catalog_, _RuntimeLoader_.
* _RuntimeLoader_ and/or _Catalog_ can be safely removed from the solution without breaking the remaining functionality.
* Parser (_%LOCALAPPDATA%\\Microsoft\\VisualStudio\\nn.n\\Extensions\\\<VSIX_installation_folder\>\\Man.UnitsOfMeasurement.Parser.dll_) is required for parsing unit/scale text definitions at design-time. It is also required by _RuntimeLoader_ at run-time (if the loader is to be used at run-time).

#### Core

Types to be implemented or used by other components:

* _Dimension_ struct providing dimensional aspect (sense) of units (_Length_, _Time_, _Mass_, _Temperature_ etc.)
* _SymbolCollection_ supporting multiple unit symbols (e.g.: "m", "meter", "metre" for _Meter_ unit).
* _IQuantity\<T\>_ and _ILevel\<T\>_ interfaces to be implemented by all unit / scale types.
* _Unit\<T\>_ and _Scale\<T\>_ proxy types for handling / querying generated unit / scale types about their properties (_Sense_, _Family_, _Factor_, _Format_, _Symbol_, _Offset_).

#### Units

* _\_definitions.txt_ : unit & scale user definitions (input for _\_generator.tt_).
* _\_generator.tt_ : T4 template for generating unit & scale types (in .cs file(s)). You can customize generated types by modifying _ProcessUnit_ and/or _ProcessScale_ methods within this template.
* _\_generator.txt_ : report from generating units & scales.
* _\*.cs_ : generated unit & scale types as well as user .cs files extending functionality of generated types.

#### Catalog

* _UnitCatalog\<T\>_ for 1) cataloging and querying unit collections 2) parsing text input into _IQuantity\<T\>_ values.
* _ScaleCatalog\<T\>_ for 1) cataloging and querying scale collections 2) parsing text input into _ILevel\<T\>_ values.

Sample usage:
```C#
// Catalog of length units (compile-time members of Meter.Family)
var units = UnitCatalog<double>.LoadFromAssembly(typeof(Meter).Assembly, Meter.Family);
IQuantity<double> quantity;
if (units.TryParse("100 in", out quantity))
{
    Inch inches = (Inch)quantity;
    Meter meters = (Meter)inches;
    // ...or the same result in one step:
    // Meter meters = Meter.From(quantity);
}

// Catalog of temperature scales (compile-time members of Kelvin.Family)
var scales = ScaleCatalog<double>.LoadFromAssembly(typeof(Kelvin).Assembly, Kelvin.Family);
ILevel<double> level;
if (scales.TryParse("100 °C", out level))
{
    Celsius celsius = (Celsius)level;
    Fahrenheit fahrenheits = (Fahrenheit)celsius;
    // ...or the same result in one step:
    // Fahrenheit fahrenheits = Fahrenheit.From(level);
}
```

#### RuntimeLoader

* To load (late) units and scales from a definition text file (or string) at run-time. Late definitions have the same syntax as compile-time definitions and may refer to compile-time units exactly the same way as if it were specified at compile time.
* You can customize generated types by modifying _ProcessUnit_ and/or _ProcessScale_ methods within _RuntimeLoader\\Generator.tt_ (preprocessed/run-time) template.
* The loader requires types from _Man.UnitsOfMeasurement.Parser.dll_ at runtime (apart from _Core_ types it requires at compile-time).

Sample usage:
```C#
// Note that the definitions below refer to compile-time unit "Meter" 
string lateUnitDefinitions =
       "unit /* international */ Cable \"cb\" = Meter / 185.2;" +
       "unit /* international */ NauticalMile \"nmi\" = Meter / 1852;";

string[] references = { typeof(Meter).Assembly.Location };
RuntimeLoader ldr = new RuntimeLoader();
Assembly lateUnits = ldr.LoadFromString(lateUnitDefinitions, references);
if (lateUnits == null)
{
    foreach (var e in ldr.Errors) Console.WriteLine(e);
    return; // errors: invalid definitions
}

// Catalog of length units (compile-time members of Meter.Family)
var units = UnitCatalog<double>.LoadFromAssembly(typeof(Meter).Assembly, Meter.Family);

// Extend the catalog with late units (runtime members of Meter.Family)
units.AppendFromAssembly(lateUnits, Meter.Family);

// Make use of late units:
IQuantity<double> length;
if (units.TryParse("1 nmi", out length))
{
    IQuantity<double> cables = units["cb"].From(length);    // convert to other runtime unit
    Kilometer kilometers = Kilometer.From(length);          // convert to compile-time unit

    CultureInfo ci = CultureInfo.InvariantCulture;
    Console.WriteLine((length as IFormattable).ToString("{0} {1}", ci));    // 1 nmi
    Console.WriteLine((cables as IFormattable).ToString("{0} {1}", ci));    // 10 cb
    Console.WriteLine(kilometers.ToString(ci));                             // 1.852 km
}
```