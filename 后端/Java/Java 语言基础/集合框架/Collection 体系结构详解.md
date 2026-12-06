## 完整的继承关系图

首先我们把图记在脑子里面，后面的所有内容都是围绕着它展开的：

```mermaid
flowchart BT
    Collection["Collection&lt;E&gt;"] --> Iterable["Iterable&lt;E&gt;"]
    List["List&lt;E&gt;"] --> Collection
    Set["Set&lt;E&gt;"] --> Collection
    Queue["Queue&lt;E&gt;"] --> Collection

    ArrayList --> List
    Vector --> List
    LinkedList --> List

    HashSet --> Set
    SortedSet["SortedSet&lt;E&gt;"] --> Set
    LinkedHashSet --> HashSet
    TreeSet --> SortedSet

    Deque["Deque&lt;E&gt;"] --> Queue
    ArrayDeque --> Deque
    LinkedList --> Deque
```

这里有几个关键点：

1. 最顶层的是 Iterable，不是 Collection，只要实现了 Iterable，就可以使用 for-each 循环遍历
2. LinkedList 同时实现了 List 和 Deque，所以它既能当列表用，也能当队列/栈用
3. Vector 是远古遗留类，和 ArrayList 功能一样，但是所有方法都增加了 `synchronized`，性能差，现在基本不用

## Collection 接口

Collection 是所有单值集合的父接口，它规定了所有集合都必须有的通用方法，我们可以看一眼它有哪些核心方法，以后不管用哪个具体实现的类，这些方法都能用：

```java
package com.lc.main;

import java.util.ArrayList;
import java.util.Arrays;
import java.util.Collection;
import java.util.Iterator;

public class Demo {
    public static void main(String[] args) {
        // 用父接口接收
        Collection<String> c = new ArrayList<>();

        // 增加
        c.add("Apple");
        c.add("Banana");
        c.add("Cherry");

        // 删除
        c.remove("Banana");
        // 全部清空
        // c.clear();

        // 查找
        System.out.println(c.size()); // 元素个数
        System.out.println(c.isEmpty()); // 是否为空
        System.out.println(c.contains("Apple")); // 是否包含

        // 遍历
        // 第一种，for each
        for (String s : c) {
            System.out.println(s);
        }

        // 第二种 迭代器
        Iterator<String> it = c.iterator();
        while (it.hasNext()) {
            System.out.println(it.next());
        }

        // 第三种 Stream
        c.forEach(System.out::println);

        // 转换为数组
        Object[] arr = c.toArray();
        System.out.println(Arrays.toString(arr));

        /*
         * 2
         * false
         * true
         * Apple
         * Cherry
         * Apple
         * Cherry
         * Apple
         * Cherry
         * [Apple, Cherry]
         */
    }
}
```

记住这些方法，几乎适用于所有集合，这就是面向接口编程的好处，学会一套 API，几乎到处都能用。

## 三大子接口

### `List<E>` 有序、可重复、有下标

- 有序指的是插入顺序，不是大小顺序，我们先放入 A，再放入 B，那么遍历的顺序就是 A、B。
- 可重复：同一个元素可以加入多次
- 有下标：可以用 `get(int index)` 按照位置访问

示例代码：

```java
List<String> list = new ArrayList<>();
list.add("A");
list.add("B");
list.add("A");              // 允许重复
System.out.println(list);   // [A, B, A]
System.out.println(list.get(1));  // B，按下标取
```

经典场景：购物车、历史记录、需要按照顺序处理的数据。

### `Set<E>` 不重复、通常无序

- 不重复：加入相同元素会被自动忽略（靠 `equals`​ 和 `hashCode` 判断）
- 通常无序：`HashSet`​ 完全无序，`LinkedHashSet`​ 保留插入顺序，`TreeSet` 按大小排序
- 没有下标：不能 `get(0)`，只能遍历

示例代码：

```java
Set<String> set = new HashSet<>();
set.add("A");
set.add("B");
set.add("A");               // 重复，被忽略
System.out.println(set);    // [A, B]，只有两个
System.out.println(set.size()); // 2
// set.get(0);              // ❌ 编译错误，Set 没有 get(int) 方法
```

经典场景：去重、权限集合、标签集合

### `Queue<E>` 先进后出为主

Queue 用来实现排队场景，主要方法是 `offer`​ 入队和 `poll` 出队。

示例代码：

```java
Queue<String> queue = new LinkedList<>();
queue.offer("first");
queue.offer("second");
queue.offer("third");

System.out.println(queue.poll());  // first，先进先出
System.out.println(queue.poll());  // second
System.out.println(queue.peek());  // third，查看但不取出
```

Queue 还有一个子接口 `Deque`，两头都能进出，既能当队列，也能当栈用。ArrayDeque 是现在推荐的栈实现（比老的 Stack 类好用）。

经典场景：任务队列、消息缓冲、BFS 广度优先搜索

### 对比

直接上三个子接口的对比表格：

|接口|是否有序|是否可重复|是否有下标|经典实现|
| -----| ------------------| ----------| ----------| ----------------------|
|List|有序（插入顺序）|可重复|有|ArrayList、LinkedList|
|Set|看实现|不可重复|无|HashSet、TreeSet|
|Queue|有序（按队列规则）|可重复|无|LinkedList、ArrayDeque|

## 多态调用

这就是面向接口的优点，可以看看代码：

```java
public static void printAll(Collection<String> c) {
    // 参数是 Collection，意味着 List、Set、Queue 都能传进来
    for (String s : c) {
        System.out.println(s);
    }
}

public static void main(String[] args) {
    List<String> list = new ArrayList<>();
    list.add("a"); list.add("b");

    Set<String> set = new HashSet<>();
    set.add("x"); set.add("y");

    printAll(list);  // ✅
    printAll(set);   // ✅
}
```

如果 `printAll`​ 的参数写成 `ArrayList<String>`​，那么 `HashSet` 就传不进来了，参数类型越往父接口靠近，方法的适用范围越广。

## 小结

总结一下目前的需要记住的点：

1. Iterable 是最顶层接口，支持 for-each 的本质是实现了它
2. Collection 三大子接口：List、Set、Queue
3. Map 不在这个体系里，它是独立的一套
4. LinkedList 身兼二职：既是 List 又是 Deque
5. 声明变量用接口、方法参数用接口，是集合编程的基本素养
