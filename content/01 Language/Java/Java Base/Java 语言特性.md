# 仅值传递

Java 只有值传递（pass-by-value），不存在引用传递。

这一点之所以被很多人误解，是因为传递对象时传过去的那个值恰好是一个引用值。

例如：
``` java
public class Main {
    public static void main(String[] args) {
        User user = new User();
        user.setName("Alice");
        change(user);
        System.out.println(user.getName());
    }

    static void change(User user) {
        User temp = user;
        user = new User();
        temp.setName("David");
        user.setName("Tim");
    }
}
```

此时实际上 temp 和外部的 user 保存的是同一引用值，而方法内部的 user 副本保存的引用值被改变，通过该引用值进行的操作已经不是同一对象。

最终打印 David。

本质上来说，方法参数是把 user 中保存的 reference value 复制一份传进去，调用之后天然就有外部 user 和内部 user_param 两个变量，只是它们保存着相同的引用值，而不是将 user 变量直接传进去，这在 Java 中是不存在的。

而引用传递这个概念在 C++ 里明确存在，如：
``` C++
void foo(int x) {
    x = 100;
}
void foo(int& x) {
    x = 100;
}
```
分别调用：
``` C++
int a = 1;
foo(a);
```
前者 a 仍为 1，后者 a 为 100。

# 静态类型与强类型

Java 中变量、参数、返回值的类型大多在编译期就确定，编译器会做大量类型检查。因此 Java 的一个重要特点是，类型错误在编译期就能发现。

强类型指不同类型之间不能随意进行隐式转换。

# class-based OOP

Java 是最典型的以类为核心的面向对象。特性包括：封装、继承、多态。尤其重要的是多态，这是一切面向抽象接口编程的基础。

[[Java OOP]]

# 强运行时能力

[[JVM G1]]

[[JVM 其他垃圾收集器]]

# 泛型

[[Java 泛型]]

# 反射

[[Java Reflection]]

