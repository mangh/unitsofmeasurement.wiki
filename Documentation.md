### Sample unit definitions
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
```
These definitions would generate the following C# classes:
* length units: *Meter*, *Kilometer*, *Inch*, *Foot*, *Yard*, *Mile*,
* time units: *Second*, *Minute*, *Hour*,
* velocity units: *Meter_Sec*, *Kilometer_Hour*.

Each class implements the corresponding unit as well as arithmetic and conversion relationships with other units as specified in the above definitions. See [demo definitions](https://github.com/mangh/unitsofmeasurement/blob/master/Demo/UnitsOfMeasurement/Units/_definitions.txt) for more samples and [demo units](https://github.com/mangh/unitsofmeasurement/tree/master/Demo/UnitsOfMeasurement/Units) for the corresponding, generated classes.


### Definition syntax
```
<Definition> ::= <Unit> | <Scale>
<Unit> ::= 'unit'[<ValueType>] unit-name <Tags> [<Format>] '=' <Dim Expr> [ '|' <Dim Expr> ] ';'
<Scale> ::= 'scale' scale-name [<Format>] '=' unit-name <Num Expr> ';'
    
<ValueType> ::= '<double>' | '<float>' | '<decimal>'

        Numeric type underlying the unit. Optional. The default is '<double>'.

Unit-, scale-name ::= identifier
 
        The identifier has to be valid both as a C# class name and a file name.
        For example: Meter.

<Tags> ::= StringLiteral+

        One or more (string) symbols of the unit, separated by spaces.
        For example: "m" "meter".

<Format> ::= ':' StringLiteral

        String to be used as a composite format parameter in ToString (format, …)
        or String.Format(format, …) output methods. Optional. The default is
        "{0} {1}": {0} as a value placeholder, {1} as a placeholder for unit symbol (tag).

<Dim Expr> ::= dimensional expression

        An expression build of numbers, string literals, unit names, dimension
        keywords (magnitudes) and multiplicative operators (*, /). It sets dimension
        of the unit, its conversion factor and arithmetic (operator) relationship
        with other units. There might be several expressions (ways) to obtain the unit.

<Magnitude> ::= '<Length>'
             |  '<Time>'
             |  '<Mass>'
             |  '<Temperature>'
             |  '<ElectricCurrent>'
             |  '<AmountOfSubstance>'
             |  '<LuminousIntensity>'
             |  '<Other>' | '<Money>'
             |  '<>'    // for dimensionless quantities

<Num Expr> ::= numeric expression

        An expression build of numbers, string literals and arithmetic operators
        (*, /, +, -). It specifies a reference level for the associated scale.
```


* Parser makes no assumptions of any conventions applied in engineering or measurement practice. Therefore you can choose any names, symbols and expressions (relationships) for your units.

* All numbers, regardless of their syntax, are handled as floating-point numbers of the specified `<ValueType>`, with dot "." as a decimal point (invariant culture). For example: `123`, `456.78`, `1.0e-10`.

* String literals in `<Dim Expr>` and `<Num Expr>` expressions are handled as numbers of unknown value. Their evaluation and syntax check is left to C# compiler. For example: `"Math.PI"`.

* Single-line (`//`) and block (`/* */`) comments may be used to clarify (or exclude) sections of definitions.

* Product (or quotient) of (exactly) 2 units, i.e. expression of the form `unit*unit` or `unit/unit`, generate _binary (2-argument)_ operators. For example the definition:

    ```
    unit Watt "W" = Joule / Second;
    ```
    would generate the following operators:
    ```C#
    public static Watt operator /(Joule lhs, Second rhs)
    public static Joule operator *(Watt lhs, Second rhs)
    public static Joule operator *(Second lhs, Watt rhs)
    ```
* Product (or quotient) of a unit and numeric expression, i.e. expression of the form `unit*numexpr`, `numexpr*unit`, `unit/numexpr` or `numexpr/unit`, generate _conversion_ operators. For example the definition:

    ```
    unit Kilometer "km" = Meter / 1000;
    ```
    would generate the following conversion operators:

    ```C#
    public static explicit operator Meter(Kilometer q)
    public static explicit operator Kilometer(Meter q)
    ```

### Simple definitions explained
**Primary units**
```
unit Meter "m" = <Length>; 
unit Second "s" = <Time>;
```
The above definitions specify: _Meter_ as a _length_ unit (of symbol "m") and _Second_ as a _time_ unit (of symbol "s") correspondingly; each unit of (implicit) conversion factor 1.0. They do not specify, either explicitly or implicitly, any relationship with other units. Units defined this way can be considered as _primary_.

**Conversion relationship**
```
unit Centimeter "cm" = 100 * Meter;
```
It defines _Centimeter_ in terms of (previously defined) _Meter_, as a unit that can be obtained (among others) from _Meter_ by conversion. It has symbol "cm", dimension _length_ (inherited from _Meter_) and (explicit) conversion factor 100.0, meaning:

    (length in Centimeters) = 100.0 * (length in Meters).

The conversion relationships would be implemented as explicit conversion operators in _Meter_ and _Centimeter_ classes:
```C#
public static explicit operator Meter(Centimeter q)    // in Meter.cs
public static explicit operator Centimeter(Meter q)    // in Centimeter.cs
```

**Arithmetic (product or quotient) relationship**
```
unit Meter_Sec "m/s" = Meter / Second;
```
It derives *Meter_Sec* unit as a quotient of _Meter_ and _Second_ units. It has symbol "m/s", dimension _velocity_ (_length/time_ as derived from underlying units) and conversion factor 1.0 (calculated from underlying units). The relationship *Meter_Sec = Meter / Second* between (quantities of type) _Meter_, _Second_ and *Meter_Sec* would be implemented as arithmetic operators:
```C#
public static Meter_Sec operator /(Meter lhs, Second rhs) // in Meter.cs: Meter_Sec = Meter / Second
public static Second operator /(Meter lhs, Meter_Sec rhs) // in Meter.cs: Second = Meter / Meter_Sec
public static Meter operator *(Meter_Sec lhs, Second rhs) // in Meter_Sec.cs: Meter = Meter_Sec * Second
public static Meter operator *(Second lhs, Meter_Sec rhs) // in Meter_Sec.cs: Meter = Second * Meter_Sec
```

**Multiple relationships**
```
unit Kilometer_Hour "km/h" = Kilometer / Hour | Meter_Sec * (1/1000) / ((1/60)/60);
```
The *Kilometer_Hour* unit (specified in terms of previously defined _Kilometer_, _Hour_ and *Meter_Sec* units) can be obtained both as a quotient _Kilometer / Hour_ and by conversion from *Meter_Sec*.

It has symbol "km/h" and dimension _velocity_. Its conversion factor is calculated from conversion factors of defining units via (quotient and conversion) expressions given in the definition. Note that both expressions must produce the same dimension and conversion factor. Otherwise the definition would be rejected.

The quotient relationship *Kilometer_Hour = Kilometer / Hour* would be implemented as arithmetic operators:
```C#
public static Kilometer_Hour operator /(Kilometer lhs, Hour rhs) // Kilometer.cs
public static Hour operator /(Kilometer lhs, Kilometer_Hour rhs) // Kilometer.cs
public static Kilometer operator *(Kilometer_Hour lhs, Hour rhs) // Kilometer_Hour.cs
public static Kilometer operator *(Hour lhs, Kilometer_Hour rhs) // Kilometer_Hour.cs
```
The conversion relationship would be implemented as:
```C#
public static explicit operator Kilometer_Hour(Meter_Sec q) // Kilometer_Hour.cs
public static explicit operator Meter_Sec(Kilometer_Hour q) // Meter_Sec.cs
```

The weird factor `(1/1000) / ((1/60)/60)` uses the same numbers and in the same role (numerator, denominator) as previously used in the definition of _Kilometer_ and _Hour_ units (and units underlying them). This way it ensures consistent conversion factors produced by both expressions in the definition i.e. factors equal up to maximum internal precision built into C# floating-point engine.


### Families
Family is a subset of units (or a subset of scales) that can be converted to each other e.g. _Meter_ and _Centimeter_ units, as combined by the conversion relationship below, form a family:
```
unit Centimeter "cm" = 100 * Meter;
```
Internally family is implemented as an integer number (family id) automatically assigned to each unit when parsing unit definitions. Units belonging to a family have assigned the same family id and implement conversion operator(s) within the family.

Family relationship is transitive: in the example below _Centimeter_ and _Inch_ belong to the same family because they both belong to Meter family (even though there is no explicit conversion formula combining _Centimeter_ and _Inch_):
```
unit Centimeter "cm" = 100 * Meter;
unit Inch "in" = 100 * Meter / 2.54;
```
Note that families are based on your definitions which might not conform to general engineering conventions. In the example below _Centimeter_ is not included into the common family of _Meter_ and _Inch_ i.e. it cannot be converted to/from _Meter_ or _Inch_, and this might be surprising:
```
unit Centimeter "cm" = 100 * <Length>;
unit Inch "in" = 100 * Meter / 2.54;
```
Note also that all units in a family have the same dimension but the reverse statement might not be true i.e. units of the same dimension might belong to disjoint families e.g. energy and torque. It is only the conversion relationship that is deciding about family membership.


### Quantities vs. levels, units vs. scales
_Quantity_ is simply an amount (number) of a given _unit_ of measurement. Formally: a pair {number, unit}. For example 5 m (5 meters) is a quantity. 

5°C (5 degree Celsius), however, has a dual meaning. It can be a _quantity_ e.g. as an increase in temperature of 5°C in a physical system. Just as well, it could be an initial temperature _level_ at which the physical process starts. The _level_ is understood here as a position relative to a reference point (zero level) on a given _scale_, measured in units of that scale. In other words: a quantity measured relative to the scale. Formally: a pair {quantity, scale-reference-level}.

Having in mind the above duality, how can we convert 5°C into Kelvins? As a _quantity_ (increase) it would be converted to 5 K (increase of 5 degree Kelvin), but as a _level_ it would be converted to 278.15 K (corresponding level on Kelvin scale). It is not clear which is correct unless the temperature is clearly qualified as either _quantity_ or _level_.

For the above reason unit and scale classes are designed as distinct (though interrelated). At definition stage they are defined separately under different names. A unit has to be specified first before it can be assigned to a scale (along with a suitable reference level). For example:
```
unit DegKelvin "K" "deg.K" = <Temperature>;
unit DegCelsius "\u00B0C" "deg.C" = DegKelvin;
unit DegRankine "\u00B0R" "deg.R" = (9/5) * DegKelvin;
unit DegFahrenheit "\u00B0F" "deg.F" = (9/5) * DegKelvin;

// The following scales take absolute zero temperature (expressed in scale
// units) as a common reference level, used when converting levels from
// one scale to another:
scale Kelvin = DegKelvin 0.0;
scale Celsius = DegCelsius -273.15;
scale Rankine = DegRankine 0.0;
scale Fahrenheit = DegFahrenheit -273.15 * (9 / 5) + 32;
```
Scale is built on top of its associated unit: the unit is embedded in the scale and provides the scale with dimension, family, conversion factor and symbols (tags). Reference level (inherent to the scale) is the only factor that makes it (structurally) different from unit; functionally, there are more differences regarding its arithmetic (see below).

Unit instances (objects) play the role of quantities (implement _IQuantity\<T\>_ interface), whereas scale instances (objects) play the role of levels (implement _ILevel\<T\>_ interface, _T_ = _double_ |  _float_ | _decimal_):
```
Celsius initial = new Celsius(5.0);     // initial temperature (level) at 5°C
DegCelsius delta = new DegCelsius(5.0); // increase in temperature of 5°C (quantity)

// Output the above values, converted to Kelvins:
Console.Writeline((Kelvin)initial);     // output: 278.15 K
Console.Writeline((DegKelvin)delta);    // output: 5 K
```
Note also differences in quantity and level arithmetic. In particular, you cannot add, multiply or divide levels as you can do it with quantities. You can only subtract levels (giving quantity) and add/subtract quantity to/from level (giving level). In more details it is shown in the following table:

| op | quantity arithmetic                  | level arithmetic                              |
|--- |--------------------------------------|-----------------------------------------------|
| `+`  | `quantity + quantity -> quantity`      | `level + quantity | quantity + level -> level` |
| `++` | `++quantity | quantity++ -> quantity` | `++level | level++ -> level`                   |
| `-`  | `quantity - quantity -> quantity`      | `level - level -> quantity | level - quantity -> level`                     |
| `--` | `--quantity | quantity-- -> quantity`  | `--level | level-- -> level`                   |
| `*`  | `quantity * number -> quantity`        | `N/A`                                           |
| `/`  | `quantity / number -> quantity`        | `N/A`                                           |
| `*`  | `quantity * quantity -> quantity`      | `N/A`                                           |
| `/`  | `quantity / quantity -> quantity`      | `N/A`                                           |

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
