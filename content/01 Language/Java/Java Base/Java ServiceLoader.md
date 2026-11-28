首先需要明确，SPI ≠ 热插拔插件系统。 SPI 是一种思想：框架只依赖接口，运行时发现实现。而热插拔插件系统意味着：框架只依赖接口，运行时发现实现，并且运行时可以动态新增实现。

> **基于 ServiceLoader 实现一个最基础的插件系统**

首先需要两个 projects，定义 framework 为插件加载者，plugin 为插件提供者。

framework 提供一个支付 SPI 接口：

``` java
package com.example;

/* 框架定义 SPI */
public interface PaymentProvider {
    void pay();
}
```

以及 main 方法：

``` java
package com.example;

import java.net.URL;
import java.net.URLClassLoader;
import java.nio.file.Path;
import java.util.ServiceLoader;

public class Main {
    public static void main(String[] args) throws Exception {
	    // 这里简化实现，因此将路径写死。如果希望达到真正的热插拔，那么至少需要
	    // 额外实现一个 WatchService / 定时扫描，实时发现新 JAR，再进入当前
	    // 流程。
        URL pluginJar = Path.of("plugin/alipay-plugin.jar")
                .toUri()
                .toURL();

        ClassLoader parent = PaymentProvider.class.getClassLoader();

		// 创建一个用于加载插件的 class loader
        URLClassLoader childLoader = new URLClassLoader(
                new URL[] { pluginJar },
                parent);

        System.out.println("Parent loader: " + parent);
        System.out.println("Child loader: " + childLoader);

		// 将其设为 TCCL
        Thread.currentThread().setContextClassLoader(childLoader);

        System.out.println("TCCL: " + 
		        Thread.currentThread().getContextClassLoader());

		// load 会取出 TCCL 来加载 PaymentProvider 的实现
        ServiceLoader<PaymentProvider> loader = 
		        ServiceLoader.load(PaymentProvider.class);
        for (PaymentProvider provider : loader) {
            System.out.println("Provider: " + provider.getClass());
            System.out.println("Provider loader: " + 
		            provider.getClass().getClassLoader());

            provider.pay();
        }
    }
}
```

注意这里有两个发现层级：
- URLClassLoader 发现 JAR。
- ServiceLoader 发现 JAR 中的 SPI Provider。

plugin 提供支付实现：

``` java
package com.plugin;

/* 插件提供实现 */
public class AliPayProvider implements PaymentProvider {
    @Override
    public void pay() {
        System.out.println("AliPay");
    }
}
```

此时的问题是，PaymentProvider 接口存在于框架，不存在于插件，但 AliPayProvider 在编译时需要这个接口。

于是，框架需要单独提供一个 SPI API 包：
- `javac -d out src/com/example/PaymentProvider.java`（`-d out` 表示把编译产生的 `.class` 按照 package 结构放到 out 下）
- `jar -cf payment-spi-api.jar -C out .`（`-C out .` 表示将 out 目录作为打 JAR 的根目录）

查看 JAR 结构（`jar tf payment-spi-api.jar | tree --fromfile`）：

```
├── META-INF
│   └── MANIFEST.MF
└── com
    └── example
        └── PaymentProvider.class
```

插件拿到这个 SPI API JAR 包后，就可以在实现类中 `import com.example.PaymentProvider`。

然后编译插件，必须把 `payment-spi-api.jar` 放进编译 classpath：
- `javac -cp payment-spi-api.jar -d out src/com/plugin/AliPayProvider.java`（`javac -cp` 用于编译期类型查找）

这样，编译器才能解析 PaymentProvider，正常生成 `AliPayProvider.class`。`AliPayProvider.class` 内部保存了对 `com/example/PaymentProvider` 的符号引用。

---

现在已经有了 `AliPayProvider.class`，将来要将其打成 JAR 交给框架。还有很重要的一点，需要为插件类加载器明确提供实现类的全限定名：
- `childLoader.loadClass("com.plugin.AliPayProvider")`

这一点需要插件显式声明给框架。

ServiceLoader 约定，实现提供者要将待加载的目标实现声明在 `META-INF/services` 目录下，文件名为接口全限定类名，文件内容为实现全限定类名：
- `META-INF/services/com.example.PaymentProvider`
- 内容：`com.plugin.AliPayProvider`

该目录置于 out 目录下，因为要交予框架。

下一步把插件打成 JAR：
- `jar -cf alipay-plugin.jar -C out .`

结构：

```
├── META-INF
│   ├── MANIFEST.MF
│   └── services
│       └── com.example.PaymentProvider
└── com
    └── plugin
        └── AliPayProvider.class
```

最后将插件 JAR 通过某种渠道交给框架。

---

编译 Main：
- `javac -cp payment-spi-api.jar -d out src/com/example/Main.java`

执行 main（`java -cp` 声明运行时依赖）：
- `java -cp "out:payment-spi-api.jar" com.example.Main`

打印结果：

```
Parent loader: jdk.internal.loader.ClassLoaders$AppClassLoader@42110406
Child loader: java.net.URLClassLoader@73d16e93
TCCL: java.net.URLClassLoader@73d16e93
Provider: class com.plugin.AliPayProvider
Provider loader: java.net.URLClassLoader@73d16e93
AliPay
```

可以额外进行一项实验，执行时将插件 JAR 也加入 classpath：
- `java -cp "out:payment-spi-api.jar:plugin/alipay-plugin.jar" com.example.Main`

如果这样执行，`plugin/alipay-plugin.jar` 就进入了 AppClassLoader 的搜索路径，当 URLClassLoader 尝试加载 `com.plugin.AliPayProvider` 的时候，其委托尝试会成功。

因此最终会打印：
- `Provider loader: jdk.internal.loader.ClassLoaders$AppClassLoader@42110406`
