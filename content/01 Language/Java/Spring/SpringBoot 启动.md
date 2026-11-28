JVM 看到 `META-INF/MANIFEST.MF` 中的：
- `Main-Class: org.springframework.boot.loader.launch.JarLauncher`

首先加载 JarLauncher。

AppClassLoader 的 classpath-root 只有外层 fat jar 的根路径，与 JarLauncher 的路径组合：
- `app.jar/org/springframework/boot/loader/...`

该路径可以查询到，JarLauncher 由 AppClassLoader 加载。

启动 `JarLauncher.main(args)`。

JarLauncher 是 Spring Boot 打包时专门放在 fat jar 外层的启动基础设施，它分析：
- `BOOT-INF/classes/`
- `BOOT-INF/lib/*.jar`

然后构造 Spring Boot 自己的 LaunchedClassLoader。因此 LaunchedClassLoader 本质上是一类 ‘Custom ClassLoader’。

简单来说，Spring Boot 应用的 LaunchedClassLoader 代替了普通 Java 应用中 AppClassLoader 的角色。

下一步，LaunchedClassLoader 会被设置为 main Thread 的 TCCL。

LaunchedClassLoader 首先加载 `Start-Class: cn.bugstack.xfg.dev.tech.Application`。

然后反射调用 `MyApplication.main(args)`，业务程序真正启动。

来到：

``` java
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(MyApplication.class, args);
    }
}
```

JVM 执行 `SpringApplication.run(...)`，首先解析符号引用：
- `org.springframework.boot.SpringApplication`

使用引用者 Application 的 defining loader 去解析：
- `LaunchedClassLoader#loadClass("org.springframework.boot.SpringApplication")`

委派失败，查自己的路径 `BOOT-INF/lib/spring-boot-x.x.x.jar`，找到 `SpringApplication.class`。

这一点上，很多人想象成：
- Spring 框架 → 父 ClassLoader
- 业务代码 → 子 ClassLoader

但其实这里并不是这种关系。

`SpringApplication.run()` 开始执行，进入 Spring Framework：[[Spring Bean 生命周期]]

