`.java` 源代码 → 编译成 `.class` → 打包成 `.jar` → 运行/发布

# JAR

JAR 全称 Java Archive，是一种 ZIP 格式的压缩包，是 Java 世界里用来分发一批 `.class`、资源文件和元数据的标准压缩包。简单来说就是 class 文件的发现源。

例如：

``` text
├── META-INF  
│   ├── MANIFEST.MF  
│   ├── maven  
│   │   └── cn.bugstack  
│   │       └── xfg-dev-tech-app  
│   │           ├── pom.properties  
│   │           └── pom.xml  
│   └── spring-configuration-metadata.json  
├── application-dev.yml  
├── application-prod.yml  
├── application-test.yml  
├── application.yml  
├── cn  
│   └── bugstack  
│       └── xfg  
│           └── dev  
│               └── tech  
│                   ├── Application.class  
│                   └── config  
│                       ├── OllamaConfig.class  
│                       ├── RedisClientConfig.class  
│                       └── RedisClientConfigProperties.class  
└── logback-spring.xml
```

JAR 有两种常见用途：

## 库

比如在项目中引用了 `import com.fasterxml.jackson.databind.ObjectMapper;`

Jackson 就是以 JAR 的形式被下载到本地，里面包含 `ObjectMapper.class`，于是代码就可以引用该 class。

## 应用

对于有程序入口的 JAR，可以通过 `java -jar xxx.jar` 启动应用 。

此时重点在于 `META-INF/MANIFEST.MF`：
- `Main-Class`：声明 JAR 的程序入口在哪，如 `com.example.Main`。
- `Class-Path`：声明该 JAR 需要的外部依赖，如 `lib/mysql.jar lib/jackson.jar`。此时这些目录才会被加入 AppClassLoader 的搜索路径。

# Maven

Maven 是 Java 项目的构建工具与依赖管理工具。

它解决两个问题：
- 依赖管理
	- pom 声明，Maven 自动从云仓库下载相应 JAR 与该 JAR 的全部必需依赖到本地 Maven 仓库，并加入项目 classpath。
- 构建项目
	- Maven 将 Java 项目构建需要执行的步骤标准化。
	- 如 `mvn compile`、`mvn test`、`mvn package`。

Maven 的构建输出目录为 `/target`。

