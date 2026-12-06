## `@Builder.Default`

如果我们直接在字段上赋值，那么在 Builder 其实是不生效的，比如下面的代码：

```java
package com.kaede.pojo;

import lombok.Builder;
import lombok.ToString;

@Builder
@ToString
public class Config {
    private int timeout = 300;
}
```

然后尝试通过 Builder 实例化看看：

```java
import com.kaede.pojo.Config;
import org.junit.jupiter.api.Test;

public class MyTest {
    @Test
    public void test() {
        Config config = Config.builder().build();
        System.out.println(config);
        // Config(timeout=0)
    }
}
```

果然，失效了；这里我们需要给字段增加这样的一个注解，才能让字段有默认值。

```java
package com.kaede.pojo;

import lombok.Builder;
import lombok.ToString;

@Builder
@ToString
public class Config {
    @Builder.Default
    private int timeout = 300;
}
```

这个时候，输出就是 `Config(timeout=300)` 了。

## `@Singular`

如果配合 List、Set、Map 使用的话，Lombok 会生成单数形式的 add 方法，以及批量添加 addAll 和清空 clear 方法。

```java
package com.kaede.pojo;

import lombok.Builder;
import lombok.Singular;
import lombok.ToString;

import java.util.List;

@Builder
@ToString
public class ShoppingCart {
    private String userId;

    // 生成 item、items、clearItems
    @Singular
    private List<String> items;
}
```

使用的时候就很方便了：

```java
import com.kaede.pojo.ShoppingCart;
import org.junit.jupiter.api.Test;

import java.util.Arrays;

public class MyTest {
    @Test
    public void test() {
        ShoppingCart cart = ShoppingCart.builder()
                .userId("u_999")
                // 单个添加
                .item("Keyboard")
                .item("Mouse")
                // 批量添加
                .items(Arrays.asList("鼠标", "电脑", "显示器"))
                .build();

        System.out.println(cart);
        // ShoppingCart(userId=u_999, items=[Keyboard, Mouse, 鼠标, 电脑, 显示器])
    }
}
```

> [!warning]
> 不过 `@Singular` 生成的集合是不可变的，build 之后无法 add、remove，它强制我们在 Builder 阶段完成所有修改。

## 自定义 Builder 方法名

我们可以修改入口方法名和返回类型，更适合工厂语义更强的场景。

比如这样：

```java
package com.kaede.pojo;

import lombok.Builder;
import lombok.ToString;

@Builder(builderMethodName = "newOrder", buildMethodName = "save")
@ToString
public class Order {
    private String orderId;
    private String userId;
}
```

那么我们使用的时候，就可以直接通过自定义方法名调用了：

```java
import com.kaede.pojo.Order;
import org.junit.jupiter.api.Test;

public class MyTest {
    @Test
    public void test() {
        Order o = Order.newOrder()
                .orderId("ID_IS8AZX")
                .userId("U_A7S")
                .save();

        System.out.println(o);
        // Order(orderId=ID_IS8AZX, userId=U_A7S)
    }
}
```
