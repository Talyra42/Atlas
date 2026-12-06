## Optional 的由来

让我们看一段熟悉的代码：

```java
User user = userService.findById(123);
String name = user.getName(); // 如果 user 是 null，NPE
```

NullPointerException 是 Java 开发里最常见的错误，根源是 Java 的类型系统没有区分一定有值和可能没值。

`User user`​ 这个类型既可以指向真实对象，也可以是 `null`，编译器不会报错。

于是，Java 8 引入了 `Optional` ​试图解决这个问题，用类型显式表达可能没值。

```java
Optional<User> user = userService.findById(123);
// 类型本身告诉你：这里可能是空的,用之前必须处理
```

关键就在于显式，一旦某个 API 返回 Optional，那么调用方不可能忽略空置情况，编译器不会允许直接使用 `.getName()`​ 方法，必须要通过 `Optional` 的方法取值，取值的时候自然就会思考，如果没有值应该怎么办了。

## 创建 Optional

三种方式：

```java
// 1. 明确有值(值不能是 null，否则 NPE)
Optional<User> o1 = Optional.of(user);

// 2. 可能有值,可能 null
Optional<User> o2 = Optional.ofNullable(user);

// 3. 明确空
Optional<User> o3 = Optional.empty();
```

注意 `of`​ 和 `ofNullable`​ 的区别：`of` ​要求传入非 null，传入 null 会直接 NPE，用途是不一样的：

- 如果确信非 null，则使用 `of`，因为 null 传进来就是 Bug，最好早被发现
- 值可能为 null，用 `ofNullable`​，会自动转换为 `empty`

## 判断与取值

最差的一种方式，就是像判断 null 一样判断 Optional：

```java
// 反模式
if (opt.isPresent()) {
    User u = opt.get();
    System.out.println(u.getName());
}
```

这个写法虽然能用，但是完全没有发挥 Optional 的价值，他和 null 检查的写法一模一样，只是多了一层包装而已。

或者更不好的一种写法：

```java
// 最糟糕
User u = opt.get();   // 如果 opt 是 empty,直接 NoSuchElementException
```

`get()` ​方法之所以存在，是给我们已经确认了（通过 `isPresent`）的场景兜底的，独立使用 get 是反模式，和直接处理 null 没有什么区别，甚至可能更加糟糕。

实战中，尽量不要使用 `get()`​，Java 10 之后官方甚至推出了 `orElseThrow()`​ 作为 `get()` ​的替代，语义也会更加清晰。

---

好的写法是按照函数式风格进行处理：

```java
// 有值就做点事
opt.ifPresent(u -> System.out.println(u.getName()));

// 有值转换,空就保持空
Optional<String> name = opt.map(User::getName);

// 链式取字段 + 默认值
String name = opt.map(User::getName).orElse("匿名");
```

这才是 Optional 的正确使用方式，把他当作只有 0 或者 1 个元素的小型 Stream，用 map、flatMap、filter 链式处理。

## Optional 和 Stream 的同构

这是理解 Optional 的关键视角：

|Stream|Optional|含义|
| --------| ---------| --------------------------------|
|`stream.map(f)`|`opt.map(f)`|有元素就转换|
|`stream.flatMap(f)`|`opt.flatMap(f)`|一对多并展平 / 避免嵌套 Optional|
|`stream.filter(p)`|`opt.filter(p)`|不满足条件就变空|
|`stream.findFirst()`|`opt.get()` ​类似|取出唯一值|
|空流处理|`orElse`​/`orElseGet`|没值时的兜底|

`Optional` ​的本质就是一个容量为 0 或者 1 的 Stream。

## map 与 flatMap

map 可以用于普通字段的提取：

```java
Optional<User> opt = ...;

Optional<String> name = opt.map(User::getName);
// 如果 opt 有值,返回 Optional.of(user.getName())
// 如果 opt 为空,返回 Optional.empty()
```

flatMap 可以避免嵌套使用 Optional，比如下面这种情况：

```java
class User {
    public Optional<Address> getAddress() { ... }
}

// 用 map 会怎样?
Optional<Optional<Address>> nested = opt.map(User::getAddress);
// 外层 Optional<Optional<...>> 极其难用
```

可以写作下面这样：

```java
Optional<Address> addr = opt.flatMap(User::getAddress);
// 展平成单层 Optional<Address>
```

其实和前面的 Stream 部分完全同源：当 Lambda 的返回值本身就是容器类型的时候，用 flatMap 避免嵌套。

## orElse vs orElseGet

他们都提供了空时的默认值，但是行为有很大的差异。表面上，传入的类型不同：

```java
// orElse:接收一个 T 类型的值
String name1 = opt.orElse("默认");

// orElseGet:接收一个 Supplier<T>
String name2 = opt.orElseGet(() -> "默认");
```

结果都是默认，但是实际的差异在于求值的时机：

```java
// orElse
String name1 = opt.orElse(expensiveComputation());

// orElseGet
String name2 = opt.orElseGet(() -> expensiveComputation());
```

`expensiveComputation()` ​会不会执行呢？

- `orElse`：无论 opt 有没有值，都会执行；因为方法调用必须先求职再传参
- `orElseGet`​：只有 opt 为空时才执行；Supplier 是配方，调用 `.get` 才会触发

这也就是 Supplier 的核心价值：把产生值这件事情延迟到真正需要的时候，也就是所谓的延迟求职。

如果没有 Supplier 的话，那么我们只能写 orElse，必然会带来部分性能损耗；这就是 Supplier 的好处了。

---

实战中：

```java
// 反模式:默认值要查数据库
User u = repo.findById(id).orElse(loadDefaultFromDB());
// 无论 findById 找到没找到,loadDefaultFromDB 都会跑!

// 正确
User u = repo.findById(id).orElseGet(() -> loadDefaultFromDB());
```

反正：有副作用或者代价，就使用 `orElseGet`​，纯常量才 `orElse`。

> [!note] ✏️ 其他的几个 orXXX 方法
> ```java
> // 为空时抛异常(自定义异常)
> User u = opt.orElseThrow(() -> new UserNotFoundException(id));
>
> // 为空时抛 NoSuchElementException(Java 10+ 无参版本)
> User u = opt.orElseThrow();
>
> // 为空时从另一个 Optional 拿(Java 9+)
> Optional<User> result = opt.or(() -> backupRepo.findById(id));
> ```
>
> `or`​ 和 `orElseGet`​ 的区别就是：`orElseGet`​ 返回 `T`​，`or`​ 返回 `Optional<T>`。

## filter 条件过滤

```java
Optional<User> adult = opt.filter(u -> u.getAge() >= 18);
```

- 原 Optional 有值且满足条件：保留
- 原 Optional 有值但不满足条件：变空
- 原 Optional 本来就空：仍空

用法：

```java
opt.filter(User::isActive)
   .map(User::getEmail)
   .orElse("");
```

## ifPresent 与 ifPresentOrElse

```java
// 有值才做事,空则跳过
opt.ifPresent(u -> System.out.println(u.getName()));

// Java 9+:有值和空分别处理
opt.ifPresentOrElse(
    u -> System.out.println(u.getName()),
    () -> System.out.println("没用户")
);
```

这两个方法返回 void，是流水线的终点，不能继续链式操作。

## Optional 不该用的地方

`Optional` ​有明确的设计定位，不是万能的 null 替代品。

### 不该用作字段

```java
// 反模式
class User {
    private Optional<String> nickname; // 别这么设计
}
```

理由：

- `Optional` 不可序列化，会破坏对象的序列化
- 多了一层对象分配，内存和性能浪费
- 语义上，字段确实的表达应该留给 `null` ​或设计模式

推荐字段保持 null，在 getter 返回值上包裹 Optional：

```java
class User {
    private String nickname; // 可能 null

    public Optional<String> getNickname() {
        return Optional.ofNullable(nickname);
    }
}
```

### 不该用作方法参数

```java
// 反模式
public void updateUser(Long id, Optional<String> newName) { ... }
```

调用方需要重写 `updateUser(1L, Optional.of("alice"))`​，非常地啰唆。直接允许 `null` ​或用方法重载：

```java
public void updateUser(Long id, String newName) { ... }   // 允许 null
// 或
public void updateUser(Long id) { ... }
public void updateUser(Long id, String newName) { ... }
```

### 不该用作集合元素

```java
// 反模式
List<Optional<User>> users = ...;
```

集合里的空位应该用空集合或者过滤掉 null 来表达，而不是塞一堆的 `Optional.empty()` ​进去。

### 该用的唯一场景：方法返回值

`Optional` ​的设计目标就是作为返回值类型，尤其是查找类 API，比如 `findById`​、`findByName`​、`getFirst` ​等。调用方看到 Optional 的签名，就知道可能查不到了，不会忘了处理。

## 小结

- Optional 解决的是类型系统无法区分可能为空的问题，本质是用类型显式标记空值风险
- 把 `Optional` ​当成容量 0 或者 1 的 Stream，用 `map`​、`flatMap`​、`filter` ​链式处理
- `get` ​是反模式，优先使用 `orElse`​、`orElseGet`​、`orElseThrow` ​取值
- `orElse(x)` ​始终求职 x，`orElseGet(() -> x)` ​只在空时求值，这就是 `Supplier` ​延迟求值的价值
- 常量默认用 `orElse`​，有待家的默认用 `orElseGet`
- `Optional` ​专为方法返回值设计，不该用作字段、参数、集合元素
- `flatMap` ​用于展平 Optional，和 Stream 的 flatMap 同源
