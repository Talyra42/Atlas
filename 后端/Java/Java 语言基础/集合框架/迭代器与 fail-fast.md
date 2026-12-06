## 为什么需要迭代器

假如我们需要遍历一个集合，我们可能会想：直接用下标不就行了吗？

```java
package com.lc.main;


import java.util.ArrayList;
import java.util.List;

public class Demo {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>();
        for (int i = 0; i < list.size(); i++) {
            System.out.println(list.get(i));
        }
    }
}
```

这对于 ArrayList 确实没什么问题，但是对于 HashSet、HashMap、LinkedList 来说，显然就不可以了，因为：

- HashSet 根本没有下标
- LinkedList 的 `get(i)` 是 $O(n)$，下标遍历的复杂度高达 $O(n^2)$

所以 Java 需要一种统一的遍历方式，不管底层是数组、链表还是哈希表，调用方式都是用同一套 API，这就是迭代器。

## Iterator 接口

`Iterator` 只有三个核心方法：

```java
public interface Iterator<E> {
    boolean hasNext();             // 是否还有下一个元素
    E next();                      // 返回下一个元素，并把"游标"后移
    default void remove() { ... }  // 删除最后一次 next() 返回的元素
}
```

标准用法如下：

```java
package com.lc.main;


import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;

public class Demo {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>();
        list.addAll(List.of("A", "B", "C", "D"));

        Iterator<String> it = list.iterator();
        while (it.hasNext()) {
            String s = it.next();
            System.out.println(s);
        }
    }
}
```

它的好处是，不管集合内部怎么存放，外部遍历完全一致；HashSet、TreeMap、LinkedList 全部都使用同样的代码。

## for-each 的真相

`for-each` 是 Java 5 引入的语法糖，本质上就是迭代器，下面两段代码编译后完全等效：

```java
// 你写的
for (String s : list) {
    System.out.println(s);
}

// 编译器实际生成的
Iterator<String> it = list.iterator();
while (it.hasNext()) {
    String s = it.next();
    System.out.println(s);
}
```

所以 `for-each`​ 能工作的条件就是：这个类实现了 Iterator 接口（提供了 `iterator()`​ 方法），这也就是为什么数组和集合都能 `for-each`，但普通对象不行。

## 遍历中删除问题

如果我们在遍历的时候，删除元素：

```java
List<String> list = new ArrayList<>(Arrays.asList("A", "B", "C", "D"));
for (String s : list) {
    if (s.equals("B")) {
        list.remove(s);
    }
}
```

那么这个时候会直接报错：

```txt
Exception in thread "main" java.util.ConcurrentModificationException
    at java.util.ArrayList$Itr.checkForComodification(...)
```

这个报错为：ConcurrentModificationException（并发修改异常），简称 CME；但是我们的这个代码明明是单线程，哪来的并发？这就是 fail-fast 机制。

## fail-fast 原理

ArrayList 内部维护了一个计数器：

```java
protected transient int modCount = 0;   // 结构修改次数
```

每次调用 `add | remove | clear`​ 这种修改结构的操作，`modCount++`。

当我们获取迭代器的时候，迭代器会记录当前的 modCount：

```java
// ArrayList.Itr 源码简化
private class Itr implements Iterator<E> {
    int cursor;                       // 下一个要返回的元素下标
    int expectedModCount = modCount;  // 创建时记录

    public E next() {
        checkForComodification();
        // ...
    }

    final void checkForComodification() {
        if (modCount != expectedModCount)
            throw new ConcurrentModificationException();
    }
}
```

每次 `next`​ 都会检查 `modCount`​ 是不是和当初记录的一样，如果在遍历过程中调用了 `list.remove`​，`modCount`​ 变了，下一次 `next()` 就会抛出异常。

这就叫 fail-fast，一旦检测到集合被外部修改，立刻抛出异常，而不是继续带病运行产生错误结果；fail-fast 的意思是尽早失败。

## 为什么这样设计

如果没有报错的话，可以想象到下面这样的流程：

```java
List<String> list = [A, B, C, D]
cursor = 0

next() → 返回 A，cursor = 1
next() → 返回 B，cursor = 2
此时 remove("B")，list 变成 [A, C, D]
next() → 返回 list[2]，也就是 D  ←  跳过了 C！
```

遍历中途修改底层数据，会导致遍历结果错乱：跳过元素、重复元素、下标越界等等。fail-fast 让这种 Bug 立刻暴露。

## 如何边遍历边删除

### 方法 1

如果真的需要的话，我们需要使用迭代器自己的 remove 方法。

```java
List<String> list = new ArrayList<>(Arrays.asList("A", "B", "C", "D"));
Iterator<String> it = list.iterator();
while (it.hasNext()) {
    String s = it.next();
    if (s.equals("B")) {
        it.remove();
    }
}
System.out.println(list);  // [A, C, D]
```

这样可以是因为 `Iterator.remove()`​ 内部删除元素以后，会同步更新 `expectedModCount`：

```java
public void remove() {
    // ... 实际删除元素
    expectedModCount = modCount;   // 重新同步
}
```

所以下一次检查 `modCount == expectedModCount`，不会抛出异常。

不过需要注意，`it.remove()`​ 必须在 `it.next()`​ 之后调用，并且两次 `next()`​ 之间只能调用一次 `remove()`。

### 方法 2

直接使用 Java 8 的 removeIf，更加简洁：

```java
list.removeIf(s -> s.equals("B"));
```

### 方法 3

倒序下标删除，毕竟只要倒着遍历，就不会有删除后下标错位的问题，但是这种写法只能用于 `List`​，`Set`​ 和 `Map` 用不了。

### 方法 4

收集要删掉的元素，遍历完再删除。

当然，这个方法不推荐，因为他性能差、代码啰嗦，了解即可。

```java
List<String> toRemove = new ArrayList<>();
for (String s : list) {
    if (s.equals("B")) toRemove.add(s);
}
list.removeAll(toRemove);
```

## Map 遍历删除

同理，Map 也有 fail-fast，处理方式也一样，使用迭代器的 remove：

```java
Map<String, Integer> map = new HashMap<>();
map.put("a", 1); map.put("b", 2); map.put("c", 3);

Iterator<Map.Entry<String, Integer>> it = map.entrySet().iterator();
while (it.hasNext()) {
    Map.Entry<String, Integer> e = it.next();
    if (e.getValue() == 2) {
        it.remove();
    }
}
```

或者使用 Java 8 的方式，更加简洁：

```java
map.entrySet().removeIf(e -> e.getValue() == 2);
```

## fail-fast 不是线程安全机制

这点容易被误解，fail-fast 只是尽力检测，不保证一定能够发现问题，而且它只在单线程遍历中误删这种场景比较可靠。

在真正的多线程场景下，fail-fast 并不能当做线程安全的手段：

1. 它只会抛出异常，不阻止错误操作
2. `modCount` 本身不是 volatile，线程 A 修改了 B 不一定立刻看到
3. 可能漏报（异常没抛出来但数据已经错乱）

多线程场景应该用 `ConcurrentHashMap`​、`CopyOnWriteArrayList` 这些线程安全的容器，而不是指望 fail-fast。

## fail-safe 另一种选择

与 fail-fast 相对的是 fail-safe（安全失败）机制，代表是并发包里的容器：

|容器|机制|
| ---------------------------| ---------|
|ArrayList、HashMap、HashSet|fail-fast|
|ConcurrentHashMap|fail-safe|
|CopyOnWriteArrayList|fail-safe|

fail-safe 的做法是：迭代时操作的是底层数据的快照，所以遍历过程中原集合的修改不会影响底层迭代器，也不会抛出异常。

```java
CopyOnWriteArrayList<String> list = new CopyOnWriteArrayList<>(
    Arrays.asList("A", "B", "C")
);
for (String s : list) {
    list.add("D");
}
System.out.println(list);  // [A, B, C, D, D, D]
```

`CopyOnWriteArrayList` 每次写操作都会复制一份数据，写完替换引用；读操作完全无锁，迭代器拿的是旧数据的快照。

代价就是，写操作很贵，适合读多写少的场景，比如配置、白名单。

## ListIterator

List 还有一个更加强大的迭代器 ListIterator，多了几个能力：

```java
List<String> list = new ArrayList<>(Arrays.asList("A", "B", "C"));
ListIterator<String> it = list.listIterator();

while (it.hasNext()) {
    String s = it.next();
    if (s.equals("B")) {
        it.set("b");    // 修改当前元素
        it.add("B2");   // 在当前位置后插入
    }
}
System.out.println(list);  // [A, b, B2, C]

// 还能反向遍历
while (it.hasPrevious()) {
    System.out.println(it.previous());
}
```

ListIterator 只有 List 才有，Set 和 Map 没有，因为它们没有下一个或者是上一个的线性顺序概念。

## 小结

总结一下：

1. 迭代器是统一的遍历方式，`for-each` 是他的语法糖
2. 能用 `for-each`​ 的类都实现了 `Iterable` 接口
3. fail-fast 靠 `modCount` 检测结构修改，遍历中外部会抛 CME
4. 边遍历边擦除：用 `Iterator.remove()`​ 或者 `removeIf`，不要直接调集合的 remove
5. fail-fast 不是线程安全机制，只是帮你尽早发现 bug
6. fail-safe 容器（CopyOnWriteArrayList、ConcurrentHashMap）迭代时不抛 CME
7. ListIterator 是 List 专属，支持双向遍历和 set、add
