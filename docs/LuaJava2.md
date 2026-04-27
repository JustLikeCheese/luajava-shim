# LuaJava 2.0 API 草案

本文档定义一个面向未来的 LuaJava API，目标是：

1. 可预测：减少隐式行为和歧义。
2. 可调试：错误信息明确、可定位。
3. 可扩展：核心稳定，增强能力可渐进加入。
4. 可兼容：可通过适配层平滑承接历史 API。

## 设计原则

1. 显式优先  
字段、方法、转换、重载选择都优先使用显式 API。

2. 单一主名  
同一能力只定义一个主函数名。历史别名放兼容层，不进入核心规范。

3. 失败可解释  
调用失败时，错误里至少包含：目标类型、成员名、实参数量、候选签名摘要。

4. 强类型边界  
重载冲突场景允许手工 `cast` / `overload`，避免“猜错但不报错”。

## 顶层命名空间

统一使用 `java` 作为入口：

```lua
local java = require("java")
```

## L1: 核心 API（必须实现）

### 1) `java.class(name) -> Class`

绑定 Java 类。支持 primitive 与数组语法。

```lua
local String = java.class("java.lang.String")
local int = java.class("int")
local StrArr = java.class("java.lang.String[]")
```

约束：

1. 未找到类时抛错：`ClassNotFound`。
2. primitive 名称大小写固定（`int`、`double` 等）。

### 2) `java.new(clazzOrName, ...args) -> object`

创建实例，支持自动构造器重载匹配。

```lua
local ArrayList = java.class("java.util.ArrayList")
local list = java.new(ArrayList, 16)
```

约束：

1. `clazzOrName` 可传 `Class` 或类名字符串。
2. 无匹配构造器时抛 `NoSuchConstructor`，并给出候选签名。

### 3) `java.call(target, methodName, ...args) -> any`

显式调用方法，支持实例和静态调用。

```lua
local Math = java.class("java.lang.Math")
local x = java.call(Math, "max", 10, 20)   -- 静态方法
local s = java.new("java.lang.String", "abc")
local n = java.call(s, "length")           -- 实例方法
```

约束：

1. `target` 可是对象或 `Class`。
2. 重载冲突建议搭配 `java.cast` 或 `java.overload`。

### 4) `java.get(target, fieldName) -> any`
### 5) `java.set(target, fieldName, value) -> nil`

显式字段读写。

```lua
local Build = java.class("android.os.Build")
local model = java.get(Build, "MODEL")
```

约束：

1. `final` 字段写入时抛 `FieldNotWritable`。
2. 字段不存在时抛 `NoSuchField`。

### 6) `java.is(value, typeOrName) -> boolean`

类型判断（`instanceof`）。

```lua
if java.is(obj, "java.util.List") then
  print("is list")
end
```

### 7) `java.cast(value, typeOrName) -> any`

显式类型转换，主要用于重载消歧。

```lua
local long = java.class("long")
java.call(foo, "setId", java.cast(1, long))
```

### 8) `java.array(typeOrName, sizeOrTable[, dim2...]) -> array`

统一数组创建与转换。

```lua
local a1 = java.array("int", 3)                 -- new int[3]
local a2 = java.array("java.lang.String", {"a","b"})
local a3 = java.array("int", 2, 3)              -- new int[2][3]
```

约束：

1. 索引规范遵循宿主实现（建议明确为 0-based）。
2. 传 table 时进行元素类型校验。

### 9) `java.map(tbl[, keyType[, valueType]]) -> java.util.Map`

Lua table 转 Java Map。

```lua
local m = java.map({a = 1, b = 2}, "java.lang.String", "int")
```

### 10) `java.proxy(interfaceOrName, impl) -> object`

创建动态代理。`impl` 可是 table 或 function（单抽象方法接口）。

```lua
local Runnable = java.class("java.lang.Runnable")
local r = java.proxy(Runnable, function()
  print("run")
end)
```

### 11) `java.unwrap(proxy) -> table|function`

获取代理背后的 Lua handler。

## L2: 工程增强 API（建议实现）

### 1) `java.method(targetOrClass, methodName[, ...paramTypes]) -> MethodHandle`

缓存/复用 method handle，减少热路径反射损耗。

```lua
local add = java.method("java.util.ArrayList", "add", "java.lang.Object")
java.call(add, list, "hello")
```

### 2) `java.overload(targetOrClass, methodName, signature) -> MethodHandle`

手动选重载，避免歧义。

```lua
local f = java.overload(Math, "max", "(int,int)")
local r = java.call(f, nil, 1, 2)
```

### 3) `java.import(pathOrClass[, opts]) -> table|Class`

导入便捷层（可选能力）。

```lua
local util = java.import("java.util.*")
local list = java.new(util.ArrayList)
```

### 4) `java.try(fn) -> ok, resultOrErr`

桥接 Java/Lua 异常，简化业务侧防御式编程。

```lua
local ok, ret = java.try(function()
  return java.call(obj, "dangerousOp")
end)
```

### 5) `java.toLua(value[, opts]) -> luaValue`

Java -> Lua 转换策略（浅拷贝/深拷贝可配置）。

### 6) `java.list(tbl[, elementType]) -> java.util.List`

Lua array-table 转 Java `List`，用于替代“把数组塞进 Map”的非直觉写法。

### 7) `java.setOf(tbl[, elementType]) -> java.util.Set`

Lua table 转 Java `Set`，用于去重语义。

### 8) `java.bytes(strOrTable) -> byte[]`

二进制桥接能力，覆盖编码、IO、网络常见场景。

### 9) `java.buffer(sizeOrBytes) -> java.nio.ByteBuffer`

提供 NIO 兼容缓冲区，便于与 Java 库零拷贝对接。

### 10) `java.enum(enumType, nameOrOrdinal) -> Enum`

统一处理 Java 枚举，避免手写 `Enum.valueOf`。

### 11) `java.optional(value) -> java.util.Optional`

可选值桥接，减少空值分支样板代码。

### 12) `java.annotation(target, annotationType) -> table|nil`

读取注解并转换为 Lua table，便于反射驱动框架。

### 13) `java.signature(methodOrCtor) -> string`

返回标准签名字符串（如 `(int,java.lang.String):void`），用于日志与重载调试。

### 14) `java.members(clazz[, opts]) -> table`

列出字段/方法/构造器元信息，支持过滤（public/static/inherited）。

### 15) `java.thread(fn[, opts]) -> ThreadHandle`

创建并管理后台线程任务，作为 `java.async` 的稳定前置能力。

### 16) `java.schedule(delayMs, fn[, opts]) -> TaskHandle`

调度执行与取消控制（移动端场景非常常见）。

### 17) `java.sync(lockObj, fn) -> any`

同步执行块，显式进入 monitor，降低并发共享对象的踩坑率。

### 18) `java.close(obj) -> nil`

若对象实现 `AutoCloseable/Closeable`，执行安全关闭。

### 19) `java.using(resource, fn) -> any`

Lua 侧 `try-with-resources` 风格封装，自动调用 `java.close`。

### 20) `java.requireClass(name[, minApi]) -> Class`

带能力探测的类绑定。用于 Android 版本分叉能力降级。

### 21) `java.version() -> table`

返回 runtime 信息（VM 名称、版本、API level、厂商等）用于诊断。

### 22) `java.trace([enabled]) -> boolean`

开启/关闭调用跟踪，记录方法分发和转换决策，便于线上问题排查。

## L3: 实验 API（默认关闭）

1. `java.async(...)`
2. `java.reflect(...)`
3. `java.gc(...)`

这类功能风险和复杂度都高，建议以 feature flag 发布。

## 错误模型（建议）

所有错误抛 Lua error，消息采用统一前缀：`LuaJavaError:<Code>: <Message>`。

推荐错误码：

1. `ClassNotFound`
2. `NoSuchMethod`
3. `NoSuchConstructor`
4. `NoSuchField`
5. `FieldNotWritable`
6. `TypeMismatch`
7. `OverloadAmbiguous`
8. `ProxyError`
9. `IllegalState`
10. `UnsupportedFeature`
11. `ThreadViolation`
12. `ResourceClosed`

示例：

```text
LuaJavaError:NoSuchMethod: java.util.ArrayList.add(java.lang.Integer,java.lang.Object) not found
Candidates:
  add(java.lang.Object)
  add(int,java.lang.Object)
```

## 性能与缓存建议

1. 类缓存：`className -> Class`。
2. 成员缓存：`(class, name, signature) -> handle`。
3. 失败缓存（可选）：高频错误签名短期缓存，减少重复反射扫描。
4. 转换策略缓存：`(luaType,targetType) -> converter`，降低重复装箱/拆箱成本。
5. 调用热点统计：记录 topN 方法签名，辅助预热 `method/overload` 缓存。

## 兼容层策略

兼容旧 API，但标记为 legacy，统一转发到新 API：

1. `luajava.bindClass` -> `java.class`
2. `luajava.new/newInstance` -> `java.new`
3. `luajava.instanceof` -> `java.is`
4. `luajava.toJavaObject` -> `java.cast` 或 `java.object`（如后续定义）
5. `luajava.toJavaArray` -> `java.array`
6. `luajava.toJavaMap` -> `java.map`
7. `luajava.createProxy` -> `java.proxy`
8. `luajava.unwrap` -> `java.unwrap`

注意：

1. 历史别名（`toObject` / `toArray` / `toMap` / `asString`）仅兼容，不进入 2.0 主规范。
2. 兼容函数建议输出一次性 deprecation 提示（可配置关闭）。

## 最小落地顺序（实现优先级）

1. `class/new/call/get/set/is/cast`
2. `array/map/proxy/unwrap`
3. `method/overload/try`
4. `list/setOf/enum/signature/members`
5. `bytes/buffer/optional/import/toLua`
6. `thread/schedule/sync/using/trace`
7. 实验 API

## 验收基线（测试建议）

1. 构造器重载分发（含 varargs）。
2. 方法重载分发 + `cast` 消歧。
3. 字段读写（static/instance/final）。
4. 数组（一维/多维、读写、越界）。
5. map 转换（key/value 类型约束）。
6. proxy + unwrap。
7. 错误消息包含候选签名。
8. 缓存命中正确性（热调用场景）。

## 非目标（当前阶段不做）

1. 自动魔法导入所有包。
2. 全自动深层对象图双向同步。
3. 未约束的隐式数值窄化/拓宽。
