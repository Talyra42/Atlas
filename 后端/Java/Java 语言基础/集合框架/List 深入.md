## 底层数据结构

ArrayList 和 LinkedList，它们的所有差异，根源都在底层数据结构不同，记住这一点，其他性能差异都是它的推论。

### ArrayList

底层是动态数组，其中的关键字段如下：

```java
// ArrayList 源码里最核心的字段（JDK 8+）
transient Object[] elementData;   // 真正存数据的数组
private int size;                 // 实际元素个数（不是数组长度！）
```

内存中，其实和我们手动实现查不太多：

```txt
elementData:  [A][B][C][D][ ][ ][ ][ ][ ][ ]
               0  1  2  3  4  5  6  7  8  9
               ↑           ↑              ↑
             首元素       size=4       capacity=10
```

其中：

- capacity：底层数组的实际长度
- size：真正装了多少个元素
- 容量总是大于等于大小，多出来的位置是预留空间，用来给我们 add 用的

### LinkedList

底层是双向链表，核心接口如下：

```java
// LinkedList 源码里的核心结构
private static class Node<E> {
    E item;          // 数据
    Node<E> next;    // 指向下一个节点
    Node<E> prev;    // 指向上一个节点
}

transient Node<E> first;  // 头节点
transient Node<E> last;   // 尾节点
transient int size;
```

内存布局则是靠指针串联起来的：

```txt
first → [prev=null | A | next] ⇄ [prev | B | next] ⇄ [prev | C | next=null] ← last
```

关键区别：ArrayList 的元素在内存里是连续的，LinkedList 的节点是分散的，靠引用连接起来。

## ArrayList 的扩容机制

这是面试的高频考点，一定要搞清楚！

```java
ArrayList<Integer> list = new ArrayList<>();  // 初始容量 0（JDK 8 起是懒加载）
list.add(1);  // 第一次 add 时扩容到 10
```

扩容规则：当 `size == capacity` 再 add 时触发扩容：

1. 新容量 = 旧容量 + 就容量 / 2 = 旧容量的 1.5 倍
2. 创建一个更大的数组
3. 把老数组的数据整个复制到新数组（`Arrays.copyOf`）
4. 把 `elementData` 指向新数组

所以，如果我们预先知道需要存储 1000 个元素，可以一开始就指定容量，避免反复扩容复制：

```java
// 反复扩容，性能差
List<Integer> list1 = new ArrayList<>();
for (int i = 0; i < 10000; i++) list1.add(i);

// 没有扩容开销
List<Integer> list2 = new ArrayList<>(10000);
for (int i = 0; i < 10000; i++) list2.add(i);
```

LinkedList 没有扩容的概念，毕竟是链表，有一个新的元素，就挂一个新的 Node 上去，最大取决于内存的大小限制。

## 核心操作的性能对比

这是一定要记住的表：

|操作|ArrayList|LinkedList|原因|
| ---------------| ---------| ----------------| ------------------------------------------|
|`get(i)` 按下标访问|O(1)|O(n)|数组直接算偏移量，链表得从头走|
|`add(e)` 尾部追加|O(1) 均摊|O(1)|数组直接放在 size 位置；链表接到 last 后面|
|`add(0, e)` 头部插入|O(n)|O(1)|数组要把所有元素后移；链表改两个指针就好|
|`add(i, e)` 中间插入|O(n)|O(n)|数组要搬移；链表要先走到 i 再改指针|
|`remove(i)` 按下标删除|O(n)|O(n)|同上|
|`contains(e)` 查找|O(n)|O(n)|同上|
|内存占用|小|大（节点，指针）|-|

可以通过代码验证一下头部插入的性能差异：

```java
package com.lc.main;

import java.util.*;

public class Demo {
    public static void main(String[] args) {
        int n = 100_100;

        // ArrayList
        List<Integer> arrayList = new ArrayList<>();
        long t1 = System.currentTimeMillis();
        for (int i = 0; i < n; i++) {
            arrayList.add(0, i);
        }
        System.out.println("ArrayList 头部插入：" + (System.currentTimeMillis() - t1) + " ms");

        // LinkedList
        List<Integer> linkedList = new LinkedList<>();
        long t2 = System.currentTimeMillis();
        for (int i = 0; i < n; i++) {
            linkedList.add(0, i);
        }
        System.out.println("LinkedList 头部插入：" + (System.currentTimeMillis() - t2) + " ms");

        /*
         * ArrayList 头部插入：175 ms
         * LinkedList 头部插入：3 ms
         */
    }
}
```

可以看到，我的机器上这个差距都有几十倍了；如果反过来，我们通过 `get(i)` 进行访问，则这里的效率就会反过来了：

```java
package com.lc.main;

import java.util.*;

public class Demo {
    public static void main(String[] args) {
        int n = 100_100;

        // ArrayList
        List<Integer> arrayList = new ArrayList<>();
        long t1 = System.currentTimeMillis();
        for (int i = 0; i < n; i++) {
            arrayList.add(0, i);
        }
        System.out.println("ArrayList 头部插入：" + (System.currentTimeMillis() - t1) + " ms");

        // LinkedList
        List<Integer> linkedList = new LinkedList<>();
        long t2 = System.currentTimeMillis();
        for (int i = 0; i < n; i++) {
            linkedList.add(0, i);
        }
        System.out.println("LinkedList 头部插入：" + (System.currentTimeMillis() - t2) + " ms");

        // 新增代码，查询
        long t3 = System.currentTimeMillis();
        for (int i = 0; i < n; i++) {
            arrayList.get(i);
        }
        System.out.println("ArrayList get：" + (System.currentTimeMillis() - t3) + " ms");

        long t4 = System.currentTimeMillis();
        for (int i = 0; i < n; i++) {
            linkedList.get(i);
        }
        System.out.println("LinkedList get：" + (System.currentTimeMillis() - t4) + " ms");

        /*
         * ArrayList 头部插入：174 ms
         * LinkedList 头部插入：2 ms
         * ArrayList get：0 ms
         * LinkedList get：2514 ms
         */
    }
}
```

可以看到，这里甚至用了两秒多，这个效率还是差非常多的。

## ArrayList 的 `add(e)` 均摊 O(1)

这是一个容易被问到的细节，因为扩容那一次是 O(n)，怎么能说 add 是 O(1)呢？

这是因为，扩容不是每次都发生，假设我们可以连续 add 100 万次：

- 大部分 add 只是把元素放入 `elementData[size++]`，O(1)
- 只有少数几次触发扩容，每次扩容的代价均摊到后面很多次 add 上

算下来，平均每次 add 仍然是常数时间，所以叫做均摊。

## LinkedList 中间插入其实不快

很多教材都会说，链表中间插入是 O(1)，这其实是有前提的：我们已经拿到了那个位置的节点引用。

但是如果我们调用的是 `linkedList.add(5000, x)`，那么 LinkedList 得：

1. 从 first 开始往后走 5000 步，找到第 5000 个节点：O(n)
2. 修改两个指针插入新节点：O(1)

总体还是 O(n)，而且常数因子比 ArrayList 还大（需要跳指针，缓存不友好）。

所以实际测试中，我们就会发现：中间插入，ArrayList 往往比 LinkedList 更快，虽然理论复杂度一样；这就是为什么现代 Java 实践中 LinkedList 越来越少用的原因之一。

## 什么时候用哪个

这是最为实用的结论：

用 ArrayList 的场景（绝大多数情况）：

- 需要按照下标频繁访问
- 主要是尾部追加
- 数据量不确定但读多写少
- 没想好的时候默认用它就好

用 LinkedList 的场景（其实很少）：

- 频繁在头部增删（此时才有明显优势）
- 需要当队列、双端队列、栈用（它实现了 Deque）
- 但即使是队列场景，ArrayDeque 通常更快，更推荐

实际业务：

- ArrayList 的使用占比通常超过 95%，LinkedList 的作者 Josh Bloch 自己都说过 “我写了 LinkedList，但我从来不用它。”

主要原因是链表对 CPU 缓存极不友好，每次跳 next 指针都可能 cache miss，而数组是连续内存，CPU 一次能预取一大片，现代硬件让数组的理论劣势在实际中往往被反超。

## 常见坑点

### `ArrayList.remove` 重载陷阱

对于 int 这种类型，remove 的话，到底如何 remove 元素？

```java
List<Integer> list = new ArrayList<>();
list.add(1); list.add(2); list.add(3);

list.remove(1);                   // ⚠️ 调用的是 remove(int index)，删除下标 1 的元素（即 2）
list.remove(Integer.valueOf(1));  // ✅ 这才是按元素删除值为 1 的
```

一定记住，只有传入包装类，才是按照值进行删除，否则就是按照下标进行删除！

### `Arrays.asList` 返回类型

这里需要注意，Arrays.asList 返回的是 Arrays 内部类 ArrayList，它是固定长度的：

```java
List<Integer> list = Arrays.asList(1, 2, 3);
list.add(4);   // 抛 UnsupportedOperationException
```

如果需要一个可以转换长度的 ArrayList，则需要这样做：

```java
List<Integer> list = new ArrayList<>(Arrays.asList(1, 2, 3));
list.add(4);
```

## 小结

我们需要记住：

1. ArrayList 就是动态数组，LinkedList 就是双向链表
2. ArrayList 扩容规则：1.5 倍，复制整个数组，预知大小需要指定初始容量
3. 随机访问看 ArrayList，头部增删看 LinkedList，其他场景 ArrayList 一般更快
4. LinkedList 中间插入 O(1) 有前提，需要先定位到节点
5. 默认用 ArrayList，LinkedList 现在基本被 ArrayDeque 取代
6. 小心 `remove(int)`​ 和 `remove(Object)` 的重载歧义
