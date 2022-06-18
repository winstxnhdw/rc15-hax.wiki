# Unsafe methods

In general, try not to use methods/functions implemented after .NET Framework 4.0. The following methods are known to cause errors after injection.

```cs
string.IsNullOrWhitespace(string value);
```