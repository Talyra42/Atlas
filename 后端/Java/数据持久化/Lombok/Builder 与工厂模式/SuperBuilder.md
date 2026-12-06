当父类和子类都添加 `@Builder` 的时候，子类的 Builder 无法访问父类字段，导致父类属性只能通过构造器或 setter 设置，链式调用被打破了。

于是，我们可以使用 `@SuperBuilder`，将父类和子类都替换为这个，这样 Lombok 会生成支持继承的抽象 Builder 链，父类字段可以在子类 Builder 中直接使用。

例如下面这样子：

```java
import lombok.ToString;
import lombok.experimental.SuperBuilder;
import org.junit.jupiter.api.Test;


@SuperBuilder
@ToString
class Animal {
    private String name;
    private int age;
}

@SuperBuilder
@ToString(callSuper = true)
class Dog extends Animal {
    private String breed;
}

public class MyTest {
    @Test
    public void test() {
        Dog dog = Dog.builder()
                .name("旺旺")
                .age(3)
                .breed("柴犬")
                .build();

        System.out.println(dog);
        // Dog(super=Animal(name=旺旺, age=3), breed=柴犬)
    }
}
```

这里注意两个点就好：

- `@SuperBuilder` 也支持 toBuilder，子类对象同样可以复制再修改。
- `@Builder`​ 和 `@SuperBuilder`​ 不能混用，一旦父类用了 `@SuperBuilder`​，那么所有子类都必须使用 `@SuperBuilder`。
