Collection 和 Collections 都是位于 `java.util` 包下的类

Collection 是集合类的父类，它是一个顶级接口，大部分抽象类比如说 `AbstractList`、`AbstractSet` 都继承了 Collection 类，Collection 类只定义一节标准方法比如说 add、remove、set、equals 等，具体的方法由抽象类或者实现类去实现。

Collections 是集合类的工具类，Collections 提供了一些工具类的基本使用

* sort 方法，对当前集合进行排序, 实现 Comparable 接口的类，只能使用一种排序方案，这种方案叫做自然比较
* 比如实现线程安全的容器 `Collections.synchronizedList`、 `Collections.synchronizedMap` 等
* reverse 反转，使用 reverse 方法可以根据元素的自然顺序 对指定列表按降序进行排序。
* fill，使用指定元素替换指定列表中的所有元素。

有很多用法，读者可以翻阅 Collections 的源码查看，Collections 不能进行实例化，所以 Collections 中的方法都是由 `Collections.方法` 直接调用。