
# Extending LuNari API in a 5 minutes

**Please note:** this page for everyone who wants to contribute to LuNari.
* Not for end-users! Read [this](API) instead.

-------

## How does it work

API Layer works mainly over [Direct binding](API#direct-binding). LuNari controls the all interaction with user-scope by API of upper-layer (ILua51, ILua52, ILua53, ...)

`net.r_eg.LuNari.API`

### Requirements

1. Please use only lambda-functions instead of DLR because of [speed](https://github.com/3F/Conari/issues/10) and moreover, this is more transparent for debug.
2. LuNari provides `LuNari.XML` file for each public release. Thus, please comment all your covered Lua function with related information from Lua documentation. XML format, e.g.:

```csharp
/// <summary>
/// [-0, +1, -] int lua_rawgeti (lua_State *L, int index, lua_Integer n);
/// 
/// Pushes onto the stack the value t[n], where t is the table at the given index. 
/// The access is raw, that is, it does not invoke the __index metamethod.  
/// </summary>
/// <param name="L"></param>
/// <param name="index"></param>
/// <param name="n"></param>
/// <returns>the type of the pushed value.</returns>
public int rawgeti(LuaState L, int index, LuaInteger n)
```

Here's API of Lua:

* [v5.1](https://www.lua.org/manual/5.1/manual.html#3)
* [v5.2](https://www.lua.org/manual/5.2/manual.html#4)
* [v5.3](https://www.lua.org/manual/5.3/manual.html#4)
* ...

### Basic example

We'll add the [lua_pushnumber](https://www.lua.org/manual/5.1/manual.html#lua_pushnumber). 

As you can see Lua 5.1, 5.2, 5.3 contains same signature: 

```cpp
void lua_pushnumber (lua_State *L, lua_Number n);
```

So it's very simply to cover this:

* Add the following equivalent into **ILua51** interface (`net.r_eg.LuNari.API.Lua51`):

```csharp
void pushnumber(LuaState L, LuaNumber n);
```

* Then, just implement related binding for this in **Func51**, for example:

```csharp
public void pushnumber(LuaState L, LuaNumber n)
{
    bind<Action<LuaState, LuaNumber>>("pushnumber")(L, n);
}
```

**Note:** Please avoid `lua_` prefix from Lua function names because of used `bind<>`. For details, please read the documentation from Conari project.

After, we only need to expose similar signatures for the remaining versions (e.g. ILua52, ILua53, ...)

[ Done ]

### Example for different logic with identical signatures

For example, the [lua_setglobal](https://www.lua.org/manual/5.1/manual.html#lua_setglobal) in Lua 5.1 defined as macro (yes, we need to add this because it's part of Lua API). However, starting with [5.2](https://www.lua.org/manual/5.2/manual.html#lua_setglobal) it defined as normal C-exported-function with own logic.

That is, Lua 5.1, 5.2, 5.3:

```cpp
void lua_setglobal (lua_State *L, const char *name);
```

For this or similar case we just need to implement it as **virtual** method and provide another logic in newer version.

[ Done ] **But,** please note the return-types restriction:

### Different return-types

When we have the same signature with different return-types. As you should know, we can't just override it, for example:

* [lua_pushstring](https://www.lua.org/manual/5.1/manual.html#lua_pushstring) 5.1:

```cpp
void lua_pushstring (lua_State *L, const char *s);
```

* 5.2 & 5.3:

```cpp
const char *lua_pushstring (lua_State *L, const char *s);
```

#### Solutions

So, what to do for this case:

The latest changes provides `_.LuaState`(LunaRoad: `Rt_.`) special type which is a simple wrapper to original `LuaState`. 

As the most transparent way for end-users, now we can avoid this problems because LuaState is required arg for most cases.

However, you also should know about **other possible ways**:

1. Replace method only in child object ('new' keyword) - be careful, it cannot be really overridden (just replaced as `new` method). But, for our case it's also a correct variant with API of upper layer! And it was before with `internalWarning` tags, but anyway, it does not give guarantee the predictability or safety in future at all.
1. The most right way - to avoid classic horizontal inheritance by all abstract FuncX objects at all. For example, the Mixin pattern and Traits should help, or similar...

```csharp
internal abstract class Func51: LuaX, ILua51
```

The Traits is most powerful variant than mixin, you can also check it, for example, in PHP lang that supports traits by compiler, etc. :)

