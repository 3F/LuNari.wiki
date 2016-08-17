-------

**Please note:** this page only for developers of LunaRoad ! not for end-users.

-------

`net.r_eg.LunaRoad.API`

We recommend to use lambda-functions instead of DLR for develop .NET API-layer, because it faster and more transparent for debug etc.

### Basic sample

We'll add the [lua_pushnumber](https://www.lua.org/manual/5.1/manual.html#lua_pushnumber) - as you can see v5.1, 5.2, 5.3 contains same signature: 

```cpp
void lua_pushnumber (lua_State *L, lua_Number n);
```

So it very simply to cover this:

* Add into interface ILua51 (`net.r_eg.LunaRoad.API.Lua51`) the following equivalent:

```csharp
void pushnumber(LuaState L, LuaNumber n);
```

* Then implement it in Func51, for example:

```csharp
public void pushnumber(LuaState L, LuaNumber n)
{
    bind<Action<LuaState, LuaNumber>>("pushnumber")(L, n);
}
```
Note: used `bind<>` thus we avoid `lua_` prefix from function name. As variant you can define full name with `bindFunc<>`

* For all other interfaces of Lua API (e.g. ILua52, ILua53) we only need to define similar signature.

Done.

### Sample with different logic for identical signature

For example, the [lua_setglobal](https://www.lua.org/manual/5.1/manual.html#lua_setglobal) in v5.1 defined as a macro (yes, we did, because it's also part of Lua API), but starting with [5.2](https://www.lua.org/manual/5.2/manual.html#lua_setglobal) it defined as normal c-exported-function and contains own logic.

v5.1, 5.2, 5.3:
```cpp
void lua_setglobal (lua_State *L, const char *name);
```

For similar case we simply should implement it as **virtual** method and provide another logic in newer version.

Done. But:

### return-types

However, not all so good if we have same signature with different variants of return-type. We can't override it, for example:

* [lua_pushstring](https://www.lua.org/manual/5.1/manual.html#lua_pushstring) v5.1:

```cpp
void lua_pushstring (lua_State *L, const char *s);
```

* v5.2 & 5.3:

```cpp
const char *lua_pushstring (lua_State *L, const char *s);
```

So, what to do for this case:

The latest changes provides Rt_.LuaState special type which is only a simply wrapper to original LuaState. Now we can use it to avoid problem with overriding, because LuaState is a most required arg.
And it absolutely transparent for using, i.e. it has no any differences with using API for end-user.

But, you also should know about other possible variants:

1. Replace method only in child object ('new' keyword) - but for this way, be careful, it cannot be really overridden (just replaced as `new` method). However for our case it also a correct variant with API of upper layer ! And it was before with `internalWarning` tags, but anyway, it does not guarantee the predictability or safety in future at all.
1. The most right choice - to avoid classic horizontal inheritance by all abstract FuncX objects at all. For example, the Mixin pattern and Traits should help, or similar...

```csharp
internal abstract class Func51: LuaX, ILua51
```

The Traits is most powerful variant than mixin, you can also check it, for example, in PHP lang. that's supports traits by compiler, etc. :)

