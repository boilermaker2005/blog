# Servlet

`jakarta.servlet` 是 Java 服务端处理请求、生成响应的一套标准接口。最常见的用途是处理 HTTP 请求，开发者通常继承 `HttpServlet`，实现 `doGet()`、`doPost()` 等方法。

例如：

``` java
@WebServlet(urlPatterns = "/hello", loadOnStartup = 1)
public class HelloServlet extends HttpServlet {

    @Override
    public void init() {
        System.out.println("初始化");
    }

    @Override
    protected void doGet(
            HttpServletRequest request,
            HttpServletResponse response) throws IOException {

        response.setContentType("text/plain;charset=UTF-8");
        response.getWriter().write("你好");
    }

    @Override
    public void destroy() {
        System.out.println("清理资源");
    }
}
```

通常情况下，这些类交给 ‘Servlet 容器’ 实例化。Servlet 容器还负责管理这些实例的生命周期、分发请求等。Tomcat 就是最常见的 Servlet 容器。

# Tomcat

Tomcat 部署应用时会扫描 `@WebServlet`，建立 URL 与 Servlet 的映射，反射创建实例。

实例创建后，Tomcat 调用 `servlet.init(servletConfig)`。对于继承 HttpServlet 的类，这个调用最终会执行示例里重写的无参 `init()`。实例初始化成功后才能处理请求。

Tomcat 会缓存实例供请求复用。每个 Servlet 注册项在一个 JVM 中为单例，多个请求线程可以同时调用它。

Tomcat 接收到 HTTP 请求时（假设应用访问前缀为 `/demo`，请求 `GET /demo/hello`）：

1. 解析请求，根据 URL 找到 Servlet

2. 取得已创建的 HelloServlet 实例。

3. 调用 `servlet.service(request, response)`，该方法会根据 HTTP 方法分发。`GET` 就会被分发到重写的 `doGet()`。

应用停止或 Servlet 被移出服务时，容器调用 `destroy()`。

# Spring MVC

在 Spring MVC 出现之前，你可能需要：

```java
public class UserServlet extends HttpServlet {

    private final UserService userService = new UserService();

    @Override
    protected void doGet(
            HttpServletRequest request,
            HttpServletResponse response)
            throws ServletException, IOException {
        // 根据 path 分发
		String path = request.getPathInfo();
		
		if ("/detail".equals(path)) {
		    showDetail(request, response);
		} else if ("/list".equals(path)) {
		    showList(request, response);
		} else {
		    response.sendError(404);
		}
    }
}
```

然后在 `WEB-INF/web.xml` 中配置，这样 Tomcat 才能知道映射关系：

```xml
<servlet>
    <servlet-name>userDetail</servlet-name>
    <servlet-class>com.example.UserDetailServlet</servlet-class>
</servlet>

<servlet-mapping>
    <servlet-name>userDetail</servlet-name>
    <url-pattern>/user/*</url-pattern>
</servlet-mapping>
```

而 Spring MVC 简化了这部分工作，因为它提前写好了一个继承 `HttpServlet` 的 `DispatcherServlet` 类，这个类实现了一套通用的请求调度流程：

- 委托 `HandlerMapping` 找到处理器。
- 委托 `HandlerAdapter` 执行处理器。
- 组织异常处理。

对 Tomcat 来说，Spring MVC 应用的入口就是一个 `DispatcherServlet`，Tomcat 将请求转发给它后，不再关心后续流程，等待响应即可。`DispatcherServlet` 背后的 Controller、Service 等 Bean 由 Spring IoC 容器管理（`WebApplicationContext`）。

![[Pasted image 20261107161056.png|709]]

此时，只需要做如下配置：

```java
@Configuration
@EnableWebMvc
@ComponentScan("com.example.controller")
public class WebConfig { }

// Servlet 规范提供启动扩展接口 ServletContainerInitializer，
// 它允许框架在 Web 应用启动时执行初始化代码
public class AppInitializer implements WebApplicationInitializer {

    @Override
    public void onStartup(ServletContext servletContext) {
        // 准备 Spring 容器，指定配置类
        var context = new AnnotationConfigWebApplicationContext();
        context.register(WebConfig.class);

        // 创建 Servlet，并关联 Spring Web 容器
        var servlet = new DispatcherServlet(context);

        // 将 Servlet 注册到 Tomcat
        var registration = servletContext.addServlet("dispatcher", servlet);
        registration.addMapping("/");
        registration.setLoadOnStartup(1);
    }
}
```

如果使用 Spring Boot + 内嵌 Tomcat，这些注册工作通常由自动配置完成。

