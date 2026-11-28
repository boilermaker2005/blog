类加载器的核心职责：

1. `loadClass(String name, boolean resolve)`
	- 当需要加载某个类时的入口方法。
	- 负责委派机制。
2. `findClass(String name)` 
	- 根据类的 ‘全限定类名’ 组合出搜索路径，查找相应的二进制字节流（`byte[]`），将其交给 JVM。JVM 会进行 `defineClass()` 真正创建 JVM 内部类结构。
3. 参与决定 ‘类的身份’。在 Java 中，类的唯一身份由 ‘类的全限定名 + 定义它的 ClassLoader’ 共同决定。类是由哪个类加载器加载的，类就属于哪个类加载器。

# 类加载器体系

1. Bootstrap ClassLoader
	- 负责加载 JVM 最核心的类库，如 `java.lang.String`、`java.lang.Object`、`java.lang.Class`、`java.lang.Thread`。
	- 来自 `jrt:/java.base`。
	- 该类由 JVM 内部 C/C++ 实现。

2. Platform ClassLoader

3. Application ClassLoader
	- 由 Java launcher 自动创建，其搜索范围来自启动命令 `java -cp`。该命令告知 launcher，建立应用运行环境时，让 AppClassLoader 从这些 classpath entries 中加载类和资源。
	- AppClassLoader 的搜索逻辑是：
		- `for (classpath-entry : classpath-entries) -> classpath-entry + 全限定类名`

4. Custom ClassLoader
	- 自定义类加载器必须继承 `abstract class ClassLoader`。
	- 绝大多数情况下重写 `findClass()` 就够了。比如 JDK 提供的 URLClassLoader。
	- 只有确实需要改变委派模型时，才重写 `loadClass()`。

自定义类加载器示例：

``` java
public class MyClassLoader extends ClassLoader {

    private final String classPath;

    public MyClassLoader(String classPath) {
        this.classPath = classPath;
    }

    @Override
    protected Class<?> findClass(String name) throws ClassNotFoundException {
        try {
            byte[] classBytes = loadClassBytes(name);
            return defineClass(name, classBytes, 0, classBytes.length);
        } catch (Exception e) {
            throw new ClassNotFoundException(name, e);
        }
    }

    private byte[] loadClassBytes(String className) throws Exception {
        String path = classPath + "/" + className.replace(".", "/") + ".class";
        return java.nio.file.Files.readAllBytes(java.nio.file.Paths.get(path));
    }
}
```

# 默认委派机制

该方法存在于 `abstract class ClassLoader`。

``` java
protected Class<?> loadClass(String name, boolean resolve)
        throws ClassNotFoundException {

    synchronized (getClassLoadingLock(name)) {
        // 1. 先检查这个类是否已经被加载过
        Class<?> c = findLoadedClass(name);

        if (c == null) {
            try {
                // 2. 如果有父加载器，先委派给父加载器
                if (parent != null) {
                    c = parent.loadClass(name, false);
                } else {
                    // 3. 找不到父加载器，说明父加载器是 Bootstrap
                    // 因为 Bootstrap 是 JVM 内部加载器，Java 代码无法直接找到
                    c = findBootstrapClassOrNull(name);
                }
            } catch (ClassNotFoundException e) {
                // 父加载器加载失败，子加载器再尝试
            }

            if (c == null) {
                // 4. 父加载器找不到，自己再通过 findClass 加载
                // 因此重写 findClass 不会影响双亲委派
                c = findClass(name);
            }
        }

        if (resolve) {
            // 这一步和 解析阶段 有关，符号引用解析为直接引用。
            resolveClass(c);
        }

        return c;
    }
}
```

Java 的加载器委派机制常称为 ‘双亲委派’。

为什么需要 ‘双亲委派’ ？

- 保证核心类库安全
	- 双亲委派会优先让 BootstrapClassLoader 去加载核心类。
	- 例如，如果在应用层自己定义一个 String，这个类不会替换 JDK 自带的 String。
- 避免类被重复加载
	- 每次加载类都会先向上委派，所以核心类会被顶层加载器统一加载。也就是保证父加载器能加载的类不会被子加载器重复加载。
	- 不同自定义类加载器仍然可以加载同名类，从而形成隔离，这不算重复加载。

双亲委派的关键语义是：
- 当子加载器与父加载器出现同名类，父加载器总是获得加载权力。

# TCCL

由于 AppClassLoader 的搜索范围必须在程序运行之初确定，但对于一些需要 ‘动态新增 JAR 或资源’ 的场景，框架程序运行之初无法得知所有类的来源，需要在运行时不断补充。

这时框架往往需要约定一个类来源的渠道，并持续扫描该渠道是否有新增资源。一旦出现新增资源，就创建自定义类加载器去加载。

而 TCCL 其实就是当前框架上下文对这个自定义类加载器的引用，可以理解为一种 ThreadLocal。
- `Thread.currentThread().setContextClassLoader(childLoader);`

于是框架在加载动态资源时，就不需要传类加载器这个参数了。

详见：[[Java ServiceLoader]]

有一个常见误区是说 TCCL 打破了双亲委派，但实际上这并不是一个层级的定义，它们之间不存在 ‘打破’ 关系。双亲委派指的是 `ClassLoader#loadClass(String name, boolean resolve)` 中的逻辑，重写该方法才称之为 ‘打破双亲委派’。而 TCCL 简单理解就是 ‘自定义类加载器’，而 ‘自定义类加载器’ 不一定而且多数情况下往往不重写 `loadClass()`。

# 打破双亲委派

一个典型的需要打破双亲委派的场景是 ‘依赖版本隔离’。

假设 ‘框架’ 和 ‘插件’ 分别依赖 `jackson-databind-2.15.jar` 和 `jackson-databind-2.18.jar`，并且插件用到了 2.18 版本中 ObjectMapper 的新增方法。

如果使用标准 parent-first 委派原则，框架使用 ‘插件类加载器’ 加载 ObjectMapper 时，会被委托给 ‘框架类加载器’，框架类加载器在它的搜索路径下找到 ObjectMapper 后会直接返回。

但框架加载的 ObjectMapper 中没有新增方法，结果是在运行时出现 `NoSuchMethodError`。

这里问题的关键在于，parent-first 是一种避免同一类型多次加载的算法，而此处我们恰恰希望同一类型被多次加载。

因此此处需要改变委派逻辑为 child-first。child-first 为插件获得真正独立的类命名空间。

实际上，真正的插件系统对于 parent-first 和 child-first 也并不是简单二选一，而是结合使用，对不同包采用不同委派策略。

但原则上是，公共依赖 parent-first，私有依赖 child-first。



