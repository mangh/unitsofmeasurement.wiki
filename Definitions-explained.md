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
