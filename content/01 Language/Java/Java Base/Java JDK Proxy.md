JDK 动态代理属于 `java.lang.reflect.Proxy`。

首先要区分：
- 静态代理
	- 编译时存在代理类的 `.class` 文件。
- 动态代理
	- 编译时不存在代理类的 `.class` 文件，代理类在程序运行时生成。

# 静态代理

静态代理，或称装饰器模式。

``` java
public interface UserService {
    String queryUser(String id);
}

public class RealUserService implements UserService {
    @Override
    public String queryUser(String id) {
        return "用户信息：id=" + id; // 真实业务逻辑
    }
}

public class UserServiceProxy implements UserService {

    private UserService realUserService; // 持有真实对象
 
    public UserServiceProxy(UserService realUserService) {
        this.realUserService = realUserService;
    }
 
    // 增强的 queryUser
    @Override
    public String queryUser(String id) {
        System.out.println("日志：开始查询用户，id=" + id);
        String result = realUserService.queryUser(id);
        System.out.println("日志：查询用户结束，结果=" + result);

        return result;
    }
}
```

通过 Proxy 间接访问对象：

``` java
public class Client {
    public static void main(String[] args) {
        UserService realService = new RealUserService();
        UserService proxy = new UserServiceProxy(realService); // 创建代理
        proxy.queryUser("1001"); // 客户端调用代理
    }
}
```

静态代理的问题是不够灵活。如果 UserService 中增加了方法，Proxy 就也需要相应进行增加，但很可能业务上对这些方法的增强逻辑都是相同的，这就是在做重复的工作。

# JDK Proxy

JDK 动态代理的本质是，在运行时生成一个合法的接口实现类，也称为代理类。对代理类执行的任何方法调用都会被直接转交给提前写好的增强函数 InvocationHandler。

``` java
public interface InvocationHandler {
	public Object invoke(Object proxy, Method method, Object[] args) 
			throws Throwable;
}
```

之后调用：

``` java
Proxy.newProxyInstance(ClassLoader loader, 
					Class<?>[] interfaces, 
					InvocationHandler h);
```

使用 JDK 动态代理至少需要提供目标接口与增强回调。

例如：

``` java
// 目标接口
public interface UserService {
    String queryUser(String id);
    
    String deleteUser(String id);
}
```

`Proxy.newProxyInstance(...)` 会根据接口信息生成类似代理类（伪代码）：

``` java
public final class $Proxy0 extends Proxy implements UserService {
    
    private static Method m0;
    private static Method m1;
    
    public $Proxy0(InvocationHandler h) {
        super(h); // 其父类 Proxy 持有该字段
    }
    
    @Override
    public String queryUser(String id) {
        try {
            return (String) h.invoke(this, m0, new Object[]{id});
        } catch (Throwable e) {
            throw new RuntimeException(e);
        }
    }

    @Override
    public String deleteUser(String id) {
        try {
            return (String) h.invoke(this, m1, new Object[]{id});
        } catch (Throwable e) {
            throw new RuntimeException(e);
        }
    }
}
```

增强回调有两类常见编写思路。

## AOP

存在接口实现，代理对原业务实现 RealUserService 进行增强。

这类代理的目的通常是：加日志、加事务、权限校验、统计耗时。

``` java
public class RealUserService implements UserService { 
    @Override
    public String queryUser(String id) {
		// 查询...
    }
    
    @Override
    public String deleteUser(String id) {
        // 删除...
    }
}
```

``` java
// 增强回调
public class UserInvocationHandler implements InvocationHandler {
    
    private Object target;
    
    public UserInvocationHandler(Object target) {
        this.target = target;
    }
 
    @Override
    public Object invoke(Object proxy, Method method, Object[] args) 
		    throws Throwable {
        System.out.println("前置通知...");
        Object ret = method.invoke(target, args); // 把方法转发给真实对象
        System.out.println("后置通知...");
 
        return ret;
    }
}
```

``` java
public class Client {
    public static void main(String[] args) {
	    UserService realUserService = new RealUserService();
	    
        UserService proxy = (UserService) Proxy.newProxyInstance(
                realUserService.getClass().getClassLoader(), // 类加载器
                new Class[]{UserService.class},              // 代理类实现的接口
                new UserInvocationHandler(realUserService)   // 增强回调
        );
 
        proxy.queryUser("1010");
        proxy.deleteUser("1010");
    }
}
```

## 声明式编程

直接根据接口元信息完成代理。

``` java
public class Client {
    public static void main(String[] args) {
        UserService proxy = (UserService) Proxy.newProxyInstance(
                UserService.class.getClassLoader(),
                new Class[]{UserService.class},
                (proxy, method, methodArgs) -> {
                
                    System.out.println("调用的方法：" + method.getName());
                    
                    if ("queryUser".equals(method.getName())) {
                        // 查询...
                    }
                    if ("deleteUser".equals(method.getName())) {
                        // 删除...
                    }
                    
                    throw new UnsupportedOperationException(
                            "不支持的方法：" + method.getName()
                    );
                }
        );
        
        proxy.queryUser("1010");
        proxy.deleteUser("1010");
    }
}
```

使用这种思路的框架包括 MyBatis、Retrofit 等。

