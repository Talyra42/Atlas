## 为什么需要 Builder？

当一个类有很多字段，用构造器传参会出现不知道每个参数意义的情况。

而 Builder 可以让每个字段都有名字，代码自文档化。

例如有一个这样的电商订单类：

```java
package com.kaede.pojo;

import lombok.Builder;
import lombok.ToString;

@Builder
@ToString
public class Order {
    private String orderId;
    private String userId;
    private String productName;
    private int quantity;
    private double price;
    private String address;
    private String remark;
}
```

那么，调用的时候我们就不需要直接写参数列表，或者是一个个 set 了，可以直接链式调用：

```java
import com.kaede.pojo.Order;
import org.junit.jupiter.api.Test;

public class MyTest {
    @Test
    public void test() {
        Order order = Order.builder()
                .orderId("ORD_20266000")
                .userId("u_888")
                .productName("Keyboard")
                .quantity(2)
                .price(399.9)
                .address("China")
                .build();

        System.out.println(order);
        // Order(orderId=ORD_20266000, userId=u_888, productName=Keyboard, quantity=2, price=399.9, address=China, remark=null)
    }
}
```

> [!tip]
> Lombok 在编译期生成了一个静态内部类 `Order.OrderBuilder`​，包含了所有字段的 setter 和 `build()`。

## toBuilder

使用这个属性，可以从已有对象复制再改，用于不可变对象的更新场景。

设置直接在注解里面设置属性：

```java
package com.kaede.pojo;

import lombok.Builder;
import lombok.ToString;

@Builder(toBuilder = true)
@ToString
public class Order {
    private String orderId;
    private String userId;
    private String productName;
    private int quantity;
    private double price;
    private String address;
    private String remark;
}
```

随后，比如我们可以复制一个 Order 出来：

```java
import com.kaede.pojo.Order;
import org.junit.jupiter.api.Test;

public class MyTest {
    @Test
    public void test() {
        Order order = Order.builder()
                .orderId("ORD_20266000")
                .userId("u_888")
                .productName("Keyboard")
                .quantity(2)
                .price(399.9)
                .address("China")
                .build();

        // 生成新的Order
        Order order2 = order
                .toBuilder()
                // build 前可以进行修改
                .address("YinChuan")
                .build();

        System.out.println(order2);
        // Order(orderId=ORD_20266000, userId=u_888, productName=Keyboard, quantity=2, price=399.9, address=YinChuan, remark=null)
    }
}
```

> [!warning]
> 注意：toBuilder 是浅拷贝，如果字段是可变对象，修改副本中的集合会影响原对象！
