打包 SpringBoot 程序：
- Maven 先通过普通 JAR 打包逻辑生成一个普通 JAR。（[[Java 构建与交付#JAR]]）
- Spring Boot Maven Plugin 执行 repackage。
- 普通 JAR 被保存为 `.original` 后缀，再生成一个新的 JAR。
- 该 JAR 是一个 Spring Boot executable JAR，或称 SpringBoot fat JAR。

例如：

``` text
├── BOOT-INF  
│   ├── classes  
│   │   ├── application-dev.yml  
│   │   ├── application-prod.yml  
│   │   ├── application-test.yml  
│   │   ├── application.yml  
│   │   ├── cn  
│   │   │   └── bugstack  
│   │   │       └── xfg  
│   │   │           └── dev  
│   │   │               └── tech  
│   │   │                   ├── Application.class  
│   │   │                   └── config  
│   │   │                       ├── OllamaConfig.class  
│   │   │                       ├── RedisClientConfig.class  
│   │   │                       └── RedisClientConfigProperties.class  
│   │   └── logback-spring.xml  
│   ├── classpath.idx  
│   ├── layers.idx  
│   └── lib  
│       ├── HikariCP-5.0.1.jar  
│       ├── JavaEWAH-1.1.12.jar  
│       ├── SparseBitSet-1.2.jar  
│       ├── angus-activation-2.0.1.jar  
│       ├── antlr-runtime-3.3.jar  
│       ├── antlr4-runtime-4.13.1.jar  
│       ├── apache-mime4j-core-0.8.9.jar  
│       ├── apache-mime4j-dom-0.8.9.jar  
│       ├── asm-9.3.jar  
│       ├── bcmail-jdk18on-1.76.jar  
│       ├── bcpkix-jdk18on-1.76.jar  
│       ├── bcprov-jdk18on-1.76.jar  
│       ├── bcutil-jdk18on-1.76.jar  
│       └── ...  
├── META-INF  
│   ├── BOOT.SF  
│   ├── MANIFEST.MF  
│   ├── maven  
│   │   └── cn.bugstack  
│   │       └── xfg-dev-tech-app  
│   │           ├── pom.properties  
│   │           └── pom.xml  
│   ├── services  
│   │   └── java.nio.file.spi.FileSystemProvider  
│   └── spring-configuration-metadata.json  
└── org  
    └── springframework  
        └── boot  
            └── loader  
                ├── jar  
                │   ├── ManifestInfo.class  
                │   ├── MetaInfVersionsInfo.class  
                │   ├── NestedJarFile$JarEntriesEnumeration.class  
                │   ├── NestedJarFile$JarEntryInflaterInputStream.class  
                │   ├── NestedJarFile$JarEntryInputStream.class  
                │   ├── NestedJarFile$NestedJarEntry.class  
                │   ├── NestedJarFile$RawZipDataInputStream.class  
                │   ├── NestedJarFile$ZipContentEntriesSpliterator.class  
                │   ├── NestedJarFile.class  
                │   ├── NestedJarFileResources.class  
                │   ├── SecurityInfo.class  
                │   └── ZipInflaterInputStream.class  
                ├── jarmode  
                │   └── JarMode.class  
                ├── launch  
                │   ├── Archive$Entry.class  
                │   ├── Archive.class  
                │   ├── ClassPathIndexFile.class  
                │   ├── ExecutableArchiveLauncher.class  
                │   ├── ExplodedArchive$FileArchiveEntry.class  
                │   ├── ExplodedArchive.class  
                │   ├── JarFileArchive$JarArchiveEntry.class  
                │   ├── JarFileArchive.class  
                │   ├── JarLauncher.class  
                │   ├── JarModeRunner.class  
                │   ├── LaunchedClassLoader$DefinePackageCallType.class  
                │   ├── LaunchedClassLoader.class  
                │   ├── Launcher.class  
                │   ├── PropertiesLauncher$Instantiator$Using.class  
                │   ├── PropertiesLauncher$Instantiator.class  
                │   ├── PropertiesLauncher.class  
                │   ├── SystemPropertyUtils.class  
                │   └── WarLauncher.class  
                ├── log  
                │   ├── DebugLogger$DisabledDebugLogger.class  
                │   ├── DebugLogger$SystemErrDebugLogger.class  
                │   └── DebugLogger.class  
                ├── net  
                │   ├── protocol  
                │   │   ├── Handlers.class  
                │   │   ├── jar  
                │   │   │   ├── Canonicalizer.class  
                │   │   │   ├── Handler.class  
                │   │   │   ├── JarFileUrlKey.class  
                │   │   │   ├── JarUrl.class  
                │   │   │   ├── JarUrlClassLoader$OptimizedEnumeration.class  
                │   │   │   └── ...  
                │   │   └── nested  
                │   │       ├── Handler.class  
                │   │       ├── NestedLocation.class  
                │   │       ├── NestedUrlConnection$ConnectionInputStream.class  
                │   │       ├── NestedUrlConnection.class  
                │   │       └── NestedUrlConnectionResources.class  
                │   └── util  
                │       └── UrlDecoder.class  
                ├── nio  
                │   └── file  
                │       ├── NestedByteChannel$Resources.class  
                │       ├── NestedByteChannel.class  
                │       ├── NestedFileStore.class  
                │       ├── NestedFileSystem.class  
                │       ├── NestedFileSystemProvider.class  
                │       └── NestedPath.class  
                ├── ref  
                │   ├── Cleaner.class  
                │   └── DefaultCleaner.class  
                └── zip  
                    ├── ByteArrayDataBlock.class  
                    ├── CloseableDataBlock.class  
                    ├── DataBlock.class  
                    ├── DataBlockInputStream.class  
                    ├── FileChannelDataBlock$ManagedFileChannel.class  
                    ├── FileChannelDataBlock$Tracker.class  
                    ├── FileChannelDataBlock.class  
                    ├── NameOffsetLookups.class  
                    └── ...
```

其中有四个核心部分：
- `BOOT-INF/classes`：应用代码和资源（普通 JAR 中除 META-INF 外的其他全部内容）。
- `BOOT-INF/lib`：应用所需依赖。
- `META-INF`：JAR 自身的元数据（普通 JAR 中的 META-INF）。
- `org/springframework/boot/loader`：Spring Boot 运行 fat JAR 所需的启动基础设施。

普通 JAR 只放自己应用的 `.class`，而 Spring Boot fat JAR 另外将所有依赖 JAR 都打进了应用 JAR，因此叫 fat JAR。

这实际上是一种 Spring Boot 创造的特殊 JAR 布局。但对于 Manifest 的 `Class-Path` 来说，它只能引用相对于当前 jar 所在位置的外部目录或外部 jar，不能将其设为当前 JAR 的某个子目录。

因此 Spring Boot 自己实现了一套对这种 fat JAR 布局的支持：[[SpringBoot 启动]]。

fat JAR 的 `META-INF/MANIFEST.MF`：

``` text
Manifest-Version: 1.0
Created-By: Maven JAR Plugin 3.3.0
Build-Jdk-Spec: 17
Implementation-Title: xfg-dev-tech-app
Implementation-Version: 1.0
Main-Class: org.springframework.boot.loader.launch.JarLauncher
Start-Class: cn.bugstack.xfg.dev.tech.Application
Spring-Boot-Version: 3.2.3
Spring-Boot-Classes: BOOT-INF/classes/
Spring-Boot-Lib: BOOT-INF/lib/
Spring-Boot-Classpath-Index: BOOT-INF/classpath.idx
Spring-Boot-Layers-Index: BOOT-INF/layers.idx
```

注意 `Main-Class` 和 `Start-Class` 字段。

`java -jar xxx.jar` 会第一时间找 `Main-Class`，因此程序首先执行的是 JarLauncher，之后才会找到 `Start-Class`。



