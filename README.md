# Aurora.Math

Byte units, percentages and random values.

```
dotnet add package Aurora.Math
```

Targets: .NET Framework 4.8, .NET 5, 6, 7, 9 and 10 (.NET 8 projects use the .NET 7 version). License: GPL-3.0-or-later.

## Contents

- [Overview](#overview)
- [Byte units](#byte-units)
- [Percentage](#percentage)
- [Random values](#random-values)
- [Known limitations](#known-limitations)

## Overview

| Class | Purpose |
|---|---|
| `Bytes` | converts and formats sizes in decimal (kB, MB) and binary (KiB, MiB) units |
| `Bytes.Unit` | one unit with its names, factor and format |
| `Math` | percentage of a value |
| `RandomExtensionMethods` | random `ulong` numbers and texts for `System.Random` |

The class `Aurora.Math.Math` has the same name as `System.Math`. Inside a namespace starting with `Aurora` write `System.Math` in full.

## Byte units

`Bytes.FormatSize` selects the unit itself:

```csharp
string binary = Bytes.FormatSize(1536);                               // "1.5 KiB"
string dec = Bytes.FormatSize(1_500_000, Bytes.MathBase.Decimal);     // "1.5 MB"
string small = Bytes.FormatSize(999);                                 // "999 B"
string fixedCulture = Bytes.FormatSize(1536, Bytes.MathBase.Binary, CultureInfo.InvariantCulture);
```

The number is formatted with the current culture unless a provider is given.

If the unit is known, get it with `Bytes.GetUnit`:

```csharp
Bytes.Unit mebibyte = Bytes.GetUnit(Bytes.UnitFactor.Mega, Bytes.MathBase.Binary);

double exact = mebibyte.ComputeBytesFractioned(1_572_864);   // 1.5
long rounded = mebibyte.ComputeBytes(1_572_864);             // 2
string text = mebibyte.ComputeBytesAndFormat(1_572_864);     // "1.50", without the unit
string unit = mebibyte.ShortName;                            // "MiB"
```

| Member of `Bytes` | Result |
|---|---|
| `Units` | all units, can be replaced |
| `GetUnit(factor, base)` | the unit, `null` if there is none |
| `GetUnitShortName(factor, base)` | e.g. `MiB`, empty if there is none |
| `GetUnitLongName(factor, base)` | e.g. `Mebibyte`, empty if there is none |
| `GetUnitFormat(factor, base)` | number format, `#,#` if there is no unit |

`Bytes.UnitFactor` goes from `Byte`, `Kilo`, `Mega`, `Giga`, `Tera`, `Peta`, `Exa` and `Zetta` to `Yotta`. `Bytes.MathBase` is `Binary` (1024) or `Decimal` (1000).

A `Unit` has the fields `Base`, `Factor`, `ShortName`, `LongName` and `Format`. The default format has as many decimals as the factor: `N1` for kilo, `N2` for mega, `N3` for giga. Set `Format` to change it for everyone using this unit.

## Percentage

`Math.GetPercentage(value, percent)` returns how many percent of the first number the second one is. The result is rounded up and is never above 100:

```csharp
int quarter = Aurora.Math.Math.GetPercentage(200, 50);    // 25
int started = Aurora.Math.Math.GetPercentage(200, 1);     // 1, rounded up from 0.5
int limited = Aurora.Math.Math.GetPercentage(200, 500);   // 100
int empty = Aurora.Math.Math.GetPercentage(0, 5);         // 0
```

## Random values

```csharp
Random random = new Random();

ulong any = random.NextLong();
ulong below = random.NextLong(1000);          // 0 to 999
ulong between = random.NextLong(5, 8);        // 5, 6 or 7

string code = random.AlphaNumeric(8);         // A-Z, a-z and 0-9
string letters = random.Alphabet(8);          // A-Z and a-z
```

If the minimum and the maximum are equal, this value is returned. A maximum below the minimum throws an `ArgumentOutOfRangeException`.

## Known limitations

- In `AlphaNumeric` a digit, an upper case and a lower case letter are equally likely, so each digit occurs more often than each letter.
- `System.Random` is predictable. Do not use these texts as passwords or tokens.
- `NextLong` returns `ulong`, not `long`.
- There is no binary unit for `UnitFactor.Byte`: `GetUnit(UnitFactor.Byte, MathBase.Binary)` returns `null`.
