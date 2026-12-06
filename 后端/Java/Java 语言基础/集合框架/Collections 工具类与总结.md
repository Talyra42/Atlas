## Collections 工具类

包为 `java.uril.Collections`​（注意带 `s`，不要混在一起了），它是一个静态工具类，提供了一堆操作集合的方法。

### 排序

```java
List<Integer> list = new ArrayList<>(Arrays.asList(3, 1, 4, 1, 5, 9, 2, 6));

Collections.sort(list);                          // 升序
Collections.sort(list, (a, b) -> b - a);         // 自定义比较器（降序）
Collections.reverse(list);                       // 反转
Collections.shuffle(list);                       // 随机打乱
```

当然，Java 8 之后更推荐使用 `list.sort(comparator)`，是 List 接口自带的方法，效果是一样的。

### 查找与统计

```java
List<Integer> list = Arrays.asList(1, 3, 5, 7, 9);

Collections.max(list);            // 9
Collections.min(list);            // 1
Collections.frequency(list, 5);   // 5 出现的次数：1
Collections.binarySearch(list, 7); // 二分查找，返回下标 3（要求已排序）
```

### 不可变集合

```java
List<String> list = new ArrayList<>(Arrays.asList("a", "b"));
List<String> readOnly = Collections.unmodifiableList(list);
readOnly.add("c");   // ❌ UnsupportedOperationException
```

`unmodifiableXxx` 返回一个只读包装，写操作会抛出异常，需要注意它是包装，不是复制，原来的 list 变了，这里的 readOnly 也会跟着变。

Java 9 之后有更加简洁的写法：

```java
List<String> list = List.of("a", "b", "c");        // 不可变
Set<String> set = Set.of("x", "y");                // 不可变
Map<String, Integer> map = Map.of("a", 1, "b", 2); // 不可变
```

`List.of()` 创建的集合完全不可变，内部都不能修改，更加安全。

### 线程安全包装

```java
List<String> syncList = Collections.synchronizedList(new ArrayList<>());
Map<String, Integer> syncMap = Collections.synchronizedMap(new HashMap<>());
Set<String> syncSet = Collections.synchronizedSet(new HashSet<>());
```

这是给非线程安全的集合套一层 `synchronized` 包装，不推荐用于高并发场景，它本质是一把全表大锁，性能比 ConcurrentHashMap、CopyOnWriteArrayList 差很多。

并且有个坑，遍历时需要手动加锁：

```java
synchronized (syncList) {  // 必须手动加锁
    for (String s : syncList) {
        // ...
    }
}
```

不然遍历过程中其他线程仍然可能修改集合，照样出问题。

### 创建空集合 / 单元素集合

```java
List<String> empty = Collections.emptyList();    // 不可变空 list
Set<String> emptySet = Collections.emptySet();
Map<String, Integer> emptyMap = Collections.emptyMap();

List<String> single = Collections.singletonList("only one");  // 只含一个元素
```

`emptyList()`​ 比 `new ArrayList<>()` 更省内存，它是单例的，在方法返回空结果时用它更加合适。

```java
public List<User> findUsers(String name) {
    if (name == null) return Collections.emptyList();   // 不要返回 null
    // ...
}
```

## 线程安全集合对比

集中对比一下：

前面零散讲过几个，这里集中对比一下：

|非线程安全|线程安全替代|机制|适用场景|
| ----------------| ------------| -------------------------| ------------------|
|`ArrayList`|`Collections.synchronizedList`|全表锁|不推荐，旧代码兼容|
|`ArrayList`|`CopyOnWriteArrayList`|写时复制|读多写极少|
|`HashMap`|`Collections.synchronizedMap`|全表锁|不推荐|
|`HashMap`|`ConcurrentHashMap`|CAS + 锁桶|通用并发场景|
|`HashSet`|`CopyOnWriteArraySet`|基于 CopyOnWriteArrayList|读多写少|
|`HashSet`|`ConcurrentHashMap.newKeySet()`|基于 ConcurrentHashMap|通用并发场景|
|`LinkedList`（队列用法）|`ConcurrentLinkedQueue`|CAS 无锁|高并发队列|
|`LinkedList`（队列用法）|`LinkedBlockingQueue`|锁 + 条件变量|生产者-消费者|

记住两个原则：

1. 多线程 Map → ConcurrentHashMap，几乎不会错
2. 多线程 List → 看读写比例，读多写少用 CopyOnWriteArrayList，读写都频繁就考虑用 ConcurrentHashMap 模拟，或者加外部锁

## CopyOnWriteArrayList 详解

我们需要清楚它的原理和取舍。

```java
// 源码简化
public class CopyOnWriteArrayList<E> {
    private volatile Object[] array;   // volatile 保证可见性

    public boolean add(E e) {
        synchronized (lock) {
            Object[] old = array;
            Object[] newArr = Arrays.copyOf(old, old.length + 1);  // 复制
            newArr[old.length] = e;
            array = newArr;            // 替换引用
        }
        return true;
    }

    public E get(int index) {
        return (E) array[index];       // 完全无锁
    }
}
```

核心思想：

- 读完全无锁，速度极快
- 写时复制整个数组，加锁保证只有一个线程在复制
- 写完后用新数组替换旧数组，旧数组上的迭代器继续走自己的快照，互不影响

优点：读性能极高，迭代时不会抛出 CME

缺点：

- 每次写都复制整个数组，写多了会性能崩盘
- 内存占用高（短时间内有两份数组）
- 数据弱一致性，读到的可能是刚才的数据，不是最新的

适用场景：监听器列表、白名单黑名单、配置项

## 集合选型决策树

把整个集合框架的选择浓缩为一棵决策树：

```txt
我要存的是？
├─ 单值
│  ├─ 要不要去重？
│  │  ├─ 不要 → List
│  │  │  ├─ 单线程 → ArrayList（默认选）
│  │  │  └─ 多线程
│  │  │     ├─ 读多写少 → CopyOnWriteArrayList
│  │  │     └─ 读写均衡 → 加锁的 ArrayList 或换设计
│  │  │
│  │  └─ 要去重 → Set
│  │     ├─ 单线程
│  │     │  ├─ 不关心顺序 → HashSet（默认选）
│  │     │  ├─ 要插入顺序 → LinkedHashSet
│  │     │  └─ 要排序 → TreeSet
│  │     └─ 多线程 → ConcurrentHashMap.newKeySet()
│  │
│  └─ 当队列用 → Queue
│     ├─ 单线程 → ArrayDeque
│     └─ 多线程
│        ├─ 无界无锁 → ConcurrentLinkedQueue
│        └─ 生产消费模型 → LinkedBlockingQueue
│
└─ 键值对 → Map
   ├─ 单线程
   │  ├─ 不关心顺序 → HashMap（默认选）
   │  ├─ 要插入顺序 / 实现 LRU → LinkedHashMap
   │  └─ 要 key 排序 / 范围查询 → TreeMap
   └─ 多线程 → ConcurrentHashMap
```

记住默认选择：ArrayList、HashSet、HashMap、ConcurrentHashMap；这四个能够覆盖 90% 以上的开发场景。

## 性能对比表

|操作|ArrayList|LinkedList|HashMap|TreeMap|HashSet|TreeSet|
| :--------------| ---------| ----------| -------| --------| -------| --------|
|添加（尾/末）|O(1)\*|O(1)|O(1)\*|O(log n)|O(1)\*|O(log n)|
|按下标/key 访问|O(1)|O(n)|O(1)\*|O(log n)|—|—|
|查找元素|O(n)|O(n)|O(1)\*|O(log n)|O(1)\*|O(log n)|
|删除|O(n)|O(n)|O(1)\*|O(log n)|O(1)\*|O(log n)|
|内存占用|小|大|中|中|中|中|

其中，带有 `*` 代表均摊，最坏的情况可能退化。
