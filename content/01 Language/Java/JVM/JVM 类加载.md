JVM 对具体什么时候加载一个类给予实现很大的自由，它可以真正用到时懒加载，也可以提前加载。

# 加载 Loading

该阶段主要做三件事：

- 根据类的全限定名，通过 [[JVM 类加载器]] 获取定义该类的二进制字节流。这个字节流通常来自 `.class` 文件，也可能来自 jar 包、网络、动态代理生成。

- `.class` 文件是磁盘上格式化的二进制文件，JVM 会将其转换为方法区中的运行时数据结构（[[JVM 内存区域#方法区]]）。对于 HotSpot，JDK 8 之后这些类元数据主要存放在 Metaspace 中。

- 加载阶段还会在堆中生成一个代表该类的 `java.lang.Class` 对象，作为 Java 程序访问该类元数据的入口。

该阶段创建了 Klass / Class mirror，但并不意味着 JVM 已经信任它们。下一步，验证器要对它们做完整的语义和字节码验证。即使已经分配了 InstanceKlass、Method、常量池乃至 `java.lang.Class` mirror，它们此时也只是 JVM 内部建立起来的 ‘类表示’，并不意味着该类已经处于可以安全执行的状态。

# 链接 Linking

## 验证 Verification

Linking 阶段的第一步，目的是确保 Class 文件的字节流中包含的信息符合 ‘Java 虚拟机规范’ 的全部约束要求，保证其不会危害虚拟机自身的安全。因为 JVM 面向的是字节码，而不是 Java 源码。JVM 不能无条件相信这份字节码，因为 `.class` 完全可以不是 `javac` 编译出来的，也可能被手工修改、字节码增强工具生成，甚至被恶意构造。

因此 JVM 需要进行验证。

这包括四类检查：
- Class 文件格式验证（该检查实际上发生于加载阶段）
- 元数据验证
- 字节码验证
- 符号引用验证

## 准备 Preparation

对 ‘类变量’（static）进行内存分配。

静态变量的实际值存储在堆中其 Class 对象关联的一块内存区域中（[[JVM 内存区域#字段的存放位置]]），因此该阶段就需要在堆中进行内存分配并设置零值（0、false、null）。

即使我们在代码中初始化了这些类变量，该阶段也不会进行任何赋值操作，因为此时 JVM 还没有开始真正执行字节码。除非该变量是编译期可知的 static final，那么会直接在该阶段为其赋值。但要注意，并不是所有 static final 都是编译期常量，如：

``` java
public static final Integer A = 10;
public static final int B = new Random().nextInt();
public static final String C = new String("hello");
public static final Object D = new Object();
```

这些就都不是编译期常量。

## 解析 Resolution

JVM 把原来基于名字、描述符的引用，解析成可以直接定位目标的引用形式。也就是将常量池内的符号引用替换为直接引用。

本质上，解析就是把某个常量池里的某个符号引用绑定到具体的运行时实体。

- *符号引用：以字面量描述所引用的目标，比如常量池里可能记录：类 com/example/User；方法名 getName。*
- *直接引用：指向目标的指针、相对偏移量或句柄。前提是目标存在，也就是 Class/Klass 存在*

JVM 会采用 lazy resolution。当某条字节码真正需要某个符号引用时，才解析这个特定符号引用，必要时加载对应的类。

JVM 规范明确规定，在解析类 D 的某个类符号引用 C 时，如果触发 C 类型的加载，使用加载 D 的 class loader 去加载 C。

例如：

``` java
class OrderService { // ChildLoader 定义
    private Framework framework; // ParentLoader 定义
    
    public static void getContext() {
        Framework f = new Framework();
    }
}
```

当执行 `OrderService.getContext()`：

1. 执行 new 指令。该指令引用 OrderService 运行时常量池中的 `com/framework/Framework` 符号引用。

2. 如果该符号引用尚未解析，则解析符号引用，由 ChildLoader 发起对 Framework 的加载。loadClass 方法中，首先检查该类型是否已经加载（[[JVM 类加载器#默认委派机制]]）。如已加载，直接复用；如未加载，委托 ParentLoader 完成加载流程。

3. Framework 符号引用解析为直接引用。

4. new 构成对 Framework 的 ‘主动引用’，如 Framework 未完成初始化，则完成初始化。
5. 进入 [[JVM 对象的创建]]。

# 初始化 Initialization

当且仅当类被 ‘主动引用’，才可能进入该阶段。

对于哪些情况属于主动引用，JVM 做了严格的定义，主要包括：

- `new User();`
	- [[JVM 对象的创建]]
- `User.foo();`
	- 调用类的静态方法
- `User.value;`
	- 访问类的静态属性（编译期常量除外，因为编译期常量可能已经被内联到调用方的常量池）
- `Class.forName("com.xxx.User");`
	- 反射导致类初始化
- 初始化一个类但其父类还未初始化
- JVM 启动时初始化包含 `main()` 的启动类

反例：
- 创建 A 类的数组，不会触发 A 类初始化。因为这里主动使用的是数组类而不是 A 类，A 类是被引用的。

到该阶段，JVM 才真正开始执行字节码，也就是执行 `<clinit>()`。

注意，该方法并不是构造器（`<init>()`）。该方法是编译器自动收集类中所有类变量的赋值动作，以及静态语句块中的语句，合并后按源码顺序执行。如果一个类没有静态变量赋值语句，也没有静态代码块，编译器可以不生成 `<clinit>()`。
