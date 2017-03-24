_Quantity_ is simply an amount (number) of a given _unit_ of measurement. Formally: a pair {number, unit}. For example 5 m (5 meters) is a quantity. 

5°C (5 degree Celsius), however, has a dual meaning. It can be a _quantity_ e.g. as an increase in temperature of 5°C in a physical system. Just as well, it could be an initial temperature _level_ at which the physical process starts. The _level_ is understood here as a position relative to a reference point (zero level) on a given _scale_, measured in units of that scale. In other words: a quantity measured relative to the scale. Formally: a pair {quantity, scale-reference-level}.

Having in mind the above duality, how can we convert 5°C into Kelvins? As a _quantity_ (increase) it would be converted to 5 K (increase of 5 degree Kelvin), but as a _level_ it would be converted to 278.15 K (corresponding level on Kelvin scale). It is not clear which is correct unless the temperature is clearly qualified as either _quantity_ or _level_.

#### **Defining units and scales**

For the above reason unit and scale classes are designed as distinct (though interrelated). At definition stage they are defined separately under different names. A unit has to be specified first before it can be assigned to a scale (along with a suitable reference level). For example:
```
unit DegKelvin "K" "deg.K" = <Temperature>;
unit DegCelsius "\u00B0C" "deg.C" = DegKelvin;
unit DegRankine "\u00B0R" "deg.R" = (9/5) * DegKelvin;
unit DegFahrenheit "\u00B0F" "deg.F" = (9/5) * DegKelvin;

// The following scales take Absolute Zero temperature
// (expressed in scale units) as a common reference level,
// used when converting levels from one scale to another:
scale Kelvin AbsoluteZero = DegKelvin 0.0;
scale Celsius AbsoluteZero = DegCelsius -273.15;
scale Rankine AbsoluteZero = DegRankine 0.0;
scale Fahrenheit AbsoluteZero = DegFahrenheit -273.15 * (9 / 5) + 32;
```
Scale is built on top of its associated unit: the unit is embedded in the scale and provides the scale with dimension, conversion factor and symbols (tags). Offset to the reference level (specific to the scale) seems to be the only factor that makes it (structurally) different from unit. More important (functional) distinction lies in arithmetic which is different for units and scales (see below) and this is vital for dimensional analysis.

Note that all scales in the example above share the same _AbsoluteZero_ identifier (as a name of the reference level that is common to all scales). This way the scales are combined into a [conversion family](https://github.com/mangh/unitsofmeasurement/wiki/Families) i.e. subset of scales that can be converted to each other.

#### **Quantities and levels as instances of units and scales**

Unit instances (objects) play the role of _quantities_ (implement _IQuantity\<T\>_ interface), whereas scale instances (objects) play the role of _levels_ (implement _ILevel\<T\>_ interface), _T_ = _double_ |  _float_ | _decimal_:
```
Celsius initial = new Celsius(5.0);     // initial temperature (level) at 5°C
DegCelsius delta = new DegCelsius(5.0); // increase in temperature of 5°C (quantity)

// Output the above values, converted to Kelvins:
Console.Writeline((Kelvin)initial);     // output: 278.15 K
Console.Writeline((DegKelvin)delta);    // output: 5 K
```
   
#### **Arithmetic of quantities and levels**

Arithmetic of levels is different from arithmetic of quantities: you cannot add, multiply or divide levels as you can do it with quantities; you can only subtract levels (giving quantity) and add/subtract quantity to/from level (giving level). In more details it is shown in the following table:

<table style="background-color: floralwhite; width:100%">
    <tr>
		<th style="text-align: center;">operator</th><th style="text-align: left;">quantity arithmetic</th><th style="text-align: left;">level arithmetic</th>
    </tr>
    <tr>
		<td style="text-align: center;">+</td><td>quantity + quantity &rarr; quantity</td><td>level + quantity &rarr; level<br/>quantity + level &rarr; level</td>
    </tr>
    <tr>
		<td style="text-align: center;">-</td><td>quantity - quantity &rarr; quantity</td><td>level - level &rarr; quantity<br/>level - quantity &rarr; level</td>
    </tr>
    <tr>
		<td style="text-align: center;">++</td><td>++quantity &rarr; quantity<br/>quantity++ &rarr; quantity</td><td>++level &rarr; level<br/>level++ &rarr; level</td>
    </tr>
    <tr>
		<td style="text-align: center;">--</td><td>--quantity &rarr; quantity<br/>quantity-- &rarr; quantity</td><td>--level &rarr; level<br/>level-- &rarr; level</td>
    </tr>
    <tr>
		<td style="text-align: center;">*</td><td>quantity * number &rarr; quantity<br/>number * quantity &rarr; quantity<br/>quantity * quantity &rarr; quantity</td><td style="color: darkred;"><i>not available</i></td>
    </tr>
    <tr>
		<td style="text-align: center;">/</td><td>quantity / number &rarr; quantity<br/>number / quantity &rarr; quantity<br/>quantity / quantity &rarr; quantity</td><td style="color: darkred;"><i>not available</i></td>
    </tr>
</table>

Continuing previous example:
```
Celsius final = initial + delta; // final level at 10°C (level = level + quantity)
delta = final - initial;         // change of 5°C (quantity = level - level)
initial = final – delta;         // back to initial level at 5°C (level = level - quantity)
```

#### **Annoying duality**

_Quantity_-_Level_ duality has an annoying consequence: whenever you build some functionality for _quantities_ (_units_) then you find quickly that it is needed for _levels_ (_scales_) as well. In the end you build that functionality twice: one for _units_ and its twin copy for _scales_.

_LevelParser_ and _QuantityParser_ classes (see [Demo/UnitsOfMeasurement/Parsers](https://github.com/mangh/unitsofmeasurement/tree/master/Demo/UnitsOfMeasurement/Parsers)) is a good example of such redundancy: each of the classes is almost an exact copy of the other one, except that _Scale\<T\>_ replace _Unit\<T\>_ and _ILevel\<T\>_ replace _IQuantity\<T\>_. Yet both classes serve the same purpose i.e. to parse the same input text with the same collections of allowed units: after all, input text of "100 deg.C" looks the same and refers to the same units (e.g. DegKelvin.Family) regardless of its final interpretation as either a _level_ or a _quantity_.

To mitigate the problem new conversion methods have been introduced (as of release 2.0) for scales:

```C#
// Fahrenheit scale (for example)
public static Fahrenheit From(IQuantity<double> q)
```
and their proxies:

```C#
// Scale<T> proxy
public abstract ILevel<T> From(IQuantity<T> quantity);
```

Their goal is to ease interpreting _quantity_ as a _level_ (or attaching _quantity_ to a _scale_) and defer issues resulting from distinguishing _levels_ and _quantities_ to a moment when the distinction is really essential. Now you can focus on _quantities_ as a basic processing entities and apply _QuantityParser_ for parsing _levels_ (!):

```C#
ILevel<double> GetTemperatureLevel(string input)
{
    // Scales provide units required by the QuantityParser:
    var allowedScales = Catalog.Scales<double>(Kelvin.Family);

    // QuantityParser instead of LevelParser:
    var parser = new QuantityParser<double>(allowedScales); 

    IQuantity<double> temperature;
    if (!parser.TryParse(input, out temperature))
    {
        return null;
    }
    else
    {
        // Get scale correponding to the unit applied in the input string:
        Scale<double> scale = Catalog.Scale(Kelvin.Family, temperature.Unit);
        return /*ILevel<double>*/ scale.From(temperature);
    }
}
```

and forget about _LevelParser_ (at least in this case). See [_Demo/RuntimeUnits_](https://github.com/mangh/unitsofmeasurement/tree/master/Demo/RuntimeUnits) for an additional example.