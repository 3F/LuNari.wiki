Architecture of LunaRoad provides a few ways to work with Lua API:

* Direct binding via lambda-functions.
* Direct binding via DLR.
* And .NET API-layer to work with Lua C API.

## Direct binding

The LunaRoad already provides powerful and flexible binding between different versions via lambda-functions.

It does not require the creation of any additional **delegate**. The LunaRoad will do it automatically instead of you.

Just use `bind<>` method and have fun !

```csharp
l.bind<...>("api-function")
```

you already may invoke it immediately:

```csharp
l.bind<Action<LuaState, string>>("setglobal")(L, "onKeyDown");
```

or later:

```csharp
var set = l.bind<Action<LuaState, string>>("setglobal");
...
set(L, "onKeyDown");
```

### Types

The LunaRoad provides all necessary requirements to flexible binding.

* Basic signature:

```csharp
l.bind<Action<LuaState, string>>("pushstring")(L, "Hello from LunaRoad !");
```

* Return value:

```csharp
LuaNumber num = l.bind<Func<LuaState, int, LuaNumber>>("tonumber")(L, 7);
```

* ByRef-arguments with [out](https://msdn.microsoft.com/en-us/library/t3c3bfhx.aspx) modifier:

```csharp
size_t len;
CharPtr name = bind<FuncOut3<LuaState, int, size_t, IntPtr>>("tolstring")(L, 1, out len);
string myName += name; // (IntPtr)name; .Raw; .Ansi; .Utf8; ...
```

etc.

All additional types you can find in:

```csharp
net.r_eg.LunaRoad.Types
```

## DLR

DLR features are similar to lambda-functions above, except that an binding **fully** automatically generated at runtime ! 

Something like - '.NET API-layer at runtime'. You don't need anything, simply:

```csharp
dlr.any_function_of_Lua(L, 123, "arg3", ...)
```

for return value:

```csharp
var data = dlr.any_function_of_Lua<return_type>(L, 123, "arg3", ...)
```

For example:

```csharp
// all this will be generated at runtime:
dlr.pushcclosure(L, onProc, 0);
dlr.setglobal(L, "onKeyDown");
...
LuaNumber num = dlr.tonumber<LuaNumber>(L, 7);
```

## .NET API-layer

As you can see, even the `Direct binding` is the most easy way to work without additional overhead. 

But, the LunaRoad is much more elegant, and also provides API-layer.

```
net.r_eg.LunaRoad.API
```

It provides full standardization by specific Lua version (5.1, 5.2, 5.3, ... ) and flexible working between all of this (internal structure allows to feel free).

Mainly, this works over `Direct binding` so you can also complete (fully) it with us. We're ready for your pull-requests !

### How to - for developers of LunaRoad

The LunaRoad controls the all interaction with user-scope by API of upper-layer (ILua51, ILua52, ILua53, ...)

* [API-Dev](API.Dev)

