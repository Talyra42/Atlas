## Map 接口概览

`Map<K, V>` 存储的是键值对，key 不可重复，value 可以重复；它不属于 Collection 体系，是独立的一套东西。

常见的实现类有：

|实现类|底层结构|有序性|线程安全|
| -----------------| --------------------| ------------| --------|
|HashMap|数组 + 链表 + 红黑树|无序|❌|
|LinkedHashMap|HashMap + 双向链表|插入顺序|❌|
|TreeMap|红黑树|key 自然顺序|❌|
|Hashtable|数组 + 链表|无序|✅|
|ConcurrentHashMap|数组 + 链表 + 红黑树|无序|✅|

## Map 的基本用法

直接上代码：

```java
package com.lc.main;

import java.util.HashMap;
import java.util.Map;

public class Demo {
    public static void main(String[] args) {
        Map<String, Integer> map = new HashMap<>();

        // 增、改
        map.put("apple", 10);
        map.put("banana", 20);
        map.put("apple", 15); // 覆盖了上面的value

        // 查
        System.out.println(map.get("apple"));
        System.out.println(map.getOrDefault("cherry", 0)); // key 不存在则返回第二个参数
        System.out.println(map.containsKey("banana")); // 是否包含key
        System.out.println(map.containsValue(20)); // 是否包含值

        // 删
        map.remove("banana");

        // 遍历
        for (Map.Entry<String, Integer> e : map.entrySet()) {
            System.out.println(e.getKey() + " = " + e.getValue());
        }

        // 或者只遍历 key
        for (String k : map.keySet()) System.out.println(k);

        // 或者是使用Lambda表达式
        map.forEach((k, v) -> System.out.println(k + " = " + v));

        /*
         * 15
         * 0
         * true
         * true
         * apple = 15
         * apple
         * apple = 15
         */
    }
}
```

当然，我们不建议第二种遍历，如果我们需要获取元素，直接通过 entrySet 就可以了。

## HashMap 底层结构

HashMap 是面试的重灾区，一定要吃透；JDK 8 之后它的底层是数组 + 链表 + 红黑树：

```txt
索引 0    1    2    3    4    5    6    7
数组（桶）：  [ ][Node][ ][Node][ ][ ][Node][ ]
                  ↓         ↓                ↓
                Node      Node             Node
                  ↓         ↓                ↓
                Node      Node (链表长度 > 8 时变红黑树)
                            ↓
                           ...
```

源码里的核心字段为：

```java
transient Node<K,V>[] table;       // 数组，每个位置叫一个"桶"(bucket)
transient int size;                // 实际键值对数量
int threshold;                     // 扩容阈值 = capacity * loadFactor
final float loadFactor;            // 负载因子，默认 0.75

static class Node<K, V> {
    final int hash;    // key 的哈希值，缓存起来避免重复计算
    final K key;
    V value;
    Node<K,V> next;    // 链表的下一个节点
}
```

还有几个关键的常量：

```java
DEFAULT_INITIAL_CAPACITY = 16;     // 默认初始容量
DEFAULT_LOAD_FACTOR = 0.75f;       // 默认负载因子
TREEIFY_THRESHOLD = 8;             // 链表长度达到 8 转红黑树
UNTREEIFY_THRESHOLD = 6;           // 红黑树节点 ≤ 6 转回链表
MIN_TREEIFY_CAPACITY = 64;         // 数组长度 ≥ 64 才允许树化
```

## Put 流程

往 Map 里面存放数据是最核心的流程，我们进行拆解：

1. 如果 table 为空，则进行初始化（默认 16）
2. 根据 key 的 hash 计算下标（`i = (n - 1) & hash`）
3. 如果 `table[i]` 为空，直接 new Node 放进去
4. 如果 `table[i]` 不为空（发生了哈希冲突）：
   1. 如果第一个节点的 key 和新 key 相等，覆盖 value
   2. 如果是红黑树节点，按照树的方式插入
   3. 否则遍历链表
      1. 找到相同 key，覆盖
      2. 走到链表末尾，尾插新节点
      3. 插入后链表长度大于等于 8 且数组长度大于等于 64，链表转换为红黑树
5. `size++`，如果 size 大于 threshold，则进行扩容

计算下标的小技巧：

```java
i = (n - 1) & hash
```

因为位运算比取模运算快得多，但它成立有个前提：n 必须是 2 的幂次方，当 n 是 2 的幂次方时，结果等价于 `hash % n`。

这就是为什么 HashMap 的容量永远都是 2 的幂，即便我们规定大小 `new HashMap<>(10)`，它也会自动将容量变为 16。

---

hash 方法的扰动：

```java
static final int hash(Object key) {
    int h;
    return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
}
```

为什么要把 hashCode 的高 16 位和低 16 位异或呢？这是因为 `(n - 1) & hash` 这一步其实只用到了 hash 的低几位，高位信息其实用不上，这样可以减少哈希冲突。

## 为什么引入红黑树

JDK 8 之前，HashMap 只有数组 + 链表，如果大量 key 哈希值相同，全部挤到同一个桶里，链表会越来越长，查找退化为 O(n)。

极端情况下，比如有人恶意构造哈希冲突，这会编程 DoS 攻击。JDK8 的优化：当链表长度大于等于 8 且数组长度大于等于 64 的时候，链表转化为红黑树，查找从 O(n) 降低为 O(log n)。

为什么这里是 8 呢？是因为在哈希函数分布良好的情况下，一个桶里出现 8 个冲突的概率小于千万分之一，走到这一步说明哈希函数可能有问题，需要树化保底。

## 扩容机制

当 `size > capacity * loadFactor` 的时候，触发扩容：

1. 新容量 = 旧容量 x 2（保持 2 的幂次方）
2. 新阈值 = 新容量 x 0.75
3. 把旧数组的每个节点重写计算位置，迁移到新数组

重新计算位置时，JDK 8 发现了一个规律：每个节点新位置要么和原来一样，要么是新位置 + 旧容量，二选一。

原因：扩容后 n 由 16 变为 32，下标计算由 `hash & 15`​ 变为 `hash & 31`，差别只在于 hash 的第五位：

- 第五位是 0 → 新下标 = 旧下标
- 第五位是 1 → 新下标 = 旧下标 + 16

这样迁移的时候不需要重新计算 hash，判断一位 bit 就行，性能提升很大。

---

同理，如果我们预知要放多少个元素，还是指定初始容量，避免多次扩容：

```java
// 准备放 1000 个，按 loadFactor 0.75 算，容量至少要 1000/0.75 ≈ 1334
// HashMap 会向上取到 2048
Map<String, Integer> map = new HashMap<>(2048);
```

## HashMap 的线程不安全

HashMap 在多线程下会出现各种问题，下面列举一下问题。

### JDK 7 扩容导致的死循环

JDK 7 的链表扩容用的是头插法，并发扩容可能导致链表形成环，后续 get 死循环打满 CPU，JDK 8 改用尾插法解决了这个问题。

### 数据丢失

即使在 JDK 8，两个线程同时 put 到同一个桶，同时发现这个桶为空，同时创建新节点，后写入的会覆盖前面的，导致一个 put 丢失。

### size 不准

`size++` 不是原子操作，多线程下计数会错乱。

多线程场景绝对不要使用 HashMap，用 ConcurrentHashMap。

## ConcurrentHashMap

### JDK 7 分段锁

JDK 7 的 ConcurrentHashMap 把整个表分为了 16 个 Segment，每个 Segment 是一个小的 HashMap，自带一把锁。

不同的 Segment 上的操作可以并发执行，同一个 Segment 上的操作才串行。

```txt
ConcurrentHashMap
    ├─ Segment[0]  (lock)  → HashEntry[]
    ├─ Segment[1]  (lock)  → HashEntry[]
    ├─ ...
    └─ Segment[15] (lock)  → HashEntry[]
```

相当于把一把大锁拆分为 16 把小锁，并发度最高 16。

### JDK 8 CAS + synchronized

JDK 8 彻底重写了，放弃了 Segment，改成和 HashMap 一样的数组 + 链表 + 红黑树结构，锁粒度细化到每个桶。

```java
// put 流程的简化版
if (table[i] == null) {
    // 桶为空 → CAS 方式写入，无锁
    casTabAt(tab, i, null, newNode);
} else {
    // 桶不为空 → 锁住这个桶的首节点
    synchronized (table[i]) {
        // 在链表或红黑树上操作
    }
}
```

两个要点：

1. 桶为空时用 CAS：CAS 是一种无锁的原子操作，比加锁快
2. 桶不为空时锁首节点：锁的粒度是单个桶，不同桶的写操作完全并发

这样并发度从 JDK 7 的 16 提升到了数组长度，性能大幅提升。

### size 怎么算

JDK 8 用了一个类似 LongAdder 的机制，用多个 CounterCell 分散计数，读的时候把所有的 Cell 累加起来，避免了单个计数器的竞争。

### 注意点

ConcurrentHashMap 不支持 null key 和 null value，原因是并发场景下，`map.get(k)` 返回 null 时无法区分 key 不存在还是 value 就是 null，这种歧义在并发下可能导致 bug。

而 HashMap 是单线程用的，可以先 `containsKey`​ 再 `get`，不会有歧义。

## Map 实现类选型

直接上表格：

|场景|推荐|
| --------------------------------| -------------------|
|单线程，无序，最快|HashMap|
|单线程，要求插入顺序|LinkedHashMap|
|单线程，要求 key 排序 / 范围查询|TreeMap|
|多线程|CocurrentHashMap|
|多线程且旧代码兼容|Hashtable（已过时）|

## LinkedHashMap 的 LRU 缓存

LinkedHashMap 有个构造参数 accessOrder，设置为 true 以后，每次 get 都会把该节点移动到链表尾部，配合 removeEldestEntry 方法，只需要几行代码就可以实现一个 LRU 缓存。

```java
class LRUCache<K, V> extends LinkedHashMap<K, V> {
    private final int capacity;

    public LRUCache(int capacity) {
        super(capacity, 0.75f, true);  // accessOrder = true
        this.capacity = capacity;
    }

    @Override
    protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > capacity;  // 超过容量时自动删除最老的
    }
}

LRUCache<Integer, String> cache = new LRUCache<>(3);
cache.put(1, "a");
cache.put(2, "b");
cache.put(3, "c");
cache.get(1);         // 1 被访问，移到尾部
cache.put(4, "d");    // 容量满了，删除最老的 2
System.out.println(cache);  // {3=c, 1=a, 4=d}
```

这是 LinkedHashMap 的一个经典用法，面试题也常考。

## 小结

总结一下我们学到的东西：

1. HashMap 底层 = 数组 + 链表 + 红黑树，容量永远是 2 的幂
2. Put 流程：算 hash → 定位桶 → 冲突时链表 / 红黑树处理 → 必要时扩容
3. 链表长度 大于等于 8 且数组大于等于 64 时树化，节点小于等于 6 时退化
4. 扩容 2 倍，JDK 8 用 bit 位判断优化迁移
5. HashMap 线程不安全，并发下会丢数据、size 错乱
6. ConcurrentHashMap JDK 8 用 CAS + synchronized 锁桶，并发度 = 数组长度
7. ConcurrentHashMap 不允许 null key / value
8. LinkedHashMap 可以实现 LRU 缓存
