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
* Each component has a separate solution folder.
* RuntimeLoader and/or Catalog can be safely removed from the solution without breaking the remaining functionality.
* Parser (%LOCALAPPDATA%\\Microsoft\\VisualStudio\\nn.n\\Extensions\\\<VSIX_installation_folder\>\\Man.UnitsOfMeasurement.Parser.dll) is required for parsing unit/scale text definitions at design-time. At run-time it may also be also required by RuntimeLoader (if that is going to be used).

#### Core

Types to be implemented or used by other components. These are primarily:

* IQuantity\<T\> and ILevel\<T\> interfaces to be implemented by all unit / scale types.
* Unit\<T\> and Scale\<T\> proxy types for handling / querying generated unit / scale types about their properties (Sense, Family, Factor, Format, Symbol, Offset). 

#### Units

User definitions of units/scales (data model), generating template and generated unit/scale types:

* \_definitions.txt : unit & scale definitions (input for \_generator.tt).
* \_generator.tt : T4 template for generating unit & scale types (in .cs files). You can change content of generated types by modifying ProcessUnit and/or ProcessScale methods within this template.
* \_generator.txt : report from generating units & scales.
* \*.cs : generated unit & scale types as well as user .cs files extending functionality of generated types.

#### Catalog

* UnitCatalog\<T\> for 1) cataloging and querying unit collections 2) parsing text input into IQuantity\<T\> values.
* ScaleCatalog\<T\> for 1) cataloging and querying scale collections 2) parsing text input into ILevel\<T\> values.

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

* To load (late) units and scales from a definition text file at run-time.
* You can also change content of generated types by modifying ProcessUnit and/or ProcessScale methods within RuntimeLoader\\Generator.tt (preprocessed/run-time) template.
* Apart from Core types it depends also on types from Man.UnitsOfMeasurement.Parser.dll.

Sample usage:
```C#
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