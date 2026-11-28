`java.lang.reflect.Type` 是 reflect 包下的一个重要顶级接口，用于分析泛型信息。

常见实现包括：

```
Type
├── java.lang.Class
├── ParameterizedType
├── TypeVariable
├── WildcardType
└── GenericArrayType
```

常见的 Class 只是 Type 的一个实现。Class 只能表示 JVM 中真实存在的运行时类型，不能表示泛型。

很多分析类型的方法都有两个版本 `getXxxType()` 与 `getGenericXxxType()`，前者返回 JVM 擦除后的真实类型，后者返回带完整泛型声明的逻辑类型。

例如：

``` java
public class Main {
    public static void main(String[] args) throws Exception {
        User tim = new User("Tim", new ArrayList<>());
        tim.hobbies.add("football");

        Field name = User.class.getDeclaredField("name");
        Field hobbies = User.class.getDeclaredField("hobbies");

        System.out.println("[instanceof] name: " +
                name.getClass().getName() +
                ", hobbies: " +
                hobbies.getClass().getName());

        System.out.println("[真实类型的 Type 描述] name: " +
                name.getType().getTypeName() +
                ", hobbies: " +
                hobbies.getType().getTypeName());

        System.out.println("[真实类型的 Type 描述 instanceof] name: " +
                name.getType().getClass().getName() +
                ", hobbies: " +
                hobbies.getType().getClass().getName());

        System.out.println("[逻辑类型的 Type 描述] name: " +
                name.getGenericType().getTypeName() +
                ", hobbies: " +
                hobbies.getGenericType().getTypeName());

        System.out.println("[逻辑类型的 Type 描述 instanceof] name: " +
                name.getGenericType().getClass().getName() +
                ", hobbies: " +
                hobbies.getGenericType().getClass().getName());
    }
}
```

打印结果：

```
[instanceof]
name: java.lang.reflect.Field
hobbies: java.lang.reflect.Field

[真实类型的 Type 描述]
name: java.lang.String
hobbies: java.util.List

[真实类型的 Type 描述 instanceof]
name: java.lang.Class
hobbies: java.lang.Class

[逻辑类型的 Type 描述]
name: java.lang.String
hobbies: java.util.List<java.lang.String>

[逻辑类型的 Type 描述 instanceof]
name: java.lang.Class
hobbies: sun.reflect.generics.reflectiveObjects.ParameterizedTypeImpl
```

# Super Type Token

Super Type Token 是一种设计模式，其设计用于读取 ‘局部变量’ 中的泛型信息。因为对于局部变量，不存在任何反射可读位置。

例如：
- `List<User> users = objectMapper.readValue(json, ???);`

如果泛型信息只存在于局部变量，运行时将不能通过任何方式获取。因为反射都是围绕着类元信息，而局部变量不存在于类元信息。

因此，思路是人为制造一个可以保留泛型签名的声明位置，将临时变量的泛型信息包装为一个类，使其存在于类中可被 `getGenericXxx()` 读取的地方。

通常的做法是利用 `getGenericSuperclass()` 或 `getGenericInterfaces()`。

包括 Jackson 的 `TypeReference<T>`、Gson 的 `TypeToken<T>`、Guava 的 `TypeToken<T>`，本质都是利用的这个思路。

Jackson `TypeReference<T>` 源码如：

``` java
public abstract class TypeReference<T> {
    
    protected final Type _type;

    protected TypeReference() {
        Type superClass = getClass().getGenericSuperclass();
        if (superClass instanceof Class<?>) { // sanity check, should never happen
            throw new IllegalArgumentException(
                    "Internal error: TypeReference constructed without actual type information");
        }
        /*
         * 22-Dec-2008, tatu: Not sure if this case is safe -- I suspect
         * it is possible to make it fail?
         * But let's deal with specific
         * case when we know an actual use case, and thereby suitable
         * workarounds for valid case(s) and/or error to throw
         * on invalid one(s).
         */
        _type = ((ParameterizedType) superClass).getActualTypeArguments()[0];
    }

    public Type getType() {
        return _type;
    }
}
```

使用：

``` java
public class Main2 {    
    public static void main(String[] args) {
        TypeReference<List<User>> ref = new TypeReference<>() { };
        
        Type type = ref.getType();
        
        System.out.println(type);
        System.out.println(type.getTypeName());
        System.out.println(type.getClass());
    }
}
```

打印结果：

```
java.util.List<User>
java.util.List<User>
class sun.reflect.generics.reflectiveObjects.ParameterizedTypeImpl
```

这里最关键的一点是 `new TypeReference<>() { }`，这是匿名内部类语法，其含义等价于创建一个：

- `class Xxx extends TypeReference<List<User>> {}`

这样，泛型信息就被保存在匿名内部类的类签名中了。

之后调用 `ref.getType()` 时会调用到继承来的 `TypeReference#getType()`，进入方法后调用：

- `getClass().getGenericSuperclass()`

这里又会动态分派到匿名内部类，由此才得到了泛型信息。

此处设计为抽象类很好地表达了这一设计意图，因为抽象类不能直接 new，实际上禁止了用户直接创建 TypeReference 实例。因为创建 TypeReference 实例没有任何意义，用户必须创建子类。

