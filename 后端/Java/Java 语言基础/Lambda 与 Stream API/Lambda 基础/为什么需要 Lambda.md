## 匿名内部类的痛点

假设我们需要在 Java 8 之前，对一个字符串列表按照字符串长度排序，我们需要这么写：

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.Comparator;
import java.util.List;

public class Demo {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>(List.of("banana", "apple", "kiwi", "strawberry"));

        // 匿名内部类实现排序
        Collections.sort(list, new Comparator<String>() {
            @Override
            public int compare(String o1, String o2) {
                return o1.length() - o2.length();
            }
        });

        System.out.println(list); // [kiwi, apple, banana, strawberry]
    }
}
```

## 痛点在哪里

我们仔细分析一下，其实这个排序代码中，有用的逻辑只有一行：

```java
return o1.length() - o2.length();
```

但是为了表达这一行，我们写了一堆的东西：

- `new Comparator<String>() { ... }` 创建匿名内部类
- `@Override public int compare(...)` 方法签名

真正有意义的代码只有不到 20%，剩下的 80% 都是所谓的样板代码，这就暴露了 Java 在函数式编程上的一个根本性缺陷：

|问题|说明|
| -------------------| -----------------------------------------------|
|冗余|一个简单逻辑要包一层类,代码噪音大|
|"行为" 不是一等公民|Java 里你只能传递对象,不能直接传递一段行为/逻辑|
|表达意图被淹没|读代码的人要先剥掉外壳才能看到核心逻辑|
|可读性差|嵌套层级深,尤其多个回调嵌套时形成 "回调地狱"|

其中的第二个问题最为关键，方法不能够直接传递，而是需要作为一个类，然后传递这个类。

## 其他语言如何解决

其他的语言早就解决了这个问题了，比如熟悉的 JavaScript 可以直接写：

```javascript
list.sort((a, b) => a.length - b.length);
```

Python 里也是差不多：

```python
list.sort(key=lambda s: len(s))
```

它们都把函数作为可以自由传递的值，Java 8 引入了 Lambda，本质上就是要补全这个能力，让行为可以像数据一样被直接传递。

## Lambda 改写

同样的排序逻辑，Java 8 之后可以这样改写：

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class Demo {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>(List.of("banana", "apple", "kiwi", "strawberry"));

        Collections.sort(list, (s1, s2) -> s2.length() - s1.length());

        System.out.println(list); // [strawberry, banana, apple, kiwi]
    }
}
```

代码量大量减少，并且意图一目了然，读代码的人一眼就能看出来，排序规则式按照字符串的长度比较。

## 常见误解

有些人看到这里，就会认为：Lambda 就是匿名内部类的语法糖，编译器只是会帮我少写几个字而已。

这是不对的，需要理解：

- 匿名内部类会在编译后生成一个独立的 `.class` 文件
- Lambda 在编译后不会生成额外的 class 文件，而是用 JVM 的 `invokedynamic` 指令在运行时动态生成

只需要记住：Lambda 和匿名内部类是两个东西！

## 容易踩的坑

虽然没有写多少 Lambda 代码，但是有两个认知误区需要指出来：

1. 不要把 Lambda 当做万能简化器，Lambda 只能用在函数式接口（只有一个抽象方法的接口）的场合，不能拿 Lambda 去 new 一个有两个抽象方法的接口
2. Lambda 不等于更短的代码就更好，当 Lambda 体超过三行，或者逻辑复杂到需要注释的时候，抽成普通方法 + 方法引用反而更加清晰

## 小结

- Java 8 之前，传递行为必须借助匿名内部类，导致样板代码泛滥
- 根本原因是：Java 里函数不是一等公民，只能通过对象间接传递
- Lambda 的核心价值：让行为可以像数据一样被传递，让代码聚焦在做什么，而不是怎么做
- Lambda 不是匿名内部类的语法糖，底层机制完全不同
- Lambda 只能用于函数式接口
