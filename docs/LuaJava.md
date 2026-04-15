# LuaJava Shim

LuaJava Shim 兼容层旨在让所有 LuaJava 分支行为一致。

## luajava.bindClass

类似 `Class.forName(className)`, 查找类名对应的 `Class` 对象。  
例如 `luajava.bindClass("java.lang.String")` 返回 `String.class`。

```lua
local String = luajava.bindClass("java.lang.String")
print(String) -- class java.lang.String
```

可以使用 `void`, `boolean`, `char`, `byte`, `short`, `int`, `long`, `float`, `double` 来获取原始类型

```lua
local int = luajava.bindClass("int")
print(int) -- class int
```
