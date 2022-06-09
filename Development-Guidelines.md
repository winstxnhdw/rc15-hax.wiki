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