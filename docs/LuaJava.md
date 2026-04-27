# LuaJava Shim

LuaJava Shim 兼容层用于统一不同 LuaJava 分支的行为，降低跨实现迁移成本。

## luajava.class(className)

类似 `Class.forName(className)`，根据类名查找对应的 `Class` 对象。  

```lua
local String = luajava.class("java.lang.String")
print(String) -- class java.lang.String
```

## luajava.is(obj, class)

判断 `obj` 是否为 `class` 类型，返回 `true` 或 `false`。

```lua
local String = luajava.class("java.lang.String")
local jvm_string = String("hello")
if luajava.is(jvm_string, String) then
  print("text is a String")
end
```

## luajava.cast(object, class)

将 Lua 值转换为 Java 对象。可选参数 `class` 用于指定目标类型，默认为 `Object`。

```lua
local Integet = luajava.class("java.lang.Integer")
local Float = luajava.class("java.lang.Float")

local number = 42
local intValue = luajava.cast(number, Integer)
local floatValue = luajava.cast(number, Float)

print(intValue.getClass()) -- class java.lang.Integer
print(floatValue.getClass()) -- class java.lang.Float
```

## luajava.asString(string, obj)

将 Java 对象转换为 Lua 字符串（底层调用对象的 `toString()`）。

```lua
local Button = luajava.class("android.widget.Button")
print(luajava.asString(Button)) -- class android.widget.Button
```

## luajava.asTable(obj)

将 Java 对象转换为 Lua 表。

```lua
local String = luajava.class("java.lang.String")
local int = luajava.int

local luaMap = {
  ["user1"] = 20,
  ["user2"] = 20,
  ["user3"] = 50,
  ["user4"] = 100
}

local javaMap = luajava.map(luaMap, String, int)
local map = luajava.asTable(javaMap)
print(map["user1"]) -- 20
```

## luajava.createArray(clazz, dim1 [, dim2, ...])

创建 Java 数组对象，类似 `new clazz[dim1][dim2]...`。

> 注意：在 NexLuaJava 中，Java 数组使用 0 作为起始索引，并支持 `ipairs`、`pairs` 遍历。

```lua
local String = luajava.class("java.lang.String")
local myArray = luajava.createArray(String, 10)
local length = #myArray

for i = 0, length - 1 do
  myArray[i] = "Hello"
end

for key, value in pairs(myArray) do
  print(key, value)
end

for key, value in ipairs(myArray) do
  print(key, value)
end
```

## luajava.createProxy(clazz, handler)

创建 Java 代理对象，类似 `Proxy.newProxyInstance(clazz.getClassLoader(), new Class[]{clazz}, handler)`。

```lua
local Runnable = luajava.bindClass("java.lang.Runnable")

-- 使用 table 作为 handler
local luaRunnable1 = luajava.createProxy(Runnable, {
  run = function()
    print("Run!")
  end
})
luaRunnable1.run()

-- 也可以使用 function 作为 handler
local luaRunnable2 = luajava.createProxy(Runnable, function()
  print("Here we go!")
end)
luaRunnable2.run()
```

## luajava.unwrap(obj)

返回 `LuaProxy` 代理对应的 Lua table 或 function。

```lua
local Runnable = luajava.bindClass("java.lang.Runnable")

local proxy1 = luajava.createProxy(Runnable, {
  run = function()
    print("Run!")
  end
})
local raw1 = luajava.unwrap(proxy1)
print(type(raw1)) -- table

local proxy2 = luajava.createProxy(Runnable, function()
  print("Here we go!")
end)
local raw2 = luajava.unwrap(proxy2)
print(type(raw2)) -- function
```

# NexLuaJava 语法

## 创建 Java 对象

```lua
-- 获取类
local MyClass = luajava.bindClass("com.test.MyClass")
local myObj = MyClass(1) -- 传入数字 1 作为构造参数
```

## 静态/实例字段读写

```lua
-- 获取类
local MyClass = luajava.bindClass("com.test.MyClass")

-- 静态字段
MyClass.STATIC_FIELD = 1
print(MyClass.STATIC_FIELD)

-- 实例字段
local myObj = MyClass(1)
myObj.myField = 1
```

## 静态/实例方法调用

```lua
-- 获取类
local MyClass = luajava.bindClass("com.test.MyClass")

-- 静态方法
print(MyClass.staticMethod) -- function: 0xb8a05340
MyClass.staticMethod(1)

-- 实例方法
local myObj = MyClass(1)
myObj.myMethod(1)
```

## get/set 属性访问语法糖

调用 Java 方法时，如果方法符合 `getXxx` / `setXxx` 形式，可省略 `get` / `set`，且不区分首字母大小写。  
`set` 还支持省略末尾的 `Listener`。

```lua
-- 创建 EditText
local EditText = luajava.bindClass("android.widget.EditText")
local editText = EditText(activity)

-- 传统写法
editText.setText("Hello, Sun!")
print(editText.getText())
print(editText.isEnabled())

-- get/set 语法糖
editText.Text = "Hello, Moon!"
print(editText.Text)

-- 忽略首字母大小写
editText.text = "Hello, World!"
print(editText.text)
```

## 数组操作

```lua
-- 创建数组
-- 创建大小为 3 的 int 类型数组，相当于 new int[3]
local int = luajava.bindClass("int")
local myArray1 = int[3]

-- 创建 int 类型数组，初始值为 1, 2, 3，相当于 new int[]{1, 2, 3}
local myArray2 = int{1, 2, 3}

-- 创建 int 类型二维数组，相当于 new int[][]{{1, 2, 3}, {10}, {20}}
local myArray3 = int{{1, 2, 3}, {10}, {20}}

-- 也可以省去部分花括号
local myArray4 = int{{1, 2, 3}, 10, 20}

-- 获取数组长度
print(#myArray1)
print(myArray1.length)

-- 数组读写（Java 数组在 Lua 中保持 0 起始）
print(myArray1[0])
myArray1[0] = 10

-- 二维数组读写
print(myArray3[0][1])
myArray3[0][1] = 10

-- 支持 ipairs / pairs 遍历
for i, v in ipairs(myArray1) do
  print(i, v)
end
```
