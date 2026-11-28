若不使用 Java 泛型，尝试编译以下代码：

``` java
public class Main {
    public static void main(String[] args) {
        List list = new ArrayList();
        list.add(100L);
        list.add("100");

        String str = (String) list.get(0);
    }
}
```

``` text
boilermaker@macpro demo % javac Main.java 
注: Main.java使用了未经检查或不安全的操作。
注: 有关详细信息, 请使用 -Xlint:unchecked 重新编译。
```

结果是可以通过编译，得到 `Main.class` 文件（产生警告）。

执行 Main：

``` text
boilermaker@macpro demo % java Main      
Exception in thread "main" java.lang.ClassCastException: class java.lang.Long cannot be cast to class java.lang.String (java.lang.Long and java.lang.String are in module java.base of loader 'bootstrap')
	at Main.main(Main.java:9)
```

运行时报错，因为 Long 不能转换为 String。编译期无法保证 List 内部元素的类型安全，因此错误潜伏到运行时。

Java 泛型诞生之前，所有集合元素取出来都是 Object，开发者负责手动 cast。如果有人误放入了其他类型，编译器完全不会阻止。

Java 5 引入泛型后，本质上是将 ‘程序员约定’ 转换为 ‘编译器强制’。因此可以说，Java 泛型就是服务于编译期类型安全。

例如：

``` java
public class Main {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>();
        list.add(100);
    }
}
```

``` text
boilermaker@macpro demo % javac Main.java
Main.java:6: 错误: 不兼容的类型: int无法转换为String
        list.add(100);
                 ^
```

引入泛型后，这样的代码无法通过编译检查。

# 类型擦除

类型擦除是 Java 泛型的实现方式。

例如：

``` java
class Box<T> {
    private T value;

    public void set(T value) {
        this.value = value;
    }

    public T get() {
        return value;
    }
}
```

擦除后在概念上接近：

``` java
class Box {
    private Object value;

    public void set(Object value) {
        this.value = value;
    }

    public Object get() {
        return value;
    }
}
```

运行时，泛型类型参数已经不存在了。

如果泛型有上界，擦除后变成上界：

``` java
class Box<T extends Number> { // 擦除前
    T value;
}

class Box { // 擦除后
    Number value;
}
```

因此在 Java 中 `Box<String>` 和 `Box<Integer>` 是一个类，JVM 在运行时不知道二者的区别。

这会带来一些限制：
- 不能 `new T();`
- 不能 `if (obj instanceof T) {}`
- 不能 `new List<String>[10]` 或 `new T[]`
	- 因为数组类型必须在运行时可知，只能 `new ArrayList[n]`。
- 不能 `List<int>`
	- 因为 int 不能擦成 Object，这里只能写 Integer，而拆装箱会带来额外开销。

# 与 C++ Template 的对比

C++ 在泛型的实现上与 Java 完全不同，C++ 真正针对不同类型生成不同代码。

例如：

```C++
template<typename T>
T create() {
    return T();
}

create<int>()
create<MyClass>()
```

编译器会分别生成 int 版本 和 MyClass 版本。

从这个角度来收，C++ Template 的能力的确比 Java Generic 更强，但这两种实现方式其实没有优劣之分，只是它们要解决的问题不同：
- Java 泛型旨在保持 JVM 兼容性的前提下，引入编译期类型安全。
- C++ Template 旨在为不同类型生成高性能专用代码。

# 运行时获取泛型信息

Java 泛型是擦除实现，实际意思就是 JVM descriptor 眼中不存在泛型这一概念，但这并不意味着泛型信息在任何地方都不存在。实际上，编译器会把泛型声明信息放进 class 文件的 Signature 属性中。

因此，泛型信息存在于 class 文件元数据层，以及方法区。Java 代码可以利用反射获取泛型信息。

[[Java Reflection#Type]]



