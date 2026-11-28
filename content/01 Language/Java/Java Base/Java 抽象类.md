当发现一组对象有共通的行为流程，但某些步骤的具体实现又各不相同，那么如何将 ‘共通的流程’ 与 ‘不同的细节’ 分开，从而复用公共逻辑？这时常用抽象类将共通的部分抽象出来。

例如：

``` java
public abstract class Animal { // 这是一个抽象类

    public void sleep() {
        System.out.println("sleep...");
    }
    
    public abstract void speak(); // 这是一个抽象方法
}
```

抽象方法定义出了 Animal 共同的特征，也就是每个动物都会发出声音。但在 Animal 的层级，无法决定每个动物是怎么 speak 的，这件事只有动物自己知道：

``` java
public class Dog extends Animal {

    @Override
    public void speak() {
        System.out.println("汪汪");
    }
}
```

抽象类定义出不变的结构骨架，变化的部分留给子类实现。

但在本质上，这并不是抽象类被创造出来所要解决的问题。因为分离变与不变，使用普通类之间的继承也能做到。但这里的关键是：抽象类能更好地表达设计约束。

如果 Animal 只是普通类，其方法必须有实现，但 Animal 根本不知道 speak 该怎么实现，只能直接 return，而其子类 Dog 可能误认为 speak 已经被实现过了。这是完全可能发生的，因为子类不会被编译器强制要求重写父类的任何方法。

但如果父类是抽象类，此时父类不需要也不能实现由 abstract 修饰的方法，其子类必须自行实现，编译器会强制落实这个约束。

这实际上也是抽象类的本质：编译层面强制要求子类实现其抽象方法。

# 抽象类和 interface

代码层面，抽象类与 interface 最明显的区别在于，抽象类可以有普通实例字段。这些字段会被子类继承，表示整个家族类都应具有的状态。

但二者本质上的不同其实是：interface 是面向外界调用者的，而抽象类是面向其实现类的。这也是为什么 interface 中方法的修饰符都默认为 public abstract，而抽象类的方法可以使用任意访问修饰符。

抽象类和 interface 在使用上不会有冲突，常见设计是：

- interface 定义能力边界。
- 进一步，抽象类定义实现骨架。
- 再进一步，普通类在抽象类留下的扩展点上进行具体实现。

抽象类 implements interface 后，可以不实现接口中的方法，而是把完成接口契约的责任继续留给后面的具体子类。抽象类虽然没有实现接口方法，但是可以调用，因为编译器已经知道这个方法一定存在于它的类型体系中，最终的具体子类也一定能保证方法实现存在。

# 设计抽象类

``` java
public interface Executor {
    void execute();
}

public abstract class AbstractExecutor implements Executor {

    public final void execute() {
        step1();
        step2();
        step3();
        step4();
        step5();
    }
    
    protected void step1() {
        System.out.println("step1");
    }
    
    protected abstract void step2();
    
    protected void step3() { }
    
    protected final void step4() {
        System.out.println("step4");
    }
    
    private void step5() {
        System.out.println("step5");
    }
}

public class TaskExecutor extends AbstractExecutor {
  
    @Override
    protected void step2() {
        System.out.println("task");
    }
}

public class Application {
  
    public static void main(String[] args) {
        Executor taskExecutor = new TaskExecutor();
        taskExecutor.execute();
    }
}
```

1. execute 称为模板方法，这样的设计被称为模板方法模式，因为它定义出了一整个算法模板。
	- 这样的设计本质上是一种 IoC 思想。
	- 通常我们习惯在子类方法中通过 super 去调用父类的方法，main 中调用子类的方法。
	- 但在这里，main 是去调用继承自 AbstractExecutor 的 execute 方法，execute 内部，Java 动态绑定会执行 `TaskExecutor#step2()`。由此，控制权从具体实现类反转到了抽象父类。
	- 这对应着一个代码设计的经典原则：*Don't call me; I'll call you.*
	- 模版方法常被 final 修饰。这表示架构约束整个流程为协议，不允许子类重写。

2. step1 有抽象类提供的默认实现，但子类可 Override。

3. step2 被 abstract 修饰，强制子类对其进行实现。

4. step3 无默认实现，子类想扩展时可以 Override，这通常被称为 hook。

5. step4 是抽象类实现的公共方法，被 final 修饰表示其不希望被子类重写，但子类可调用该方法帮助自己实现业务逻辑。可以看作是工具方法。

6. step5 是抽象类内部实现，不需要对子类开放。

这样的设计完美符合了 ‘开闭原则’，对扩展开放，对修改关闭。面对可预见的功能扩展，应尽量通过增加代码来完成，而不是修改核心代码。如果业务中增加了其他 Executor，只需要让其 extends AbstractExecutor，它自然就知道该实现什么逻辑，而 AbstractExecutor 中的代码不需要做任何修改。

在实践中，设计出优秀抽象类，最重要的是先识别业务上的 ‘稳定部分’ 和 ‘变化部分’，这和设计出优秀的框架思想是一致的。

抽象类本质上是在设计 ‘生命周期’，它的关键并不是抽象出事物是什么，而是抽象出事物的运行规则。

