If you plan to develop this cheat, here is a list of things to keep in mind. RC15 uses an old and incompatible version of `mscorlib` which is incompatible with .NET 4.8. I have implemented my own helper functions to combat this problem. You may extend it further if required in the [Global](https://github.com/winstxnhdw/rc15-hax/blob/master/rc15-hax/Scripts/Static/Global.cs) script.

# Unsafe Namespaces

The following namespaces are unsafe to use during development.

```cs
using System;
using System.Linq;
using System.ComponentModel;
```

# Unsafe methods

In general, try not to use methods/functions implemented after .NET Framework 4.0. The following methods are known to cause errors after injection.

```cs
string.IsNullOrWhitespace(string value);
```