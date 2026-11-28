`.java` 文件经编译后生成 `.class` 文件，[[JVM 类加载器]] 在适当的时候把它加载进 JVM。JVM 据此生成自己的内部运行时类型结构，这些运行时结构保存在方法区（[[JVM 内存区域]]），另外还会放相应的 `java.lang.Class` 实例在堆上。

`.class` 中本身包含着一切类型信息，JVM `InstanceKlass` 将其结构化地保存，Reflection API 本质上就是把这些 JVM 内部运行时类型元数据，通过 `java.lang.Class` 暴露给 Java 程序，从而达到对 JVM 的间接访问。

简单来说，ClassLoader 负责把类型带入 JVM，Reflection 负责观察和操作已经存在于 JVM 中的类型。

# Class

首先一个容易被忽略的点是，`java.lang.Class` 本身也是 `java.lang.Object` 的子类。

关系例如（<~ 表示 extends；<- 表示 instanceof）：
- `java.lang.Object` <~ `java.lang.Class` <- `User.class`
- `java.lang.Object` <~ `User` <- `new User()`

这里最大的区别是，我们不能在代码中 `new Class<User>`，因为 Class 的实例化由 JVM 在类加载的加载阶段完成。

另外，Class 不单单是 ‘类的表示’，还有诸如 `String.class`、`int.class`、`void.class`、`String[].class`、`int[][].class`。

## 获得 Class 实例

编译期已知类型：
- `Class<User> clazz = User.class;`
- `Class<?> clazz = user.getClass();`

编译期未知类型：
- `Class<?> clazz = Class.forName("com.example.User");`
	- 该操作会触发类的初始化。
	- 如果不希望初始化，使用 `Class.forName("Foo", false);`
- `Class<?> clazz = classLoader.loadClass("com.example.User");`

后者是 SPI、插件系统能够动态扩展的基础。

# Type

[[Java Reflection Type]]

# Proxy

[[Java JDK Proxy]]

# 应用

反射在真正意义上赋予了程序分析未知类的能力。

例如一个简单程序打印器：

``` java
public static void printObject(Object obj)
        throws IllegalAccessException {

    Class<?> clazz = obj.getClass();

    for (Field field : clazz.getDeclaredFields()) {

        field.setAccessible(true);

        System.out.println(
            field.getName()
            + " = "
            + field.get(obj)
        );
    }
}
```

它不需要提前知道任何具体类，只需要 Object。这就是反射最本质的价值，对未知类型编写通用框架程序。如 Spring、Jackson、JUnit、ORM 框架、RPC 框架等都会大量利用反射。

但普通业务系统往往不会过多接触反射。

# 代价

反射的代价常包括三类：

- 调用成本比直接调用高。
	- JIT 对直接调用有更多的优化策略。
	- 反射究竟会造成多大的性能影响，要结合实际。比如最常被调用的 Method，创建 Method 对象是一个主要性能影响点。所以缓存 Method、使用 [[Java MethodHandle]] 这些就相对重要。

- 失去编译器类型检查，导致类型安全问题隐藏到运行时。

- 破坏重构安全性。重构反射代码时，IDE 更难可靠跟踪其影响。