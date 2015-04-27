_Quantity_ is simply an amount (number) of a given _unit_ of measurement. Formally: a pair {number, unit}. For example 5 m (5 meters) is a quantity. 

5°C (5 degree Celsius), however, has a dual meaning. It can be a _quantity_ e.g. as an increase in temperature of 5°C in a physical system. Just as well, it could be an initial temperature _level_ at which the physical process starts. The _level_ is understood here as a position relative to a reference point (zero level) on a given _scale_, measured in units of that scale. In other words: a quantity measured relative to the scale. Formally: a pair {quantity, scale-reference-level}.

Having in mind the above duality, how can we convert 5°C into Kelvins? As a _quantity_ (increase) it would be converted to 5 K (increase of 5 degree Kelvin), but as a _level_ it would be converted to 278.15 K (corresponding level on Kelvin scale). It is not clear which is correct unless the temperature is clearly qualified as either _quantity_ or _level_.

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
Scale is built on top of its associated unit: the unit is embedded in the scale and provides the scale with dimension, conversion factor and symbols (tags). Reference level (specific to the scale) is the only factor that makes it (structurally) different from unit. Functionally, there are more differences regarding arithmetic that is allowed for units and scales (see below).

Note that all scales in the example above share the same _AbsoluteZero_ identifier (as a name of the reference level that is common to all scales). This way the scales are combined into a [conversion family](https://github.com/mangh/unitsofmeasurement/wiki/Families) i.e. subset of scales that can be converted to each other.

Unit instances (objects) play the role of quantities (implement _IQuantity\<T\>_ interface), whereas scale instances (objects) play the role of levels (implement _ILevel\<T\>_ interface, _T_ = _double_ |  _float_ | _decimal_):
```
Celsius initial = new Celsius(5.0);     // initial temperature (level) at 5°C
DegCelsius delta = new DegCelsius(5.0); // increase in temperature of 5°C (quantity)

// Output the above values, converted to Kelvins:
Console.Writeline((Kelvin)initial);     // output: 278.15 K
Console.Writeline((DegKelvin)delta);    // output: 5 K
```
Note also differences in quantity and level arithmetic. In particular, you cannot add, multiply or divide levels as you can do it with quantities. You can only subtract levels (giving quantity) and add/subtract quantity to/from level (giving level). In more details it is shown in the following table:

```
  OP        QUANTITY ARITHMETIC                LEVEL ARITHMETIC
+----+----------------------------------+-----------------------------------+
| +  | quantity + quantity -> quantity  | level + quantity -> level         |
|    |                                  | quantity + level -> level         |
+----+----------------------------------+-----------------------------------+
| ++ | ++quantity -> quantity           | ++level -> level                  |
|    | quantity++ -> quantity           | level++ -> level                  |
+----+----------------------------------+-----------------------------------+
| -  | quantity - quantity -> quantity  | level - level -> quantity         |
|    |                                  | level - quantity -> level         |
+----+----------------------------------+-----------------------------------+
| -- | --quantity -> quantity           | --level -> level                  |
|    | quantity-- -> quantity           | level-- -> level                  |
+----+----------------------------------+-----------------------------------+
| *  | quantity * number -> quantity    | N/A                               |
|    | quantity * quantity -> quantity  |                                   |
+----+----------------------------------+-----------------------------------+
| /  | quantity / number -> quantity    | N/A                               |
|    | quantity / quantity -> quantity  |                                   |
+--- +----------------------------------+-----------------------------------+
```
For example:
```
Celsius final = initial + delta; // final level at 10°C (level = level + quantity)
delta = final - initial;         // change of 5°C (quantity = level - level)
initial = final – delta;         // back to initial level at 5°C (level = level - quantity)
```

Of course, you can build other scale types as well (not only for temperatures). For example:
```
// Building Height Scales
// Note: building ground floor level is taken as a reference level
scale GroundLevel = Meter 0.0;
scale GarageLevel = Meter 8.0;  // the reference level is 8 Meters above garage floor
```

After that, you can more clearly and safely switch between scales: _GroundLevel_ and _GarageLevel_ types are distinct and you cannot combine them by mistake in an arithmetic expression, unless an explicit conversion is applied:
```C#
int floorCount = 5; // 5 floors (excluding garages)
Meter floorHeight = (Meter)4.0; // 4 m each floor

// height relative to the ground floor (excluding garages)
Meter buildingHeight = floorCount * floorHeight; // 20 m

// top & bottom level relative to the ground floor
GroundLevel buildingTop = GroundLevel.Zero + buildingHeight; // 20 m
GroundLevel buildingbottom = (GroundLevel)GarageLevel.Zero;  // -8 m

// height relative to the garage level
Meter totalHeight = buildingTop - buildingbottom; // 28 m
```
