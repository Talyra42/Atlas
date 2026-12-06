## Set 的三个实现类

记住下面的这个图表，很重要：

|实现类|底层结构|是否有序|性能|
| -------------| ------------------------| ----------------| ---------------------------|
|HashSet|哈希表（其实是 HashMap）|无序|增删查 O(1)|
|LinkedHashSet|哈希表 + 双向链表|插入顺序|增删查 O(1)，略慢于 HashSet|
|TreeSet|红黑树|自然顺序（大小）|增删查 O(log n)|

## HashSet 底层

HashSet 的内部其实就是一个 HashMap，可以看看它的一部分源码：

```java
public class HashSet<E> implements Set<E> {
    private transient HashMap<E, Object> map;   // 内部就是一个 HashMap
    private static final Object PRESENT = new Object();  // 占位用的假 value

    public boolean add(E e) {
        return map.put(e, PRESENT) == null;     // 把元素当 key，value 统一用 PRESENT
    }

    public boolean contains(Object o) {
        return map.containsKey(o);
    }
}
```

也就是说，HashSet 把我们 add 进去的元素当做 HashMap 的 key，value 统一放一个占位对象，Set 不重复的特性，完全来自于 HashMap 的 key 不重复。

所以学会了 HashMap，你就学会了 HashSet；我们先记住，哈希表通过先计算哈希值定位桶，再用 equals 比较来判断元素是否相等。

## HashSet 去重两步走

当我们调用 `set.add(obj)` 时，它内部是这样判断的：

1. 调用 `obj.hashCode()` 算出哈希值，定位到某个桶
2. 如果桶里有元素，再用 `equals()` 逐个比对
   1. 如果 equals 返回 true，认为重复，不加入
   2. 如果 equals 返回 false，加入这个桶

这意味着两个对象被判定为相同的条件是：

- hashCode 返回相同的值
- equals 返回 true

## 典型案例 自定义对象去重

如果我们想要通过 HashSet 去重：

```java
package com.lc.main;

import java.util.*;

class Student {
    String name;
    int age;

    public Student(String name, int age) {
        this.name = name;
        this.age = age;
    }
}

public class Demo {
    public static void main(String[] args) {
        Set<Student> set = new HashSet<>();

        set.add(new Student("Alice", 20));
        set.add(new Student("Alice", 20));
        set.add(new Student("Alice", 20));

        System.out.println(set.size()); // 3
    }
}
```

显然，输出的和我们预期的 1 是不相符的，这是因为我们没有重载 hashCode 和 equals，默认继承 Object：

- `Object.hashCode()` 默认根据对象的内存地址算哈希值，两个 new 出来的对象地址不同，哈希值不同
- `Object.equals()`​ 默认就是 `==`，比较的是引用

几个 `new Student()` 在 JVM 里是两个不同的对象，地址不同，所以 HashSet 认为它们不重复。

---

正确做法就是重写这两个方法：

```java
import java.util.*;

class Student {
    String name;
    int age;

    public Student(String name, int age) {
        this.name = name;
        this.age = age;
    }

    @Override
    public boolean equals(Object obj) {
        if (this == obj) return true;
        if (!(obj instanceof Student)) return false;
        Student s = (Student) obj;
        return age == s.age && Objects.equals(name, s.name);
    }

    @Override
    public int hashCode() {
        return Objects.hash(name, age);
    }
}
```

这个时候再运行代码，输出的就是 1 了。

当然，实际开发中，我们不需要手写这么多东西，直接实用 Lombok 的 `@EqualsAndHashCode` 注解就好。

## hashCode 和 equals 的约定

Java 规定了一个必须遵守的约定：如果两个对象 equals 返回 true，那么它们的 hashCode 必须相等，反之不然。

违反会怎么样呢？这会导致 HashSet 或者 HashMap 出现诡异的 Bug：

```java
package com.lc.main;

import java.util.*;

class Student {
    String name;
    int age;

    public Student(String name, int age) {
        this.name = name;
        this.age = age;
    }

    // 没有实现 equals 仅仅实现了 hashCode
    @Override
    public int hashCode() {
        return Objects.hash(name, age);
    }
}

public class Demo {
    public static void main(String[] args) {
        Student s1 = new Student("Alice", 20);
        Student s2 = new Student("Alice", 20);

        System.out.println(s1.equals(s2));
        System.out.println(s1.hashCode() == s2.hashCode());

        Set<Student> set = new HashSet<>();
        set.add(s1);
        System.out.println(set.contains(s2));

        /*
         * false
         * true
         * false
         */
    }
}
```

因为 contains 先用 hashCode 定位桶，两个哈希值不同，跑到不同的桶里找，压根找不到。

记住这个铁律：重写 equals 必须同时重写 hashCode，单独重写一个就是在埋雷。

## LinkedHashSet

HashSet 是完全无序的，我们添加的顺序和遍历的顺序没有任何关系：

```java
Set<String> hashSet = new HashSet<>();
hashSet.add("C"); hashSet.add("A"); hashSet.add("B");
System.out.println(hashSet);  // [A, B, C] 或 [B, A, C] 或其他，看哈希值
```

如果我们想要去重又想要保留加入顺序，那么我们应当使用 LinkedHashSet：

```java
Set<String> linkedSet = new LinkedHashSet<>();
linkedSet.add("C"); linkedSet.add("A"); linkedSet.add("B");
System.out.println(linkedSet);  // [C, A, B] 保证就是这个顺序
```

它的底层是 HashMap + 双向链表：HashMap 负责去重和 O(1)查找，额外的双向链表把所有节点按插入顺序串起来，遍历的时候走链表。

经典场景：需要去重但是又不想要打乱顺序，比如统计文章里出现过的不重复单词，并按出现顺序输出。

## TreeSet

TreeSet 底层是红黑树，元素会自动按照大小顺序排列：

```java
TreeSet<Integer> tree = new TreeSet<>();
tree.add(5); tree.add(1); tree.add(3); tree.add(2);
System.out.println(tree);  // [1, 2, 3, 5]，自动排序
```

因为要排序，TreeSet 必须知道哪个大哪个小，所以元素必须是可以比较的，有两种方式。

### 实现 Comparable 接口

Integer 和 String 等已经实现好了，如果是我们自定义类，则需要手动实现：

```java
class Student implements Comparable<Student> {
    String name;
    int age;

    @Override
    public int compareTo(Student other) {
        return this.age - other.age;   // 按年龄升序
    }
}

TreeSet<Student> set = new TreeSet<>();
set.add(new Student("Bob", 22));
set.add(new Student("Alice", 20));
// 遍历顺序：Alice(20), Bob(22)
```

### 传入 Comparator

在创建 Set 的时候，传入这个参数即可：

```java
// 按年龄降序
TreeSet<Student> set = new TreeSet<>((a, b) -> b.age - a.age);
set.add(new Student("Bob", 22));
set.add(new Student("Alice", 20));
// 遍历顺序：Bob(22), Alice(20)
```

这里需要注意，TreeSet 判断是否重复用的不是 equals，而是用的 compareTo/compare，这和 HashSet 完全不同！

```java
TreeSet<Student> set = new TreeSet<>((a, b) -> a.age - b.age);  // 只按年龄比
set.add(new Student("Alice", 20));
set.add(new Student("Bob", 20));    // 年龄相同，compare 返回 0 → 被认为重复！
System.out.println(set.size());     // 1
```

为了避免这种问题，比较器里面需要处理所有可能相等的字段：

```java
TreeSet<Student> set = new TreeSet<>(
    Comparator.comparingInt((Student s) -> s.age)
              .thenComparing(s -> s.name)   // 年龄相同再按名字
);
```

### TreeSet 独特技能

因为底层是有序的树，所以 TreeSet 提供了一些 HashSet 没有的方法：

```java
TreeSet<Integer> set = new TreeSet<>(Arrays.asList(1, 3, 5, 7, 9));

set.first();        // 1，最小
set.last();         // 9，最大
set.floor(6);       // 5，≤ 6 的最大元素
set.ceiling(6);     // 7，≥ 6 的最小元素
set.headSet(5);     // [1, 3]，小于 5 的子集
set.tailSet(5);     // [5, 7, 9]，≥ 5 的子集
```

这些范围查询能力让 TreeSet 在某些场景很好用，比如找到大于某个值的用户的 ID。

## 三者选型对照表

默认来说我们选择 HashSet，有顺序需求再更换另外两个就好：

|需求|推荐|
| ----------------------------------| -------------|
|就是去重，不关心顺序，速度快|HashSet|
|去重 + 保留插入顺序|LinkedHashSet|
|去重 + 按照大小排序 / 需要范围查询|TreeSet|

## 小结

需要记住如下内容：

1. HashSet 底层就是 HashMap，元素当 key，value 是固定的占位对象
2. HashSet 去重靠 hashCode + equals 两步，先定位桶，再逐个对比
3. 重写 equals 必须同时重写 hashCode
4. LinkedHashSet 多了一条双向链表维护插入顺序
5. TreeSet 用红黑树排序，判断重复靠 compareTo 返回 0，不是 equals
6. 默认用 HashSet，有顺序需求再换
