因为 HashMap 不是一个线程安全的容器，所以并发场景下推荐使用 `ConcurrentHashMap` ，或者使用线程安全的 HashMap，使用 `Collections` 包下的线程安全的容器，比如说

```java
Collections.synchronizedMap(new HashMap());
```

还可以使用 HashTable ，它也是线程安全的容器，基于 key-value 存储，经常用 HashMap 和 HashTable 做比较就是因为 HashTable 的数据结构和 HashMap 相同。

上面效率最高的就是 ConcurrentHashMap。